# Infosphera Security Toolbox

**Defensive Security-Werkzeuge für Organisationen ohne eigenes Security-Team.** 31 Tools, Open Source (MIT), Version 1.0. Ein Produkt von **Infosphera**, der Security-Marke von SWISSNAND.

🌐 [infosphera.swissnand.com](https://infosphera.swissnand.com) · 💻 [github.com/swissnand/security-toolbox](https://github.com/swissnand/security-toolbox) · 📥 [DMG herunterladen](https://github.com/swissnand/security-toolbox/releases/latest) · 🌐 [Im Browser](https://swissnand.github.io/security-toolbox/)

## Grundsätze

- 🛡 **Nur defensiv:** keine Exploits, keine Scans fremder Systeme. Nach aussen nur passive Abfragen öffentlicher Angaben (DNS, TLS, Header).
- 🔒 **Lokal zuerst:** Logs, Dateien, Passwörter und Header werden auf dem eigenen Gerät ausgewertet.
- 🇨🇭 **Schweizer Kontext:** Meldepflicht an das BACS (24 h), Datenschutz nach DSG, IKT-Minimalstandard.
- 💬 **Ehrlich erklärt:** jeder Befund mit Bedeutung und Massnahme, Note A–F, Bericht als Markdown.

## Die vier Linien

| Linie | Frage | Tools | Beispiele |
|---|---|---|---|
| **Prüfen · Sphera Lens** | Wie sieht mich ein Angreifer von aussen? | 8 | Mail Security Check (SPF, DKIM, DMARC …), DNS & Domain Check, Web Security Check, CSP-Builder |
| **Härten · Sphera Shield** | Sind Geräte, Server und Daten geschützt? | 7 | macOS Hardening Check, SSH-Konfiguration prüfen, Secret Scanner, Metadaten entfernen |
| **Erkennen · Sphera Orbit** | Ist etwas faul? Bin ich betroffen? | 8 | Passwort-Leak-Check, Lookalike-Domains, Link-Prüfer, Mail-Header-Analyse, Log-Auswertung, CVE-Suche |
| **Reagieren · Sphera Command** | Was tun wir im Ernstfall? | 5 | Cyber-Quick-Check, Notfallkarte, Meldepflicht-Assistent mit 24-h-Countdown, Incident Playbooks |
| Wissen | | 3 | Security-Glossar, Riskante Ports, Meldestellen & Hilfe |

## Installation

Wie bei der [IT Toolbox](IT-Toolbox): DMG laden, in **Programme** ziehen, beim ersten Start Rechtsklick → **Öffnen**. Die meisten Tools laufen auch im Browser. Ausnahmen: Web Security Check und macOS Hardening Check brauchen die App.

## Ausblick

Kostenpflichtige Tools für KMU, Gemeinden und IT-Dienstleister, z. B. der **KMU Cyber-Check** (geplant Q1 2027).
