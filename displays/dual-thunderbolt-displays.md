# Dual Thunderbolt displays / Dos pantallas Thunderbolt

2026-12-11: both Apple Thunderbolt 1 displays authorized automatically at 10 Gb/s. DRM: DP-2, DP-3 and eDP-1 connected; DP-1 disconnected. Connector names may change. Verify physical displays.

Ambas pantallas autorizadas automáticamente a 10 Gb/s. Los nombres de conectores pueden cambiar. Verifique las pantallas físicas.

```bash
boltctl list
for c in /sys/class/drm/card*-*/status; do
    printf '%s: ' "$c"
    cat "$c"
done
```

Redact UUIDs and serials before sharing. / Elimine UUID y números de serie antes de compartir.
