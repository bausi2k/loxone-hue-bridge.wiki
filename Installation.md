# Installation

Die Bridge wird als Docker-Container bereitgestellt. Das ist der einfachste Weg.

## Voraussetzungen
* Ein Server mit Docker & Docker Compose (z. B. Raspberry Pi, Synology NAS, Unraid, Linux-VM).
* Eine Philips Hue Bridge (eckiges Modell V2).
* Einen Loxone Miniserver.

## Docker 🐳

### Schritt 1: Ordner erstellen
Erstelle auf deinem Server einen Ordner, z. B. `loxhuebridge`.

### Schritt 2: docker-compose.yml
Erstelle darin eine Datei `docker-compose.yml`:

```yaml
services:
  loxhuebridge:
    image: ghcr.io/bausi2k/loxone-hue-bridge:latest
    container_name: loxhuebridge
    restart: always
    # WICHTIG für Linux/Raspberry Pi: Host Mode für korrekte UDP-Kommunikation
    network_mode: "host"
    environment:
      - TZ=Europe/Vienna
    volumes:
      # Hier liegen deine Einstellungen und die Datenbank
      - ./data:/app/data
```

> **Synology (Container Manager):** Verwende in der `docker-compose.yml` **keinen**
> `logging`-Block mit dem Treiber `json-file`. Sonst zeigt der Container Manager im
> Reiter „Protokoll" keine Logs mehr an. Die Bridge selbst schreibt ihr Log weiter in
> die Datenbank (`data/logs.db`) und rotiert sie, sichtbar unter System › Logs.
>
> **Linux und Raspberry Pi:** Hier kannst du die Docker-Logdatei begrenzen, sonst wächst
> sie im Dauerbetrieb unbegrenzt:
>
> ```yaml
>     logging:
>       driver: "json-file"
>       options:
>         max-size: "10m"
>         max-file: "3"
> ```

> **Achtung, falls du einer älteren Anleitung folgst:** Das Image heißt
> `ghcr.io/bausi2k/loxone-hue-bridge`, nicht `loxhuebridge`. Unter dem alten
> Namen ist kein Image veröffentlicht.

### Schritt 3: Starten

```bash
docker compose up -d
```

Die Oberfläche ist danach unter `http://<IP-DES-SERVERS>:8555` erreichbar.

### Aktualisieren

```bash
docker compose pull && docker compose up -d
```

Deine Konfiguration und die Logdatenbank liegen im Ordner `data/` und bleiben
dabei erhalten.

---

## 💻 Spezialfall: Mac & Windows (Docker Desktop)

`network_mode: "host"` funktioniert unter macOS und Windows oft nicht korrekt.

**Für lokale Tests:** Nutze `ports: - "8555:8555"` statt `network_mode: "host"`.
UDP-Rückmeldungen an Loxone können in diesem Modus durch Firewalls blockiert
sein. Für den **Produktivbetrieb** empfehlen wir Linux oder einen Raspberry Pi.

---

## Ohne Docker

Der Quellcode dieses Projekts ist nicht öffentlich – eine Installation aus dem
Repository ist deshalb nicht möglich. Der Container ist der vorgesehene Weg.

Zur Einordnung, falls du den Container selbst betreibst: Im Abbild läuft
**Node.js 24**. Das ist keine Empfehlung, sondern Voraussetzung – die Bridge
nutzt das native SQLite-Modul, das es in älteren Versionen nur hinter einem
Startparameter gibt.

[Weiter geht's hier](Einrichtung-Mapping)
