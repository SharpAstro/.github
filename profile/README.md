# SharpAstro

A .NET ecosystem for astrophotography automation (from hardware control to fully automated imaging sessions), plus a set of general-purpose, AOT-compatible .NET libraries that grew out of that work.

**[sharpastro.github.io](https://sharpastro.github.io/)**: what it all does, with screenshots. The planner and sky atlas run [in your browser](https://sharpastro.github.io/tianwen/), no install. The image viewer is in the Microsoft Store as [Astro Photo Viewer](https://apps.microsoft.com/detail/9pmdzp16tgbg).

## Astrophotography

### Core

- **[TianWen](https://github.com/SharpAstro/tianwen)** (天文): Free, open-source astronomical imaging suite for .NET. Manages cameras, mounts, focusers, filter wheels, and guiders via ASCOM, Alpaca, ZWO, QHYCCD, Meade, Skywatcher, OnStep, and iOptron, with first-class support for multi-OTA (dual-rig) setups. Ships as a NuGet library (`SharpAstro.TianWen`), a cross-platform CLI with an interactive TUI, a headless REST API server (used by [Touch N Stars](https://github.com/Touch-N-Stars/Touch-N-Stars)), a standalone FITS viewer (in the Microsoft Store as [Astro Photo Viewer](https://apps.microsoft.com/detail/9pmdzp16tgbg)), and an integrated N.I.N.A.-style GUI. Includes an automated session orchestrator (cooling, focusing, guiding, meridian flips, dithering), FITS I/O, star detection, and plate solving.
- **[TianWen.DAL](https://github.com/SharpAstro/TianWen.DAL)**: Vendor-neutral Device Access Layer defining the core abstractions for consumer astronomical hardware (cameras, mounts, focusers, filter wheels). Pure interfaces, implemented by the device SDKs below.

### Device SDKs & bindings

- **[ZWOptical.SDK](https://github.com/SharpAstro/ZWOptical.SDK)**: NuGet packages wrapping ZWO's native C SDKs (ASI cameras, EAF focusers, EFW filter wheels) via P/Invoke, with bundled native binaries for Windows and Linux (x86/x64/ARM). Implements `TianWen.DAL`.
- **[QHYCCD.SDK](https://github.com/SharpAstro/QHYCCD.SDK)**: QHYCCD native SDK wrapper for .NET, with `TianWen.DAL` integration.
- **[PlayerOne.SDK](https://github.com/SharpAstro/PlayerOne.SDK)**: Player One cameras and filter wheels, with bundled native binaries for Windows, Linux and macOS. Implements `TianWen.DAL`.
- **[ToupTek.SDK](https://github.com/SharpAstro/ToupTek.SDK)**: ToupTek cameras, and the brands that rebadge the same SDK (Altair, Omegon, OGMA, MallinCam and others), through one binding. Implements `TianWen.DAL`.
- **[SVBony.SDK](https://github.com/SharpAstro/SVBony.SDK)**: SVBONY cameras, with bundled native binaries for Windows (x64) and Linux (x64/ARM). Implements `TianWen.DAL`.
- **[Canon.EDSDK](https://github.com/SharpAstro/Canon.EDSDK)**: Modern .NET 10 P/Invoke bindings for Canon's EDSDK, fully source-generated (`LibraryImport`) and NativeAOT-compatible.
- **[FC.SDK](https://github.com/SharpAstro/FC.SDK)** ("Free Canon SDK"): Canon EOS camera control via PTP over USB and Wi-Fi, pure managed C# with no EDSDK binary required, making it an alternative for platforms where Canon's closed-source, Windows-only EDSDK isn't an option.

### Formats & imaging

- **[SER.Lib](https://github.com/SharpAstro/SER.Lib)**: Pure-managed reader/writer for the SER planetary-imaging video format (Lucam Recorder v3), with memory-mapped, frame-accurate random access even in multi-gigabyte files. Consumed by `tianwen`'s FITS viewer to open SER captures as a frame sequence.
- **[FITS.Lib](https://github.com/SharpAstro/FITS.Lib)**: Fork of the CSharpFITS library with a significant performance boost for writing large, multi-dimensional int/short arrays, the common case for astronomical imaging data.

### Utilities

- **[openphd2-multiscope](https://github.com/SharpAstro/openphd2-multiscope)**: Lets several imaging programs (N.I.N.A., SGP, APT; one per camera on a multi-scope rig) share one PHD2, and dithers only once all of them asked, so no program's dither ruins another's exposure. One self-contained download for Windows, Linux or macOS; no TianWen needed. Built on TianWen's PHD2 driver and tested in CI against a real PHD2.
- **[skyfi-forwarder](https://github.com/SharpAstro/skyfi-forwarder)**: Puts a Sky-Watcher mount on a serial cable onto the network, as a SynScan WiFi adapter (SkyFi) does, for the SynScan app, EQMOD, INDI or TianWen. Finds the mount by itself and carries on after a pulled cable. One small native program for Windows, Linux (a Raspberry Pi at the mount, say) or macOS; no TianWen needed. Tested in CI with TianWen's Skywatcher driver against a simulated mount.
- **[usbreset](https://github.com/SharpAstro/usbreset)**: Small USB reset tool, handy for recovering wedged cameras/focusers without a physical replug.

## General-purpose .NET libraries

Pure-managed, AOT/trim-friendly libraries with no native dependencies, built to support the astrophotography stack (rendering, terminal UI, codecs) but independently useful.

- **[DIR.Lib](https://github.com/SharpAstro/DIR.Lib)**: Device-independent input and rendering foundation shared by GPU (SDL3 + Vulkan) and terminal (console) front ends.
- **[SdlVulkan.Renderer](https://github.com/SharpAstro/SdlVulkan.Renderer)**: SDL3 + Vulkan rendering surface built on `DIR.Lib` primitives, AOT-compatible.
- **[WebGl.Renderer](https://github.com/SharpAstro/WebGl.Renderer)**: WebGL2 backend for the same `DIR.Lib` `Renderer<TSurface>`: Blazor WebAssembly, command-buffer JS interop, MSDF text. A widget written once therefore draws on the desktop through Vulkan and in a browser tab through WebGL, which is what puts the planner and sky atlas at [sharpastro.github.io/tianwen](https://sharpastro.github.io/tianwen/).
- **[Console.Lib](https://github.com/SharpAstro/Console.Lib)**: Library for building terminal applications: dock-based layouts, widgets, mouse/keyboard input, VT styling, and Sixel graphics. Also ships `mdcat`, a `cat`-for-Markdown CLI built on it.
- **[Fonts.Lib](https://github.com/SharpAstro/Fonts.Lib)**: Pure-managed OpenType/TrueType font loading and rendering: hinting, CFF outlines, COLR color glyphs, bitmap emoji, variable fonts, PostScript Type 1, and WOFF/WOFF2.
- **[Codecs](https://github.com/SharpAstro/Codecs)**: Family of pure-managed, AOT-compatible image codec NuGets for .NET, with a facade that sniffs a byte stream's magic bytes and dispatches to the right decoder.
- **[Lzip.Lib](https://github.com/SharpAstro/Lzip.Lib)**: Pure-managed lzip (LZMA1) compressor/decompressor, including parallel decoding of multi-member files, compatible with the reference `lzip` binary.
- **[AppShell](https://github.com/SharpAstro/AppShell)**: Single-instance desktop apps: a later launch hands its file to the window already open, per app or per folder, and that window comes to the front.
- **[LAN.Lib](https://github.com/SharpAstro/LAN.Lib)**: Zero-dependency LAN peer discovery: a symmetric UDP announce beacon plus a self-expiring peer table over a shared broadcast domain, filtered by service name. `TimeProvider`-driven, so beacon cadence and expiry stay deterministic in tests.
- **[Node.Lib](https://github.com/SharpAstro/Node.Lib)**: What a per-user background process needs: one instance per socket, a start that outlives the program that started it, and hosting in ASP.NET Core with control over who may send commands. Shared by `tianwen` and `pilot`.
- **[Serial.Lib](https://github.com/SharpAstro/Serial.Lib)**: Serial port I/O that does one job well. Cancellable, deadline-honouring reads and writes that never abort spuriously (the CH34x trap of `System.IO.Ports` async reads), typed failures (a timeout carrying the partial reply, a removed device, a busy port), port enumeration with a stable hardware identity (USB vendor and product, serial number, socket), and an in-memory loopback pair for testing without hardware. Built for `tianwen`'s native serial drivers: mounts, focusers, flat panels.
- **[LALR.CC](https://github.com/SharpAstro/LALR.CC)**: LALR(1) parser-table generator and runtime for C#, with a YAML grammar schema and a Roslyn source generator pipeline.
