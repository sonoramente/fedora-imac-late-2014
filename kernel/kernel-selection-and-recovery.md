# Kernel selection and recovery / Selección y recuperación del kernel

Known working reference: `7.0.14-101.fc43.x86_64`. Instability reported after update; 7.3.6 suspected but failing boot not confirmed. GRUB selection of earlier kernel restored operation. Retain fallback until supported replacement is validated. Not a permanent security policy.

Referencia funcional: `7.0.14-101.fc43.x86_64`. Inestabilidad reportada tras actualizar; se sospecha de 7.3.6 sin confirmar el arranque fallido. Seleccionar kernel anterior en GRUB recuperó funcionamiento. Conserve la alternativa hasta validar un reemplazo con soporte. No constituye una política permanente de seguridad.

```bash
uname -r
sudo grubby --default-kernel
rpm -q kernel-core
```
