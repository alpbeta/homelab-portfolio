# scripts — Operational Safety (Ops)

Dieser Ordner ist für kleine Hilfs-Skripte zum **sicheren Betrieb (Operational Safety)** meines Homelab-Setups vorgesehen.

> **Status:** Im Aufbau – die Skripte unten sind geplant und noch nicht im Repository.

## Ops-Prinzipien
- **Erst prüfen, dann ändern:** z. B. `nginx -t` vor einem Reload, `--dry-run` vor dem Löschen (siehe `pvesm prune-backups` in Projekt F).
- **Rollback/Backup:** vor Änderungen werden Konfigurationen gesichert.
- **Nachvollziehbarkeit:** kurze, klare Skripte mit sinnvollen Ausgaben/Logs.

## Geplante Skripte
- `apply-nginx.sh` — NGINX-Config testen und nur bei Erfolg neu laden (minimiert Ausfallzeiten)
- `check-backup.sh` — prüft Alter des jüngsten Backup-Archivs und Füllstand der Backup-SSD (Lehre aus Projekt F)
- `healthcheck-http.sh` — HTTP-Checks für die Website und interne Endpoints
