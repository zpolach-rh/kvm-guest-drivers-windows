# NetKVM receive (RX) path

This document follows a received frame from the host device to NDIS and back
to the RX virtqueue. It is a code-reading guide for one adapter; the
[architecture](ARCHITECTURE.md) and [initialization](INITIALIZATION.md)
guides cover how the queues and the negotiated features come into existence.
Source links name the relevant symbol beside the file link; they do not use
line numbers.
Terms such as *queue pair*, *ownership*, or *receive queue* are defined in the
[vocabulary](VOCABULARY.md).

## Overview

The RX path is built around one idea: **the driver owns a fixed pool of
receive buffers, and every buffer is either posted to the device or in the
hands of NDIS**.

* A buffer is described by an `RxNetDescriptor` (`_tagRxNetDescriptor` in
  [ndis56common.h](../Common/ndis56common.h)). It holds the physical pages,
  the scatter/gather array posted to the virtqueue, the MDL chain that NDIS
  will see, and the parsed `NET_PACKET_INFO`.
* Each RX virtqueue is wrapped by one `CParaNdisRX` object (see
  `CParaNdisRX` in [ParaNdis-RX.h](../Common/ParaNdis-RX.h)). There is one per
  queue pair, so a multiqueue adapter has several independent buffer pools.
* The device fills a posted buffer and returns it through the used ring. The
  driver validates the frame, wraps the same memory into a `NET_BUFFER_LIST`
  (NBL) **without copying**, and indicates it. When NDIS returns the NBL, the
  descriptor is posted to the ring again.

```mermaid
flowchart LR
    Dev["Host virtio-net device"] -->|fills posted buffer| Ring["RX virtqueue<br/>(used ring)"]
    Ring -->|"GetBuf<br/>CParaNdisRX::ProcessRxRing"| Cls["Analyze + filter + RSS classify<br/>CParaNdisRX::ProcessReceivedPacket"]
    Cls -->|drop| Reuse
    Cls -->|"own queue"| UQ["UnclassifiedPacketsQueue"]
    Cls -->|"RSS target queue"| RQ["ReceiveQueues[n]"]
    UQ --> PQ["ProcessReceiveQueue<br/>ParaNdis_PrepareReceivedPacket"]
    RQ --> PQ
    PQ -->|"NdisMIndicateReceiveNetBufferLists"| NDIS
    NDIS -->|"ParaNdis6_ReturnNetBufferLists"| Reuse["CParaNdisRX::ReuseReceiveBuffer"]
    Reuse -->|"AddRxBufferToQueue + Kick"| Ring
```

Draining the virtqueue and classifying frames happens under the queue's lock.
Building and indicating NBLs happens afterwards, without that lock. A frame
can be handed from the CPU that drained the ring to the CPU that RSS selected.

## What triggers receive processing

A completed RX buffer makes the device raise an interrupt (MSI-X message or
legacy INTx). The ISR does not process packets; it masks the queue and
schedules work. With MSI-X the ISR is `MiniportMSIInterrupt` in
[ParaNdis6_Impl.cpp](../wlh/ParaNdis6_Impl.cpp), in both modes: it calls
`DisableInterrupts` on the path of the message and then `FireDPC`. The two
modes differ only from `FireDPC` on. `MiniportInterrupt` (INTx) disables all
queues and asks NDIS for the default DPC; it does not call `FireDPC`.

| Step | Interrupt/DPC mode | Poll mode (Win11 build, `*NdisPoll`) |
| --- | --- | --- |
| Scheduling | `CParaNdisTemplatePath::FireDPC` in [ParaNdis-AbstractPath.h](../Common/ParaNdis-AbstractPath.h) queues a DPC on `DPCAffinity` with `NdisMQueueDpcEx`. | `FireDPC` calls `ParaNdisPollNotify`, which requests a poll with `NdisRequestPoll`. |
| Work function | `MiniportMSIInterruptDpc` / `MiniportInterruptDPC` call `ParaNdis_RXTXDPCWorkBody`, which runs `RxDPCWorkBody` in [ParaNdis_Common.cpp](../Common/ParaNdis_Common.cpp). | NDIS calls `NdisPollHandler::HandlePoll` in [ParaNdis_Poll.cpp](../wlh/ParaNdis_Poll.cpp), which calls `RxPoll`. |
| End of work | `RxDPCWorkBody` calls `CParaNdisRX::RestartQueue`, which re-enables the queue callback. If buffers are pending, the work function returns `true` and `MiniportMSIInterruptDpc` queues another DPC. | `RxPoll` calls `CParaNdisRX::RestartQueue`. If buffers are pending, it sets `NumberOfRemainingNbls` to `NDIS_ANY_NUMBER_OF_NBLS` and NDIS polls again. |

For the Poll Mode prerequisites, see [Driver compatibility](DRIVER_COMPATIBILITY.md).

`ParaNdis_RXTXDPCWorkBody` picks the queue pair for the current CPU
(`pPathBundles + ParaNdis_GetCurrentCPUIndex()`, or the only queue pair when
`nPathBundles == 1`). The DPC target of queue pair *i* is CPU *i*, set up by
`SetupDPCTarget`. If RSS schedules a DPC on a CPU that has no queue pair, the
work body runs without one (`pathBundle` is null) and only drains the RSS
queue of that CPU.

`RestartQueue` runs `RestartQueueSynchronously` through
`ParaNdis_SynchronizeWithInterrupt`, that is, synchronized with the ISR. It
returns true when buffers are pending; the callback is then disabled again and
the work function requests another iteration.

The number of NBLs indicated in one DPC is limited by
`min(MaxNblsToIndicate, uNumberOfHandledRXPacketsInDPC)`; the registry value
`NumberOfHandledRXPacketsInDPC` defaults to `MAX_RX_LOOPS` (1000). Note that
only *indication* is throttled: `ProcessRxRing` still drains everything the
device has completed into the receive queues.

## Receive buffer layout

Every RX buffer is built by `CParaNdisRX::CreateRxDescriptorOnInit` in
[ParaNdis_RX.cpp](../Common/ParaNdis_RX.cpp) from `RxLayout`, which
`PrepareRXLayout` computes once at initialization. The layout (header block,
indirect area, tail, data allocation), the SG entries posted to the device,
and the resulting `HeaderPage`, `FirstRxDataPage`, and `DataStartOffset` are
described in [BUFFER_LAYOUTS.md](BUFFER_LAYOUTS.md).

### Mergeable buffers

`MRG_RXBUF` is accepted only when the registry value `MergeableBuffers` is
`1` (its default is `0`) and the device offers it. It changes the header to
`virtio_net_hdr_mrg_rxbuf`, whose `num_buffers` field tells how many buffers
the device used for one frame.

`CParaNdisRX::CreateRxDescriptorOnInit` builds the special single-page
descriptor from `CreateMergeableRxDescriptorOnInit` **only if**
`bUseMergedBuffers`, `bAnyLayout` and `RxLayout.TotalAllocationsPerBuffer > 1`
all hold; see [BUFFER_LAYOUTS.md](BUFFER_LAYOUTS.md#mergeable-buffer). For
a 1500-byte MTU the layout needs one allocation, so the ordinary descriptor is
used even when `MRG_RXBUF` is negotiated. The descriptor has a pre-allocated
`FullPageMDL` covering its page, so chaining pages never allocates memory in
the hot path.

`CParaNdisRX::ProcessMergedBuffers` handles a completed buffer:

1. Read `num_buffers` from the header of the first buffer.
2. `1`: single-buffer fast path; `dataLength = length - nVirtioHeaderSize`.
3. `0` or more than `VIRTIO_NET_MAX_MRG_BUFS` (17): a protocol violation.
   The buffer is freed, the capacity is decremented, and
   `ProcessRxRing` calls `FailAdapter` after releasing `m_Lock`, which logs
   an error and asks NDIS to remove the miniport.
4. Otherwise `CollectRemainingMergeBuffers` pulls the next `num_buffers - 1`
   entries from the used ring into `m_MergeContext`. If the ring runs out the
   collected buffers are returned with `ReuseCollectedBuffers` and the packet
   is dropped.
5. `AssembleMergedPacket` stores the extra descriptors in
   `MergedBuffers[]` of the first descriptor, copies their pages and chains
   the `FullPageMDL`s behind the first MDL. The first descriptor now
   represents the whole frame.

When a merged frame is returned, `ReuseReceiveBufferNoLock` recursively
reposts the additional buffers and `DisassembleMergedPacket` restores the
first descriptor to its one-page state.

## Buffer pool and lifetime

State kept per `CParaNdisRX` (private members in [ParaNdis-RX.h](../Common/ParaNdis-RX.h)):

| Member | Meaning |
| --- | --- |
| `m_NetReceiveBuffers` | Descriptors that are posted to the device. |
| `m_NetNofReceiveBuffers` | Number of descriptors in that list. |
| `m_NetMaxReceiveBuffers` | Total descriptors owned by this queue (posted or held by NDIS). |
| `m_MinRxBufferLimit` | `m_NetMaxReceiveBuffers * MinRxBufferPercent / 100`; below it the queue is in *shortage*. |
| `m_Reinsert` | When false (queue shut down) returned buffers are parked, not posted. |

The lock `m_Lock` protects these members and the virtqueue. `ProcessRxRing`
takes it with `TDPCSpinLocker` (the caller is already at DISPATCH_LEVEL);
`ReuseReceiveBuffer`, `PopulateQueue`, `AllocateMore` and `Shutdown` use
`TPassiveSpinLocker`, which raises the IRQL when needed.

**Creation.** `CParaNdisRX::Create` allocates the virtqueue and calls
`PrepareReceiveBuffers`. With `FastInit` (default `1`) only
`INITIAL_RX_BUFFERS` (16) descriptors are created; otherwise the full
`RxCapacity` (`maxRxBufferPerQueue`) is allocated up front. `RxCapacity` has
a code default of 256 but the INF (`netkvm-base.txt`) installs 1024, and
`AllocateMore` never exceeds the ring size.

**Lazy growth.** `CSystemThread::ThreadProc` in [ParaNdis_Util.cpp](../Common/ParaNdis_Util.cpp)
wakes up every millisecond and calls `CParaNdisRX::AllocateMore` for each
queue, adding at most one descriptor per queue per wake-up, until every queue
reports it is full. Allocation happens at passive level outside `m_Lock`;
only the posting is done under the lock. The thread holds the power mutex so
it cannot race with `ParaNdis_PowerOff`. When it finishes it records
`lazyAllocTime`.

**Recycling.** `CParaNdisRX::ReuseReceiveBufferNoLock` appends the descriptor
to `m_NetReceiveBuffers` and posts it with `AddRxBufferToQueue`. It kicks the
device when the pool is in shortage or when a quarter of the buffers
(`m_nReusedRxBuffersLimit = m_NetMaxReceiveBuffers / 4 + 1`) were reposted
since the last kick.
If posting fails the descriptor is freed and the capacity is reduced.

**Suspend and resume.** On power-off the queues are shut down (`Shutdown`
discards the ring and sets `m_Reinsert` to false); the descriptors stay in
`m_NetReceiveBuffers`, and buffers returned by NDIS meanwhile are parked there
too. `PopulateQueue`, called from `ParaNdis_PowerOn`, re-posts every
descriptor to the renewed ring. See [Device power management](POWER_MANAGEMENT.md).

**Failure.** After `FailAdapter` sets `bAdapterFailed`, `ProcessRxRing`,
`AllocateMore`, `PopulateQueue` and `RestartQueue` stop touching the ring and
`ReuseReceiveBufferNoLock` parks buffers instead of posting them.
`FailAdapter` calls `FailureSyncBarrier` for every RX path; it takes and
releases `m_Lock`.

## Draining the ring and classifying frames

`CParaNdisRX::ProcessRxRing` repeats the following until `GetBuf` returns
nothing:

1. Remove the completed descriptor from `m_NetReceiveBuffers`.
2. Compute `PacketInfo.dataLength`: `used length - nVirtioHeaderSize`, or the
   merged length from [Mergeable buffers](#mergeable-buffers).
3. Call `CParaNdisRX::ProcessReceivedPacket`.

`ProcessReceivedPacket` performs, in order:

| Stage | Function | Outcome |
| --- | --- | --- |
| Parse L2/L3 | `ParaNdis_AnalyzeReceivedPacket` in [sw_offload.cpp](../Common/sw_offload.cpp) | Fills `NET_PACKET_INFO`: addresses, unicast/multicast/broadcast, VLAN tag, IP version and header lengths. A malformed frame is dropped and counted in `ifInErrors` and `ifInDiscards`. |
| Filter | `ShallPassPacket` in [ParaNdis_RX.cpp](../Common/ParaNdis_RX.cpp) | Drops oversize frames, frames of another VLAN id (when `VlanId != 0`), and frames that do not match `PacketFilter` (promiscuous, directed, broadcast, all-multicast, or the multicast list). A drop counts `ifInDiscards` and `framesFilteredOut`. |
| RSS hash | `ParaNdis6_RSSAnalyzeReceivedPacket` in [ParaNdis6_RSS.cpp](../wlh/ParaNdis6_RSS.cpp) | Computes the hash and type when RSS is not disabled. |
| Select queue | `ParaNdis6_RSSGetScalingDataForPacket` in [ParaNdis6_RSS.cpp](../wlh/ParaNdis6_RSS.cpp) | Returns the target RSS queue and processor, or `PARANDIS_RECEIVE_UNCLASSIFIED_PACKET`. |
| Enqueue | `ParaNdis_ReceiveQueueAddBuffer` | Puts the descriptor in `m_UnclassifiedPacketsQueue` of this queue, or in `ReceiveQueues[n]` of the adapter. |

Dropped frames are recycled immediately with `ReuseReceiveBufferNoLock`.

When the RSS target queue differs from the current CPU's queue, the frame is
still enqueued, and the target CPU is woken: in Poll Mode with
`ParaNdisPollNotify` (called at `SYNCH_LEVEL`), otherwise with `NdisMQueueDpcEx` on the target affinity. The counters
`framesRSSHits`, `framesRSSMisses` and `framesRSSUnclassified` record which
case happened. When the RSS configuration changes,
`ParaNdis_ResetRxClassification` moves everything waiting in
`ReceiveQueues[]` back to the unclassified queues of the owning RX paths.

RSS configuration, modes, and hashing are described in [RSS.md](RSS.md).
Without `PARANDIS_SUPPORT_RSS`, every frame goes to the unclassified queue.
Device-supplied hashes (`HASH_REPORT`) are not used for steering; the driver
computes the hash itself and `NBLSetRSSInfo` only cross-checks the reported
value, counting mismatches in `framesRSSError`.

## Building and indicating NBLs

`RxDPCWorkBody` and `RxPoll` share the same sequence:

1. Try to take the *ownership* of the path's unclassified queue
   (`COwnership::Acquire`). See [Ownership](#ownership) below.
2. Call `ProcessRxRing`, which always runs, even for a non-owner.
3. If it is the owner, run `ProcessReceiveQueue` on the unclassified queue.
4. With RSS, run `ProcessReceiveQueue` also on
   `ReceiveQueues[CurrCpuReceiveQueue]`. This step is not guarded by the
   ownership.
5. Indicate the collected chain, then release the ownership.
6. Call `RestartQueue` (unless it is already known that more work remains).

### Ownership

`COwnership` in [ParaNdis-Util.h](../Common/ParaNdis-Util.h)
(`COwnership::Acquire`) is a non-blocking try-lock built on a reference
counter: the caller that raises the count from 0 to 1 becomes the owner, any
other caller drops its reference and gets `false`. There is one lock per
`UnclassifiedPacketsQueue`, that is, per queue pair. It is acquired before
`ProcessRxRing` and released after the indication.

`ParaNdis_RXTXDPCWorkBody` selects the queue pair by the current CPU index,
and always queue pair 0 when `nPathBundles == 1`. With a single queue pair, a
DPC that RSS queues for another CPU (`ProcessReceivedPacket` calls
`NdisMQueueDpcEx`; in Poll Mode `ParaNdisPollNotify`) therefore works on the
same queue pair as the DPC that queued it. If that DPC still holds the
ownership, `Acquire` returns `false` in the second one.

A context that does not get the ownership:

* calls `ProcessRxRing`: it drains the used ring and puts the frames into the
  unclassified queue under `m_Lock`;
* does not run `ProcessReceiveQueue` for the unclassified queue;
* runs `ProcessReceiveQueue` for `ReceiveQueues[CurrCpuReceiveQueue]`, which is
  not guarded by the ownership;
* calls `RestartQueue` and `ReceiveQueueHasBuffers`. If the unclassified queue
  still holds frames, the work function reports remaining work: the DPC is
  queued again, or in Poll Mode `NumberOfRemainingNbls` is set. The frames are
  indicated by the owner's loop or by a later invocation.

`ProcessReceiveQueue` in [ParaNdis_Common.cpp](../Common/ParaNdis_Common.cpp)
pops descriptors and, if `ParaNdis_IsTxRxPossible` (not surprise-removed, not
failed, link connected), calls `ParaNdis_PrepareReceivedPacket` in
[ParaNdis6_Impl.cpp](../wlh/ParaNdis6_Impl.cpp):

* strips the 802.1Q tag when `ulPriorityVlanSetting != 0` and the frame has a VLAN header
  (`ParaNdis_StripVlanHeaderMoveHead` moves the MAC addresses forward by four
  bytes; the NET_BUFFER offset skips the leftover bytes);
* pads frames shorter than `ETH_MIN_PACKET_SIZE` (60) with zeros
  (`ParaNdis_PadPacketToMinimalLength`);
* shortens the MDL chain to the real frame length
  (`ParaNdis_AdjustRxBufferHolderLength`; a no-op for mergeable descriptors);
* allocates one NBL that contains exactly one NET_BUFFER on top of the
  descriptor's MDLs with `NdisAllocateNetBufferAndNetBufferList` — no data is
  copied (see [NBL structure](#nbl-structure));
* sets the NBL out-of-band data: RSS hash (`NBLSetRSSInfo`), VLAN/priority
  (`NBLSet8021QInfo`), and checksum or RSC info;
* stores the descriptor in `pNBL->MiniportReserved[0]`.

If the NBL cannot be built or the link is down, the descriptor is recycled
and the frame is counted as an error or filtered out.

### NBL structure

One received frame becomes one NBL that holds one NET_BUFFER. The MDL chain of
that NET_BUFFER describes the frame: several MDLs for a multi-page buffer or a
merged mergeable frame. A coalesced (RSC) frame is also one NBL with one
NET_BUFFER; `NET_BUFFER_LIST_COALESCED_SEG_COUNT` carries the segment count.
NDIS requires exactly one NET_BUFFER per NET_BUFFER_LIST in Ethernet receive
indications (see [Indicating Received Ethernet Frames](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/indicating-received-ethernet-frames)).

Several NBLs are linked into a chain with `NET_BUFFER_LIST_NEXT_NBL`
(`ProcessReceiveQueue` appends each new NBL to `indicate`/`indicateTail`).
The chain is what `NdisMIndicateReceiveNetBufferLists` receives in DPC mode,
or what `RxPoll` stores in `RxData.IndicatedNblChain` in Poll Mode.
`NumberOfIndicatedNbls` (Poll Mode) and `nIndicate` (DPC mode) count NBLs,
which equals the number of frames. The NBL limit from NDIS is therefore a
frame limit.

**Checksums.** `ParaNdis_CheckRxChecksum` in [ParaNdis_Common.cpp](../Common/ParaNdis_Common.cpp)
combines the virtio header flags with the configured RX offloads:
`VIRTIO_NET_HDR_F_DATA_VALID` means the host verified the checksum
(`framesRxCSHwOK`); `VIRTIO_NET_HDR_F_NEEDS_CSUM` means the driver must
complete the checksum; with neither flag the driver verifies the checksums
that the enabled `fRx*Checksum` options request. The result is reported to
NDIS as success or failure flags in `TcpIpChecksumNetBufferListInfo`.

**RSC.** If the header has a GSO type other than `NONE` the buffer is a
coalesced frame. With `VIRTIO_NET_HDR_F_RSC_INFO` the segment and duplicate-ACK
counts come from the header (`framesCoalescedWindows`); otherwise
`PktGetTCPCoalescedSegmentsCount` estimates the segment count from `gso_size`
(`framesCoalescedHost`). `NBLSetRSCInfo` then marks the NBL, and checksum
values are reported as valid-but-not-computed, since the device does not
calculate the TCP checksum for coalesced packets. The segment count also
feeds the packet statistics in `UpdateReceiveSuccessStatistics`.

**Indication.** The NBL chain is registered with
`m_RxStateMachine.RegisterOutstandingItems` before it is handed over, so
Pause cannot complete while NDIS still holds NBLs. If registration fails
(the flow is stopping) the NBLs are released immediately with
`ParaNdis_ReuseRxNBLs`. Otherwise:

| Condition | Call | Who owns the buffers afterwards |
| --- | --- | --- |
| Normal | `NdisMIndicateReceiveNetBufferLists` with `NDIS_RECEIVE_FLAGS_DISPATCH_LEVEL` | NDIS, until it calls `ParaNdis6_ReturnNetBufferLists`. |
| Pool in shortage (`IsRxBuffersShortage`) | Same call with `NDIS_RECEIVE_FLAGS_RESOURCES` | The driver: NDIS must copy the data before the call returns, and the driver reclaims the buffers at once (`rxIndicatesWithResourcesFlag`). |

`MinRxBufferPercent` defaults to `0`, so `IsRxBuffersShortage` never
fires unless the parameter is configured. In Poll Mode, `RxPoll` only fills
`RxData.IndicatedNblChain` and NDIS does the indication; the
`NDIS_RECEIVE_FLAGS_RESOURCES` branch is not used there.

When `NETKVM_COPY_RX_DATA` is defined, `ParaNdis_PrepareReceivedPacket`
returns a copy of the frame in a second NBL pool (`BufferListsPoolForArm`)
made by `CloneNblFreeOriginalForArm`; the descriptor is attached to the copy.
The macro is not defined anywhere in this source tree, so the standard builds
never take this branch.

## Returning buffers

NDIS calls `ParaNdis6_ReturnNetBufferLists` in [ParaNdis6_Driver.cpp](../wlh/ParaNdis6_Driver.cpp).
It sorts NBLs by pool: NBLs allocated from the adapter's own
`BufferListsPool` go to `ParaNdis_ReuseRxNBLs`; NBLs that came from the
SR-IOV virtual function (standby/failover feature) go back through
`ParaNdis_ProtocolReturnNbls`. If the protocol part is not active, all NBLs
are treated as NetKVM's.

`ParaNdis_ReuseRxNBLs` frees each NBL (and its NET_BUFFER) with
`NdisFreeNetBufferList`, finds the descriptor in `MiniportReserved[0]`, and
calls `CParaNdisRX::ReuseReceiveBuffer` on the descriptor's own queue
(`pBuffersDescriptor->Queue`), which reposts it to the ring. The MDL chain
stays bound to the descriptor, so reuse needs no allocation.
Finally `m_RxStateMachine.UnregisterOutstandingItems` lets a pending Pause
complete.

Frames that never reach NDIS (filtered, malformed, link down, adapter
shutting down) take the shorter route through `ReuseReceiveBuffer`
directly.

## Statistics

Counters touched on this path, kept in `Statistics` and `extraStatistics` of
`PARANDIS_ADAPTER`:

| Counter | Incremented in |
| --- | --- |
| `ifHCInOctets`, `ifHCIn{Ucast,Broadcast,Multicast}{Pkts,Octets}` | `UpdateReceiveSuccessStatistics` |
| `ifInErrors`, `ifInDiscards` | `ProcessReceivedPacket`, `UpdateReceiveFailStatistics` |
| `framesFilteredOut` | `ProcessReceivedPacket`, `ProcessReceiveQueue` |
| `framesRSSHits`, `framesRSSMisses`, `framesRSSUnclassified`, `framesRSSError` | `ProcessReceivedPacket`, `NBLSetRSSInfo` |
| `minFreeRxBuffers` | `ProcessRxRing`, `PrepareReceiveBuffers` |
| `totalRxIndicates`, `rxIndicatesWithResourcesFlag` | `RxDPCWorkBody`, `RxPoll` |
| `framesCoalescedWindows`, `framesCoalescedHost`, `framesRxCSHwOK`, `framesRxPriority` | `ParaNdis_PrepareReceivedPacket`, `ParaNdis_CheckRxChecksum`, `NBLSet8021QInfo` |
