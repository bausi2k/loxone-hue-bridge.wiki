# Diagnose & Fehlerbehebung

## Der Bereich 🩺 Diagnose

Er ist in vier Untertabs gegliedert: Netzwerk, Geräte, Zuverlässigkeit und (ab 2.17) Neue Geräte.

### 🌐 Netzwerk
Verbindungsdaten der Hue Bridge und des Zigbee-Netzes:

* **Zigbee-Kanal samt Frequenz**, etwa „Kanal 25 (2475 MHz)". Die Frequenz
  steht dabei, weil Zigbee und WLAN völlig verschiedene Kanalnummern benutzen –
  ein Vergleich der Nummern führt in die Irre. Vergleichbar sind nur die
  Frequenzen: Ein WLAN-Kanal belegt 20 MHz, also ±10 MHz um seine Mittenfrequenz.
* **Extended PAN ID** – die Kennung deines Zigbee-Netzes.
* **Verbindungsstatus je Gerät,** nach **Gruppe** (💡 Licht, 📡 Sensor,
  🔘 Schalter, 🔧 Sonstige) und darin alphabetisch nach Name sortiert. Neben dem
  Namen stehen **Hersteller und Modell** des Geräts, so lässt sich ein
  auffälliges Gerät gleich einem Fabrikat zuordnen:
  * `connected` – alles in Ordnung.
  * `connectivity_issue` – das Gerät ist nicht erreichbar. Rot hervorgehoben.

### 🔋 Geräte
Alle zugeordneten Geräte im Überblick, **nach Typ gruppiert**: 💡 Licht,
📦 Gruppe, 📡 Sensor, 🔘 Schalter – jeweils mit der Anzahl.

* **Batteriestände.** Unter 20 % orange, unter 10 % rot mit dem Zusatz „Leer".
* **Letzter Wert** des Geräts, etwa „On:1 Bri:62". Ist eine Lampe nicht
  erreichbar, steht davor „Nicht erreichbar".
* **Lampen-Fähigkeiten:** ob eine Lampe Dimmen, Farbe oder Farbtemperatur
  beherrscht – und welche **Effekte** sie physikalisch kann. Nicht jede Lampe
  kann jeden Effekt.

Jede Zeile ist **klickbar**, auch per Tastatur (Enter). Das kleine ⓘ am Zeilenende
weist darauf hin. Der Klick öffnet das Detailfenster.

#### Das Detailfenster
Es zeigt alles, was loxHueBridge und die Hue Bridge über das Gerät wissen. Oben stehen
die **Einstellungen** und der **aktuelle Status** (siehe
[Einrichtung & Mapping](Einrichtung-Mapping)). Darunter folgt, was beim Öffnen von der
Hue Bridge nachgeladen wird:

* **Fähigkeiten** (nur Lampen): Dimmen, Farbe und Weißtöne. Beim **Weißton-Bereich**
  stehen zwei Angaben nebeneinander: *verwendet* – damit rechnet die Bridge – und
  *Bridge meldet* – das gibt die Lampe an. Meldet sie keinen Bereich, rechnet die
  Bridge mit 153–500 mirek (2000–6536 K) und schreibt **Ersatzwert** dazu. Dazu kommen
  die kleinste Helligkeit, der Farbraum und die Effekte.
* **Gerät:** Hersteller, Produkt, Modell-ID, Softwarestand, Zertifizierung und der
  Name auf der Hue Bridge.
* **Zigbee:** Status, MAC-Adresse (verrät den Hersteller) und Kanal.
* **Strom:** Batteriestand und -zustand.
* **Gruppe:** Raum oder Zone, Name und Mitglieder.
* **Weitere Dienste** mit allen Feldern: der Zustand des Lichts auf der Hue Bridge,
  Bewegung, Temperatur, Helligkeit, Kontakt und Tasten.
* **Zuverlässigkeit** seit dem letzten Neustart (siehe unten).

Zwei Bereiche sind eingeklappt: **Lokale Daten** (Mapping und Status, jedes Feld) und
**Rohdaten der Bridge** als JSON. Die Rohdaten eignen sich zum Kopieren in ein
GitHub-Issue, wenn sich ein Gerät unerwartet verhält.

Das Fenster öffnet sofort; die Angaben der Hue Bridge erscheinen, sobald sie
antworten. Antwortet sie nicht, bleiben die lokalen Daten sichtbar und der Grund
steht oben im Fenster.

### 📶 Zuverlässigkeit
Je Lampe, wie viele Befehle nicht angekommen sind, und bei eingeschaltetem
Nachlesen zusätzlich die Spalte **Nachgesteuert** in der Form „2 / 14": zwei
Abweichungen bei vierzehn Prüfungen.

Bei Geräten ohne eingeschaltetes Nachlesen bleibt die Spalte leer – eine 0
würde dort fälschlich nahelegen, es sei geprüft worden.

Die Spalte **Hersteller / Modell** nennt Hersteller und darunter das Modell der
Lampe, etwa „GLEDOPTO, GL-C-008P". Das hilft beim Vergleichen: Häufen sich
Widersprüche bei einem Fabrikat, liegt es meist an der Lampe und nicht an der
Bridge.

Die Spalte **Nicht ausgeführt** zählt Befehle, die die Bridge ausdrücklich
abgelehnt hat, meist mit „communication issues", weil die Lampe nicht erreichbar
war. Fährst du mit der Maus über die Zahl, siehst du den letzten Fehlertext.

Was du mit diesen Zahlen anfängst, steht unter [Zuverlässigkeit](Zuverlaessigkeit).

---

### 🆕 Neue Geräte (ab 2.17)
Die Bridge führt einen Katalog bekannter Gerätemodelle. Taucht ein Modell auf, das nicht
darin steht, wird es **einmal** gemeldet:

* eine Zeile im Log (Kategorie ⚙️): `Neue Geraete erkannt: …`,
* ein Hinweis oben in der Diagnose mit **Ansehen** und **Nicht mehr zeigen**.

Danach kommt nichts mehr, auch nicht bei einem Neustart. Das Modell bleibt in der Liste
unter **Neue Geräte**, mit Anzahl und Status (*noch nicht gemeldet*, *gemeldet*, *nicht
melden*). Ein Zähler am Reiter nennt die Modelle, die noch nicht gemeldet sind.

**Bericht erstellen** öffnet einen Dialog mit einer Vorschau. Der Bericht beschreibt das
Modell: Hersteller, Modell, Firmware, Archetyp, die Dienste (zum Beispiel drei Lichter oder
ein Licht mit Gradient, Entertainment-Segmente) und die Fähigkeiten (Farbe, Weißton-Bereich,
Effekte). **Nicht enthalten** sind von dir vergebene Namen, UUIDs, MAC-Adressen, die IP der
Bridge und aktuelle Zustandswerte.

**Die Bridge sendet nichts von selbst.** Du entscheidest, wohin der Bericht geht:

| Weg | Konto nötig | Hinweis |
|---|---|---|
| **GitHub-Issue vorbereiten** | ja | Öffnet ein vorausgefülltes Issue im [öffentlichen Repo](https://github.com/bausi2k/loxone-hue-bridge/issues). Ist der Bericht zu lang für den Link, landet er in der Zwischenablage. |
| **Kopieren** | nein | Zum Einfügen in ein Forum oder eine Nachricht. |
| **Als Datei** | nein | Speichert `loxhuebridge-geraet-<Modell>.json`. |

Wer keine Hinweise möchte, schaltet sie unter **System › Einstellungen › Hinweis auf neue
Geräte** ab. Dann gibt es weder Logzeile noch Hinweis; die Liste bleibt erreichbar.

**Warum ist mein Gerät „neu"?** Der Katalog enthält die Modelle, die bisher dokumentiert
wurden. „Neu" heißt nur: noch nicht dokumentiert. Das Gerät funktioniert in der Regel
trotzdem; ein Bericht hilft, es künftig sicher zu unterstützen.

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
**Erst messen, dann ändern.** Die Bridge nutzt eine Warteschlange, damit die Hue
Bridge nicht überlastet wird (Fehler 429). Im Debug-Modus nennt jede gesendete
Zeile, wie lange der Befehl dort stand:

```
OUT -> Hue (wcspiegel) [Warteschlange 1179ms]: {"on":{"on":false}}
```

Steht ein Befehl **zwei Sekunden oder länger** an, kommt zusätzlich eine Warnung –
auch ohne Debug-Modus, in der Kategorie ⚙️:

```
Warteschlange (light) fuer fernseher stand 2149ms an, bevor der Befehl gesendet wurde. Noch 0 Befehl(e) warten.
```

Das trennt die möglichen Ursachen:

* **Wartezeit klein, das Licht reagiert trotzdem spät:** Die Zeit geht nicht in der
  Warteschlange verloren. Prüfe die Hue Bridge, den Funkweg und Loxone. Die Zahl misst
  nur die Warteschlange; zwischen `IN` und `OUT` kann zusätzlich Zeit vergehen. Ist
  auch sonst alles träge, hilft der nächste Abschnitt.
* **Wartezeit groß:** Die Befehle stauen sich. Entweder kam ein Schwall gleichzeitiger
  Befehle – alle Einzellichter teilen sich eine Warteschlange (bis zu drei Befehle sind
  gleichzeitig unterwegs, je Lampe aber immer nur einer), Gruppen haben eine
  eigene, in der ein Befehl nach dem anderen läuft –, oder die Hue Bridge hat nicht geantwortet. Im zweiten Fall stehen kurz
  davor `ECONNREFUSED`, `503` oder `timeout of 5000ms exceeded` im Log.

Wenn es ein Stau ist, helfen diese Hebel:

* Nutze `/all/0` statt vieler Einzelbefehle.
* Fasse Lampen in der Hue-App zu Gruppen zusammen und steuere die Gruppe.
* Verringere die Drosselung in den Einstellungen (Standard 100 ms), wenn dein
  Netz stabil ist. Bei Lichtern ist das der Abstand zwischen zwei Starts, nicht
  eine Pause nach der Antwort.

Beachte: Für **Gruppen** hält die Bridge mindestens **300 ms** Abstand ein. Eine
Messung an der Hue Bridge ergab bis zu zehn Gruppenbefehle pro Sekunde ohne
„Too Many Requests" (429); 300 ms sind dafür ein reichlicher Abstand.
Meldet die Bridge im Dauerbetrieb doch 429, wird der Abstand wieder angehoben. Identische Wiederholungen werden
dabei übersprungen und tauchen im Debug-Modus als `SKIP` im Log auf. Spätestens
alle fünf Minuten geht auch ein unveränderter Befehl wieder hinaus.

### „Alles ist träge – liegt es an der NAS?"
Läuft die Bridge auf einer NAS, kann deren Speicher die Ursache sein. Im Debug-Modus
schreibt die Bridge jede Logzeile in eine Datenbank (`logs.db`). Ist der Datenträger
langsam, wartet sie bei jedem Schreibzugriff mit, und das fällt als Verzögerung beim
Schalten auf. Ein ausgeschalteter Debug-Modus verringert die Schreibzugriffe deutlich.

**1. Auslastung messen** – auf der NAS per SSH:

```bash
iostat -x 2 3
```

Interessant sind die Spalten `w_await` (Wartezeit je Schreibzugriff in Millisekunden)
und `%util`. Eine gesunde SSD liegt bei wenigen Millisekunden. Dauerhaft über 100 ms
bei einer Auslastung nahe 100 % ist ein Befund. Vergleiche die Laufwerke
untereinander: Fällt **ein** Laufwerk eines Cache-Paares aus der Reihe, liegt es an diesem.

**2. Das Laufwerk eingrenzen** (Synology):

```bash
sudo synodisk --info /dev/nvme1n1            # Modell
sudo synodisk --smart_info_get /dev/nvme1n1  # Zustand und Verschleiß
sudo lspci | grep "Class 0108"               # Adressen der NVMe-Laufwerke
sudo lspci -vvv -s 02:00.0 | grep LnkSta     # PCIe-Anbindung (Adresse anpassen)
```

* **SMART:** `Percentage Used` zeigt den Verschleiß, `Media errors` und
  `Critical Warning` sollten 0 sein. Ist alles unauffällig und das Laufwerk
  trotzdem langsam, ist es kein Defekt, sondern ein Leistungsproblem.
* **`LnkSta`:** zeigt, mit welcher Geschwindigkeit der Slot das Laufwerk anbindet,
  etwa `Speed 5GT/s (downgraded), Width x1`. Läuft das bei beiden Laufwerken gleich,
  kommt der Unterschied vom Laufwerk, nicht vom Slot.

**Ein Beispiel aus der Praxis:** Nach dem Tausch einer Cache-SSD an einer DS918+
schalteten Lichter wieder träge, obwohl die Wartezeiten in der Warteschlange unter
einer Sekunde lagen. `iostat` zeigte bei der neuen SSD (Kingston KC3000) 140–200 ms
je Schreibzugriff bei fast voller Auslastung, bei der älteren (WD Black SN7100)
5–7 ms. SMART war bei beiden einwandfrei, beide liefen mit derselben Anbindung
(5 GT/s, x1). Vermutlich kommt der Controller der neuen SSD mit der eingeschränkten
Anbindung schlechter zurecht.

**3. Gegenprobe:** Lass den Container zeitweise auf einem anderen Gerät laufen, etwa
einem Raspberry Pi. Kopiere den `data`-Ordner, stoppe den Container auf der NAS
(`docker stop loxhuebridge`) und starte ihn auf dem Pi. Starte nie beide gleichzeitig,
sonst senden beide an dieselbe Hue Bridge und an Loxone. Läuft es dort sauber, liegt
es am Speicher der NAS. Schalte auf dem Pi vorher den **SD-Card Mode** ein (siehe
[Einrichtung & Mapping](Einrichtung-Mapping)), damit das Log die SD-Karte nicht
belastet.

### „Ein Gerät wird im Dashboard nicht aktualisiert"
Wenn es in Loxone funktioniert, im Dashboard aber hängt:

* Lade die Seite neu (`F5`).
* Prüfe im Untertab **🌐 Netzwerk**, ob das Gerät `connectivity_issue` meldet.
* Falls du einen Adblocker nutzt, deaktiviere ihn für die Adresse der Bridge.

### „Eine Lampe steht auf AN, ist aber aus oder nicht erreichbar"
Ist eine Lampe per Zigbee nicht erreichbar (in der Hue-App „Nicht erreichbar"),
meldet die Hue Bridge weiter den zuletzt gesetzten Zustand. Das Dashboard zeigt
dann das Kennzeichen **NICHT ERREICHBAR**, und der Wert `reachable` steht auf 0.
Die angezeigten Werte sind die letzten bekannten, nicht der echte Zustand.

* Prüfe im Untertab **🌐 Netzwerk**, ob das Gerät `connectivity_issue` meldet.
* Ein Befehl an so eine Lampe wird nicht mehr als ausgeführt gezählt: Das Log
  enthält eine Warnung, und der Zustand wird nicht gesetzt.
* Solange die Lampe nicht erreichbar ist, melden wir ihre Werte (`on`, `bri`,
  Farbe) nicht an Loxone und MQTT. Loxone behält den letzten Wert.
* Kommt die Lampe zurück, lädt die Bridge ihren Zustand neu.
* Nutze `reachable` in Loxone, siehe [Einrichtung & Mapping](Einrichtung-Mapping).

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
