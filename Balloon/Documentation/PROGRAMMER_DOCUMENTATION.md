# Balloon programmer documentation

This index collects programmer documentation for the Windows virtio-balloon
driver (`balloon.sys`) and its memory-statistics service (`blnsvr.exe`).

## Start here

1. [Architecture](ARCHITECTURE.md) — functional blocks, the VirtIO boundary,
   the main mechanisms, the KMDF device lifecycle, the blnsvr service, and the
   build variant without the service. Start here: this page is the overview
   of the driver and links to the detailed guides below.
2. [How memory ballooning works](BALLOONING.md) — the purpose of ballooning,
   the terms used in this documentation, the worker loop, inflating and
   deflating, best-effort behavior, VirtIO features, and how host-side tools
   (QMP, libvirt) express the balloon size.

## Diagnostics

- [WPP tracing](../../Documentation/Tracing.md) — how to collect WPP traces
  from the drivers in this repository. The Balloon trace script is
  [balloon.bat](../../Tools/Trace/balloon.bat).
