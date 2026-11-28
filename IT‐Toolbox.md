# SWISSNAND IT Toolbox

**70 Werkzeuge für Admins, Entwickler und Techniker in einer schnellen Mac-App.** Open Source (MIT). Ein Produkt von SWISSNAND Tools.

💻 [github.com/swissnand/it-toolbox](https://github.com/swissnand/it-toolbox) · 📥 [DMG herunterladen](https://github.com/swissnand/it-toolbox/releases/latest) · 🌐 [Im Browser nutzen](https://swissnand.github.io/it-toolbox/)

## Warum

Subnetze rechnen, Hashes prüfen, JWTs lesen, Passwörter erzeugen, Cron verstehen, DNS abfragen: ohne zehn Browser-Tabs und ohne Daten an fremde Webseiten zu schicken.

- 🔒 **Privat:** Alles läuft lokal. Nur DNS-Lookup und «Meine IP» gehen bewusst ins Internet.
- ⚡ **Schnell:** `⌘K` öffnet die Schnellsuche, Favoriten und «Zuletzt verwendet»
- 🎨 **SWISSNAND Design:** Dark & Light Mode, folgt macOS
- 💻 **Universal:** Apple Silicon und Intel

## Die Werkzeuge

| Gruppe | Anzahl | Beispiele |
|---|---|---|
| Kodieren & Konvertieren | 13 | Base64, JWT Decoder, JSON Formatter, CSV ↔ JSON, JSON → YAML |
| Sicherheit & Krypto | 9 | Hash, HMAC, Passwort-Generator und -Check, UUID, 2FA/TOTP-Codes |
| Netzwerk | 9 | Subnetz-Rechner, IPv6, DNS Lookup, Meine IP, Wake-on-LAN |
| Text | 9 | Text-Vergleich (Diff), Regex-Tester, Markdown-Vorschau |
| Entwicklung | 7 | Cron-Ausdrücke, chmod, QR-Codes, curl Builder, docker run → Compose |
| Zeit & Datum | 5 | Unix Timestamp, Weltzeituhr, Kalenderwochen |
| Rechner | 8 | RAID, Übertragungszeit, MwSt (CH), IBAN-Prüfer |
| Referenzen | 7 | HTTP-Statuscodes, Port-Liste, Git-, macOS- und Linux-Befehle |
| System | 3 | System-Info, Tastatur-Tester, Bildschirm-Test |

Vollständige Liste: [README](https://github.com/swissnand/it-toolbox#-alle-tools)

## Installation

1. Neuste `.dmg` bei den [Releases](https://github.com/swissnand/it-toolbox/releases/latest) laden
2. **SWISSNAND IT Toolbox** in **Programme** ziehen
3. Beim ersten Start: Rechtsklick auf die App → **Öffnen** → **Öffnen**

> Die App ist (noch) nicht von Apple notarisiert. Meldet macOS «App ist beschädigt»:
> ```bash
> xattr -cr "/Applications/SWISSNAND IT Toolbox.app"
> ```
