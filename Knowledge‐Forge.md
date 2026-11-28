# Knowledge Forge

**Where skills are forged.** Die Lernplattform von SWISSNAND. 🟢 Live unter **[knowledge-forge.swissnand.com](https://knowledge-forge.swissnand.com)**.

## Was sie ist

Online-Kurse zu IT, Cloud, Netzwerk und Security, mit Videos, Tests, Fortschritt und Zertifikat. Kurse kann man einzeln kaufen (lebenslanger Zugriff) oder alle im **Pro-Abo** nutzen.

## Kurse

| Kurs | Bereich | Umfang | Preis |
|---|---|---|---|
| **Kubernetes Masterclass:** Vom Einsteiger zum Profi | Cloud & DevOps | 224 Lektionen · ca. 92 Std. · eigenes Lab, 4 Praxisprojekte | CHF 149 |
| **Networking Basics:** Netzwerke verstehen, bauen und analysieren | Netzwerke | 102 Lektionen · ca. 40 Std. · Lab, 27 Erklärvideos | CHF 149 |
| **IT-Basics:** Computer, Internet und Sicherheit verstehen | IT-Grundlagen | 64 Lektionen · ca. 28 Std. | CHF 19 |

Aktuelle Liste: [knowledge-forge.swissnand.com/kurse](https://knowledge-forge.swissnand.com/kurse)

## Funktionen

**Für Lernende**
- Kurskatalog mit Suche und Filtern, Vorschau-Lektionen
- Lernansicht mit Kapiteln, Lektionen und Fortschrittsanzeige
- Inhalte: Text, Bild, Video, Diagramm, 3D-Modell, Hinweis-Boxen, Code, Zitat
- **Tests** (eine oder mehrere Antworten, Richtig/Falsch) mit Bestehensgrenze und Erklärungen
- **Zertifikat** nach Abschluss: Prüfseite mit Code, PDF, «Zum LinkedIn-Profil hinzufügen»
- **Begleit-E-Book** pro Kurs, im eigenen Fenster (auf einen zweiten Bildschirm ziehbar)
- Öffentliches Profil (optional) unter `/u/benutzername`
- **Für Teams:** Firmen stellen eine Anfrage und erhalten Team-Zugänge

**Studio (für Lehrer)**
- Kurse, Kapitel, Lektionen und Tests mit einem Block-Editor bauen
- Blog mit geplanter Veröffentlichung, auch Kurse zeitgesteuert veröffentlichen
- Kompletten Kurs als ZIP importieren

**Admin-Center**
- Dashboard: Benutzer, Umsatz, Abos, Zertifikate, Besucher
- Benutzer verwalten, Kurse freischalten, eigene Rollen aus 14 Einzelrechten
- Bestellungen, Abos, Team-Anfragen, Einstellungen (Preise, Kategorien, Stripe)

## Konto

Seit November 2026 meldet man sich mit der **[SWISSNAND ID](SWISSNAND-ID)** an. Bestehende Konten wurden übernommen: gleiche E-Mail, gleiches Passwort.

## Technik

| | |
|---|---|
| App | Next.js 16, TypeScript, Drizzle ORM |
| Datenbank | Supabase Postgres, eigenes Schema `kf` (seit Nov. 2026, vorher Neon) |
| Dateien | Supabase Storage (privat, Zugriff nur mit Berechtigung) |
| Login | SWISSNAND ID (gemeinsames Cookie für `*.swissnand.com`) |
| Zahlungen | Stripe (Einzelkauf und Abo, Webhook) |
| Hosting | Vercel |

**Wartungsmodus:** Eine Umgebungsvariable schaltet die Seite auf eine Wartungsseite. Stripe-Benachrichtigungen werden in dieser Zeit abgelehnt und von Stripe später automatisch erneut zugestellt, es geht also nichts verloren.

### Umzug Neon → Supabase (22.11.2026)

Alle 19 Tabellen wurden 1:1 übernommen, 235 Dateien (214 MB) liegen jetzt in Supabase Storage statt in der Datenbank. Die Datenbank schrumpfte dadurch auf rund 16 MB. Gleichzeitig wurde der Login auf die SWISSNAND ID umgestellt.

## Rechtliches

Impressum, Datenschutz, AGB, Widerruf, Cookie-Richtlinie und eine Kündigungsseite («Verträge hier kündigen») sind auf der Plattform verlinkt.
