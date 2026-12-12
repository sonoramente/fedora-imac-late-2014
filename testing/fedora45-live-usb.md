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
