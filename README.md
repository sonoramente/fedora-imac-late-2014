# Fedora Linux on iMac (Retina 5K, 27-inch, Late 2014 — AMD Radeon R9 M295X)

This repository documents real-hardware Linux compatibility, graphics stability and recovery on the iMac15,1.

## Tested configuration — GC001 (2026-12-11)

- Intel Core i7-4790K, 32 GB RAM
- Radeon R9 M295X (1002:6938; Apple subsystem 106b:013a), amdgpu
- Fedora 43 Workstation, kernel `7.0.14-101.fc43.x86_64`
- GNOME Wayland, Mesa 25.3.6-3.fc43
- Internal panel 3840 × 2160, 150% scaling; two Apple Thunderbolt Displays 2560 × 1440 each, 100% scaling (saved modes)
- Broadcom BCM4360 using wl; Ethernet operational

## Critical graphics and kernel notes

GC001 uses `amdgpu.runpm=0 amdgpu.dpm=0`. Both values were verified at runtime; individual necessity is untested. Instability was reported after a kernel update; 7.3.6 is suspected, not confirmed. Selecting 7.0.14 in GRUB restored operation. Fedora 43 is end-of-life; this is historical evidence, not a recommendation to remain on unsupported software. Fedora 45 Live (kernel 7.2.11-300.fc45) passed intended non-suspending desktop and SFS functional tests; production migration remains pending.

## Documentation / Documentación

- [Hardware inventory](hardware/hardware-inventory.md)
- [Storage health](hardware/storage-health.md)
- [AMDGPU](drivers/amdgpu-r9-m295x.md)
- [Broadcom Wi-Fi](drivers/broadcom-bcm4360-wifi.md)
- [Dual Thunderbolt displays](displays/dual-thunderbolt-displays.md)
- [Wayland configuration](displays/wayland-display-configuration.md)
- [Kernel recovery](kernel/kernel-selection-and-recovery.md)
- [GPU power management](kernel/amdgpu-power-management.md)
- [GC001](configurations/gc001-fedora43.md)
- [Incidents](incidents/README.md)
- [Fedora 45 testing](testing/fedora45-live-usb.md)

- [SFS001 baseline](configurations/sfs001-fedora43.md)
- [FM001 fan management](configurations/fm001-fan-management.md)
- [Steam and Proton](applications/steam-proton.md)
- [SFS acceptance](applications/spaceflight-simulator.md)
- [Recovery and independent backup](recovery/sfs-backup-and-restore.md)

## Increment 005 — 13 December 2026

F003 data preservation and application acceptance complete. Both recovery archives verified on secondary HDD and independent computer. FM001 automatic minimum 2000 RPM validated in monitored gameplay, not persistent. Next: prepare controlled migration, validate updated kernel, implement persistent fan and sleep policies, verify Wi-Fi and production acceptance. No production migration approval yet.

## Scope and limitations

Native 5K, suspend/resume, reliable hotplug and long-term freeze-free operation are not established. Back up data before changes. Private identifiers are excluded.

---

# Fedora Linux en iMac (Retina 5K, 27 pulgadas, finales de 2014 — AMD Radeon R9 M295X)

Este repositorio documenta compatibilidad, estabilidad gráfica y recuperación en hardware real iMac15,1.

## Configuración probada — GC001 (2026-12-11)

- Intel Core i7-4790K, 32 GB de RAM
- Radeon R9 M295X (1002:6938; subsistema Apple 106b:013a), amdgpu
- Fedora 43 Workstation, kernel `7.0.14-101.fc43.x86_64`
- GNOME Wayland, Mesa 25.3.6-3.fc43
- Pantalla interna 3840 × 2160, escala 150%; dos pantallas Apple Thunderbolt 2560 × 1440 cada una, escala 100% (modos guardados)
- Broadcom BCM4360 con wl; Ethernet operativo

## Notas críticas sobre gráficos y kernel

GC001 utiliza `amdgpu.runpm=0 amdgpu.dpm=0`. Ambos valores se verificaron durante la ejecución; su necesidad individual no se ha probado. Se reportó inestabilidad tras actualizar el kernel; se sospecha de 7.3.6, sin confirmación. Seleccionar 7.0.14 en GRUB recuperó el funcionamiento. Fedora 43 ha terminado su soporte; esta referencia es evidencia histórica, no una recomendación de mantener software sin soporte. Fedora 45 Live superó pruebas de escritorio sin suspensión y SFS; migración pendiente.

## Alcance y limitaciones

No se ha establecido la compatibilidad con 5K nativo, suspensión/reanudación, conexión en caliente fiable ni estabilidad prolongada sin bloqueos. Realice copias de seguridad antes de modificar el sistema. Se excluyen identificadores privados. Los enlaces anteriores conducen a documentos bilingües.
