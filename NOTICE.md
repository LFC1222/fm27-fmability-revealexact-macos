# Credits & attribution

This project is a **tiny modification** of **FM-Ability** by **guruofnauru**
(plugin id `com.guruofnauru.fmability`), plus its community **macOS (Apple Silicon) port**
(internal build `0.7.33.54`).

**All of the substantial work is theirs** — the native memory reader, the RTTI object
scanner, the UI paint hooks, and the macOS port (Mach-O / Itanium-RTTI / `mach_vm_read`,
the arm64 hook-deferral, the recalculated object offsets). This repository adds only a
**single ~3-line behaviour change** (`RevealExact`) plus documentation.

**No binaries from FM-Ability are redistributed here.** FM-Ability ships without a licence,
so it is "all rights reserved" by its author; you must obtain FM-Ability (and its macOS port)
from the original author yourself, then apply the patch in `patch/` to your own copy.

Please keep this attribution and respect the original author's terms.
