# SWISSNAND Control (Konzept)

💡 **Idee, noch nicht in Entwicklung.** Arbeitstitel für ein Admin-Center von SWISSNAND Tools.

## Die Idee

**Alle IT-Dienste von einem Ort aus steuern.** Active Directory, DNS, DHCP, Backup, Dateifreigaben, Mail, VPN, Firewall, Zertifikate, Passwort-Safe, Monitoring und Updates erscheinen in einer Web-Oberfläche als «Apps». Die Dienste selbst laufen weiter dort, wo sie hingehören: auf dem eigenen Server, beim Kunden oder im Container.

```mermaid
flowchart LR
    C["SWISSNAND Control<br/>Web-Oberfläche · 1 Login · Protokoll"]
    C -- "Befehle & Status<br/>signiert, verschlüsselt" --> G1
    subgraph G1["Eigene Server"]
        DC["dc01<br/>Active Directory, DNS"]
        D["dock01 (Docker)<br/>Mail, DHCP, Zertifikate, Monitoring"]
        N["nas01<br/>Backup, Dateifreigaben"]
        F["fw01<br/>Firewall, VPN"]
    end
```

## Was es können soll

- **Jeder Dienst eine App** mit den gleichen drei Bereichen: *Verwalten*, *Einstellungen*, *Container & Logs*
- **Personen & Zugänge:** eine Person einmal anlegen, sie bekommt AD-Konto, Postfach, Freigaben, VPN und Passwort-Safe. Austritt sperrt alles mit einem Klick.
- **Wo läuft was:** Übersicht, welcher Dienst auf welchem Server oder Container läuft
- **Dienst hinzufügen:** neue Dienste (z. B. Nextcloud, Wiki) aus einem Katalog als Container installieren

## Grundsätze

| | |
|---|---|
| Keine offenen Ports | Ein kleiner Agent pro Server holt Befehle selbst ab (wie bei [SWISSNAND Backup](SWISSNAND-Backup)) |
| Daten bleiben vor Ort | Zentral liegen nur Status, Befehle und Protokoll |
| Läuft ohne Zentrale weiter | Fällt das Admin-Center aus, laufen alle Dienste normal weiter |
| Vier-Augen-Prinzip | Kritische Aktionen (z. B. Domain Controller neu starten) brauchen eine zweite Freigabe |
| Login | über die [SWISSNAND ID](SWISSNAND-ID) mit 2FA |

## Bausteine, die es schon gibt

- Agent-Technik und Auftragslogik aus **SWISSNAND Backup**
- Login und Rechte über die **SWISSNAND ID**

Sinnvolle erste Module wären Backup und Active Directory.
