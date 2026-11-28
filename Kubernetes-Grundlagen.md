
# Kubernetes – Grundlagen

## Was ist Kubernetes?

Kubernetes (auch K8s genannt) ist eine Open-Source-Plattform
zur automatisierten Verwaltung von containerbasierten Anwendungen.

Kubernetes übernimmt die Aufgabe, Anwendungen zu starten,
zu überwachen, zu verteilen und bei Bedarf neu zu starten.

## Warum braucht man Kubernetes?

Wenn viele Anwendungen in Containern betrieben werden,
wird die manuelle Verwaltung schnell aufwendig.

Kubernetes automatisiert diese Aufgaben und ermöglicht
einen zuverlässigen und skalierbaren Betrieb.

## Welche Aufgaben übernimmt Kubernetes?

- Automatisches Starten von Anwendungen
- Neustarten ausgefallener Container
- Skalieren von Anwendungen
- Verteilen von Netzwerkanfragen
- Verwalten von Ressourcen
- Bereitstellen neuer Anwendungsversionen

## Aufbau von Kubernetes

Ein Kubernetes-Cluster besteht aus einer zentralen
Steuerung und einem oder mehreren Servern.

| Begriff | Beschreibung |
| --- | --- |
| Cluster | Gesamte Kubernetes-Umgebung |
| Control Plane | Zentrale Steuerung des Clusters |
| Node | Physischer oder virtueller Server |
| Pod | Kleinste ausführbare Einheit in Kubernetes |
| Container | Enthält die Anwendung |
| Deployment | Verwaltet die Bereitstellung von Pods |
| Service | Ermöglicht den Netzwerkzugriff auf Pods |
| Namespace | Logische Unterteilung eines Clusters |

## Einfaches Beispiel

Eine Webanwendung wird mit drei Instanzen betrieben.

Fällt eine Instanz aus, erstellt Kubernetes automatisch
eine neue Instanz, damit wieder drei Instanzen laufen.

Bei steigender Auslastung können mit entsprechender
Konfiguration weitere Instanzen gestartet werden.

## Vorteile

- Hohe Verfügbarkeit
- Automatisierung
- Skalierbarkeit
- Effiziente Ressourcennutzung
- Standardisierte Anwendungsbereitstellung
- Unabhängigkeit von einzelnen Servern

## Fazit

Kubernetes ist ein Werkzeug zur Container-Orchestrierung.

Während Container die eigentlichen Anwendungen enthalten,
kümmert sich Kubernetes um deren Verwaltung und Betrieb.

## Weiterführende Links

- [Offizielle Kubernetes-Webseite](https://kubernetes.io/)
- [Kubernetes-Dokumentation](https://kubernetes.io/de/docs/)
