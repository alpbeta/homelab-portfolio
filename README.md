# Homelab Portfolio – Systemintegration & Infrastruktur

Dieses Repository dokumentiert meine praxisorientierten Homelab-Projekte im Bereich **Systemintegration**, **Virtualisierung**, **Containerisierung**, **Netzwerk**, **IT-Security** und **Backup**.
Fokus: realitätsnahe Szenarien, klare Struktur, nachvollziehbare Dokumentation – als Portfolio für Bewerbungen.

**Live:** https://mesutslab.dev – die Website läuft selbst im Homelab (Proxmox → Ubuntu-VM → NGINX, veröffentlicht über Cloudflare Tunnel).

## Projekte (Dokumentation)

| | Projekt | Doku | Live |
|---|---|---|---|
| A | Proxmox VE: Installation, Netzwerk-Fehleranalyse, Ubuntu-VM & Hardening | [`docs/PROJECT_A_PROXMOX.md`](docs/PROJECT_A_PROXMOX.md) | [Seite](https://mesutslab.dev/docs/proxmox/) |
| B | Docker/Compose & NGINX Reverse Proxy | [`docs/PROJECT_B_DOCKER_COMPOSE_UBUNTU.md`](docs/PROJECT_B_DOCKER_COMPOSE_UBUNTU.md), [`docs/PROJECT_B_NGINX_REVERSE_PROXY.md`](docs/PROJECT_B_NGINX_REVERSE_PROXY.md) | [Seite](https://mesutslab.dev/docs/docker/) |
| C | Security Hardening: SSH & Fail2ban | [`docs/PROJECT_C_SSH_FAIL2BAN.md`](docs/PROJECT_C_SSH_FAIL2BAN.md) | [Seite](https://mesutslab.dev/docs/security/) |
| D | Cloudflare Tunnel: Publishing von mesutslab.dev | [`docs/PROJECT_D_CLOUDFLARE_TUNNEL.md`](docs/PROJECT_D_CLOUDFLARE_TUNNEL.md) | [Seite](https://mesutslab.dev/docs/tunnel/) |
| E | Monitoring mit Prometheus & Grafana | [`docs/PROJECT_E_MONITORING.md`](docs/PROJECT_E_MONITORING.md) | [Seite](https://mesutslab.dev/docs/monitoring/) |
| F | Datensicherung & Wiederherstellung (Backup/Restore) | [`docs/PROJECT_F_BACKUP_RESTORE.md`](docs/PROJECT_F_BACKUP_RESTORE.md) | [Seite](https://mesutslab.dev/docs/backup/) |

### Kurzbeschreibung
- **A – Proxmox VE:** Aufbau der Virtualisierungsplattform; instabile LAN-Verbindung auf einen inkompatiblen Hub zurückgeführt; Ubuntu-VM mit Key-only-SSH, UFW und Snapshot.
- **B – Docker & Reverse Proxy:** Reproduzierbare Service-Bereitstellung; mehrere interne Services über einen zentralen NGINX (path-based Routing).
- **C – SSH & Fail2ban:** Zusätzliche Schutzschicht gegen Brute-Force; Bedrohungsmodell (SSH nicht aus dem Internet erreichbar), Konfiguration und Funktionstest.
- **D – Cloudflare Tunnel:** Veröffentlichung ohne Port-Forwarding; Analyse eines 502-Fehlers (Origin zeigte auf Port 8006).
- **E – Monitoring:** Host- und Container-Metriken mit Prometheus, node-exporter, cAdvisor und Grafana.
- **F – Backup & Restore:** Tägliche vzdump-Backups auf externe SSD; Störung „Platte voll, Backups monatelang unbemerkt fehlgeschlagen“ analysiert; Retention-Policy und isolierter Restore-Test.

## Aufbau des Repositorys

```
docs/       Projektdokumentation (Markdown)
site/       Quelltext der Website mesutslab.dev (statisches HTML/CSS)
projects/   Ältere Entwürfe und Notizen (siehe projects/README.md)
scripts/    Hilfs-Skripte für den Betrieb (im Aufbau)
```

## Website aktualisieren

Die Website ist statisch und wird vom NGINX-Container auf der Ubuntu-VM ausgeliefert. Nach Änderungen in `site/`:

```bash
# auf der Ubuntu-VM; ZIEL = Verzeichnis, das NGINX als Web-Root einbindet
# erst Vorschau (-n), dann ohne -n ausführen
rsync -avn site/ ZIEL/
```

Danach ggf. den Cloudflare-Cache leeren (Caching → Purge Everything), damit geänderte Bilder sofort sichtbar sind.

## Technologien (Auszug)
- Proxmox VE, Ubuntu Server
- Docker & Docker Compose, NGINX
- Cloudflare Tunnel, DNS
- UFW, SSH Hardening, Fail2ban
- Prometheus, Grafana, node-exporter, cAdvisor
- vzdump, Retention-Policies, Restore-Tests

## Kontakt
- Website: https://mesutslab.dev
- LinkedIn: https://www.linkedin.com/in/mesut-sirtikara-5ab4b0333/
