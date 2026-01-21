# Einrichtung & Mapping

Nach dem Start des Containers ist die Bridge unter `http://<IP-DES-SERVERS>:8555` erreichbar.

## 1. Der Setup Wizard
Beim ersten Aufruf begrüßt dich der Assistent:
1.  **Suchen:** Die Bridge sucht im Netzwerk nach deiner Hue Bridge.
2.  **Koppeln:** Du musst den großen runden Knopf auf der Hue Bridge drücken.
3.  **Loxone:** Gib die IP deines Miniservers und den UDP-Port (Standard 7000) ein.

## 2. Das Dashboard
Hier verknüpfst du deine Loxone-Logik mit den Hue-Geräten.

### Neue Verbindung erstellen
1.  Gib links einen **eindeutigen Namen** ein (z.B. `kueche` oder `bwm_flur`). Dieser Name wird später in Loxone verwendet.
2.  Wähle rechts das **Hue Gerät** aus.
3.  Klicke auf **Speichern**.

### Tabs & Funktionen
* **💡 Lichter:** Hier mappst du Lampen oder Gruppen.
    * **Übersicht:** Die Liste ist unterteilt in **Eingeschaltet** 💡 und **Ausgeschaltet** 🌑.
    * **Live-Info:** Ein Klick auf das **Info-Icon (ℹ️)** zeigt dir Live-Daten (Kelvin, Hex, Helligkeit) zum Debuggen.
* **📡 Sensoren:** Hier mappst du Bewegungsmelder, Temperatursensoren oder Helligkeitssensoren.
* **🔘 Schalter:** Hier mappst du Dimmschalter oder Tap Dials.
* **⚙️ System:** Konfiguration von Loxone, MQTT und Server-Settings.

---

## 3. System Einstellungen (Tab ⚙️)

Hier kannst du grundlegende Parameter der Bridge ändern:

### Loxone Einstellungen
* **IP & Port:** Zieladresse für UDP-Pakete.
* **Übergangszeit (Fade):** Standard-Dauer für Lichtübergänge (Standard: 400ms).
* **Befehls-Drosselung (Queue):**
    * Hier stellst du ein, wie viel Zeit *mindestens* zwischen zwei Befehlen an die Hue Bridge vergehen soll (Standard: 100ms).
    * Erhöhe diesen Wert, wenn du Fehlermeldungen (429 Rate Limit) im Log siehst.
    * Verringere ihn (z.B. auf 50ms oder 0ms), wenn du extrem viele Lampen hast und eine schnellere Reaktion wünscht.

### MQTT (Optional)
Hier kannst du die Verbindung zu einem MQTT Broker aktivieren (z.B. für Home Assistant oder ioBroker).
* **Aktivieren:** Schaltet die MQTT-Verbindung an oder aus.
* **Broker:** IP oder Hostname (z.B. `192.168.1.50`).
* **Port:** Standard `1883`.
* **Prefix:** Das Haupt-Topic (Standard `loxhue`).

---

### 💡 Der "Alles" Befehl
Die Namen `all` und `alles` sind reserviert. Du musst sie **nicht** mappen.
Ein Befehl an `/all/0` schaltet automatisch alle gemappten Lichter aus.

* **Tipp:** Die Bridge schaltet die Lichter mit einer Verzögerung von 100ms nacheinander aus. Das schützt das Stromnetz und die Bridge vor Überlastung ("Popcorn-Effekt").