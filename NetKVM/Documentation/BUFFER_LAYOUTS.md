# NetKVM buffer layouts

This document describes how NetKVM lays out the memory of RX and TX buffers
and which scatter-gather (SG) entries it gives the device for each layout. For
the receive flow around these buffers see [RX_PATH.md](RX_PATH.md); terms are
defined in the [vocabulary](VOCABULARY.md). Packet and header semantics are in
the [VirtIO specification](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html),
section "Network Device".

The device receives each buffer as an array of `VirtIOBufferDescriptor`
(`physAddr`, `length`) declared in [VirtIO.h](../../VirtIO/VirtIO.h). The sizes
below assume `sizeof(VirtIOBufferDescriptor)` = 16.

## Contents

* [Indirect descriptors](#indirect-descriptors): one ring descriptor per buffer instead of one per SG entry
  * [Negotiation](#negotiation), [with and without](#with-and-without-indirect-descriptors), [example: number of RX buffers](#example-number-of-rx-buffers)
  * [Which ring type uses the indirect area](#which-ring-type-uses-the-indirect-area), [contents](#contents-of-the-indirect-area), [location](#where-the-indirect-area-is)
* [Virtio header](#virtio-header): the four header structures and which layouts can carry them
* [RX buffers](#rx-buffers)
  * [Layout computation](#layout-computation) and [descriptor fields](#descriptor-fields)
  * [Single-allocation buffer](#single-allocation-buffer): the whole RX data size in the header block (default MTU)
  * [Multi-allocation buffer](#multi-allocation-buffer): header block plus data allocation
    * [Memory of a data allocation](#memory-of-a-data-allocation): SG entry and MDL per allocation
    * [Separate tail](#separate-tail): tail is an SG entry in the header block (`bRxSeparateTail`)
    * [Large single allocation](#large-single-allocation): tail is appended to the data allocation (`bLargeSingleAllocation`)
    * [Tail page](#tail-page): tail does not fit in the header block, one more data page
  * [Mergeable buffer](#mergeable-buffer): one page per buffer (`CreateMergeableRxDescriptorOnInit`)
  * [Previous layout](#previous-layout) (`RX_LAYOUT_AS_BEFORE`)
* [TX descriptors](#tx-descriptors)

## Indirect descriptors

`VIRTIO_RING_F_INDIRECT_DESC` (`VIRTIO_F_INDIRECT_DESC` in the VirtIO
specification, section [Indirect Descriptors](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html#x1-460003))
lets a buffer occupy one ring descriptor, whatever the number of its SG
entries. The driver writes one descriptor per SG entry into the *indirect
area*, a block in the buffer's own memory, and puts a single ring descriptor
that points at the indirect area into the ring.

### Negotiation

The feature is optional. `bUseIndirect = AckFeature(VIRTIO_RING_F_INDIRECT_DESC)`
in `ParaNdis_InitializeContext` ([ParaNdis_Common.cpp](../Common/ParaNdis_Common.cpp))
is `true` when the device offers it. There is no registry value for it.

### With and without indirect descriptors

![One RX buffer with three SG entries, with and without indirect descriptors](indirect-descriptors.svg)

| | `bUseIndirect == true` | `bUseIndirect == false` |
| --- | --- | --- |
| Ring descriptors per buffer | 1 | The number of SG entries |
| Buffer cannot be added | No free ring descriptor | Fewer free ring descriptors than SG entries (`out + in > num_unused` in `virtqueue_add_buf_split`) |
| RX buffers the ring holds | At most the ring size | At most the ring size divided by the SG entries per buffer |
| TX: SG entries per packet (`m_SGTableCapacity` in `CTXVirtQueue::Create`) | `virtio_get_indirect_page_capacity()` = `PAGE_SIZE / sizeof(vring_desc)` = 256, at most `uMaxFragmentsInOneNB` | `GetRingSize()`, at most `uMaxFragmentsInOneNB` |
| Memory per RX buffer | `ReserveForIndirectArea` in the header block | The same reservation, unused: `PrepareRXLayout` does not test `bUseIndirect` |
| Memory per TX descriptor | `PAGE_SIZE` headers area and `PAGE_SIZE` indirect area | `PAGE_SIZE` headers area |

### Example: number of RX buffers

How the size of the RX buffer pool of a queue pair is decided:

* `CParaNdisRX::PrepareReceiveBuffers` creates and posts buffers one by one.
* It stops at `RxCapacity` (`maxRxBufferPerQueue`), or earlier when
  `AddRxBufferToQueue` fails because the ring has no room.
* The number of buffers posted becomes `m_NetMaxReceiveBuffers`.

Each posted buffer takes the ring descriptors given in the previous table. For
an assumed ring of 256 descriptors (the real size is `CVirtQueue::GetRingSize`)
and `RxCapacity >= 256`:

| SG entries per buffer | Example layouts | Possible buffers posted, without indirect descriptors | Possible buffers posted, with indirect descriptors |
| --- | --- | --- | --- |
| 1 | [Single-allocation buffer](#single-allocation-buffer) with `bAnyLayout == true`: virtio header and frame in one entry | 256 | 256 |
| 2 | [Single-allocation buffer](#single-allocation-buffer) with `bAnyLayout == false`: virtio header, frame. [Separate tail](#separate-tail) with `bAnyLayout == true`: data allocation, tail | 128 | 256 |
| 3 | [Separate tail](#separate-tail) with `bAnyLayout == false`: virtio header, data allocation, tail | 85 | 256 |

With one SG entry a buffer needs one ring descriptor either way. A smaller
`RxCapacity` limits the pool further.

### Which ring type uses the indirect area

* Split ring, `virtqueue_add_buf_split` in [VirtIORing.c](../../VirtIO/VirtIORing.c):
  only for a buffer with more than one SG entry and when a ring descriptor is
  free. A buffer with one SG entry always takes a regular ring descriptor, so
  its indirect area is never used.
* Packed ring, `virtqueue_add_buf_packed` in [VirtIORing-Packed.c](../../VirtIO/VirtIORing-Packed.c):
  whenever an indirect area is passed and a ring descriptor is free, also for
  one SG entry.
* RX: `CParaNdisRX::AddRxBufferToQueue` passes the indirect area only if
  `bUseIndirect == true`. TX: `CTXDescriptor::Enqueue` passes `m_IndirectArea`,
  which `CTXDescriptor::Create` sets only if `bUseIndirect == true`.

### Contents of the indirect area

The indirect area is an array of `struct vring_desc`, declared in
[VirtIORing.c](../../VirtIO/VirtIORing.c). An entry has the same size as
`VirtIOBufferDescriptor` (16 bytes); a packed ring uses `vring_packed_desc`,
also 16 bytes.

```c
struct vring_desc {                // 16 B, one per SG entry
    __virtio64 addr;               // physAddr of the SG entry
    __virtio32 len;                // length of the SG entry
    __virtio16 flags;              // VIRTQ_DESC_F_NEXT (1): the chain continues in the entry at index next
                                   // VIRTQ_DESC_F_WRITE (2): the device writes into the buffer
                                   // VIRTQ_DESC_F_INDIRECT (4): addr points at an indirect area, not at data
    __virtio16 next;               // index of the next entry of the chain
};
```

`virtqueue_add_buf_split` chains the entries of the indirect area: it sets
`VIRTQ_DESC_F_NEXT` and `next = i + 1` on every entry, clears `VIRTQ_DESC_F_NEXT`
on the last one, and sets `VIRTQ_DESC_F_WRITE` on every RX entry (`out == 0`).
`VIRTQ_DESC_F_INDIRECT` is set on the single ring descriptor that points at the
indirect area.

### Where the indirect area is

* RX: in the header block at offset `ReserveForHeader`, with the size
  `ReserveForIndirectArea` (`IndirectEntries` times 16, aligned up to 32).
* TX: the second `PAGE_SIZE` block of the `CTXDescriptor` memory, allocated only
  with `bUseIndirect`; see [TX descriptors](#tx-descriptors).

## Virtio header

`nVirtioHeaderSize` in `PARANDIS_ADAPTER` ([ndis56common.h](../Common/ndis56common.h))
is the size of the header that starts every RX and TX buffer. It is assigned in
`ParaNdis_InitializeContext` in [ParaNdis_Common.cpp](../Common/ParaNdis_Common.cpp).
The structures are in [virtio_net.h](../Common/virtio_net.h).

| Structure | Size | Selected when |
| --- | --- | --- |
| `virtio_net_hdr` | 10 B | `VIRTIO_F_VERSION_1` not negotiated, `bUseMergedBuffers == false` |
| `virtio_net_hdr_mrg_rxbuf` | 12 B | `VIRTIO_F_VERSION_1` not negotiated, `bUseMergedBuffers == true` |
| `virtio_net_hdr_v1` | 12 B | `VIRTIO_F_VERSION_1` negotiated, `bHashReportedByDevice == false` |
| `virtio_net_hdr_v1_hash` | 20 B | `VIRTIO_F_VERSION_1` negotiated, `bHashReportedByDevice == true` |

```c
struct virtio_net_hdr {            // 10 B
    __u8       flags;              // VIRTIO_NET_HDR_F_NEEDS_CSUM: use csum_start and csum_offset
                                   // VIRTIO_NET_HDR_F_DATA_VALID: the checksum is valid
                                   // VIRTIO_NET_HDR_F_RSC_INFO: csum_start and csum_offset carry RSC data
    __u8       gso_type;           // VIRTIO_NET_HDR_GSO_NONE, _TCPV4, _UDP, _TCPV6, _UDP_L4; | _ECN
    __virtio16 hdr_len;            // length of the Ethernet, IP, and TCP/UDP headers
    __virtio16 gso_size;           // bytes to append to hdr_len per frame
    __virtio16 csum_start;         // position to start checksumming from
    __virtio16 csum_offset;        // offset from csum_start where the checksum is placed
};

struct virtio_net_hdr_mrg_rxbuf {  // 12 B
    struct virtio_net_hdr hdr;     // the 10 bytes above
    __virtio16 num_buffers;        // number of merged RX buffers of this frame
};

struct virtio_net_hdr_v1 {         // 12 B: the same bytes as virtio_net_hdr_mrg_rxbuf, as one flat structure
    __u8       flags;              // VIRTIO_NET_HDR_F_NEEDS_CSUM: use csum_start and csum_offset
                                   // VIRTIO_NET_HDR_F_DATA_VALID: the checksum is valid
                                   // VIRTIO_NET_HDR_F_RSC_INFO: csum_start and csum_offset carry RSC data
    __u8       gso_type;           // VIRTIO_NET_HDR_GSO_NONE, _TCPV4, _UDP, _TCPV6, _UDP_L4; | _ECN
    __virtio16 hdr_len;            // length of the Ethernet, IP, and TCP/UDP headers
    __virtio16 gso_size;           // bytes to append to hdr_len per frame
    __virtio16 csum_start;         // position to start checksumming from
    __virtio16 csum_offset;        // offset from csum_start where the checksum is placed
    __virtio16 num_buffers;        // number of merged RX buffers of this frame
};

struct virtio_net_hdr_v1_hash {    // 20 B
    struct virtio_net_hdr_v1 h;    // the 12 bytes above
    __virtio32 hash_value;         // hash of the frame computed by the device
    __virtio16 hash_report;        // hash type: VIRTIO_NET_HASH_REPORT_*
    __virtio16 reserved;
};
```

The structures are defined in [virtio_net.h](../Common/virtio_net.h). The values and
semantics of the fields are in the [VirtIO specification, Network Device, Device
Operation](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html#x1-2450006).

`bAnyLayout` is the acknowledged `VIRTIO_F_ANY_LAYOUT`; it is always `true` for a
`VIRTIO_F_VERSION_1` device. It decides whether the header must be a separate
SG entry. The header structure does not depend on the layout, only its
position does:

| Layout | Possible header structures |
| --- | --- |
| `bAnyLayout == true` (header combined with the data) | Any of the four |
| `bAnyLayout == false` (header separate) | `virtio_net_hdr`, `virtio_net_hdr_mrg_rxbuf` (a legacy device) |
| [Mergeable buffer](#mergeable-buffer) | Read as `virtio_net_hdr_mrg_rxbuf` (`ProcessMergedBuffers` takes `num_buffers`). `virtio_net_hdr_v1` and `virtio_net_hdr_v1_hash` start with the same 12 bytes. |

## RX buffers

`CParaNdisRX::CreateRxDescriptorOnInit` in [ParaNdis_RX.cpp](../Common/ParaNdis_RX.cpp)
builds one `RxNetDescriptor` per buffer. The shape of an ordinary buffer comes
from `RxLayout` (`tRxLayout` in [ndis56common.h](../Common/ndis56common.h)),
computed once by `PrepareRXLayout` in [ParaNdis_Common.cpp](../Common/ParaNdis_Common.cpp)
from `nMaxDataSizeHwRx`, `nVirtioHeaderSize`, and `bAnyLayout`. The call is
made from `ParaNdis_VirtIONetInit`, before the queues are created.

![How the RX buffer layout is chosen](rx-layout-selection.svg)

### Layout computation

`nMaxDataSizeHwRx` (the largest frame the device may write):

| Condition | Value |
| --- | --- |
| `RSC.bIPv4SupportedHW` or `RSC.bIPv6SupportedHW` | `MAX_HW_RX_PACKET_SIZE` = 65535 + `ETH_HEADER_SIZE` + `ETH_PRIORITY_HEADER_SIZE` = 65553 |
| otherwise | `nMaxFullSizeOS + ETH_PRIORITY_HEADER_SIZE` (1518 for MTU 1500) |

`PrepareRXLayout` first computes the *RX data size*, the number of bytes the
buffer must hold (variable `rxPayloadSize`; the name does not refer to the
TCP/UDP payload). It is `nMaxDataSizeHwRx + nVirtioHeaderSize` if
`bAnyLayout == true`, otherwise `nMaxDataSizeHwRx`. The *tail* is `rxPayloadSize % PAGE_SIZE`. All
alignments are 32 bytes.

| `RxLayout` field | Value |
| --- | --- |
| `ReserveForHeader` | 0 if `bAnyLayout == true`, otherwise `nVirtioHeaderSize` aligned up to 32 |
| `TotalAllocationsPerBuffer` | `rxPayloadSize / PAGE_SIZE + 1`, plus 1 if `ReserveForHeader + ReserveForIndirectArea + tail > PAGE_SIZE`; counts the header block |
| `IndirectEntries` | `rxPayloadSize / PAGE_SIZE + 1`, plus 1 if `tail != 0` |
| `ReserveForIndirectArea` | `IndirectEntries * sizeof(VirtIOBufferDescriptor)` aligned up to 32 |
| `ReserveForPacketTail` | the tail if `ReserveForHeader + ReserveForIndirectArea + tail <= PAGE_SIZE`, otherwise 0 |
| `HeaderPageAllocation` | `ReserveForHeader + ReserveForIndirectArea` (plus the tail if it fits), rounded up to a power of two |

The `PrepareRXLayout` trace line `header: h… + i…(…) + t… = …, allocs: …`
prints these values for a real adapter.

The header block is allocated first; the data allocation follows (see
[Memory of a data allocation](#memory-of-a-data-allocation)). Where the tail is placed depends on `bRxSeparateTail` (registry
`SeparateTail`). The configuration table in `ParaNdis_Common.cpp` gives it the
default 1. The INF default is the `INX_NETKVM_SEPARATE_TAIL` substitution, set
to 1 in [Driver.RHEL.props](../../build/Driver.RHEL.props).

### Descriptor fields

| Layout | `HeaderPage` | `FirstRxDataPage` | `DataStartOffset` | SG entries |
| --- | --- | --- | --- | --- |
| `bAnyLayout == false` (header separate) | 0 | 1 | 0 | The virtio header in the header block (length `nVirtioHeaderSize`), then the data and tail entries |
| `bAnyLayout == true` (header combined) | 1 | 1 | `nVirtioHeaderSize` | Data and tail entries only; the virtio header is the first bytes of the first data entry |

`DataStartOffset` is the offset of the Ethernet frame inside
`PhysicalPages[FirstRxDataPage]`. `IndirectArea` points into the header block
at `ReserveForHeader` and has the size `ReserveForIndirectArea`.

### Single-allocation buffer

`TotalAllocationsPerBuffer == 1`: the RX data size is below one page, so the whole
buffer, including the tail, is the header block. This is the layout for MTU 1500
without RSC (`HeaderPageAllocation` = 2048 bytes in the example).

![RX buffer in one 2048-byte allocation](rx-layout-single-block.svg)

`bAnyLayout == true`, `virtio_net_hdr_v1` in the example:

```c
// PhysicalPages[0], 2048 B
uint8_t indirect_area[32];         // offset 0 (IndirectArea)
// SG entry 0: offset 32, length 1530
struct virtio_net_hdr_v1 virtio_hdr;      // 12 B (virtio_net_hdr_v1_hash, 20 B, with hash report)
uint8_t frame[1518];               // DataStartOffset = sizeof(hdr)
```

`bAnyLayout == false`, `virtio_net_hdr` in the example:

```c
// PhysicalPages[0], 2048 B
// SG entry 0: offset 0, length 10
struct virtio_net_hdr virtio_hdr;         // 10 B (virtio_net_hdr_mrg_rxbuf, 12 B, with MRG_RXBUF)
uint8_t reserved[22];              // up to ReserveForHeader = 32
uint8_t indirect_area[32];         // offset 32 (IndirectArea)
// SG entry 1: offset 64, length 1518
uint8_t frame[1518];               // DataStartOffset = 0
```

### Multi-allocation buffer

`TotalAllocationsPerBuffer > 1`: the RX data size does not fit in one page. It
is split into whole pages and a remainder, the *tail*:

```
rxPayloadSize = N * PAGE_SIZE + tail      N = rxPayloadSize / PAGE_SIZE, tail = rxPayloadSize % PAGE_SIZE
```

Example: hardware RSC with a 12-byte header, `rxPayloadSize` = 65565 =
16 * 4096 + 29. The buffer is the header block plus the data allocation of the
N pages. The device fills the SG entries in order, so the frame continues from
the data allocation into the tail. The three variants differ in where the tail is
stored:

| Variant | Condition | Where the tail is | SG entries with `bAnyLayout == true` | Data allocation |
| --- | --- | --- | --- | --- |
| [Separate tail](#separate-tail) | The tail fits in the header block, `bRxSeparateTail != 0` | In the header block, after the indirect area | 2: data allocation, tail | `N * PAGE_SIZE` |
| [Large single allocation](#large-single-allocation) | The tail fits in the header block, `bRxSeparateTail == 0` | At the end of the data allocation | 1 | `N * PAGE_SIZE + tail` |
| [Tail page](#tail-page) | The tail does not fit in the header block | In the last, partly used data page | 1 | `(N + 1) * PAGE_SIZE` |

With `bAnyLayout == false` every variant has one more SG entry, the virtio
header. A buffer with one SG entry takes a regular ring descriptor on a split
ring and does not use its indirect area (see [Indirect descriptors](#indirect-descriptors)).
If `tail == 0` there is no tail and the data allocation is `N * PAGE_SIZE`.

The figure shows the three variants for the example above:

![RX buffer for a multi-page frame](rx-layout-large.svg)

#### Memory of a data allocation

`CreateRxDescriptorOnInit` requests the data allocation with one call of
`ParaNdis_InitialAllocatePhysicalMemory` for `PAGE_SIZE * N` bytes (plus
`ReserveForPacketTail` if `bLargeSingleAllocation == true`). The call is
`NdisMAllocateSharedMemory` and returns one `tCompletePhysicalAddress`: one
virtual address, one device address, `size`. The result is stored in one
`PhysicalPages[]` entry.

* The allocation is contiguous in virtual addresses and in the device
  addresses returned in `Physical`. `Physical` can be a logical address that
  differs from the host physical address (see the Remarks of
  [NdisMAllocateSharedMemory](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ndis/nf-ndis-ndismallocatesharedmemory)).
  The code does not use host physical addresses.
* SG entry: one per allocation, `physAddr = Physical`, `length = size`. The
  device reads and writes `size` bytes from `physAddr`.
* MDL: `ParaNdis_BindRxBufferToPacket` calls `NdisAllocateMdl` with a virtual
  address and a length for every `PhysicalPages[i]` with
  `i >= FirstRxDataPage`, so one MDL covers all pages of an allocation. The
  first MDL starts at `DataStartOffset`. The operating system fills the
  physical pages of the MDL.

If the allocation fails and `ulPagesToAlloc > 1`, the code retries with
`ulPagesToAlloc / 2` pages and sets `bLargeSingleAllocation = false`. The
remaining pages are then allocated in further allocations, each one a
`PhysicalPages[]` entry, an SG entry and an MDL. If a single page cannot be
allocated, the descriptor fails.

#### Separate tail

The tail fits in the header block and `bRxSeparateTail != 0`. The tail is an
SG entry after the indirect area.

```c
// PhysicalPages[0] = header block, 512 B
uint8_t indirect_area[288];        // offset 0 (IndirectArea)
// SG entry 0: PhysicalPages[1], length 65536 (16 pages)
struct virtio_net_hdr_v1 virtio_hdr;      // 12 B
uint8_t frame_head[65524];
// SG entry 1: PhysicalPages[0] + 288, length 29
uint8_t frame_tail[29];
```

#### Large single allocation

The tail fits in the header block, `bRxSeparateTail == 0`, and
`TotalAllocationsPerBuffer > 1` (`bLargeSingleAllocation`). The tail is appended
to the data allocation. The header block keeps the space reserved for it.

```c
// PhysicalPages[0] = header block, 512 B
uint8_t indirect_area[288];        // offset 0 (IndirectArea)
// SG entry 0: PhysicalPages[1], length 65565 (16 pages + 29 B)
struct virtio_net_hdr_v1 virtio_hdr;      // 12 B
uint8_t frame[65553];
```

#### Tail page

`ReserveForHeader + ReserveForIndirectArea + tail > PAGE_SIZE`: the tail
does not fit in the header block, `TotalAllocationsPerBuffer` is increased, and
the data allocation gets one more page. `ReserveForPacketTail == 0` and there is
no tail SG entry.

```c
// PhysicalPages[0] = header block: the indirect area only, bAnyLayout == true
uint8_t indirect_area[ReserveForIndirectArea];   // offset 0 (IndirectArea)
// SG entry 0: PhysicalPages[1], (rxPayloadSize / PAGE_SIZE + 1) pages
struct virtio_net_hdr_v1 virtio_hdr;      // nVirtioHeaderSize
uint8_t frame[];                   // the last page is partly used
```

With `bAnyLayout == false` the header is its own SG entry in the header block in all
three variants, as in the single-allocation case.

### Mergeable buffer

`CParaNdisRX::CreateMergeableRxDescriptorOnInit` is used instead of the
ordinary descriptor when `bUseMergedBuffers`, `bAnyLayout`, and
`TotalAllocationsPerBuffer > 1` all hold. The descriptor is one `PAGE_SIZE`
allocation with one SG entry; the function does not read `RxLayout`. A frame of
several buffers is assembled by `CParaNdisRX::AssembleMergedPacket`; the
processing is described in [RX_PATH.md](RX_PATH.md#mergeable-buffers).

![Mergeable RX buffers](rx-layout-mergeable.svg)

```c
// PhysicalPages[0], 4096 B. SG entry 0: offset 0, length 4096
struct virtio_net_hdr_mrg_rxbuf virtio_hdr;   // nVirtioHeaderSize; virtio_net_hdr_v1[_hash] on a V1 device
uint8_t data[];                        // DataStartOffset = nVirtioHeaderSize
// buffers 2..num_buffers of the same frame: data only, from offset 0
```

### Previous layout

`PrepareRXLayout` has a second branch under `RX_LAYOUT_AS_BEFORE`. The macro is
commented out in the source, so the branch is not compiled. That branch always
uses a full `PAGE_SIZE` header block with `ReserveForHeader` aligned to 8 and
`TotalAllocationsPerBuffer = nMaxDataSizeHwRx / PAGE_SIZE + 2`.

## TX descriptors

`CTXDescriptor::Create` in [ParaNdis-VirtQueue.h](../Common/ParaNdis-VirtQueue.h)
allocates one block per descriptor: `PAGE_SIZE` for the headers area and, with
`bUseIndirect`, a second `PAGE_SIZE` for the indirect area (`IndirectArea`).
The size does not depend on the MTU. Frame data is not copied into the block;
its physical addresses are added as SG entries.

The headers area is laid out by `CTXHeaders::Initialize` in
[ParaNdis_VirtQueue.cpp](../Common/ParaNdis_VirtQueue.cpp): the VLAN header
(`ETH_PRIORITY_HEADER_SIZE` aligned up to 8 bytes), the virtio header, the
Ethernet header (`ETH_HEADER_SIZE`, 14 bytes), then the IP headers up to the end
of the area.

`CNB::FillDescriptorSGList` in [ParaNdis_TX.cpp](../Common/ParaNdis_TX.cpp)
calls `CTXDescriptor::SetupHeaders` and then adds the data chunks. With
`ParsedHeadersLength` = P and the virtio header size h, the header chunks are:

| Condition | Chunks from the headers area |
| --- | --- |
| `bAnyLayout == true`, `TCI == 0` | One chunk: virtio header, Ethernet header and IP headers, length h + P |
| `bAnyLayout == false`, `TCI == 0` | Virtio header (h), then Ethernet and IP headers (P) |
| `TCI != 0` (VLAN tag), either value of `bAnyLayout` | Virtio header (h), Ethernet header (14), VLAN header (4), IP headers (P - 14, omitted if P == 14) |

```c
// First PAGE_SIZE bytes of the descriptor memory (layout sketch, not a type in the code)
VLAN_HEADER vlan;                  // offset 0; 8 B reserved, 4 B used (TCI, EthType)
virtio_net_hdr virtio_hdr;         // offset 8; filled by CNB::PrepareOffloads; area is nVirtioHeaderSize
ETH_HEADER eth;                    // offset 8 + nVirtioHeaderSize, 14 B
uint8_t ip_headers[];              // up to the end of the area
```

With a VLAN tag `CNB::BuildPriorityHeader` replaces the Ethernet type in the
Ethernet header with `PRIO_HEADER_ETH_TYPE` and stores the original type and
the TCI in the VLAN header.

The data chunks come from `CNB::MapDataToVirtioSGL`. If the SG list has no room
(`CTXDescriptor::HasRoom`), `CNB::AllocateAndFillCopySGL` copies the data and
`CNB::MapCopyDataToVirtioSGL` adds it instead. `CTXDescriptor::Enqueue` counts one
ring entry with `bUseIndirect`, otherwise one entry per SG chunk.

![TX descriptor headers area and SG list](tx-layout.svg)
