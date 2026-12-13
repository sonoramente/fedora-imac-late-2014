# Fedora 45 Live USB — preliminary results / Resultados preliminares

Test dates: 11–12 December 2026. Production migration is not approved. / Migración a producción aún no aprobada.

## Hardware and media / Equipo y medio

iMac15,1 (Late 2014), Radeon R9 M295X (1002:6938, Apple subsystem 106b:013a), two Apple Thunderbolt displays. Fedora Workstation Live 45-1.4 x86_64, kernel 7.2.11-300.fc45.x86_64, Mesa 26.2.3, GNOME 51 Wayland. Signed checksum verified with Fedora keyring and gpgv; sha256sum returned OK, exit 0. First USB failed during writing; replacement booted successfully. No installation to internal storage was performed.

## Boot workaround / Alternativa de arranque

Apple startup manager was not reached using the available keyboard. From existing GRUB, press c, run ls, and identify the USB by inspecting its directories. In this session it was (hd0); this identifier is NOT universal. Chainloading BOOTX64.EFI failed with Unsupported. Loading the USB configuration worked:

```text
set root=(hd0)
configfile (hd0)/EFI/BOOT/grub.cfg
```

For GC001, edit the live menu entry and append amdgpu.runpm=0 amdgpu.dpm=0 to the linux line, then Ctrl+X. Temporary only. / Cambio temporal.

## T002 — default parameters / Parámetros predeterminados

runpm=-1, dpm=-1 (automatic policies). All three displays initialized; glxinfo reported direct rendering and acceleration, OpenGL 4.6, 4 GiB VRAM. Deep S3 suspend triggered by a logged suspend-key event returned to the internal screen but both external DRM connectors were disconnected. Thunderbolt devices remained authorized. Journal recorded PCI configuration reset during resume, PCIe hotplug and USB controller resume errors. Root cause is not established; the reset alone does not prove a GPU hang. Post-resume AMDGPU temperature reached 87 C; a later power snapshot was approximately 33.74 W. No benchmark completion was established.

## T001 — GC001

Both parameters verified as 0 via sysfs and /proc/cmdline. DP-2, DP-3 and eDP-1 connected; DP-1 disconnected. OpenGL 4.6 accelerated with RadeonSI Tonga, 4 GiB VRAM. Automatic AC suspend and GNOME power-button action temporarily set to nothing in the live session. No suspend test under GC001 yet.

### Apple SMC monitoring / Monitoreo térmico

AMDGPU hwmon temperature/power telemetry was unavailable in GC001. Apple SMC exposed readable attributes directly at /sys/devices/platform/applesmc.768. Fan manual=0, min=1200, max=2700, target=1200 RPM; actual 1198 RPM. Two idle snapshots about 11 minutes apart:

| Sensor | Initial | Later |
|---|---:|---:|
| TG0D | 62 C | 62 C |
| TG0E | 61.75 C | 61.75 C |
| TG0F | 62.5 C | 62.25 C |
| TG0P | 47.25 C | 49 C |
| TG1d | 56 C | 56 C |
| Fan | 1198 RPM | 1206 RPM |

Read-only monitoring example:

```bash
SMC=/sys/devices/platform/applesmc.768
for f in "$SMC"/temp*_label; do
  case "$(cat "$f")" in
    TG0D|TG0E|TG0F|TG0P|TG1d)
      printf '%s: ' "$(cat "$f")"
      cat "${f%_label}_input"
      ;;
  esac
done
cat "$SMC/fan1_input" "$SMC/fan1_output" "$SMC/fan1_manual"
```

Temperature values are millidegrees Celsius. Exact sensor mapping and equivalence to AMDGPU temperature remain unverified. Negative/zero readings from other keys are not used. No fan settings changed. The fresh-boot SMC readings cannot be directly compared to the post-resume AMDGPU reading to establish a cooling improvement. Preliminary idle stability is supported by two snapshots, not continuous recorded history.

### Chrome / Navegador

Chrome 159.0.8154.58 installed temporarily in live session. chrome://gpu reported native Wayland, active AMD ANGLE OpenGL renderer, hardware-accelerated canvas, compositing, rasterization, WebGL and WebGPU, zero GPU process crashes at export. Dawn reported RADV Tonga Vulkan adapter available. Video decode marked accelerated but codec list empty; actual playback unverified. Video encode software only; browser Vulkan feature disabled. GPU report also showed Sandboxed: false and initialization warning; investigate before production use. No overrides recommended.

Three logical displays at 2560x1440 each, center at 150% scaling, external displays at 100%; combined logical desktop 7680x1440. Internal physical mode remains 3840x2160, not native 5K.

## Acceptance / Aceptación

- [x] Internal and both external displays simultaneously / Tres pantallas
- [x] Modes and scaling / Modos y escalas
- [x] OpenGL and browser graphics initialization / Aceleración gráfica
- [x] Preliminary idle thermal snapshots / Temperaturas en reposo
- [ ] Sustained normal desktop use and multimedia / Uso sostenido y multimedia
- [ ] Screen blanking recovery / Recuperación de pantalla
- [ ] Suspend/resume (default failed; GC001 pending) / Suspensión
- [ ] Extended workload stability / Estabilidad prolongada
- [ ] Fully updated target kernel / Kernel actualizado
- [ ] Independent backup and recovery / Respaldo y recuperación

## Native 5K research / Investigación Retina 5K

Candidate separate workstream: https://github.com/BR1UHNz/retina-5k-imac-linux . Community driver compatibility with Fedora 45, GNOME and both external displays is not validated here. No patches installed. Preserve GC001 baseline and investigate on isolated storage before production changes.

## Resumen en español

El arranque de Fedora 45 con GC001, las tres pantallas, OpenGL y Chrome Wayland funcionan en pruebas preliminares. La suspensión profunda con parámetros predeterminados perdió ambas pantallas externas. El SMC permite consultar temperaturas y ventilador sin modificar su control. No se ha demostrado estabilidad prolongada, suspensión con GC001 ni compatibilidad con el kernel actualizado. Retina 5K sigue en investigación. Mantener Fedora 43 intacto hasta completar respaldo y validación.

Official media: https://fedoraproject.org/workstation/download/

## Increment 003 — Extended stability and thermal recovery

11 December 2026, local time. GC001, Fedora 45 live kernel 7.2.11-300.fc45.

| Uptime (min) | TG0D C | TG0F C | Fan RPM | Connected displays |
|---:|---:|---:|---:|---:|
| 16 | 62 | 62.25 | 1206 | 3/3 |
| 41 | 64 | 64.5 | 1202 | 3/3 |
| 45 | 70 | 70.5 | 1203 | 3/3 |
| 46 | 73 | 73 | 1203 | 3/3 |
| 50 | 68 | 68.5 | 1203 | 3/3 |
| 53 | 67 | 67.25 | 1202 | 3/3 |

Workload increased and then decreased (one-minute load average 3.52 at 46 min, 0.18 at 50 min). Exact multimedia workload and hardware decoding were not confirmed. Temperatures recovered after load reduction, with fan near minimum throughout. These are snapshots, not continuous telemetry; sustained thermal equilibrium and fan ramp remain unverified. The 85 C experimental stopping threshold is conservative, not a manufacturer specification.

At 55 minutes, filtered kernel journal (amdgpu, drm, thunderbolt, pciehp; error/fail/timeout/reset/hang/fault/warn) returned only the initial Thunderbolt device-link creation failure. No matching AMDGPU errors. systemctl --failed returned zero units. Preliminary extended operation passes; uninterrupted display operation and a full hour are not independently established. No suspend test under GC001, updated-kernel validation or independent backup yet. No production migration approval.

**Español:** A los 55 minutos no se encontraron errores AMDGPU en el filtro utilizado ni servicios fallidos. Las tres pantallas permanecieron conectadas en cada captura. Las temperaturas bajaron al reducir la carga; la respuesta del ventilador bajo carga sostenida sigue sin comprobarse. Pendientes: respaldo independiente, kernel actualizado y suspensión con GC001.


## Increment 004 — Display power management and network acceptance

12–13 December 2026 (local/UTC boundary). Four live boots completed in total, three with GC001. Earlier pending statements above describe their respective test dates; this increment supersedes the earlier acceptance checklist.

### T003 — Third live boot, GC001

Kernel 7.2.11-300.fc45; runpm=0 and dpm=0 verified. Both Thunderbolt displays and internal panel connected. Automatic AC suspension and GNOME power-button action set to nothing. Idle delay set to 60 seconds. Mutter idle monitoring and libinput events indicated recurring Wacom Intuos3 pen activity; the exact intervention that stopped it was not recorded. User confirmed dimming recovery and all three screens going black and recovering after the idle interval. Physical monitor power state was not measured. At 40 minutes all three connectors remained connected, filtered kernel journal showed only the recurring boot-time Thunderbolt device-link warning, and no failed services were reported.

### T003.6 — Explicit s2idle suspension and recovery

Temporary test commands (historical record, NOT recommended for routine operation):

```bash
echo s2idle | sudo tee /sys/power/mem_sleep
sudo systemctl suspend
```

After approximately four minutes, a brief physical power-button press restored the internal display only. DP-2 and DP-3 remained disconnected; boltctl still reported both Thunderbolt devices authorized at 10 Gb/s. This does not establish that display tunnels were functional. Filtered journal recorded suspend entry, GART reinitialization, UVD/VCE initialization, USB reset and suspend exit; no failed services. Root cause remains unresolved.

| Checkpoint | TG0D C | TG0F C | Fan RPM | Connected displays |
|---|---:|---:|---:|---:|
| Before suspend | 64 | 64.25 | 1207 | 3/3 |
| After resume, uptime 53 min | 62 | 62 | 1195 | 1/3 |

No abnormal temperature rise in the sampled post-resume SMC readings. Different sensors, sleep modes and display workloads prevent a direct causal comparison with T002.

R001: writing detect to DP-2 and DP-3 status attributes did not restore either connector. Physical hot-plug and display AC cycling were not tested. Reboot restored all three displays. Deep suspension with GC001 remains untested.

### T004 — Fourth live boot, GC001

User confirmed all three displays operational after reboot with GC001. Rapid idle test configuration supplied:

```bash
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
gsettings set org.gnome.settings-daemon.plugins.power power-button-action 'nothing'
gsettings set org.gnome.settings-daemon.plugins.power idle-dim true
gsettings set org.gnome.settings-daemon.plugins.power idle-brightness 10
gsettings set org.gnome.desktop.session idle-delay 30
```

User accepted the resulting display behavior as sufficient. Exact per-monitor brightness, timing and command readback were not supplied; do not interpret acceptance as quantitative validation. Settings are temporary in the live environment.

### GC001-PM01 — Adopted policy, implementation pending

Retain both AMDGPU boot parameters. Prefer dimming after approximately one minute and 90% dimming (10% brightness remaining) after ten minutes; screen blanking and recovery are acceptable. Disable system suspension, hibernation, hybrid sleep and suspend-then-hibernate in production. Keep applications running during display inactivity. GNOME's standard settings do not provide independent two-stage dimming or guaranteed external monitor brightness control. Exact implementation deferred. The gsettings commands above do not block explicit system sleep requests; system-wide sleep restrictions have not yet been applied.

### Network compatibility

BCM4360 [14e4:43a0], Apple subsystem [106b:0142], bound to bcma-pci-bridge. b43, ssb and bcma modules loaded; no wireless interface in nmcli and no wl module loaded. Built-in Ethernet enp4s0f0 connected and selected by route lookup. Two additional Ethernet interfaces detected but unavailable. Internet access is wired, not Wi-Fi. Retain wired connectivity during migration; verify RPM Fusion akmod-wl, broadcom-wl and matching kernel-devel against the target kernel. No wireless driver installation attempted in live session.

### Updated acceptance and next steps

- [x] Three-display boot and accelerated graphics, preliminary normal desktop operation.
- [x] Screen dimming and blanking recovery, user acceptance.
- [x] Wired network access.
- [x] Reboot recovery after failed suspension.
- [ ] System sleep recovery: failed with default deep and GC001 s2idle; excluded from intended routine use.
- [ ] Permanent GC001-PM01 implementation and verification.
- [ ] Updated Fedora 45 kernel, proprietary Wi-Fi and Steam gaming validation.
- [ ] Independent backup and recovery before migration.

Live USB phase accepted for intended non-suspending desktop usage; production migration not yet approved. Next: return to installed Fedora 43 using known working kernel 7.0.14-101.fc43, prepare independent backup and recovery, then validate updated target kernel. Native 5K research deferred. No internal installation performed; internal mount state was not independently checked in the final live session.

**Español:** Se completaron cuatro arranques Live USB. El usuario acepta la atenuación y recuperación de pantallas. La suspensión s2idle con GC001 perdió ambas pantallas externas; la detección forzada no las recuperó, pero el reinicio sí. Se adopta GC001-PM01 como política pendiente de implementación: atenuación, sin suspensión ni hibernación. La conexión a Internet es Ethernet; Wi-Fi BCM4360 requiere validar el controlador propietario. Siguiente fase: respaldo y recuperación antes de validar el kernel actualizado y migrar. No se publican direcciones privadas, identificadores de dispositivos individuales ni registros completos.

## Increment 005 — SFS recovery and thermal acceptance

13 December 2026. F003 complete for scoped data preservation and application acceptance. Primary SSD partitions observed unmounted during live preflight. Steam initialized on secondary HDD; user confirmed smooth SFS gameplay, existing worlds, custom spacecraft, mods and save/reopen. Second test recorded 556 samples over 47m22s, GPU SMC and CPU package peaks 65 C, automatic fan minimum 2000 RPM. Exact gameplay duration and active application builds not verified. Initial freeze cause unknown. Earlier maximum fan estimate superseded by observed 2992–3004 RPM.

Both original archives passed SHA-256 after testing and on an independent computer. Temporary SSH stopped, port 22 closed. Backup covers SFS only. See [FM001](../configurations/fm001-fan-management.md), [SFS acceptance](../applications/spaceflight-simulator.md), [recovery](../recovery/sfs-backup-and-restore.md).

Pending: updated kernel, Wi-Fi, persistent FM001 and GC001-PM01, production approval. No system sleep acceptance or native 5K validation. No production installation performed.

**Español:** F003 completada: juego y recuperación funcional aceptados, respaldo independiente verificado. Pendientes kernel actualizado, Wi-Fi, persistencia de ventilador y política de suspensión, y aprobación de migración.
