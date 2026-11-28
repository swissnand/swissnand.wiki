# Architektur

Wie die SWISSNAND-Projekte technisch zusammenhängen. Grundsatz: **wenige, bewährte Bausteine**, die ein Mensch allein betreiben kann.

## Überblick

```mermaid
flowchart TB
    subgraph Web["Vercel (Hosting)"]
        WWW["swissnand.com<br/>tools · infosphera · spheracom<br/>(statische Seiten)"]
        ID["id.swissnand.com<br/>SWISSNAND ID"]
        KF["knowledge-forge.swissnand.com<br/>Kurse"]
        SC["app.spheracom.swissnand.com<br/>Community"]
    end
    subgraph SB["Supabase · Projekt swissnand-core (EU)"]
        AUTH["Auth<br/>Konten, 2FA"]
        CORE["Schema core<br/>Profile, Marken, Abos, Teams"]
        KFDB["Schema kf<br/>Kurse, Käufe, Fortschritt"]
        SCDB["Schema public<br/>Spheracom-Daten"]
        ST["Storage<br/>Dateien, Bilder"]
    end
    GH["GitHub<br/>Code, Releases, Actions"]
    STRIPE["Stripe<br/>Zahlungen"]

    ID --> AUTH & CORE
    KF --> AUTH & KFDB & ST
    SC --> AUTH & SCDB & ST
    KF --> STRIPE
    GH -- "Push auf main" --> Web
    GH -- "Releases" --> APPS["Apps zum Download<br/>IT Toolbox · Security Toolbox · Backup"]
```

## Bausteine

| Baustein | Wofür | Warum |
|---|---|---|
| **Vercel** | Hosting aller Websites und Web-Apps | Jeder Push auf `main` geht automatisch online, Vorschau pro Pull Request |
| **Supabase** (EU, Irland) | Datenbank (Postgres), Anmeldung, Dateien, Echtzeit | Ein Projekt für alles: ein gemeinsames Konto für alle Marken |
| **Next.js** | Web-Apps (ID, Knowledge Forge, Spheracom) | Server-Rendering, Server Actions, ein Stack für alle |
| **HTML/CSS/JS ohne Build** | Informationsseiten unter swissnand.com | Schnell, einfach, nichts zu warten |
| **GitHub** | Code, Releases der Apps, Automatisierung (Actions) | Öffentliche Tools sind Open Source |
| **Stripe** | Zahlungen (Kurse, Pro-Abo) | Zahlungsdaten liegen nie bei SWISSNAND |

## Ein Login für alle Marken

Die [SWISSNAND ID](SWISSNAND-ID) ist der zentrale Login.

1. Eine Marken-App (z. B. Spheracom) merkt: Besucher ist nicht angemeldet.
2. Sie schickt ihn zu `id.swissnand.com/login?brand=spheracom&next=…`.
3. Nach dem Login setzt die ID ein Cookie für **alle** Subdomains von `swissnand.com`.
4. Zurück in der App liest diese dasselbe Cookie und kennt den Benutzer.

Darum gilt: einmal anmelden, überall angemeldet. Einmal abmelden, überall abgemeldet.

## Datenbank: ein Projekt, getrennte Bereiche

Alle Apps nutzen dasselbe Supabase-Projekt, aber jede hat ihren eigenen Bereich (Schema):

| Schema | Gehört zu | Inhalt |
|---|---|---|
| `auth` | Supabase | Konten, Passwörter (nur als Hash), 2FA |
| `core` | SWISSNAND ID | Profile, Marken-Zugänge, Organisationen, Abos, Audit-Log |
| `kf` | Knowledge Forge | Kurse, Lektionen, Käufe, Fortschritt, Zertifikate |
| `public` | Spheracom | Profile, Beiträge, Chat, Events, Bewerbungen |

Jede Tabelle ist mit **Row Level Security** geschützt: Wer was lesen und ändern darf, entscheidet die Datenbank selbst, nicht nur die App.

## Domains

| Adresse | Was | Repo |
|---|---|---|
| swissnand.com | Dachmarke | `swissnand.com` |
| tools.swissnand.com, /backup | SWISSNAND Tools | `swissnand.com` |
| infosphera.swissnand.com | Infosphera | `swissnand.com` |
| spheracom.swissnand.com | Infoseite Spheracom | `swissnand.com` |
| app.spheracom.swissnand.com | Community-Plattform | `spheracom` |
| id.swissnand.com | SWISSNAND ID | `id` |
| knowledge-forge.swissnand.com | Lernplattform | `knowledge-forge` |

## Repositories

| Repo | Sichtbarkeit | Inhalt |
|---|---|---|
| [swissnand/it-toolbox](https://github.com/swissnand/it-toolbox) | öffentlich | IT Toolbox (Mac-App und Web) |
| [swissnand/security-toolbox](https://github.com/swissnand/security-toolbox) | öffentlich | Infosphera Security Toolbox |
| [swissnand/snbackup](https://github.com/swissnand/snbackup) | öffentlich | SWISSNAND Backup |
| [swissnand/swissnand](https://github.com/swissnand/swissnand) | öffentlich | GitHub-Profil und dieses Wiki |
| swissnand.com, id, knowledge-forge, spheracom, aft-invest, sn2027 | privat | Websites, Apps, Planung |
