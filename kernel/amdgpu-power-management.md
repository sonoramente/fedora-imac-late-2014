# AMDGPU power management / Gestión de energía AMDGPU

GC001: `amdgpu.runpm=0 amdgpu.dpm=0`. Both verified zero at runtime. Individual necessity untested; disabling power management may affect energy use and performance. Test changes temporarily after backup.

Ambos valores verificados en cero. Necesidad individual sin probar; desactivar gestión de energía puede afectar consumo y rendimiento. Pruebe cambios temporales tras respaldo.

```bash
cat /sys/module/amdgpu/parameters/runpm
cat /sys/module/amdgpu/parameters/dpm
```
