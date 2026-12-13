# SFS recovery / Respaldo y recuperación
Scope: SFS data and compatibility environment only, not full OS image. 13 December 2026: independent backup PASS.

Original archive (368 MiB rounded): game directory, app manifest, compatdata/1718870, game-specific Steam userdata and historical mod backup. Compatibility archive (789 MiB rounded): Proton Experimental, Steam Linux Runtime 4 and their app manifests. Total approximately 1.13 GiB. Archives preserve symlinks without dereferencing. Original creation included gzip/tar comparison and SHA-256 checks.

Copies: original installation on primary SSD; both recovery archives and checksum files on secondary HDD; independent copies of both archives on another computer. Source checksums reverified after gameplay, destination both matched. Destination directory mode 700 and files 600. Temporary SSH server on live source stopped and port 22 no longer listening. No permanent SSH enablement. Password length warning occurred; replacement not confirmed. Never publish credentials or host identifiers.

Verification in archive directory:
```bash
ls -lh *.tar.gz *.sha256
sha256sum -c *.sha256
```
Restore only to a private isolated workspace after checking archive contents and destination capacity. Preserve original archives, inspect prefix links, and verify game saves/mods and restart behavior. Exact active restoration sequence in this test not recorded; do not treat this as a fully reproducible restore script. Off-machine copy is local, not off-site disaster recovery.

**Español:** Ambos archivos verificados por SHA-256 en HDD y equipo independiente. Respaldo limitado a SFS, no imagen completa del sistema. SSH temporal cerrado.
