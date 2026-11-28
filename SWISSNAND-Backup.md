# SWISSNAND Backup

**Ein Backup-Server für dein ganzes Netz: Linux, Windows, Docker und Kubernetes.** Verschlüsselt, dedupliziert, mit Web-Konsole und Kommandozeile. Ein Produkt von SWISSNAND Tools. 🟢 Version 1.1

🌐 [tools.swissnand.com/backup](https://tools.swissnand.com/backup) · 💻 [github.com/swissnand/snbackup](https://github.com/swissnand/snbackup) · 📥 [Download](https://github.com/swissnand/snbackup/releases/latest)

## Wie es funktioniert

```mermaid
flowchart LR
    subgraph Netz["Dein Netz"]
        S["Backup-Server<br/>Web-Konsole · Zeitpläne"]
        A1["Agent<br/>Windows Server"]
        A2["Agent<br/>Linux / Docker"]
        A3["Agent<br/>Kubernetes"]
    end
    A1 & A2 & A3 -- "holen Aufträge ab<br/>(ausgehend HTTPS)" --> S
    A1 & A2 & A3 -- "verschlüsselte Daten" --> Z[("Ziel<br/>Disk · NAS · S3 · WebDAV")]
    Z -- "Kopie ausser Haus (3-2-1)" --> Z2[("Zweites Ziel")]
```

Ein **zentraler Server** plant alle Backups. Auf den anderen Rechnern läuft ein kleiner **Agent**, der seine Aufträge selbst abholt. Die Rechner brauchen deshalb **keine offenen Ports**.

## Funktionen

- **Voll, inkrementell oder differenziell**, pro Job wählbar und kombinierbar (z. B. täglich differenziell, sonntags voll)
- **14 Varianten:** Dateien, PostgreSQL, MySQL/MariaDB, Docker-Volumes, Proxmox-VMs, Hyper-V, Disk-Images, Windows Bare Metal, Befehle, Spiegelung, Archiv, Kopie ausser Haus, Integritätsprüfung, Bereinigung
- **Ziele:** lokale Disk, NAS (NFS/SMB), S3 (AWS, Wasabi, MinIO, Infomaniak, Exoscale …) mit Object Lock gegen Ransomware, WebDAV, über rclone 70+ weitere
- **Zeitpläne:** Intervall, Uhrzeiten, Wochentage, Monatstage, Cron, Verkettung, Backup-Fenster
- **Wiederherstellen per Klick**, jeder Snapshot einzeln vollständig wiederherstellbar
- **Assistent** für den ersten Job in wenigen Schritten

## Installation (Kurzfassung)

```bash
# Ubuntu Server
curl -fsSLO https://github.com/swissnand/snbackup/releases/latest/download/snbackup_amd64.deb
sudo apt install ./snbackup_amd64.deb

# Docker
docker run -d --name snbackup --restart unless-stopped \
  -p 8550:8550 -v snbackup-data:/data ghcr.io/swissnand/snbackup:latest

# Kubernetes
kubectl apply -k "https://github.com/swissnand/snbackup//deploy/kubernetes?ref=main"
```

Windows Server: ZIP herunterladen, `install.ps1` als Administrator ausführen. Danach im Browser anmelden, Ziel anlegen, Agenten hinzufügen, ersten Job erstellen. Ausführlich: [README](https://github.com/swissnand/snbackup#installation)

## Kommandozeile

```bash
snbackup job list                     # Jobs mit nächstem Lauf
snbackup job run "Webshop Server"     # sofort ausführen
snbackup snapshots                    # vorhandene Stände
snbackup restore latest --target /tmp/restore
```

## Sicherheit

| | |
|---|---|
| Daten | AES-256-GCM, verschlüsselt **vor** dem Upload |
| Integrität | SHA-256 pro Datei, HMAC pro Block, regelmässige Prüfjobs |
| Ransomware | S3 Object Lock, Kopie auf zweites Ziel |
| Agenten | nur ausgehendes HTTPS, Einmal-Token, Zertifikats-Pinning |
| Konsole | HTTPS, 2FA, Rollen, IP-Allowlist, Audit-Log |
| Code | Go, nur Standardbibliothek, keine Fremdabhängigkeiten |

## Editionen

| | Community | Business | Enterprise |
|---|---|---|---|
| Für | Privat, Schulen, Gemeinnützige | Firmen, Selbständige | IT-Dienstleister |
| Preis | **gratis** | CHF 149 pro Server/Jahr | CHF 990/Jahr, unbegrenzt |
| Funktionen | alle | alle | alle |

Der Lizenzschlüssel wird offline geprüft.
