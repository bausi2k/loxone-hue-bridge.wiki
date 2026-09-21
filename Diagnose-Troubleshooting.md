# Diagnose & Fehlerbehebung

## Der Bereich 🩺 Diagnose

Er ist in drei Untertabs gegliedert.

### 🌐 Netzwerk
Verbindungsdaten der Hue Bridge und des Zigbee-Netzes:

* **Zigbee-Kanal samt Frequenz**, etwa „Kanal 25 (2475 MHz)". Die Frequenz
  steht dabei, weil Zigbee und WLAN völlig verschiedene Kanalnummern benutzen –
  ein Vergleich der Nummern führt in die Irre. Vergleichbar sind nur die
  Frequenzen: Ein WLAN-Kanal belegt 20 MHz, also ±10 MHz um seine Mittenfrequenz.
* **Extended PAN ID** – die Kennung deines Zigbee-Netzes.
* **Verbindungsstatus je Gerät:**
  * `connected` – alles in Ordnung.
  * `connectivity_issue` – das Gerät ist nicht erreichbar. Rot hervorgehoben.

### 🔋 Geräte
Alle zugeordneten Geräte im Überblick:

* **Batteriestände.** Unter 20 % orange, unter 10 % rot mit dem Zusatz „Leer".
* **Lampen-Fähigkeiten:** ob eine Lampe Dimmen, Farbe oder Farbtemperatur
  beherrscht – und welche **Effekte** sie physikalisch kann. Nicht jede Lampe
  kann jeden Effekt.

### 📶 Zuverlässigkeit
Je Lampe, wie viele Befehle nicht angekommen sind, und bei eingeschaltetem
Nachlesen zusätzlich die Spalte **Nachgesteuert** in der Form „2 / 14": zwei
Abweichungen bei vierzehn Prüfungen.

Bei Geräten ohne eingeschaltetes Nachlesen bleibt die Spalte leer – eine 0
würde dort fälschlich nahelegen, es sei geprüft worden.

Was du mit diesen Zahlen anfängst, steht unter [Zuverlässigkeit](Zuverlaessigkeit).

---

## Logs 🔍

Im Bereich **⚙️ System**, Untertab **📜 Logs**:

* **Filtern** nach Kategorie über die Symbole (💡 📡 🔘 ⚙️).
* **Suchen** über das Suchfeld. Die Suche läuft über die **gesamte** Datenbank,
  nicht nur über das gerade angezeigte Fenster – ein Treffer von vor drei Tagen
  wird gefunden.
* **Herunterladen** im Untertab **🧰 Wartung**: wahlweise die letzten 10.000
  Zeilen oder ein Zeitraum von 1, 3, 7 oder 14 Tagen. Die Datenbank bewahrt bei
  50.000 Zeilen rund zehn Tage auf.

---

## Bekannte Fehler & Lösungen

### „Eine Lampe geht an, bleibt aber dunkel"
Der Helligkeitswert ist auf dem Funkweg verlorengegangen. Das ist der häufigste
Fall und hat eine eigene Seite: [Zuverlässigkeit](Zuverlaessigkeit).

### „Lichter reagieren verzögert"
Die Bridge nutzt eine Warteschlange, damit die Hue Bridge nicht überlastet wird
(Fehler 429). Viele Befehle gleichzeitig werden gepuffert.

* Nutze `/all/0` statt vieler Einzelbefehle.
* Fasse Lampen in der Hue-App zu Gruppen zusammen und steuere die Gruppe.
* Verringere die Drosselung in den Einstellungen (Standard 100 ms), wenn dein
  Netz stabil ist.

Beachte: Für **Gruppen** lässt die Bridge höchstens einen Befehl pro Sekunde
durch – mehr verträgt die Hue Bridge nicht. Identische Wiederholungen werden
dabei übersprungen und tauchen im Debug-Modus als `SKIP` im Log auf. Spätestens
alle fünf Minuten geht auch ein unveränderter Befehl wieder hinaus.

### „Ein Gerät wird im Dashboard nicht aktualisiert"
Wenn es in Loxone funktioniert, im Dashboard aber hängt:

* Lade die Seite neu (`F5`).
* Prüfe im Untertab **🌐 Netzwerk**, ob das Gerät `connectivity_issue` meldet.
* Falls du einen Adblocker nutzt, deaktiviere ihn für die Adresse der Bridge.

### „Loxone bekommt keine Rückmeldungen"
* Steht bei dem Gerät **Loxone Sync** auf aktiv? Ohne diese Option meldet die
  Bridge Statusänderungen nicht zurück.
* Stimmen IP und UDP-Port in den Einstellungen?
* Läuft der Container mit `network_mode: "host"`? Unter macOS und Windows
  funktioniert das oft nicht – siehe [Installation](Installation).

### „Nach einem Netzwerkausfall kam nichts mehr"
Das sollte sich von selbst erledigen. Drei Mechanismen greifen:

* **Ereignisverbindung (SSE):** Kommen fünf Minuten lang keine Daten von der
  Hue Bridge, baut ein Watchdog die Verbindung neu auf. Im Log steht dann
  „EventStream Watchdog: Keine Daten seit …s".

  Die Schwelle ist bewusst so hoch. Die Hue Bridge sendet nur beim
  Verbindungsaufbau ein Lebenszeichen, danach ausschließlich echte Ereignisse –
  passiert im Haus nichts, ist Stille völlig normal. Mit einer früheren
  Schwelle von 60 Sekunden löste der Watchdog 48-mal in 18 Stunden aus, und
  jeder Fehlalarm ließ die Bridge während des Neuaufbaus kurz taub werden.

* **MQTT:** Nach einem Abriss versucht die Bridge in festen Abständen erneut,
  sich mit dem Broker zu verbinden.

* **UDP nach Loxone:** Wird der Socket unbrauchbar, baut ihn die Bridge neu
  auf – sowohl bei einem gemeldeten Fehler als auch dann, wenn das Senden
  selbst fehlschlägt.

Bleibt es trotzdem still, hilft ein Blick ins Log (Kategorie ⚙️) und im
Zweifel ein **🔄 Server Neustart** im Untertab **🧰 Wartung**.

### „Die Oberfläche sieht seltsam aus"
Die Bridge nutzt Container-Abfragen im Stylesheet. Sehr alte Browser (vor
Chrome 105, Safari 16, Firefox 110) stellen die Gerätekarten dann einzeilig
statt zweizeilig dar. Funktional ändert das nichts.
