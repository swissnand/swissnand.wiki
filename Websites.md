# Websites

Die Informationsseiten der SWISSNAND-Markenfamilie liegen in einem Repo (`swissnand.com`, privat) und laufen auf Vercel.

| Adresse | Inhalt | Farbe |
|---|---|---|
| [swissnand.com](https://swissnand.com) | Dachmarke: Marken, Produkte, Kreislauf, Fahrplan | `#004984` |
| [tools.swissnand.com](https://tools.swissnand.com) | SWISSNAND Tools: IT Toolbox, Backup, geplante Produkte | `#004984` |
| [tools.swissnand.com/backup](https://tools.swissnand.com/backup) | Produktseite SWISSNAND Backup | `#004984` |
| [infosphera.swissnand.com](https://infosphera.swissnand.com) | Security Toolbox, vier Linien | `#8A0730` |
| [spheracom.swissnand.com](https://spheracom.swissnand.com) | Infoseite zur Community | `#1C5E15` |
| /datenschutz | Datenschutz für alle Informationsseiten | – |

Eigene Apps mit eigenem Repo: [id.swissnand.com](SWISSNAND-ID), [knowledge-forge.swissnand.com](Knowledge-Forge), [app.spheracom.swissnand.com](Spheracom).

## Aufbau

```
sites/
├── swissnand/index.html     swissnand.com
├── tools/index.html         tools.swissnand.com
├── tools/backup/index.html  tools.swissnand.com/backup
├── infosphera/index.html    infosphera.swissnand.com
├── spheracom/index.html     spheracom.swissnand.com
└── legal/datenschutz.html   /datenschutz
assets/  css/sn.css (Design-System), js/sn.js, fonts/, brand/, img/
vercel.json                  Domain → Ordner, Sicherheits-Header
```

- **Kein Framework, kein Build.** Reines HTML, CSS und JavaScript.
- **Eine Domain, ein Ordner:** `vercel.json` entscheidet anhand der aufgerufenen Domain, welche Seite unter `/` erscheint.
- **Schriften lokal**, keine Anfragen an Google. Keine Cookies, kein Tracking.
- **Hell und Dunkel**, umschaltbar. Oben rechts auf jeder Seite: Anmelden mit der SWISSNAND ID.
- **Film-Elemente:** Kapitelmarker («01 Über SWISSNAND») und ein Fortschrittsbalken in Markenfarbe.

## Inhalte ändern

Texte stehen direkt in den `index.html`-Dateien. Ein Push auf `main` stellt die Änderung automatisch online. Status-Badges bei Produkten: `st live` (verfügbar), `st soon` (bald), `st plan` (geplant).
