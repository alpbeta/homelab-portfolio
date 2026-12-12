# Projekt D: Cloudflare Tunnel – Publishing von mesutslab.dev

Ausführliche Dokumentation mit Screenshots: https://mesutslab.dev/docs/tunnel/

## Ziel
Sichere Veröffentlichung interner Services ohne Port-Forwarding durch Cloudflare Tunnel (nur ausgehende Verbindung, eingehend bleibt alles geschlossen).

## Umgebung
- Domain: mesutslab.dev + www
- Origin: Ubuntu VM (192.168.178.40) → NGINX auf http://127.0.0.1:80
- cloudflared als systemd Service
- Proxmox 192.168.178.39:8006 bleibt intern (kein Publishing-Ziel)

## Ingress (config.yml)
```yaml
# /etc/cloudflared/config.yml (Tunnel-ID gekürzt)
tunnel: <TUNNEL-ID>
credentials-file: /root/.cloudflared/<TUNNEL-ID>.json

ingress:
  - hostname: mesutslab.dev
    service: http://127.0.0.1:80
  - hostname: www.mesutslab.dev
    service: http://127.0.0.1:80
  - service: http_status:404
```
Die letzte Regel ist der Catch-all: unbekannte Hostnamen werden abgewiesen. Die Credentials-Datei ist das eigentliche Geheimnis des Tunnels und wird nicht veröffentlicht.

## Problem & Fix (502)
- **Symptom:** `curl -I https://mesutslab.dev` → 502 Bad Gateway
- **Log:** `dial tcp 127.0.0.1:8006: connect: connection refused`
- **Root Cause:** Der Tunnel zeigte auf `127.0.0.1:8006`. Die Proxmox-Oberfläche läuft aber auf dem Host (192.168.178.39), nicht in der VM – auf 127.0.0.1:8006 lauscht in der VM nichts.
- **Fix:** Origin auf `http://127.0.0.1:80` (NGINX) gesetzt, `systemctl restart cloudflared`.

## Verifikation
```bash
curl -I http://127.0.0.1:80          # lokal
curl -I https://mesutslab.dev        # extern über Cloudflare → 200
```

## Nächste Schritte
- cloudflared unter einem eigenen, unprivilegierten Benutzer statt als root betreiben.
- Externe Erreichbarkeit überwachen (HTTP-Check mit Alarm).
