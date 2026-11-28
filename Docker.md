# Docker – Grundlagen

## Was ist Docker?

Docker ist eine Plattform, um Anwendungen in **Containern** zu verpacken und auszuführen. Ein Container enthält die Anwendung mit allem, was sie zum Laufen braucht: Programmbibliotheken, Einstellungen und Laufzeit.

Dadurch läuft die Anwendung überall gleich, auf dem Laptop, auf dem Server und in der Cloud.

## Warum Container?

Ohne Container heisst es oft: «Bei mir läuft es.» Auf dem Server fehlt dann eine Bibliothek oder eine Version stimmt nicht.

Container lösen das, weil die Umgebung mitgeliefert wird. Im Gegensatz zu einer virtuellen Maschine bringt ein Container kein eigenes Betriebssystem mit. Er teilt sich den Kernel mit dem Host und startet deshalb in Sekunden.

| | Virtuelle Maschine | Container |
| --- | --- | --- |
| Enthält | ganzes Betriebssystem | nur Anwendung und Bibliotheken |
| Grösse | mehrere GB | oft nur MB |
| Start | Minuten | Sekunden |
| Isolation | sehr stark | stark (gleicher Kernel) |

## Wichtige Begriffe

| Begriff | Beschreibung |
| --- | --- |
| Image | Vorlage für einen Container, nur lesbar (z. B. `nginx:1.27`) |
| Container | Laufende Instanz eines Images |
| Dockerfile | Bauanleitung für ein eigenes Image |
| Registry | Ablage für Images (z. B. Docker Hub, GitHub Container Registry) |
| Volume | Speicher, der bleibt, auch wenn der Container gelöscht wird |
| Port-Mapping | Macht einen Port im Container von aussen erreichbar (`-p 8080:80`) |
| Docker Compose | Mehrere Container gemeinsam in einer Datei beschreiben und starten |

## Einfaches Beispiel

Einen Webserver starten:

```bash
docker run -d --name web -p 8080:80 nginx:1.27
```

Danach ist er unter `http://localhost:8080` erreichbar.

Ein Beispiel aus der Praxis, [SWISSNAND Backup](SWISSNAND-Backup) als Container:

```bash
docker run -d --name snbackup --restart unless-stopped \
  -p 8550:8550 -v snbackup-data:/data \
  ghcr.io/swissnand/snbackup:latest
```

Das Volume `snbackup-data` sorgt dafür, dass Einstellungen und Jobs ein Update des Containers überleben.

## Die wichtigsten Befehle

| Befehl | Was er tut |
| --- | --- |
| `docker ps` | laufende Container anzeigen (`-a` auch gestoppte) |
| `docker images` | vorhandene Images anzeigen |
| `docker logs -f <name>` | Ausgabe eines Containers live mitlesen |
| `docker exec -it <name> sh` | Shell im Container öffnen |
| `docker stop` / `docker start` | Container anhalten / starten |
| `docker rm <name>` | Container löschen (Volumes bleiben) |
| `docker compose up -d` | alle Container aus `compose.yaml` starten |

## Docker und Kubernetes

Docker startet Container auf **einem** Rechner. Laufen viele Container auf mehreren Servern, übernimmt [Kubernetes](Kubernetes-Grundlagen) das Verteilen, Überwachen und Neustarten.

## Fazit

Container machen Anwendungen portabel und schnell startbar. Docker ist das bekannteste Werkzeug dafür und der Einstieg in die Welt von Compose und Kubernetes.

## Weiterführende Links

- [Offizielle Docker-Dokumentation](https://docs.docker.com/)
- [Kubernetes – Grundlagen](Kubernetes-Grundlagen)
- Kurs [Kubernetes Masterclass](https://knowledge-forge.swissnand.com/kurse/kubernetes-masterclass) bei Knowledge Forge
