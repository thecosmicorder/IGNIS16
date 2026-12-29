# IGNIS 16 V0.1

Experimental native USB-launched app for the Pioneer DJ TORAIZ SP-16, based on [FreeSP16](https://github.com/freesp16/freesp16) and [Deck](https://github.com/freesp16/deck). It is not an official firmware update and must not be flashed to internal storage.

This first milestone retains the existing 16-track, 64-step playback engine and adds Euclidean, Random, Markov, Turing and Sculpt pattern editing to Track > Sequence, with mode, density and undoable generate. No physical hardware validation has been performed.

## Sources

- FreeSP16: [7424a21c905bf64bc2923ca3521be090a33d81aa](https://github.com/freesp16/freesp16/tree/7424a21c905bf64bc2923ca3521be090a33d81aa).
- Deck: [8d3297f44b15708f442ed833814bceec390c03fd](https://github.com/freesp16/deck/tree/8d3297f44b15708f442ed833814bceec390c03fd).
- Apply `ignis-v0.1.patch` to the pinned FreeSP16 source. It contains all IGNIS modifications and tests. Original upstream notices and licenses apply; IGNIS changes are AGPL-3.0-only. IGNITE was an architectural reference, not a direct port.

## Build

Open [Actions](https://github.com/thecosmicorder/IGNIS16/actions) for the ARM build. The workflow uses Deck's GCC 13 / glibc 2.13 toolchain, tests the generator, builds and verifies the ARM executable, and packages a USB candidate. A successful build does not establish hardware compatibility.

## USB test

Use a separate FAT32 stick only after the ARM build succeeds, back up projects and follow the [upstream boot menu instructions](https://github.com/freesp16/bootmenu). The pinned community boot menu is [v1.3.0](https://github.com/freesp16/bootmenu/releases/tag/v1.3.0); its `autoexec.bin` is distinct from `ignis16.bin` (the ARM app). Do not flash either file to internal firmware. The package is experimental; validate transport, audio, MIDI, controls and save/quit before live use. Return to stock by removing the USB stick and restarting as documented upstream.
