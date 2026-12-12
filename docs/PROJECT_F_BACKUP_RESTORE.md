# Projekt F: Datensicherung & Wiederherstellung

Ausführliche Dokumentation mit Logs und Screenshots: https://mesutslab.dev/docs/backup/

## Eckdaten
- **Quelle:** VM 100 (ubuntu-server-01, 52 GB) – Website, Reverse Proxy, Monitoring
- **Ziel:** externe SSD Samsung T7, 1 TB, ext4, eingebunden unter `/mnt/Backupp`
- **Zeitplan:** täglich 03:00, Snapshot-Modus, zstd
- **Aufbewahrung:** 7 täglich / 4 wöchentlich / 3 monatlich
- **Stand:** 15.10.2026

## Kurzfazit
Das Backup lief seit Februar 2026 automatisch – bis die SSD voll war. Seit dem 26.07.2026 wurde kein Backup mehr erfolgreich erstellt, ohne dass es auffiel. Ursache war eine fehlende Aufbewahrungsregel. Nach Analyse, Bereinigung und Einführung einer Retention-Policy laufen die Backups wieder; ein isolierter Restore-Test hat die Wiederherstellbarkeit bestätigt.

## Umsetzung
- SSD per UUID in `/etc/fstab` eingebunden, mit `nofail` (Host bootet auch ohne SSD).
- Proxmox-Directory-Storage `Backupp` mit `is_mountpoint 1`: Proxmox schreibt nur, wenn die SSD wirklich gemountet ist – sonst würde ein Backup unbemerkt auf der Systemplatte landen.
- vzdump-Job für VM 100: täglich 03:00, `mode snapshot` (Website bleibt erreichbar), `compress zstd`.

## Störung: Backups schlagen unbemerkt fehl
- **Symptom:** Im Backup-Verzeichnis nur noch Logdateien, jüngstes Archiv vom 26.07.2026.
- **Log:** `ERROR: Backup of VM 100 failed - vma_queue_write: write error - Broken pipe`
- **Belegung:** `df -h /mnt/Backupp` → 916G Size, 915G Used, 100 %
- **Ursachen:**
  - keine `prune-backups`-Einstellung → rund 120 Archive (je 4–10 GB) seit Februar
  - Platte voll → jeder Job brach nach wenigen Sekunden ab
  - keine Wahrnehmung: Fehlermails wurden vom Mailanbieter abgelehnt (fehlender PTR-Eintrag der privaten IP) und blieben in der lokalen Warteschlange

## Lösung
```bash
# 1. Vorschau
pvesm prune-backups Backupp --vmid 100 --keep-daily 7 --keep-weekly 4 --keep-monthly 3 --dry-run
# 2. nach Prüfung (14 Archive behalten) ohne --dry-run ausführen

# 3. Retention dauerhaft am Job setzen
pvesh set /cluster/backup/backup-0c95bee8-4301 --prune-backups keep-daily=7,keep-weekly=4,keep-monthly=3

# 4. Verifikation
vzdump 100 --storage Backupp --mode snapshot --compress zstd   # Backup job finished successfully
```

| | Vorher | Nachher |
|---|---|---|
| Belegung SSD | 915 GB (100 %) | 126 GB (15 %) |
| Archive | ca. 120 | 14 |
| Retention | keine | 7 / 4 / 3 |

## Restore-Test (isoliert)
Der Thin-Pool `local-lvm` war zu 70 % belegt; ein Restore dorthin hätte die produktive VM gefährden können. Deshalb:
1. temporären Storage `restore-test` auf der Backup-SSD anlegen
2. jüngstes Archiv als VM 999 wiederherstellen (`--unique 1` → neue MAC)
3. Netzwerk vor dem Start trennen (`link_down=1`), da die Kopie dieselbe IP hat
4. starten, über die Konsole anmelden, prüfen
5. VM und Storage wieder entfernen

**Ergebnis:** 52 GB in 97 Sekunden wiederhergestellt; VM bootete fehlerfrei, SSH, Docker und alle sieben Container starteten. `cloudflared` scheiterte erwartungsgemäß – Beleg dafür, dass die Netzwerktrennung griff.

## Lessons Learned
- Ein Backup ohne Überwachung ist kein verlässliches Backup.
- Retention gehört zur Einrichtung, nicht in die Nacharbeit.
- Erst Vorschau (`--dry-run`), dann löschen.
- Restore-Tests isoliert durchführen: eigener Storage, getrenntes Netzwerk.

## Offene Punkte
- 3-2-1 noch nicht vollständig: Offsite-Kopie fehlt.
- Benachrichtigung über SMTP-Relay des Mailanbieters statt Direktversand.
- Regelmäßiger Restore-Test, z. B. quartalsweise.
- Füllstand der Backup-SSD im Monitoring (Projekt E) mit Alarm überwachen.
