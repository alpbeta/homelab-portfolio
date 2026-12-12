# Projekt C: Security Hardening – SSH Absicherung mit Fail2ban

## 1. Projektziel
Ausführliche Dokumentation mit Screenshots: https://mesutslab.dev/docs/security/

Ziel dieses Projekts war die weitere Härtung (Hardening) eines Ubuntu Servers gegen unbefugte Zugriffsversuche, insbesondere SSH-Brute-Force-Angriffe. Dazu wurde Fail2ban eingesetzt, um Angriffe anhand von Logdateien automatisch zu erkennen und abzuwehren.

## 2. Begriffserklärung: Hardening
Hardening bezeichnet Maßnahmen zur Erhöhung der Sicherheit eines Systems, ohne dessen Funktionalität einzuschränken. Dabei werden unnötige Angriffsflächen reduziert und automatisierte Schutzmechanismen eingesetzt.

## 3. Ausgangssituation
- Ubuntu Server läuft als VM auf Proxmox VE
- SSH-Zugriff ist erforderlich für Administration
- SSH ist bereits gehärtet (Key-only Login, Root-Login deaktiviert)
- Firewall (UFW) ist aktiv
- SSH ist **nicht aus dem Internet erreichbar** (kein Port-Forwarding; öffentlich ist nur die Website über den Cloudflare Tunnel)
- Restrisiko: Angriffe aus dem Heimnetz oder eine spätere Freigabe von SSH nach außen – Fail2ban ist dafür die zweite Verteidigungslinie (Defense in Depth)

## 4. Projektumgebung
- Hypervisor: Proxmox VE
- VM: Ubuntu Server (VM-ID 100)
- Zugriff: SSH
- Firewall: UFW
- Sicherheitsdienst: Fail2ban

## 5. Durchführung
### 5.1 Installation von Fail2ban
Fail2ban wurde über das Paketmanagement installiert und als Systemdienst gestartet.

### 5.2 Konfiguration eines SSH-Jails
```ini
# /etc/fail2ban/jail.local
[sshd]
enabled  = true
port     = ssh
logpath  = /var/log/auth.log
backend  = systemd

maxretry = 3
findtime = 10m
bantime  = 1h
```
Mit `backend = systemd` liest Fail2ban das systemd-Journal (`_SYSTEMD_UNIT=sshd.service`); `logpath` wird dann ignoriert.

### 5.3 Log-Analyse
Analyse über /var/log/auth.log bzw. `journalctl -u ssh` (Invalid user / preauth etc.).
Im Beobachtungszeitraum enthielt das Log nur Cron-Sitzungen und eigene LAN-Anmeldungen – keine Angriffsversuche. Das passt zum Bedrohungsmodell, da SSH nicht öffentlich erreichbar ist.

### 5.4 Status der Jail
`fail2ban-client status sshd` → Jail aktiv; zum Zeitpunkt der Aufnahme 0 Fehlversuche, 0 Sperren.

### 5.5 Funktionstest (kontrollierte Fehlanmeldung)
Von einem zweiten Gerät im LAN (nicht vom einzigen Admin-Rechner, um sich nicht auszusperren):
```bash
for i in 1 2 3 4; do ssh -o BatchMode=yes testuser@<VM-IP>; done            # Test-Client
sudo fail2ban-client status sshd                                           # Server: IP in "Banned IP list"
sudo fail2ban-client set sshd unbanip <IP-des-Test-Clients>                # Sperre aufheben
```

## 6. Ergebnis
- Fail2ban ist installiert, startet automatisch und überwacht SSH über das Journal
- Sperrregel (3 Versuche / 10 min → 1 h) ist konfiguriert
- Zusammen mit Key-only-Login, deaktiviertem Root-Login, UFW und fehlender Internet-Freigabe ergibt sich ein mehrschichtiger Schutz
- Offen: Funktionstest aus 5.5 mit Screenshot belegen

## 7. Fazit
Fail2ban ergänzt die bestehenden Maßnahmen um eine automatische Reaktion auf Angriffsversuche und zeigt die Praxisrelevanz von Log-Analyse und Automatisierung im Hardening.
