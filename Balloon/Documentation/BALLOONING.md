# How memory ballooning works

This page explains what memory ballooning is for, defines the terms used in
the Balloon documentation, and describes how the Windows driver handles a
request from the host. The [architecture overview](ARCHITECTURE.md) shows where
the code lives; this page explains the mechanism.

## Purpose

Memory ballooning lets the host use part of the memory that was originally
assigned to a Windows virtual machine for other purposes, for example for
other virtual machines.

The host asks the virtual machine to make a certain amount of its memory
available to the host. The Balloon driver in Windows tries to satisfy the
request as well as it can. The request is not guaranteed to succeed in full:
if Windows needs the memory itself, the driver can give the host only part of
the requested amount.

When the host no longer needs the memory, it tells the driver, and the driver
returns the memory to Windows.

## The idea in four steps

1. **The host makes a request.** It tells the driver how many memory pages it
   wants to use.
2. **The driver takes memory from Windows.** It allocates that memory like any
   other driver would. Windows can no longer give the memory to processes or
   to the file cache, and the driver never uses the memory itself.
3. **The driver reports the memory to the host.** It sends the host a list of
   the allocated pages. The host can now release the physical memory behind
   them and use it elsewhere.
4. **The host gives the memory back.** When the host lowers its request, the
   driver frees the pages. Windows can use them again for its own processes.

The allocated pages behave like a balloon inside the virtual machine: the more
the host asks for, the larger the balloon grows and the less memory remains
for Windows.

```mermaid
flowchart LR
    subgraph Guest["Windows virtual machine"]
        Win["Memory available to Windows"]
        Bal["Balloon: pages allocated by balloon.sys"]
    end
    Host["Host: other virtual machines and host processes"]
    Win -- "inflate: the driver allocates pages" --> Bal
    Bal -- "the driver reports the pages, the host reuses their memory" --> Host
    Host -- "the host lowers its request" --> Bal
    Bal -- "deflate: the driver frees pages" --> Win
```

## Terms

The Balloon documentation uses the following terms. Sizes always refer to the
**balloon**, that is, to memory taken from Windows, unless the text says
"guest memory".

| Term | Meaning |
| --- | --- |
| Host | The physical machine and the software that runs the virtual machine: QEMU, the KVM hypervisor, and management tools such as libvirt. |
| Guest | The Windows virtual machine in which `balloon.sys` runs. |
| Page | A 4 KiB unit of memory. All balloon sizes are counted in pages. |
| Balloon | The set of guest pages that the driver has allocated from Windows and reported to the host. Windows cannot use these pages while they are in the balloon. |
| Balloon size | The number of pages in the balloon. |
| Inflate | Make the balloon larger: allocate pages from Windows and report them to the host. Memory moves from the guest to the host. |
| Deflate | Make the balloon smaller: free pages back to Windows and report them to the host. Memory moves from the host back to the guest. |
| Requested balloon size | The balloon size that the host asks for. The host writes it to the `num_pages` configuration field of the device. |
| Reported balloon size | The balloon size that the driver has reached. The driver writes it to the `actual` configuration field of the device. |
| PFN | Page frame number: the guest physical address of a page divided by 4096. The driver identifies balloon pages to the host by their PFNs. |
| Guest memory | The memory that remains available to the guest: the memory assigned to the virtual machine minus the balloon size. Host-side tools use this value; see [Host-side tools](#host-side-tools-qmp-and-libvirt). |
| Memory statistics | Values that describe memory use in the guest, such as free and available memory. The driver reports them so that the host can decide on a suitable request. |

## Participants

| Participant | Role |
| --- | --- |
| Management tool | Decides how much memory the host wants from the guest, either at an administrator's request or automatically, for example based on memory statistics. |
| QEMU | Emulates the virtio-balloon PCI device. It stores the requested balloon size, receives page lists, and releases or restores the host memory behind the reported pages. |
| virtio-balloon device | The interface between host and guest: two configuration fields and up to three virtqueues. |
| `balloon.sys` | The Windows driver that allocates and frees balloon pages and reports them to the device. |
| Windows memory manager | Provides the pages that the driver allocates and takes them back when the driver frees them. |
| `blnsvr.exe` | The Windows service that collects memory statistics and passes them to the driver. It does not take part in inflating or deflating. |

## Request and response

The requested and reported balloon sizes are two 32-bit fields in the
configuration space of the virtio-balloon device, defined by
`VIRTIO_BALLOON_CONFIG` in [ProtoTypes.h](../sys/ProtoTypes.h). Both sides read
and write them directly, so they behave as variables shared between the host
and the guest:

| Configuration field | Written by | Read by | Meaning |
| --- | --- | --- | --- |
| `num_pages` | host | driver | Requested balloon size |
| `actual` | driver | host | Reported balloon size |

When the host changes `num_pages`, the device sends the guest a
configuration-change interrupt so that the driver reads the new value. The
driver reads it in `BalloonGetSize` and writes `actual` in `BalloonSetSize`;
see [Device.c](../sys/Device.c).

The following diagram shows one complete request, from the management tool on
the host to the driver and back:

```mermaid
sequenceDiagram
    participant Tool as Management tool
    participant QEMU as QEMU (virtio-balloon device)
    participant Drv as balloon.sys

    Tool->>QEMU: QMP balloon command (guest memory)
    QEMU->>QEMU: convert to requested balloon size (num_pages)
    QEMU->>Drv: configuration-change interrupt
    Drv->>QEMU: read num_pages
    loop until actual equals num_pages or the driver cannot continue
        Drv->>QEMU: PFN list in inflateq or deflateq
        QEMU-->>Drv: list processed (used buffer and interrupt)
        Drv->>QEMU: write actual
        QEMU-->>Tool: BALLOON_CHANGE event
    end
```

The configuration fields carry only *how many* pages. *Which* pages are
reported through virtqueues:

| Virtqueue | Content |
| --- | --- |
| inflateq | PFNs of pages that the driver has added to the balloon |
| deflateq | PFNs of pages that the driver has removed from the balloon |
| statsq | Memory statistics (optional) |

The driver also keeps its own count of the pages it holds, `num_pages` in
`DEVICE_CONTEXT` in [ProtoTypes.h](../sys/ProtoTypes.h). Despite the shared
name, it is the driver's local copy of the balloon size, not the host's
request. The driver writes it to `actual` after every step.

## The worker loop

All balloon size changes run in one kernel thread, `BalloonRoutine` in
[Device.c](../sys/Device.c). It sleeps until an event wakes it, performs at
most one inflate or deflate step, writes the reported balloon size, and sleeps
again. The interrupt DPC, `BalloonInterruptDpc` in [Device.c](../sys/Device.c),
wakes it after every interrupt from the device.

One step moves at most 1024 pages (4 MiB), so a single request from the host
usually takes many steps. For example, a request for 6 GiB is 1 572 864 pages
and needs at least 1536 inflate steps. The steps chain themselves: each page
list that the host confirms raises an interrupt, and the interrupt wakes the
thread for the next step. Because of this:

- the reported balloon size grows or shrinks gradually, and the host sees the
  progress through QMP `BALLOON_CHANGE` events, which QEMU rate-limits to
  about one per second;
- the thread reads `num_pages` again in every step, so a new request from the
  host takes effect at the next step, even if the previous request has not
  been reached yet;
- a deflate step releases one chunk as it was allocated by an earlier inflate
  step, so deflate steps also move at most 1024 pages each.

```mermaid
flowchart TD
    Wait["Wait for WakeUpThread"] --> Stop{"Shutdown requested?"}
    Stop -- yes --> Exit["Exit the thread"]
    Stop -- no --> Diff["diff = num_pages minus held pages (BalloonGetSize)"]
    Diff --> Dir{"diff"}
    Dir -- "greater than 0" --> Fill["BalloonFill: inflate up to 1024 pages, skipped on low memory"]
    Dir -- "less than 0" --> Leak["BalloonLeak: deflate the last chunk"]
    Dir -- "equal to 0" --> Size
    Fill --> Fail{"Host timeout or queue full?"}
    Leak --> Fail
    Fail -- yes --> Again["Wake the thread again"] --> Size
    Fail -- no --> Size["Write actual (BalloonSetSize)"]
    Size --> Wait
```

## Inflating

The driver inflates when the requested balloon size is larger than the number
of pages it holds. One step handles at most 1024 pages (4 MiB), the number of
32-bit PFNs that fit into one page-sized PFN table.

1. **Wake-up.** The configuration-change interrupt wakes the worker thread
   `BalloonRoutine`, which calls `BalloonGetSize` to compute the difference
   between `num_pages` in the configuration and the pages it holds. See
   [Device.c](../sys/Device.c).
2. **Low-memory check.** If Windows signals its low-memory condition, the
   driver does not allocate anything in this step. See `BalloonFill` in
   [balloon.c](../sys/balloon.c) and `IsLowMemory` in
   [ProtoTypes.h](../sys/ProtoTypes.h).
3. **Allocation.** `BalloonFill` asks the Windows memory manager for physical
   pages with `MmAllocatePagesForMdlEx`. The pages are described by an MDL
   and are not mapped into any virtual address space; the driver never reads
   or writes them. Only pages whose PFN fits in 32 bits are requested,
   because the device accepts 32-bit PFNs only. If Windows cannot provide all
   requested pages, the driver frees the partial allocation and the step
   fails. See `BalloonFill` in [balloon.c](../sys/balloon.c).
4. **Bookkeeping.** The driver keeps the MDL in its page list
   (`PageListHead` in `DEVICE_CONTEXT`) and copies the PFNs into its PFN
   table. See `BalloonFill` and `BalloonCopyPfns` in
   [balloon.c](../sys/balloon.c).
5. **Report.** `BalloonTellHost` places the PFN table in the inflate queue,
   notifies the device, and waits up to one second for the host to confirm
   that it has processed the list. See [balloon.c](../sys/balloon.c).
6. **Size update.** `BalloonRoutine` writes the new page count to `actual`.
   Each step ends with an interrupt from the device, which wakes the thread
   again, so the balloon grows chunk by chunk until `actual` equals
   `num_pages`. See `BalloonRoutine` and `BalloonSetSize` in
   [Device.c](../sys/Device.c).

On the host side, QEMU releases the host memory behind the reported pages so
that the host can use it elsewhere.

```mermaid
sequenceDiagram
    participant Dev as virtio-balloon device
    participant DPC as ISR and DPC
    participant Thr as BalloonRoutine
    participant MM as Windows memory manager

    Dev->>DPC: configuration-change interrupt
    DPC->>Thr: wake (WakeUpThread)
    Thr->>Dev: read num_pages (BalloonGetSize)
    Thr->>MM: MmAllocatePagesForMdlEx (up to 1024 pages with 32-bit PFNs)
    MM-->>Thr: MDL describing the physical pages
    Thr->>Thr: add the MDL to PageListHead and copy the PFNs
    Thr->>Dev: PFN table in inflateq (BalloonTellHost)
    Note over Dev,DPC: the host releases the memory behind the pages
    Dev->>DPC: used-buffer interrupt
    DPC->>Thr: HostAckEvent and wake
    Thr->>Dev: write actual (BalloonSetSize)
```

## Deflating

The driver deflates when the requested balloon size is smaller than the number
of pages it holds.

1. **Wake-up.** The same as for inflating.
2. **Release.** `BalloonLeak` takes the most recently allocated chunk from the
   page list, copies its PFNs into the PFN table, and frees the pages back to
   Windows. See `BalloonLeak` in [balloon.c](../sys/balloon.c).
3. **Report.** `BalloonTellHost` places the PFNs in the deflate queue and waits
   for the host's confirmation.
4. **Size update.** `BalloonRoutine` writes the new page count to `actual`.

```mermaid
sequenceDiagram
    participant Dev as virtio-balloon device
    participant DPC as ISR and DPC
    participant Thr as BalloonRoutine
    participant MM as Windows memory manager

    Dev->>DPC: configuration-change interrupt
    DPC->>Thr: wake (WakeUpThread)
    Thr->>Dev: read num_pages (BalloonGetSize)
    Thr->>Thr: take the last MDL from PageListHead and copy the PFNs
    Thr->>MM: MmFreePagesFromMdl (Windows can use the pages again)
    Thr->>Dev: PFN table in deflateq (BalloonTellHost)
    Dev->>DPC: used-buffer interrupt
    DPC->>Thr: HostAckEvent and wake
    Thr->>Dev: write actual (BalloonSetSize)
```

The driver always releases a whole chunk, even if the request requires fewer
pages. In that case, the next step inflates again to reach the requested size.

The driver frees the pages *before* it tells the host. The VirtIO
specification allows this because the driver does not negotiate
`VIRTIO_BALLOON_F_MUST_TELL_HOST`. When Windows touches a returned page, the
host provides physical memory for it again.

## VirtIO features and page format

| Feature | Driver behavior |
| --- | --- |
| `VIRTIO_BALLOON_F_STATS_VQ` | Requested when the device offers it. Enables statsq. See `BalloonInit` in [balloon.c](../sys/balloon.c). |
| `VIRTIO_BALLOON_F_MUST_TELL_HOST` | Defined in [ProtoTypes.h](../sys/ProtoTypes.h) but never requested. The driver may therefore reuse deflated pages before the host confirms the deflate list. |
| `VIRTIO_BALLOON_F_DEFLATE_ON_OOM` | Not implemented; see [What the guest cannot do](#what-the-guest-cannot-do). |
| Free page hinting, page poisoning, free page reporting | Not implemented. |

Page lists are arrays of 32-bit PFNs, as required by the VirtIO specification.
Windows uses 64-bit `PFN_NUMBER` values on 64-bit systems, so `BalloonFill`
requests only pages below the 32-bit PFN limit and `BalloonCopyPfns` converts
the MDL PFN array into the device format. The PFN table, `pfns_table` in
`DEVICE_CONTEXT`, is one DMA page; this limits one step to 1024 pages. See
`BalloonFill` and `BalloonCopyPfns` in [balloon.c](../sys/balloon.c) and
`VIRTIO_BALLOON_PFN_SHIFT` in [ProtoTypes.h](../sys/ProtoTypes.h).

## When the request cannot be met in full

Ballooning is best effort. The reported balloon size can stay below the
requested size in these situations:

| Situation | Effect |
| --- | --- |
| Windows signals its low-memory condition | The driver stops inflating. `actual` stays below `num_pages`. |
| Windows cannot provide a whole chunk | The step fails and nothing is added to the balloon. |
| Free memory is available only at PFNs above 32 bits (above 16 TiB) | These pages cannot be reported to the device and are not used. |
| The host does not confirm a page list within one second | The driver logs a warning and continues with the next step. |
| The driver is not running (not installed, disabled, or the device is stopped) | Nothing happens; `actual` does not follow `num_pages`. |

The driver does not retry on a timer. After a failed step, it tries again only
when another interrupt from the device wakes the worker thread. If the host
polls memory statistics, each statistics request causes such an interrupt, so
the driver retries at the polling interval. Without polling, the balloon stays
at its current size until the host changes the request.

## What the guest cannot do

The guest cannot ask the host to return memory. The direction of every change
is decided by the host.

- The VirtIO specification defines `VIRTIO_BALLOON_F_DEFLATE_ON_OOM`, which
  lets a guest deflate the balloon on its own when it runs out of memory. The
  Windows driver does not implement this feature. A QEMU device configured
  with `deflate-on-oom=on` therefore has no effect on a Windows guest.
- The guest can only inform the host indirectly, through memory statistics.
  A management tool on the host must evaluate them and lower the requested
  balloon size. QEMU and libvirt do not do this automatically.

If a Windows process needs more memory while the balloon is inflated, Windows
uses its page file and can eventually fail the allocation. The balloon does
not shrink until the host lowers its request.

## Device stop and removal

The balloon normally survives a device power transition. When the device leaves
the working state temporarily, the driver keeps its page list and recalculates
the difference after the device returns. When the device leaves the working
state for the last time (KMDF target state `WdfPowerDeviceD3Final`, used when
the device is disabled, removed, or stopped for a resource rebalance, and when
the system shuts down), the driver deflates the whole balloon and reports
`actual` = 0. See `BalloonEvtDeviceD0ExitPreInterruptsDisabled` in
[Device.c](../sys/Device.c).

## Host-side tools: QMP and libvirt

On the host, the balloon is controlled through QEMU. QEMU exposes a management
interface called the **QEMU Machine Protocol (QMP)**: a JSON-based protocol on
a socket through which tools send commands to a running virtual machine and
receive replies and asynchronous events. Higher-level tools use the same
commands; for example, libvirt's `virsh setmem` sends a QMP `balloon` command.
See the [QMP reference](https://www.qemu.org/docs/master/interop/qemu-qmp-ref.html).

QMP does not use the balloon size. It uses **guest memory**, the memory that
should remain available to the guest:

| QMP item | Meaning |
| --- | --- |
| `balloon` command, `value` argument | Requested guest memory in bytes |
| `query-balloon` reply, `actual` field | Current guest memory in bytes |
| `BALLOON_CHANGE` event, `actual` field | Current guest memory in bytes, sent when it changes |

QEMU converts between guest memory and balloon size:

```text
requested balloon size (num_pages) = (memory assigned to the VM − QMP value) / 4096
QMP actual                         = memory assigned to the VM − reported balloon size × 4096
```

The QMP `actual` value and the device `actual` field therefore describe the
same state from opposite sides.

Example for a virtual machine started with 8 GiB (`-m 8G`):

| QMP command | Requested balloon size | Driver action | Guest memory (`query-balloon`) |
| --- | --- | --- | --- |
| `balloon` with 8 GiB | 0 pages | Nothing; the balloon is empty | 8 GiB |
| `balloon` with 2 GiB | 1 572 864 pages (6 GiB) | Inflate by 6 GiB | 2 GiB |
| `balloon` with 5 GiB | 786 432 pages (3 GiB) | Deflate by 3 GiB | 5 GiB |
| `balloon` with 10 MiB | 2 094 592 pages | Inflate until Windows reports low memory | Several hundred MiB, above the request |

A raw QMP exchange looks like this. The empty reply only confirms that QEMU
accepted the request; the events report progress as the driver works:

```text
-> {"execute": "balloon", "arguments": {"value": 2147483648}}
<- {"return": {}}
<- {"event": "BALLOON_CHANGE", "data": {"actual": 6442450944}, ...}
<- {"event": "BALLOON_CHANGE", "data": {"actual": 2147483648}, ...}
```

## Effect inside Windows

Windows does not see the balloon as missing memory. The installed physical
memory stays the same; the balloon pages count as memory in use by a driver,
and the available memory shrinks accordingly.

## Related guides

- [Balloon architecture](ARCHITECTURE.md)
- [Balloon programmer documentation](PROGRAMMER_DOCUMENTATION.md)
- [VirtIO specification, section 5.5: Traditional Memory Balloon Device](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html)
