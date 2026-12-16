# Tailscaled Native — Changelog

## v1.106.4-r19
- **Fix definitivo Android 16 (`network is unreachable`):** fuerza `/system/bin/ip` (iproute2 real de Android) antes del `busybox ip` de KernelSU, e instala `pref 5205 fwmark 0x80000 lookup $ACTIVE_TBL` antes del `pref 5250 unreachable` de Tailscale.
- **Actualizaciones nativas desde KernelSU (`updateJson`):** a partir de r19 puedes actualizar directo desde la UI de KernelSU sin descargar zips por Telegram.
- **WebUI simplificada:** eliminada la tarjeta de envío de archivos (recepción Taildrop silenciosa sigue activa en segundo plano) + añadido botón "Diagnóstico Red" y Exit Nodes dinámicos.
- **Fix `ts up`:** corrige error de flags no por defecto (`--exit-node-allow-lan-access`) y elimina spam `moved 0/0 files` en el log.
