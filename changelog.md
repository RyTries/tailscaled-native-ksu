# Tailscaled Native — Changelog

## v1.106.4-r20
- **Auto-roaming `pref 5205` blindado:** `service.sh` ahora usa exactamente la misma lógica directa verificada (`get_active_table` sin `sed -E`/`clean_route`), manteniendo `pref 5205 -> lookup wlan0/rmnet_data` siempre activo automáticamente al arrancar o cambiar entre Wi-Fi y 4G/5G.
- **Primera actualización nativa 1-clic desde KernelSU.**

## v1.106.4-r19
- Fix Android 16 (`/system/bin/ip` + `pref 5205`), WebUI limpia sin Taildrop y soporte `updateJson`.
