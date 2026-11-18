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

### Neue Versionen und automatische Updates (optional)

**Hinweis im Portal:** Die Bridge prüft einmal täglich, ob eine neuere stabile Version
erschienen ist. Dann steht oben im Portal „Neue Version … verfügbar" mit einem Link zu den
Änderungen, und einmal pro Version eine Zeile im Log. Das ist ein anonymer Abruf bei GitHub
ohne Daten deiner Anlage und lässt sich unter **System › Einstellungen › Hinweis auf neue
Versionen** abschalten. Die Bridge aktualisiert sich **nie selbst**: Ein Container kann sich
nicht ohne Zugriff auf den Docker-Socket ersetzen, und den soll die Bridge nicht bekommen.

**Automatisch einspielen:** Wer das nicht von Hand machen will, lässt den Server zu einer
festen Zeit dieselben Befehle ausführen wie beim Aktualisieren. Dafür braucht es kein
zusätzliches Programm, nur einen zeitgesteuerten Auftrag.

Der Ablauf, den der Auftrag ausführt (Pfad zu deinem Bridge-Ordner anpassen):

```bash
cd /pfad/zu/loxhuebridge && docker compose pull && docker compose up -d && docker image prune -f
```

`docker compose up -d` startet die Bridge nur dann neu, wenn `pull` ein neueres Image geladen
hat. Ist alles aktuell, passiert nichts. `docker image prune -f` räumt die nicht mehr
gebrauchten alten Images weg.

* **Linux und Raspberry Pi (Cron):** Mit `sudo crontab -e` ein Eintrag, der jede Nacht um 04:00
  Uhr läuft und das Ergebnis in eine Logdatei schreibt:

  ```cron
  0 4 * * * cd /pfad/zu/loxhuebridge && docker compose pull -q && docker compose up -d && docker image prune -f >> /var/log/loxhuebridge-update.log 2>&1
  ```

* **Synology:** In der Systemsteuerung unter **Aufgabenplaner** eine neue **geplante Aufgabe ›
  Benutzerdefiniertes Skript** anlegen, als Benutzer `root`, täglich um 04:00 Uhr, mit
  demselben Befehl (Pfad etwa `/volume1/docker/loxhuebridge`). Unter „Aufgabeneinstellungen"
  kannst du das Ergebnis per E-Mail schicken lassen, falls ein Update fehlschlägt.

Was dabei zu beachten ist:

* **Kurze Unterbrechung.** Beim Neustart der Bridge kommen einige Sekunden lang keine Befehle
  von Loxone durch. Nachts ist das unkritisch.
* **Jede stabile Version kommt ungeprüft.** Wer das nicht will, nutzt statt `latest` einen
  festen Tag, etwa `:2.17.0`, und stellt ihn von Hand um. Der Rückweg auf die vorige Version
  geht ebenso über den Tag.
* **Nur mit `latest`.** Der Tag `beta` ist ein interner Kanal und ändert sich oft. Für ihn
  keinen automatischen Auftrag einrichten.
* **Konfiguration bleibt erhalten.** Deine Daten liegen im Ordner `data/` und werden bei
  einem Update nicht angefasst. Beim Wechsel auf einen neuen Server darf der alte Container
  danach nicht mehr laufen (siehe Hinweis „nur eine Instanz" in der README).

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
