# Balloon architecture

The Balloon driver lets the host ask a Windows virtual machine to return part
of the memory assigned to it. The host can then give that memory to its own
processes or to other virtual machines.

The host decides every change; the guest cannot ask for memory back. To help
the host decide, the driver reports memory statistics from Windows. See
[How memory ballooning works](BALLOONING.md) for the mechanism and the terms
used in this documentation.

The project has two parts:

- `balloon.sys` in [Balloon/sys](../sys) is the KMDF driver for the
  virtio-balloon PCI device.
- `blnsvr.exe` in [Balloon/app](../app) is a user-mode Windows service that
  collects memory statistics and sends them to the driver.

This page describes the default build, in which the driver and the service work
together. The [build variant without the service](#build-variant-without-the-service)
is summarized separately at the end.

## Functional blocks

![Balloon functional block architecture](architecture.svg)

The service runs in user mode above the driver. Inside the driver, the
interrupt path wakes the balloon size control and the statistics path. Blue
arrows carry balloon PFNs toward the device, purple arrows carry memory
statistics, and orange arrows show interrupts and wake-ups. The dashed line is
access to the device configuration space. The device lifecycle block has no
arrows: it creates and destroys the resources that the other blocks use.

| Block | Responsibility | Start reading |
| --- | --- | --- |
| Device lifecycle | Register KMDF callbacks, create the device context, interrupt, device interface and locks, map PCI resources, negotiate VirtIO features, create virtqueues, and start or stop the worker thread. | `DriverEntry` in [Driver.c](../sys/Driver.c); `BalloonDeviceAdd`, `BalloonEvtDevicePrepareHardware` and `BalloonEvtDeviceD0Entry` in [Device.c](../sys/Device.c); `BalloonInit` in [balloon.c](../sys/balloon.c) |
| Balloon size control | Compare the host target with the current balloon size, allocate or free pages, and report the resulting size to the host. | `BalloonRoutine` and `BalloonGetSize` in [Device.c](../sys/Device.c); `BalloonFill` and `BalloonLeak` in [balloon.c](../sys/balloon.c) |
| Host notification | Send a PFN array to the inflate or deflate virtqueue and wait for the host to acknowledge it. | `BalloonTellHost` in [balloon.c](../sys/balloon.c) |
| Interrupt and DPC | Recognize device interrupts, collect completed inflate, deflate and statistics buffers, and wake the worker thread. | `BalloonInterruptIsr` and `BalloonInterruptDpc` in [Device.c](../sys/Device.c) |
| Memory statistics (driver) | Accept statistics from the service through a write request and return the statistics buffer to the device. | `BalloonIoWrite` in [queue.c](../sys/queue.c); `BalloonMemStats` in [balloon.c](../sys/balloon.c); `BalloonEvtFileClose` in [Device.c](../sys/Device.c) |
| blnsvr service | Run as a Windows service, find the Balloon device interface, collect statistics, and write them to the driver. | `wmain` in [main.cpp](../app/main.cpp); `CService::ServiceMain` in [service.cpp](../app/service.cpp); `CDevice::WriteLoop` in [device.cpp](../app/device.cpp); `CMemStat::Update` in [memstat.cpp](../app/memstat.cpp) |
| VirtIO integration | Provide the PCI transport, feature negotiation, virtqueues and configuration access through the shared WDF VirtIO library. | `VirtIOWdfInitialize`, `VirtIOWdfSetDriverFeatures` and `VirtIOWdfInitQueues` in [VirtIOWdf.c](../../VirtIO/WDF/VirtIOWdf.c) |

The shared driver state is `DEVICE_CONTEXT` in [ProtoTypes.h](../sys/ProtoTypes.h).
It holds the virtqueue pointers, the list of allocated page chunks, the PFN
table, the statistics buffer, the worker-thread events, and the pending write
request from the service.

## VirtIO library and host boundary

`balloon.sys` links against `virtiolib.lib` and `virtiolib_wdf.lib`, as shown
by the linker dependencies in [balloon.vcxproj](../sys/balloon.vcxproj). The
WDF layer in [VirtIO/WDF](../../VirtIO/WDF) wraps the common VirtIO PCI and
ring code for KMDF drivers. The virtio-balloon device presented by QEMU is the
boundary between the guest driver and the host. The driver never calls a QEMU
API; it uses the device's configuration space and virtqueues only.

The INF file matches the transitional (`PCI\VEN_1AF4&DEV_1002`) and modern
(`PCI\VEN_1AF4&DEV_1045`) device IDs in its `Standard.NT$ARCH$` section. Its
`BALLOON_MSI` section limits the device to one message-signaled interrupt, so
configuration changes and all virtqueues share one interrupt. See
[balloon.inx](../sys/balloon.inx) and `BalloonEvtDevicePrepareHardware` in
[Device.c](../sys/Device.c).

The device interface consists of two configuration fields, `num_pages` (the
balloon size requested by the host) and `actual` (the balloon size reported by
the driver), and up to three virtqueues: inflateq and deflateq for page lists,
and the optional statsq for memory statistics. The driver requests
`VIRTIO_BALLOON_F_STATS_VQ` when the device offers it; the shared library
accepts the generic transport features (`VIRTIO_F_VERSION_1`,
`VIRTIO_F_ANY_LAYOUT`, `VIRTIO_F_ACCESS_PLATFORM`). See `BalloonInit` in
[balloon.c](../sys/balloon.c) and `VirtIOWdfSetDriverFeatures` in
[VirtIOWdf.c](../../VirtIO/WDF/VirtIOWdf.c).

## Main mechanisms

### Ballooning

The host sets the requested balloon size. The worker thread compares it with
the pages that the driver holds, allocates pages from Windows (inflate) or
frees them (deflate) one chunk at a time, reports their PFNs to the host, and
writes the reported balloon size back to the device. The request is best
effort: when Windows runs low on memory, the balloon stops short of the
request. Entry points are `BalloonRoutine` in [Device.c](../sys/Device.c) and
`BalloonFill`, `BalloonLeak` and `BalloonTellHost` in
[balloon.c](../sys/balloon.c).

See [How memory ballooning works](BALLOONING.md) for the terms, the inflate and
deflate sequences, the cases in which a request cannot be met in full, the
supported VirtIO features, and the relation between the balloon size and the
guest memory shown by QMP and libvirt.

### Memory statistics

The statistics exchange follows the VirtIO model in which the device holds the
driver's only statistics buffer and returns it when it wants fresh values. In
QEMU, this is typically driven by the `guest-stats-polling-interval` property
of the balloon device. The buffer is an array of `VIRTIO_BALLOON_S_NR` (10)
packed `BALLOON_STAT` entries, each with a 16-bit tag and a 64-bit value. The
driver and the service share these definitions through
[public.h](../sys/public.h), which also defines `GUID_DEVINTERFACE_BALLOON`.

```mermaid
sequenceDiagram
    participant Svc as blnsvr (CDevice::WriteLoop)
    participant Drv as balloon.sys
    participant Device as virtio-balloon device

    Drv->>Device: initial statistics buffer to statsq (BalloonInit)
    Svc->>Drv: WriteFile(stats)
    Note over Drv: BalloonIoWrite keeps the request pending
    Device->>Drv: buffer used (host wants statistics)
    Note over Drv: BalloonInterruptDpc completes the pending write
    Svc->>Svc: CMemStat::Update
    Svc->>Drv: WriteFile(fresh stats)
    Drv->>Drv: copy into MemStats (BalloonIoWrite)
    Drv->>Device: return buffer to statsq (BalloonMemStats)
    Svc->>Drv: next WriteFile stays pending
```

1. **Initial buffer.** `BalloonEvtDevicePrepareHardware` allocates the
   `MemStats` DMA page and fills it with `0xFF`. `BalloonInit` places it in
   the statistics queue before it sets `DRIVER_OK`, and notifies the device
   afterwards. See
   `BalloonEvtDevicePrepareHardware` in [Device.c](../sys/Device.c) and
   `BalloonInit` in [balloon.c](../sys/balloon.c).
2. **Pending write.** The service opens the device interface and issues an
   overlapped `WriteFile`. Until the device asks for statistics,
   `BalloonIoWrite` marks the request cancelable and keeps it in
   `PendingWriteRequest`. See `BalloonIoWrite` in [queue.c](../sys/queue.c)
   and `CDevice::WriteLoop` in [device.cpp](../app/device.cpp).
3. **Host request.** When the device returns the statistics buffer, the DPC
   sets `HandleWriteRequest` and completes the pending write without copying
   its data. See `BalloonInterruptDpc` in [Device.c](../sys/Device.c).
4. **Fresh values.** The service sees the completion, collects new values,
   and writes again. This time `BalloonIoWrite` copies up to ten entries into
   `MemStats`, completes the request, and calls `BalloonMemStats` to return
   the buffer to the device. See `BalloonIoWrite` in
   [queue.c](../sys/queue.c) and `BalloonMemStats` in
   [balloon.c](../sys/balloon.c).
5. **Service exit.** When the service closes its handle,
   `BalloonEvtFileClose` fills `MemStats` with `0xFF` again and returns the
   buffer, so the host no longer receives stale values. See
   `BalloonEvtFileClose` in [Device.c](../sys/Device.c).

| Statistic tag | Value reported by blnsvr |
| --- | --- |
| `VIRTIO_BALLOON_S_SWAP_IN` | `PagesInputPerSec` raw counter × page size |
| `VIRTIO_BALLOON_S_SWAP_OUT` | `PagesOutputPerSec` raw counter × page size |
| `VIRTIO_BALLOON_S_MAJFLT` | `PageReadsPerSec` raw counter |
| `VIRTIO_BALLOON_S_MINFLT` | `PageFaultsPerSec` raw counter |
| `VIRTIO_BALLOON_S_MEMFREE` | `ullAvailPhys` from `GlobalMemoryStatusEx` |
| `VIRTIO_BALLOON_S_MEMTOT` | `ullTotalPhys` from `GlobalMemoryStatusEx` |
| `VIRTIO_BALLOON_S_AVAIL` | `ullAvailPhys` plus half of the `VIRTIO_BALLOON_S_CACHES` value |
| `VIRTIO_BALLOON_S_CACHES` | `CacheBytes`, reduced by a hard minimum file-cache size when one is set |
| `VIRTIO_BALLOON_S_HTLB_PGALLOC`, `VIRTIO_BALLOON_S_HTLB_PGFAIL` | always 0 |

The raw counters come from the WMI class `Win32_PerfRawData_PerfOS_Memory`.
See `CMemStat::Update` in [memstat.cpp](../app/memstat.cpp).

## Device lifecycle

KMDF calls the driver's PnP and power callbacks in a fixed order. Balloon uses
them as follows:

| KMDF callback | What the driver does |
| --- | --- |
| `DriverEntry` | Initializes tracing and creates the KMDF driver object with `BalloonDeviceAdd`. See [Driver.c](../sys/Driver.c). |
| `BalloonDeviceAdd` | Registers PnP and power callbacks, sets passive execution level, registers `BalloonEvtFileClose`, creates the interrupt, the `GUID_DEVINTERFACE_BALLOON` interface, the page-list lookaside list, the queue spin locks, and the write queue (`BalloonQueueInitialize` in [queue.c](../sys/queue.c)). |
| `BalloonEvtDevicePrepareHardware` | Calls `VirtIOWdfInitialize` to map PCI resources and initialize the VirtIO device, then allocates the `MemStats` and `pfns_table` DMA pages. |
| `BalloonEvtDeviceD0Entry` | Calls `BalloonInit` to negotiate features, create two or three virtqueues, set `DRIVER_OK`, and post the statistics buffer. Starts the worker thread with `BalloonCreateWorkerThread` and opens the `\KernelObjects\LowMemoryCondition` event. |
| `BalloonInterruptEnable` | Enables virtqueue callbacks, notifies the queues, and runs the ISR once to catch a pending interrupt. |
| `BalloonEvtDeviceD0ExitPreInterruptsDisabled` | Stops the worker thread. When the target state is `WdfPowerDeviceD3Final` (the device is being stopped or removed), deflates all pages and writes `actual` = 0. |
| `BalloonInterruptDisable` | Disables virtqueue callbacks. |
| `BalloonEvtDeviceD0Exit` | Closes the low-memory event, makes sure the worker thread has stopped, and calls `BalloonTerm` to destroy the virtqueues. |
| `BalloonEvtDeviceReleaseHardware` | Frees the DMA pages and calls `VirtIOWdfShutdown`. |
| `BalloonEvtDeviceSurpriseRemoval` | Sets `SurpriseRemoval` so that `BalloonTellHost` stops using the device, and signals `HostAckEvent` to release a waiting thread. |
| `BalloonEvtDeviceContextCleanup` | Deletes the page-list lookaside list. |

All callbacks except `DriverEntry` and `BalloonQueueInitialize` are in
[Device.c](../sys/Device.c).

When the device leaves `D0` for a sleep state rather than for removal, the
pages stay in the balloon. `num_pages` and the page list remain in the device
context, and the worker thread recalculates the difference after the next
`D0Entry`.

Because the device object uses `WdfExecutionLevelPassive`, the KMDF device lock
is a passive-level lock. `BalloonInit`, `BalloonTerm`,
`BalloonEvtDeviceReleaseHardware` and `BalloonEvtFileClose` take it while they
create, destroy, or use the virtqueues. Two spin locks, `InfDefQueueLock` and
`StatQueueLock`, protect the virtqueue operations shared with the DPC. See
`BalloonDeviceAdd` in [Device.c](../sys/Device.c).

## blnsvr service

`blnsvr.exe` is not installed by the INF file. It is packaged next to the
driver (the `PackOne_Files` items in [balloon.vcxproj](../sys/balloon.vcxproj))
and registered separately with `blnsvr -i`.

- **Installation and control.** `InstallService` creates the auto-start
  service `BalloonService`, which runs as LocalSystem and depends on the WMI
  service (`Winmgmt`). Other command-line options uninstall, start, stop, or
  query the service. See `wmain` in [main.cpp](../app/main.cpp) and
  `InstallService` in [utils.cpp](../app/utils.cpp).
- **Device access.** The INF grants access to the device only to SYSTEM
  (`BALLOON_SD` in [balloon.inx](../sys/balloon.inx)). `CDevice::Run` finds
  the device path through `GUID_DEVINTERFACE_BALLOON`, opens it for
  overlapped writes, and starts `CDevice::WriteLoop`. See
  [device.cpp](../app/device.cpp).
- **Device arrival and removal.** `CService` registers for interface and
  handle notifications with `CM_Register_Notification`. The device thread
  starts when the service starts and again on interface arrival;
  query-remove and remove-complete stop it. See
  `CService::RegisterDeviceInterfaceNotification` and
  `CService::ServiceHandleDeviceChange` in [service.cpp](../app/service.cpp).
- **Write loop.** `CDevice::WriteLoop` updates the statistics and writes them.
  If the write stays pending, it waits without a timeout; otherwise it waits
  one second, which keeps compatibility with older drivers that completed
  every write immediately. See `CDevice::WriteLoop` in
  [device.cpp](../app/device.cpp).

## Build variant without the service

The driver source supports two variants, selected by the `USE_BALLOON_SERVICE`
preprocessor macro. The default RHEL vendor settings define it in
[Driver.RHEL.props](../../build/Driver.RHEL.props); the alternative vendor
settings in [Driver.VZ.props](../../build/Driver.VZ.props) do not. The vendor
defaults to RHEL in [Driver.Vendor.props](../../build/Driver.Vendor.props)
unless a build sets `_VENDOR_`, so a standard build produces the variant with
the service.

| | With service (default) | Without service |
| --- | --- | --- |
| Statistics source | blnsvr, using WMI and `GlobalMemoryStatusEx` | The driver, using `ZwQuerySystemInformation` in `GatherKernelStats` ([memstat.c](../sys/memstat.c)) |
| Path into the driver | `WriteFile` to `BalloonIoWrite` ([queue.c](../sys/queue.c)) | The DPC queues `StatWorkItemWorker` ([memstat.c](../sys/memstat.c)) |
| KMDF objects | Default I/O queue and file object | Work item (`StatInitializeWorkItem` in [memstat.c](../sys/memstat.c)) |
| Package contents | `balloon.sys` and `blnsvr.exe` | `balloon.sys` only |

The balloon size control, host notification, and VirtIO integration are the
same in both variants. A second build switch,
`BALLOON_INFLATE_IGNORE_LOWMEM`, removes the low-memory check from
`BalloonFill`; no vendor settings in this repository define it. See the
`PreprocessorDefinitions` in [balloon.vcxproj](../sys/balloon.vcxproj).

## Further reading

- [Balloon programmer documentation](PROGRAMMER_DOCUMENTATION.md)
- [How memory ballooning works](BALLOONING.md)
- [WPP tracing](../../Documentation/Tracing.md) and the
  [Balloon trace script](../../Tools/Trace/balloon.bat)

Each block above is a candidate for a dedicated deep-dive document: balloon
size control, memory statistics, device power handling, and the blnsvr
service.
