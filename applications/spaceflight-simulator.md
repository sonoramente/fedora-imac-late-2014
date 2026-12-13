# Spaceflight Simulator — Functional acceptance
13 December 2026, Fedora 45 Live, GC001 + FM001. First gameplay attempt exhibited delays/freezing and was stopped. Filtered post-incident journal showed no matching GPU timeout/reset, OOM or thermal throttling; no coredumps. This does not establish root cause or exclude transient pressure.

Second test: 556 samples across 47m22s monitoring. GPU SMC peak 65 C, CPU package peak 65 C, VRAM allocation peak 3.57 GiB of 4 GiB (89.2%), RAM used peak 8608 MiB, swap unused. VRAM allocation is not GPU utilization; FPS and exact gameplay duration not measured.

User confirmed smooth gameplay, access to existing worlds, custom spacecraft/blueprints/mods working, and save, close, reopen and continue. Functional acceptance PASS. Individual audit of all 37 worlds and 63 top-level blueprints not performed. Exact restoration procedure and active builds not independently established. No claim of long-term freeze-free operation.

**Español:** Juego, mundos, planos, mods y guardado/reapertura aceptados por el usuario. Temperaturas máximas registradas de 65 C. No se determinó la causa del bloqueo inicial.
