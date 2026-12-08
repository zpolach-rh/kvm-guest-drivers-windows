# NetKVM vocabulary

This page fixes the terms used in the NetKVM programmer documentation and
connects them to names in the code, the NDIS documentation, and the VirtIO
specification. Several concepts have more than one name, and some names mean
more than one thing. Use the **canonical term** in new documentation and
mention the code name when you talk about code.

Entries marked **Ambiguous** are names that mean different things in
different places.

## How to read the tables

* **Canonical term** — the wording this documentation uses.
* **In code** — the identifier to search for. Source links follow the rule in
  [AGENTS.md](AGENTS.md): the symbol is named next to the file.
* **Other names** — synonyms you may meet in code, comments, commit messages,
  or specifications. They mean the same thing unless a note says otherwise.

## Queues and paths

| Canonical term | In code | Other names / notes |
| --- | --- | --- |
| **Queue pair** | `CPUPathBundle` in [ndis56common.h](../Common/ndis56common.h); array `pPathBundles`, count `nPathBundles` | "path bundle", "bundle", "RX/TX pair", "virtqueue pair" (VirtIO spec, `max_virtqueue_pairs`). One RX virtqueue and one TX virtqueue handled together. Queue pair *i* is normally served by CPU *i*, but with a single queue pair it serves all CPUs. |
| **Device queue pair limit** | `nHardwareQueues` | The maximum the device offers. The driver creates `nPathBundles` of them. **Ambiguous:** the name says "queues", but it counts pairs. |
| **RX path / TX path** | `CParaNdisRX` (`rxPath`), `CParaNdisTX` (`txPath`) | **Ambiguous:** "RX path" is both this object (one per queue pair) and the processing flow described in [RX_PATH.md](RX_PATH.md). Say "RX path object" or "RX flow" when it matters. |
| **Control path** | `CParaNdisCX` (`CXPath`), `bCXPathCreated` | "CX", "control queue", "control virtqueue", "CVQ" (VirtIO). One per adapter, not per queue pair. Needs `VIRTIO_NET_F_CTRL_VQ`. |
| **Path** | `CParaNdisAbstractPath` in [ParaNdis-AbstractPath.h](../Common/ParaNdis-AbstractPath.h) | Base class of the RX, TX, and control path objects. Holds the virtqueue pointer, message index, and DPC affinity. |
| **Virtqueue** | `CVirtQueue` in [ParaNdis-VirtQueue.h](../Common/ParaNdis-VirtQueue.h); `virtqueue_*` in the VirtIO library | "queue", "ring". The shared-memory structure between driver and device. |
| **Available ring / used ring** | `virtqueue_add_buf` posts; `virtqueue_get_buf` collects | The driver posts buffers in the available ring; the device returns them in the used ring. "Posting a buffer" = adding it to the available ring. |
| **Kick** | `CVirtQueue::Kick`, `KickAlways` | Notify the device that new buffers were posted (`virtqueue_kick`, `virtqueue_notify`). |
| **Queue callback** | `DisableInterrupts`, `EnableInterrupts`, `Restart` in `CVirtQueue` | The per-virtqueue flag that tells the device whether to interrupt (`virtqueue_enable_cb`, `virtqueue_disable_cb`). "Masking a queue" and "re-arming a queue" refer to it. Not the same as the NDIS interrupt enable/disable callbacks. |
| **Receive queue** | see below | **Ambiguous:** three unrelated things share this name. |

### "Receive queue" has three meanings

| Meaning | In code |
| --- | --- |
| The RX virtqueue (device ring) | `rxPath` / `CParaNdisRX::m_VirtQueue` |
| A driver-side list of frames waiting to be indicated | `PARANDIS_RECEIVE_QUEUE`: `UnclassifiedPacketsQueue()` (one per queue pair) and `ReceiveQueues[n]` (one per RSS queue) |
| An RSS receive queue, in NDIS terms | `*NumRssQueues` / `RSSMaxQueuesNumber`; index `n` of `ReceiveQueues[]` |

### Numbering

Three numberings exist for the same queue pair *i*:

| What | Value | Where |
| --- | --- | --- |
| Virtqueue index | RX `2*i`, TX `2*i+1`, control `2*nHardwareQueues` | VirtIO queue indices |
| MSI-X message (vector) | TX `2*i`, RX `2*i+1` when more than one vector exists; control `2*nPathBundles` | `ParaNdis_ConfigureMSIXVectors` in [ParaNdis6_Impl.cpp](../wlh/ParaNdis6_Impl.cpp), `GetPathByMessageId` |
| Poll handler index | `i` | `PollHandlers[i]`; `FireDPC` uses `queueIndex / 2` |

## Buffers and layout

| Canonical term | In code | Other names / notes |
| --- | --- | --- |
| **RX buffer** | `RxNetDescriptor` (`pRxNetDescriptor`, `_tagRxNetDescriptor` in [ndis56common.h](../Common/ndis56common.h)); local variables `pBufferDescriptor`, `pBuffersDesc` | "RX descriptor", "buffer descriptor". Owns the pages, the SG array, the MDL chain, and the parsed packet info. |
| **Descriptor** | | **Ambiguous:** (1) an entry in the virtio ring's descriptor table, (2) an `RxNetDescriptor`, (3) a `CTXDescriptor` on the transmit side. |
| **Header block** | `RxLayout.HeaderPageAllocation` | The first allocation of an RX buffer: optional virtio header, indirect area, optional tail. |
| **RX layout names** | `TotalAllocationsPerBuffer`, `bRxSeparateTail`, `bLargeSingleAllocation`, `CreateMergeableRxDescriptorOnInit` | Section names in [BUFFER_LAYOUTS.md](BUFFER_LAYOUTS.md): *single-allocation buffer* (`TotalAllocationsPerBuffer == 1`), *multi-allocation buffer* (`TotalAllocationsPerBuffer > 1`) with *separate tail*, *large single allocation*, or *tail page*, and *mergeable buffer*. |
| **Data allocation** | `PhysicalPages[FirstRxDataPage]`, `bLargeSingleAllocation` | The allocation that holds the page-sized data blocks of an RX buffer, after the header block. See [BUFFER_LAYOUTS.md](BUFFER_LAYOUTS.md). |
| **SG entry** | `VirtIOBufferDescriptor` (`physAddr`, `length`); `BufferSGArray`, `BufferSGLength` | One element of the scatter-gather array posted to the device. **Ambiguous** with a "descriptor" in the virtio ring's descriptor table. |
| **RX data size** | `rxPayloadSize` in `PrepareRXLayout` | Bytes an RX buffer must hold: `nMaxDataSizeHwRx` (the largest Ethernet frame, including the VLAN/priority header) plus `nVirtioHeaderSize` if `bAnyLayout == true`. **Not** the TCP/UDP payload, despite the variable name. |
| **Tail** | `RxLayout.ReserveForPacketTail`, `bRxSeparateTail` | The part of the RX data size that does not fill a page, `rxPayloadSize % PAGE_SIZE`. Registry keyword `SeparateTail`. |
| **Virtio header** | `virtio_net_hdr`, `virtio_net_hdr_v1`, `virtio_net_hdr_mrg_rxbuf`, `virtio_net_hdr_v1_hash`; size in `nVirtioHeaderSize` | "net header". Its format depends on negotiated features. |
| **Mergeable buffers** | `VIRTIO_NET_F_MRG_RXBUF`, `bUseMergedBuffers`, registry `MergeableBuffers` | "merged buffers", "merge buffers" in code names. Same feature. The registry value is `bMergeableBuffersConfigured`; `bUseMergedBuffers` is the result after negotiation. |
| **Combined layout** | `bAnyLayout`, `VIRTIO_F_ANY_LAYOUT` | "any layout", "header and data combined". Always on for VirtIO 1.x devices. |
| **Indirect descriptors** | `bUseIndirect`, `VIRTIO_RING_F_INDIRECT_DESC`, `IndirectArea` | One ring entry points to a table of SG entries stored in the buffer. |
| **Capacity** | `RxCapacity`, `maxRxBufferPerQueue`; `TxCapacity` | Maximum number of buffers per queue pair. The INF default (1024) differs from the code default. |
| **Lazy allocation** | `FastInit`, `CSystemThread::ThreadProc`, `CParaNdisRX::AllocateMore` | Start with a few RX buffers and add the rest in the background. |

## Interrupts and execution contexts

| Canonical term | In code | Other names / notes |
| --- | --- | --- |
| **MSI-X message** | `MessageId`, `m_messageIndex`, `SetMSIVector`, `MessageCount` | "vector" (VirtIO), "message" (Windows), "MSI", "MSI-X". Same thing. Function names such as `MiniportMSIInterrupt` cover MSI and MSI-X messages. |
| **INTx** | `bUsingMSIX == FALSE`, `MiniportInterrupt` | "legacy interrupt", "line-based interrupt". A fallback mode: one queue pair, and the control queue shares the vector (`bSharedVectors`). |
| **Interrupt DPC** (classic mode) | `MiniportInterruptDPC`, `MiniportMSIInterruptDpc` in [ParaNdis6_Impl.cpp](../wlh/ParaNdis6_Impl.cpp) | "DPC mode", "classic mode", "DPC". The default execution model. |
| **Poll Mode** | `*NdisPoll`, `bPollModeTry`, `bPollModeEnabled`, `NdisPollHandler` in [ParaNdis_Poll.cpp](../wlh/ParaNdis_Poll.cpp) | "poll", "NDIS Poll Mode", "poll object", "poll handler". An NDIS 6.85+ execution model that replaces the DPC. Only compiled into the Win11 build. |
| **Work function** | `ParaNdis_RXTXDPCWorkBody`, `RxDPCWorkBody`, `RxPoll` | Common name for the code that does RX/TX work after an interrupt, in either mode. |
| **Ownership** | `COwnership` in [ParaNdis-Util.h](../Common/ParaNdis-Util.h) | "owner". A non-blocking try-lock on a queue pair's unclassified queue. Not a CPU. See [RX_PATH.md](RX_PATH.md#ownership). |
| **Hardware / HW** | `nHardwareQueues`, `nMaxDataSizeHwRx`, `bIPv4SupportedHW` | In this driver "hardware" means the **virtio device presented by the host**, not a physical NIC. |
| **OS** | `nMaxFullSizeOS`, `nMaxFullSizeOsRx` | The NDIS side: what the network stack sees. |

## Receive classification

| Canonical term | In code | Other names / notes |
| --- | --- | --- |
| **Frame / packet** | `NET_PACKET_INFO`, `PacketInfo` | The documentation says "frame" for the Ethernet data the device delivers. The code says "packet". |
| **Unclassified frame** | `UnclassifiedPacketsQueue`, `PARANDIS_RECEIVE_UNCLASSIFIED_PACKET` | A frame that RSS did not assign to an RSS queue; it stays with the queue pair that received it. |
| **RSS** | `PARANDIS_SUPPORT_RSS`, `*RSS`, `RSSParameters` | NDIS Receive Side Scaling: spread frames over CPUs by a hash. |
| **Device RSS** | `VIRTIO_NET_F_RSS`, `bRSSSupportedByDevice` | The device itself steers frames to queue pairs. |
| **Guest-side RSS** | `ParaNdis6_RSSAnalyzeReceivedPacket`, `ParaNdis6_RSSGetScalingDataForPacket` | The driver hashes frames and redirects processing to other CPUs. "Host-side"/"device" RSS is the opposite. |
| **Hash report** | `VIRTIO_NET_F_HASH_REPORT`, `bHashReportedByDevice` | The device only reports a hash in the header; it does not steer. The driver still computes its own hash. |
| **Multiqueue** | `VIRTIO_NET_F_MQ`, `bMultiQueue` | More than one queue pair. Needs the control queue. |
| **RSS miss / hit** | `framesRSSMisses`, `framesRSSHits` | A frame was (not) processed on the CPU that RSS selected. |

## NDIS packet structures

| Canonical term | Meaning |
| --- | --- |
| **NBL** (`NET_BUFFER_LIST`) | A list of related NBs that share out-of-band data. Linked into chains for batch indications. |
| **NB** (`NET_BUFFER`) | One packet. On the receive path an Ethernet miniport must use exactly one NB per NBL. |
| **MDL** | One contiguous piece of memory. An NB owns a chain of them. |
| **Indication** | Handing received NBLs to NDIS: `NdisMIndicateReceiveNetBufferLists`, or the poll data in Poll Mode. |
| **Return** | NDIS giving received NBLs back: `ParaNdis6_ReturnNetBufferLists`. |

See [RX_PATH.md](RX_PATH.md#nbl-structure) for how NetKVM maps one frame to
one NBL.

## Offloads and VirtIO feature names

The same capability has a Windows name and a VirtIO name, and the VirtIO
names are written from the **device's** point of view: `HOST_*` is what the
device does with data the guest sends, `GUEST_*` is what the guest accepts
from the device.

| Canonical term | Windows / NDIS name | VirtIO feature | Direction |
| --- | --- | --- | --- |
| **TX checksum offload** | `*TCPChecksumOffloadIPv4` etc., `Offload.TxChecksum` | `VIRTIO_NET_F_CSUM` | Guest to host |
| **RX checksum offload** | `Offload.RxCS`, `fRx*Checksum` | `VIRTIO_NET_F_GUEST_CSUM` | Host to guest |
| **LSO** (large send offload) | `*LsoV2IPv4`, `*LsoV2IPv6`, `Offload.TxLSO` | `VIRTIO_NET_F_HOST_TSO4`, `HOST_TSO6` | Guest to host. VirtIO says "TSO". |
| **USO** (UDP segmentation offload) | `*UsoIPv4`, `*UsoIPv6` | `VIRTIO_NET_F_HOST_USO` | Guest to host |
| **RSC** (receive segment coalescing) | `*RscIPv4`, `*RscIPv6`, `RSC` in the adapter | `VIRTIO_NET_F_GUEST_TSO4`, `GUEST_TSO6` (plus `RSC_EXT` and `CTRL_GUEST_OFFLOADS` for dynamic control) | Host to guest. VirtIO says "guest TSO". The driver also reports "host" coalescing (`framesCoalescedHost`) when the device does not give segment counts. |

The registry keywords with a leading `*` are standardized by Microsoft; the
others are NetKVM-specific. Defaults can differ between the INF
(`netkvm-base.txt`) and the code (`defaultConfiguration` in
[ParaNdis_Common.cpp](../Common/ParaNdis_Common.cpp)).

## Lifecycle and special components

| Canonical term | In code | Other names / notes |
| --- | --- | --- |
| **Adapter** | `PARANDIS_ADAPTER` (`_PARANDIS_ADAPTER`), variable `pContext` | "context", "adapter context". One per NDIS miniport adapter instance. |
| **Flow** | `CFlowStateMachine`, `m_RxStateMachine`, `m_CxStateMachine` | A data stream that can be started and stopped: RX, TX, or control. "Outstanding items" are NBLs that NDIS still holds. |
| **Adapter states** | `Paused`, `Running`, `Suspended`, `FastSuspend` | See [POWER_MANAGEMENT.md](POWER_MANAGEMENT.md). |
| **Failover / standby** | `VIRTIO_NET_F_STANDBY`, `ParaNdis_Protocol.cpp` | "SR-IOV failover". In NetKVM source "protocol" means an **NDIS protocol edge that binds to the SR-IOV virtual function**, not a network protocol. |
| **Fail the adapter** | `_PARANDIS_ADAPTER::FailAdapter`, `bAdapterFailed` | Enter the permanent failed state for any unrecoverable error: set `bAdapterFailed`, stop the RX/TX/CX paths, and ask NDIS to remove the miniport. See [Failed adapter](ARCHITECTURE.md#failed-adapter). |

## Name quick index

If you meet one of these names, use the canonical term in the third column.

| You see | In | Say instead |
| --- | --- | --- |
| path bundle, bundle, `CPUPathBundle` | code, older docs | queue pair |
| RX/TX pair, virtqueue pair, hardware queue pair | docs, VirtIO spec | queue pair |
| `nHardwareQueues` | code | device queue pair limit |
| CVQ, control virtqueue, `CXPath` | spec, code | control path |
| vector, message, MSI, MSI-X message | spec, Windows, code | MSI-X message |
| merged buffers, merge buffers, `MRG_RXBUF` | code, spec | mergeable buffers |
| any layout, `ANY_LAYOUT`, combined header | code, spec | combined layout |
| TSO, `HOST_TSO4` | spec | LSO |
| `GUEST_TSO4`, "guest TSO" | spec | RSC |
| hardware, HW | code | the virtio device |
| DPC mode, classic mode, interrupt mode | docs | interrupt DPC |
| poll object, poll handler | NDIS, code | Poll Mode |
| owner | code, docs | ownership (of the unclassified queue) |
| context, `pContext` | code | adapter |
