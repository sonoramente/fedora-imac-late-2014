# FM001 Rev001 — Automatic fan minimum / Mínimo automático
Status: provisional production candidate, validated in one monitored Live USB gameplay session on 13 December 2026.

GC001: amdgpu.runpm=0 amdgpu.dpm=0. Apple SMC path on this machine: /sys/devices/platform/applesmc.768. Verify attributes and supported range before changing anything. Original minimum 1200 RPM; observed maximum approximately 2992–3004 RPM (earlier 2700 estimate superseded). Manual=0. Raise minimum only, preserving automatic mode:

```bash
SMC=/sys/devices/platform/applesmc.768
cat "$SMC"/fan1_{input,min,max,output,manual}
# Only if the observed range supports 2000 and manual=0:
echo 2000 | sudo tee "$SMC/fan1_min"
cat "$SMC"/fan1_{input,min,max,output,manual}
```

Rollback to observed original minimum: echo 1200 | sudo tee "$SMC/fan1_min" (verify original value first). No third-party controller or persistent service implemented. Automatic acceleration beyond minimum not demonstrated.

Mandatory before each gameplay test: verify fan settings, start continuous thermal and resource monitoring, verify displays. Experimental thresholds: monitor at 70 C, pause at sustained 80 C, stop at 85 C or deteriorating responsiveness; not manufacturer limits.

47m22s monitoring, 556 samples: TG0D/TG0F max 65 C, TG0E max 64 C, CPU package max 65 C; fan 1989–2009 RPM, manual=0 and target/minimum 2000 throughout. User reported smooth gameplay. Exact gameplay duration and sensor physical mapping unverified. Earlier freeze cause unresolved. Persistence and automatic ramp require production validation.

**Español:** Mínimo de 2000 RPM en modo automático, validado durante una sesión monitorizada. Sin persistencia ni prueba de aumento automático de velocidad. Los umbrales son experimentales.
