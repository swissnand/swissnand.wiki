# Spheracom

**Bringing people together.** Die Community von SWISSNAND auf einer eigenen Plattform, ohne Werbung und ohne Algorithmus. 🟢 Live unter **[app.spheracom.swissnand.com](https://app.spheracom.swissnand.com)** · Infos: [spheracom.swissnand.com](https://spheracom.swissnand.com)

## Themen

Information · Cyber · Space · Leadership · Education · Digital Economy · Code & Tools und weitere Räume.

## Funktionen

| Bereich | Was es kann |
|---|---|
| **Feed** | Neuste Beiträge chronologisch. Filter: Alles, Forum, Nur Feed, Mein Netzwerk |
| **Forum** | Themenräume, Sortierung, Anpinnen und Sperren |
| **Schreiben** | Editor mit Formatierung, Code-Blöcken mit Syntax-Highlighting, Bildern und YouTube-Videos |
| **Forum oder Feed** | Pro Beitrag wählbar: bleibt im Forum oder verschwindet nach 24 Std., 7 oder 30 Tagen |
| **Profile** | Bild, Headline, Über mich, Skills, Interessen |
| **Karriere & Netzwerk** | Lebenslauf (Jobs, Ausbildung, Zertifikate, Projekte), vernetzen wie bei LinkedIn |
| **Chat & Calls** | Text- und Call-Räume, Direktnachrichten, Echtzeit, Sprach- und Videoanrufe mit Bildschirmteilen (WebRTC) |
| **Events** | Mit Call-Raum, Ort, Link, Teilnehmerlimit, Zusagen |
| **Level-System** | Punkte für Aktivität, 10 Level von «Neuling» bis «Sphera», Rangliste |
| **Moderation** | Meldungen, Sperren, Rollen, Räume und Themen verwalten |
| **Shop** | Merch, Tickets und Kurse: *coming soon* |

## Mitglied werden

Spheracom ist bewusst klein und moderiert:

1. **SWISSNAND ID erstellen** (oder die bestehende nutzen, z. B. von Knowledge Forge)
2. **Bewerbung schreiben:** wer du bist, was dich interessiert, was du beitragen willst
3. **Freischaltung** durch einen Moderator oder Admin, danach geht's los mit 20 Startpunkten

## Rollen

| Rolle | Rechte |
|---|---|
| Mitglied | Posten, kommentieren, chatten, Calls, Events zusagen, vernetzen |
| Ältester | + Events erstellen, Bewerbungen lesen und empfehlen |
| Moderator | + Bewerbungen entscheiden, Inhalte löschen, anpinnen, Mitglieder sperren |
| Admin | + Rollen vergeben, Räume und Themen verwalten |

Alle Rechte prüft die Datenbank selbst (Row Level Security).

## Technik

| | |
|---|---|
| App | Next.js 16, React 19, Tiptap-Editor |
| Datenbank | Supabase Postgres (Schema `public`), Realtime für Chat, Anwesenheit und Call-Signalisierung |
| Dateien | Supabase Storage |
| Calls | WebRTC direkt zwischen den Teilnehmenden |
| Login | **SWISSNAND ID** (seit Nov. 2026), gemeinsames Cookie für `*.swissnand.com` |
| Hosting | Vercel |

Beim ersten Login mit der SWISSNAND ID wird automatisch ein Spheracom-Profil mit Status «Bewerbung offen» angelegt.
