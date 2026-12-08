# NetKVM receive side scaling (RSS)

This document describes how NetKVM implements NDIS Receive Side Scaling: what
it reports to NDIS, how NDIS configures it, how a received frame is hashed and
steered, how the settings reach the virtio device, and where the transmit path
uses them. For the surrounding receive flow see [RX_PATH.md](RX_PATH.md); terms
are defined in the [vocabulary](VOCABULARY.md). The code is in
[ParaNdis6_RSS.cpp](../wlh/ParaNdis6_RSS.cpp) and
[ParaNdis-RSS.h](../Common/ParaNdis-RSS.h).

## Availability

| Condition | Symbol |
| --- | --- |
| Code is compiled with NDIS 6.20 or later | `PARANDIS_SUPPORT_RSS` in [ndis56common.h](../Common/ndis56common.h) |
| Registry `*RSS != 0` (default 1) | `bRSSOffloadSupported` |
| Number of RSS queues from registry `*NumRssQueues` (default 16, at most `PARANDIS_RSS_MAX_RECEIVE_QUEUES` = 32) | `RSSMaxQueuesNumber` |

When `bRSSOffloadSupported == true`, `ParaNdis6_Initialize` in
[ParaNdis6_Driver.cpp](../wlh/ParaNdis6_Driver.cpp) passes
`ParaNdis6_RSSCreateConfiguration` as `RecvScaleCapabilities`. The
capabilities (`InitRSSCapabilities`) are: Toeplitz hash, message-signaled
interrupts, classification at ISR, `NumberOfReceiveQueues` =
`RSSMaxQueuesNumber`, `NumberOfInterruptMessages` = 1. Hash types are TCP/IPv4,
TCP/IPv6, and TCP/IPv6 with extension headers; UDP types are added when
`CheckNdisVersion(6, 80) == true`. With device RSS (`bRSSSupportedByDevice`)
the types are limited to those the device reports.

`OID_GEN_RECEIVE_SCALE_PARAMETERS` and `OID_GEN_RECEIVE_HASH` return
`NDIS_STATUS_NOT_SUPPORTED` when `bRSSOffloadSupported == false`
(`RSSSetParameters` and `RSSSetReceiveHash` in [ParaNdis6_Oid.cpp](../wlh/ParaNdis6_Oid.cpp)).

Two independent device features exist (see [INITIALIZATION.md](INITIALIZATION.md)):

| Feature | Flag | Device does |
| --- | --- | --- |
| `VIRTIO_NET_F_RSS` | `bRSSSupportedByDevice` | Hashes frames and steers them to queue pairs. |
| `VIRTIO_NET_F_HASH_REPORT` | `bHashReportedByDevice` | Reports the hash in the virtio header only. |

`ParaNdis6_CheckDeviceRSSCapabilities` rejects both when the device does not
support the IPv4 hash type or its maximal key size is smaller than
`NDIS_RSS_HASH_SECRET_KEY_MAX_SIZE_REVISION_2`. It additionally rejects RSS when
the device indirection table is smaller than
`NDIS_RSS_INDIRECTION_TABLE_MAX_SIZE_REVISION_2 / sizeof(PROCESSOR_NUMBER)`.

## Modes

`PARANDIS_RSS_MODE` in [ParaNdis-RSS.h](../Common/ParaNdis-RSS.h), stored in
`RSSParameters.RSSMode`:

| Mode | Entered by | Receive processing |
| --- | --- | --- |
| `PARANDIS_RSS_DISABLED` | `OID_GEN_RECEIVE_SCALE_PARAMETERS` with `NDIS_RSS_PARAM_FLAG_DISABLE_RSS` or `HashInformation == 0`; `OID_GEN_RECEIVE_HASH` that does not enable hashing | No hash is computed. Every frame goes to the unclassified queue. |
| `PARANDIS_RSS_HASHING` | `OID_GEN_RECEIVE_HASH` with `NDIS_RECEIVE_HASH_FLAG_ENABLE_HASH` and `HashInformation != 0`, while the mode is not FULL | The hash is computed and reported in the NBL. Frames are not steered. |
| `PARANDIS_RSS_FULL` | `OID_GEN_RECEIVE_SCALE_PARAMETERS` with `HashInformation != 0` | Hash and steering through the indirection table. |

`ParaNdis6_RSSSetParameters` returns `NDIS_STATUS_NOT_SUPPORTED` when the mode
is HASHING and the request enables RSS with `HashInformation != 0`.
`ParaNdis6_RSSSetReceiveHash` returns it when the mode is FULL and the request
enables hashing with `HashInformation != 0`. In FULL mode it stores the
values in `ReceiveHashingSettings` and does not change the mode or the active
settings.

## Configuration from NDIS

`ParaNdis6_RSSSetParameters` handles `OID_GEN_RECEIVE_SCALE_PARAMETERS`:

1. Validates the structure length and the flags, and `IsValidHashInfo` (Toeplitz
   only; the hash type must be a combination of the supported types).
2. Disable request: `ApplySettings` with DISABLED mode.
3. Otherwise it stores the new values in the staging structures
   `RSSScalingSettings` and `RSSHashingSettings`, unless the matching
   `*_UNCHANGED` flag is set:
   * the indirection table (a power-of-two number of `PROCESSOR_NUMBER`
     entries, `IndirectionTableSize`); `RSSHashMask` = entries - 1;
   * the default processor (structure revision 3 and later);
   * the hash information and the secret key.
4. `FillCPUMappingArray` assigns RSS queue numbers (see below).
5. `ApplySettings` copies the staging structures to `ActiveHashingSettings` and
   `ActiveRSSScalingSettings` under the write lock `RSSParameters.rwLock` and
   sets the mode to FULL.
6. After every accepted change: `ParaNdis_ResetRxClassification` moves frames
   waiting in `ReceiveQueues[]` back to the unclassified queues;
   `ParaNdis_SetupRSSQueueMap` rebuilds the transmit map;
   `SetDeviceRSSSettings` updates the device; in Poll Mode
   `ParaNdisPollSetAffinity` updates the poll affinities.

`ParaNdis6_RSSSetReceiveHash` (set) and `ParaNdis6_QueryReceiveHash` (query)
handle `OID_GEN_RECEIVE_HASH`, which carries only the hash settings.

### CPU to RSS queue mapping

`FillCPUMappingArray` walks the indirection table in order. The first time it
meets a CPU it gives that CPU the next RSS queue number, starting at
`PARANDIS_FIRST_RSS_RECEIVE_QUEUE` (0) and up to `ReceiveQueuesNumber`. Results:

| Field of `PARANDIS_SCALING_SETTINGS` | Content |
| --- | --- |
| `IndirectionTable[i]` | CPU (`PROCESSOR_NUMBER`) from NDIS for hash index *i* |
| `CPUIndexMapping[cpu]` | RSS queue of a CPU, or `PARANDIS_RECEIVE_NO_QUEUE` |
| `QueueIndirectionTable[i]` | RSS queue of entry *i* |
| `FirstQueueIndirectionIndex` | Index of the first entry that got queue 0; `INVALID_INDIRECTION_INDEX` if the assignment failed |
| `DefaultProcessor`, `DefaultQueue` | Target for frames without a hash (`SetDefaultQueue`) |

An entry whose CPU is invalid or that finds no free queue gets queue 0, and
its `IndirectionTable` entry is replaced by the CPU of the first entry.

Example: an 8-entry table `CPU0, CPU1, CPU0, CPU1, ...` yields
`CPUIndexMapping[0] = 0`, `CPUIndexMapping[1] = 1`, and
`QueueIndirectionTable = 0, 1, 0, 1, ...`.

## Receive path

Both functions run for every frame inside `CParaNdisRX::ProcessReceivedPacket`
under the read lock `rwLock`:

1. `ParaNdis6_RSSAnalyzeReceivedPacket` (when the mode is not DISABLED)
   calls `RSSCalcHash_Unsafe`. It computes the Toeplitz hash
   (`ToeplitzHash`, key `ActiveHashingSettings.HashSecretKey`) and stores
   `Value`, `Type`, `Function` in `PacketInfo.RSSHash`. The type is selected in
   this order:

   | IP version | Order |
   | --- | --- |
   | IPv4 | TCP (`NDIS_HASH_TCP_IPV4`), UDP (`NDIS_HASH_UDP_IPV4`, NDIS 6.80), IPv4 |
   | IPv6 | TCP (`NDIS_HASH_TCP_IPV6` / `_EX`), UDP (`NDIS_HASH_UDP_IPV6` / `_EX`, NDIS 6.80), IPv6 (`NDIS_HASH_IPV6` / `_EX`) |

   A type is used only if it is set in `HashInformation`. If none matches,
   `Type` is 0. With an `_EX` type the source address is taken from the home
   address option of the destination options header (`ip6HomeAddrOffset`) and
   the destination address from the routing header (`ip6DestAddrOffset`),
   when present.
2. `ParaNdis6_RSSGetScalingDataForPacket` returns the target queue:

   | Condition | Result |
   | --- | --- |
   | Mode is not FULL, or `FirstQueueIndirectionIndex` is invalid | `PARANDIS_RECEIVE_UNCLASSIFIED_PACKET` |
   | `RSSHash.Type == 0` | `DefaultQueue`, processor `DefaultProcessor` |
   | Otherwise | `QueueIndirectionTable[Value & RSSHashMask]`, processor `IndirectionTable[...]`; `PARANDIS_RECEIVE_NO_QUEUE` becomes unclassified |

3. The frame goes to `ReceiveQueues[queue]`, or to the unclassified queue of
   the receiving queue pair. If the queue differs from the one of the current
   CPU, the target CPU is woken (see [RX_PATH.md](RX_PATH.md)).

The queue of the current CPU is `ParaNdis6_RSSGetCurrentCpuReceiveQueue`:
`CPUIndexMapping` for the current CPU index in FULL mode, otherwise
`PARANDIS_RECEIVE_NO_QUEUE`. In Poll Mode `RxPoll` passes the handler index
instead and uses `ReceiveQueues[BundleIndex]`.

`NBLSetRSSInfo` in [ParaNdis6_Impl.cpp](../wlh/ParaNdis6_Impl.cpp) writes hash
type, function, and value into the NBL when the mode is not DISABLED. With
`bHashReportedByDevice` it compares them with `hash_report` and `hash_value`
from the virtio header (`virtio_net_hdr_v1_hash`) and counts differences in
`framesRSSError`.

## Device configuration

`SetDeviceRSSSettings` sends a control command through `CXPath` when
`bRSSSupportedByDevice || bHashReportedByDevice`. It is called after
`OID_GEN_RECEIVE_SCALE_PARAMETERS` and `OID_GEN_RECEIVE_HASH`.

| Device feature | Command |
| --- | --- |
| `bRSSSupportedByDevice` | `VIRTIO_NET_CTRL_MQ_RSS_CONFIG` |
| only `bHashReportedByDevice` | `VIRTIO_NET_CTRL_MQ_HASH_CONFIG` |

In DISABLED mode the command carries an empty configuration with `max_tx_vq` =
`nPathBundles`. Otherwise it carries `unclassified_queue`, the indirection
table, the key, `hash_types` (`TranslateHashTypes`), and `max_tx_vq`. The
indirection table length is the NDIS table length with device RSS, and 1 with
hash report only. Each NDIS CPU is converted to a queue pair number by
`ResolveQueue`: the queue pair whose `rxPath.DPCAffinity` is that CPU; a CPU
without a queue pair gets a queue pair from a round-robin fallback.

The driver hashes every frame in `ProcessReceivedPacket` while
`RSSMode != PARANDIS_RSS_DISABLED`, regardless of whether the device does.

`ParaNdis6_EnableDeviceRssSupport` switches `bRSSSupportedByDevice` off, or back
to its persistent value, and resends the configuration. It is reached from
`OnSetVendorSpecific5` in [ParaNdis6_Oid.cpp](../wlh/ParaNdis6_Oid.cpp).

## Transmit path

`ParaNdis_SetupRSSQueueMap` fills `RSS2QueueMap`: for each indirection table
entry the `CPUPathBundle` returned by `ResolveQueue`.
`ParaNdis6_SendNetBufferLists` in [ParaNdis6_Driver.cpp](../wlh/ParaNdis6_Driver.cpp)
uses it when `nPathBundles > 1` and the map exists: it takes
`NET_BUFFER_LIST_GET_HASH_VALUE(nbl) & RSSHashMask`, groups consecutive NBLs
with the same index, and calls `txPath.Send` of the mapped queue pair. In every
other case the NBLs go to queue pair 0.

## Relation to queue pairs

The number of queue pairs and RSS are separate decisions. `DetermineQueueNumber`
in [ParaNdis_Common.cpp](../Common/ParaNdis_Common.cpp) does not read
`bRSSOffloadSupported` (`*RSS`), `RSSMaxQueuesNumber` (`*NumRssQueues`), or
`RSSMode`; see [INITIALIZATION.md](INITIALIZATION.md). `RSSMaxQueuesNumber` is
used for `NumberOfReceiveQueues` reported to NDIS, for the RSS queue numbering
in `FillCPUMappingArray`, and in the Poll Mode condition in
`ParaNdis_FinishInitialization`
(`RSSMaxQueuesNumber >= nPathBundles`).

`ParaNdis_DeviceConfigureMultiQueue` runs when `nPathBundles > 1`:

| Condition | Control command |
| --- | --- |
| `bRSSSupportedByDevice == true` | `VIRTIO_NET_CTRL_MQ_RSS_CONFIG` with an empty configuration and `max_tx_vq` = `nPathBundles` (`SetInitialDeviceRSS`) |
| `bRSSSupportedByDevice == false` and `VIRTIO_NET_F_MQ` accepted | `VIRTIO_NET_CTRL_MQ_VQ_PAIRS_SET` with `nPathBundles` |

What decides each step:

| Step | Decided by |
| --- | --- |
| RX queue pair that receives a frame | The device. The driver sends a steering table only through `SetDeviceRSSSettings`: `RSS_CONFIG` with the NDIS indirection table when `bRSSSupportedByDevice == true`, `HASH_CONFIG` with a one-entry table when only `bHashReportedByDevice == true`, nothing otherwise. |
| Hash value | The driver, while `RSSMode != PARANDIS_RSS_DISABLED` (`ParaNdis6_RSSAnalyzeReceivedPacket`). The device only reports it when `bHashReportedByDevice == true`. |
| CPU that processes a frame | `QueueIndirectionTable` in FULL mode (see [Receive path](#receive-path)). Queue pair `i` has the DPC affinity of CPU index `i` (`SetupDPCTarget`). |
| TX queue pair | `RSS2QueueMap[hash & RSSHashMask]` when `nPathBundles > 1 && RSS2QueueMap != nullptr`; otherwise queue pair 0 (`ParaNdis6_SendNetBufferLists`). |

`RSS2QueueMap` is allocated only by `ParaNdis_SetupRSSQueueMap`, which
`ParaNdis6_RSSSetParameters` calls after `OID_GEN_RECEIVE_SCALE_PARAMETERS`.
With `*RSS == 0` that OID returns `NDIS_STATUS_NOT_SUPPORTED`, so
`RSS2QueueMap == nullptr` and all transmits use queue pair 0 even when
`nPathBundles > 1`.

Combinations (`nPathBundles > 1`):

| Accepted device features | NDIS RSS | RX queue pair | Hash | TX queue pair |
| --- | --- | --- | --- | --- |
| `MQ` | `*RSS == 0` | Device | Not computed; frames stay in the unclassified queue of the receiving queue pair | 0 |
| `MQ` | `*RSS != 0`, `RSSMode == PARANDIS_RSS_FULL` | Device | Driver; a frame whose target CPU differs from the current one is redirected (`framesRSSMisses`) | `RSS2QueueMap` |
| `RSS` | `RSSMode == PARANDIS_RSS_FULL` | Queue pair of the CPU in the NDIS table (`ResolveQueue`) | Driver | `RSS2QueueMap` |
| `HASH_REPORT` only | `RSSMode == PARANDIS_RSS_FULL` | Device | Reported by the device and recomputed by the driver | `RSS2QueueMap` |

## Statistics

| Counter | Meaning |
| --- | --- |
| `framesRSSHits` | Frame processed on the CPU that RSS selected. |
| `framesRSSMisses` | Frame redirected to another CPU. |
| `framesRSSUnclassified` | Frame left in the unclassified queue. |
| `framesRSSError` | Hash differs from the one reported by the device. |

The counters are exported in `WmiDiag.rss` together with `DeviceRssSupport` and
`DeviceRssOn` (`bRSSSupportedByDevicePersistent`, `bRSSSupportedByDevice`).
