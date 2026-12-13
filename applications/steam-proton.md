# Steam and Proton / Compatibilidad
Fedora 45 Live, kernel 7.2.11-300.fc45, GC001. Steam RPM 1.0.0.87-2.fc45; Mesa 26.2.3-1.fc45 in both architectures. RPM Fusion Steam repository enabled. Controlled installation used:
```bash
sudo dnf --disable-repo=updates install steam mesa-vulkan-drivers.i686 mesa-dri-drivers.i686 mesa-libGL.i686 mesa-libEGL.i686
```
This was a temporary test choice to avoid a broad upgrade of the live image, not a production update policy. Preview with updates would have replaced 114 packages; controlled preview installed 195 without upgrades/removals.

Fresh Steam client data redirected via symlink to a private directory on secondary HDD, separate from staged recovery library. Client initialized successfully; live root remained about 1.3 GiB used of 6.3 GiB. Steam client build, cloud settings and exact active Proton/game/runtime versions during gameplay not independently recorded. Do not infer exact archived build reproduction.

Archived Proton prefix contains absolute links to original home and stale drive mappings. Inspect and adapt only a disposable test copy; do not dereference blindly or overwrite originals. Steam may update official compatibility tools. Protect client credentials; do not publish raw logs.

**Español:** Steam inició correctamente en Live USB con datos en HDD. No se confirmó la versión activa exacta de Proton ni la configuración de nube. La exclusión de updates fue temporal.
