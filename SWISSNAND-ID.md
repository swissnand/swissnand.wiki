# SWISSNAND ID

**Ein Konto für alle Marken von SWISSNAND.** 🟢 Live seit November 2026 unter **[id.swissnand.com](https://id.swissnand.com)**.

## Was sie ist

Statt für jede Marke ein eigenes Konto anzulegen, gibt es ein einziges: die SWISSNAND ID. Damit meldest du dich an bei:

| Dienst | Stand |
|---|---|
| [Knowledge Forge](Knowledge-Forge) | ✅ umgestellt |
| [Spheracom](Spheracom) | ✅ umgestellt |
| SWISSNAND Tools, Infosphera | vorbereitet (für künftige Lizenzen und Abos) |

## Funktionen

- **Anmelden, Registrieren, Passwort vergessen**
- **Zwei-Faktor-Anmeldung (2FA)** mit einer Authenticator-App (TOTP), z. B. 1Password, Google oder Microsoft Authenticator
- **Übersicht:** bei welchen Marken du freigeschaltet bist, Abos und Lizenzen, Teams
- **Profil:** Benutzername, Anzeigename, Sprache
- **Sicherheit:** Passwort ändern, überall abmelden
- **Daten & Konto:** alle Daten als Datei herunterladen, Konto löschen (nach Schweizer DSG)
- **Marken-Design:** Die Login-Seite erscheint in der Farbe der Marke, von der du kommst

## So funktioniert es

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Marken-App<br/>(z. B. Spheracom)
    participant I as id.swissnand.com
    B->>A: Seite öffnen
    A-->>B: nicht angemeldet → weiter zur ID
    B->>I: /login?brand=spheracom&next=…
    I-->>B: Login (+ 2FA) · Cookie für *.swissnand.com
    B->>A: zurück zur App, mit Cookie
    A-->>B: angemeldet ✔
```

- Das Login-Cookie heisst `sn-auth` und gilt für alle Subdomains von `swissnand.com`.
- Rücksprünge (`next=`) sind nur auf `swissnand.com` und Subdomains erlaubt (Schutz vor Open Redirect).
- Beim ersten Login erstellt jede Marke ihr eigenes Profil zum Konto (z. B. Spheracom-Profil mit Bewerbung).

## Für Entwickler: eine App anbinden

```text
https://id.swissnand.com/login?brand=<marke>&next=<zurück-adresse>
https://id.swissnand.com/registrieren?brand=<marke>&next=<zurück-adresse>
```

Marken: `kf`, `spheracom`, `tools`, `infosphera`. Die App nutzt `@supabase/ssr` mit dem Cookie-Namen `sn-auth` und der Domain `.swissnand.com`.

## Technik

- Next.js 16 (App Router, Server Actions), gehostet auf Vercel
- Supabase Auth, Daten im Schema `core` (Profile, Marken, Organisationen, Abos, Audit-Log)
- Ein Datenbank-Hook schreibt die Marken-Rechte direkt ins Login-Token, damit Apps sie ohne zusätzliche Abfrage kennen
- Row Level Security auf allen Tabellen

## Datenschutz

Gespeichert wird nur, was nötig ist: E-Mail (nie öffentlich), Benutzername, Anzeigename, Passwort nur als Hash, 2FA-Schlüssel, Marken und Abos. Keine Werbung, kein Tracking. Details: [id.swissnand.com/datenschutz](https://id.swissnand.com/datenschutz)
