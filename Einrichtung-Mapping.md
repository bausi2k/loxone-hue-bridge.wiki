# Einrichtung & Mapping

Nach dem Start ist die Bridge unter `http://<IP-DES-SERVERS>:8555` erreichbar.

## 1. Der Setup-Assistent
Beim ersten Aufruf begrüßt dich der Assistent:
1. **Suchen:** Die Bridge sucht im Netzwerk nach deiner Hue Bridge.
2. **Koppeln:** Drücke den großen runden Knopf auf der Hue Bridge.
3. **Loxone:** Gib die IP deines Miniservers und den UDP-Port ein (Standard 7000).

## 2. Die Oberfläche

Links steht die **Navigationsspalte** mit fünf Bereichen. Auf schmalen
Bildschirmen liegt sie hinter dem Burgermenü ☰ oben links und legt sich über
die Ansicht; nach der Auswahl schließt sie von selbst.

Oben rechts schaltet ein Knopf zwischen **🌓 System · ☀️ Hell · 🌙 Dunkel** um.
„System" ist die Vorgabe und folgt der Einstellung deines Geräts. Die Wahl
bleibt gespeichert.

Neben dem Titel steht die laufende **Version**. Die Kopfzeile bleibt beim Scrollen
oben stehen.

### Gruppen als Kugeln
In der Lichter-Liste zeigt jede Gruppe (Raum oder Zone) unter ihrem Namen eine
**Kugel je Lampe**:

* **Gefüllt** = an, in der Farbe der Lampe; je heller die Lampe, desto kräftiger die Kugel.
* **Leerer Ring** = aus.
* **Gestrichelter Ring** = nicht erreichbar.

Der Name der Lampe steht als Tooltip an der Kugel; VoiceOver liest eine
Zusammenfassung („4 von 6 Lampen an, 1 nicht erreichbar"). Die Anzeige aktualisiert
sich etwa alle zwei Sekunden und kostet keine zusätzlichen Abfragen an die Bridge.
Melder im Raum zählen nicht mit, „Alle Lichter" hat keine Kugeln.

### Bedienung auf dem iPhone
Das Portal folgt den Apple Human Interface Guidelines: Tippflächen von mindestens
44 × 44 Punkten, Bedienung per Tastatur und VoiceOver (Dialoge mit Fokusführung,
Escape schließt), Abstand zu Notch und Home-Indikator sowie ein Kontrast von
mindestens 4,5:1 im Hellmodus. Nach einem Update hilft ein **harter Reload**,
falls die Seite noch alt aussieht.

| Bereich | Inhalt |
|---|---|
| 💡 **Lichter** | Lampen und Gruppen, getrennt nach „Ein" und „Aus". Bei Gruppen steht unter dem Namen eine Kugel je Lampe |
| 📡 **Sensoren** | Kontakte, Bewegungsmelder und sonstige Fühler |
| 🔘 **Schalter** | Taster, Dimmer und Drehringe |
| ⚙️ **System** | Einstellungen · Wartung · Logs |
| 🩺 **Diagnose** | Netzwerk · Geräte · Zuverlässigkeit |

## 3. Eine Verbindung anlegen

In den drei Gerätebereichen findest du links die Karte **Verbindung**:

1. Wähle oben das **Hue-Gerät** aus.
2. Darunter steht der **Loxone-Name** – er wird aus dem Gerätenamen
   vorgeschlagen. Aus „WC Spiegel" wird `wcspiegel`, aus „Küche Arbeitslicht"
   wird `kuechearbeitslicht`. Umlaute werden ausgeschrieben, Leerzeichen und
   Sonderzeichen entfallen; der Name landet unverändert in der URL und muss
   dort ansprechbar sein.
3. Ist der Name schon vergeben, wird durchnummeriert (`wcspiegel2`).
4. Du kannst den Vorschlag jederzeit überschreiben – deine Eingabe bleibt dann
   stehen, auch wenn du danach ein anderes Gerät wählst.
5. **Speichern.**

Rechts steht die Liste **Zugeordnet** mit allen eingerichteten Verbindungen.
Ein Klick auf einen Eintrag öffnet seine Einstellungen, den aktuellen Status und alle weiteren Angaben zum Gerät.

**Umbenennen in der Hue-App:** Der Name unter dem Eintrag kommt aus der Hue Bridge. Benennst
du ein Gerät dort um, übernimmt loxHueBridge den neuen Namen beim nächsten Start oder
beim Öffnen des Dashboards; im Log steht dann `Name aktualisiert`. Der **Befehlsname**
bleibt unverändert, in Loxone musst du also nichts anpassen. Der neue Name erscheint
auch im Backup und als Kommentar im XML-Export.

### Erkannte Loxone-Befehle
Schickt Loxone einen Befehl an einen Namen, den es noch nicht gibt, erscheint
er oben als Chip unter **⚡ Neue Loxone Befehle**. Ein Klick darauf übernimmt
den Namen ins Formular – du musst dann nur noch das Hue-Gerät dazu wählen.

### Erreichbarkeit einer Lampe (`reachable`)
Für jede als Lampe zugeordnete Verbindung meldet die Bridge zusätzlich, ob die
Lampe per Zigbee erreichbar ist: `hue.<name>.reachable 1` oder `0`. Der Wert
geht **auch ohne Loxone Sync** hinaus, außerdem per MQTT. Beim Start der Bridge
wird er einmal neu gesendet, sodass Loxone ihn nach einem eigenen Neustart
sofort kennt.

In Loxone legst du dafür einen **virtuellen UDP-Eingang** mit der
Befehlserkennung `hue.<name>.reachable \v` an. Der XML-Export enthält ihn nicht.
Mit der steigenden Flanke kannst du den gewünschten Zustand erneut senden.

**Solange eine Lampe nicht erreichbar ist, gehen ihre Zustandswerte `on`,
`bri`, `mirek` und `hex` nicht mehr hinaus** (weder per UDP noch per MQTT).
Die Bridge meldet für so eine Lampe weiter den Sollzustand, und der wäre falsch.
Loxone behält den letzten bekannten Wert, `reachable 0` zeigt, dass er nicht
belastbar ist. Kommt die Lampe zurück, geht erst `reachable 1` hinaus und danach
der frisch geladene Zustand.

Das gilt auch, wenn eine Lampe am Wandschalter ausgeschaltet wird: Sie geht von
selbst auf `reachable 0`, Loxone sieht kein „on 0".
Gruppen, Sensoren und Taster haben keinen solchen Wert.

### Die Sensorliste
Sensoren sind nach Art gruppiert (🚪 Kontakte, 🏃 Bewegung, 📡 Sonstige) und
innerhalb jeder Gruppe nach Zustand geteilt: **Offen** über **Geschlossen**,
**Ausgelöst** über **Ruhig**. Innerhalb eines Blocks steht die schwächste
Batterie oben, danach wird alphabetisch sortiert.

Temperatur- und Helligkeitsfühler bekommen bewusst keine Zustandsblöcke – sie
liegen immer an.

---

## 4. System (Bereich ⚙️)

Dieser Bereich hat drei Untertabs.

### Einstellungen
* **Loxone IP und UDP-Port** – wohin die Rückmeldungen gehen.
* **Übergangszeit (Fade):** Dauer für Lichtübergänge, Standard 400 ms.
* **Befehls-Drosselung (Queue):** Mindestabstand zwischen dem Start zweier Hue-Befehle,
  Standard 100 ms. Bei Gruppen gilt mindestens 300 ms. Erhöhe den Wert bei „429 Rate Limit"-Fehlern.
* **Debug-Modus:** Ausführliches Protokoll. Für den Alltag nicht nötig.
* **SD-Card Mode:** Schaltet die Schreibzugriffe auf `logs.db` ab. Die Logs liegen
  dann nur im Arbeitsspeicher (die letzten 500 Zeilen) und gehen beim Neustart
  verloren. Sinnvoll auf einem Raspberry Pi mit SD-Karte oder bei einem langsamen
  Datenträger.
* **Hinweis auf neue Geräte** (ab 2.17): Schaltet die einmalige Meldung unbekannter
  Gerätemodelle in Log und Diagnose ab. Siehe [Diagnose](Diagnose-Troubleshooting).
* **MQTT:** Broker, Port, Zugangsdaten und Prefix.

### Wartung
* **📜 Logs herunterladen** – wahlweise die letzten 10.000 Zeilen oder ein
  Zeitraum von 1, 3, 7 oder 14 Tagen. Die Datenbank bewahrt rund zehn Tage auf.
* **🔄 Server Neustart** – startet den Prozess sauber neu.
* **💾 Backup erstellen** – lädt Konfiguration und alle Mappings als JSON.
* **📂 Backup wiederherstellen** – spielt ein Backup ein und überschreibt die
  aktuellen Einstellungen.

### Logs
Das Protokoll mit Filtern nach Kategorie (💡 📡 🔘 ⚙️) und einem Suchfeld. Die
Suche läuft über die **gesamte** Datenbank, nicht nur über das gerade
angezeigte Fenster.

---

## 5. Einstellungen je Gerät

Ein Klick auf einen Eintrag in der Liste **Zugeordnet** öffnet ein Fenster mit vier
Reitern: **Status**, **Einstellungen**, **Szenen** und **Technik** (ab 2.21). Sensoren
und Schalter zeigen nur Status und Technik. Der zuletzt gewählte Reiter öffnet sich
beim nächsten Mal wieder. Unter **Einstellungen** stehen:

* **Loxone Sync** – meldet Statusänderungen per UDP an Loxone zurück. Nötig,
  wenn du auch über die Hue-App oder Alexa schaltest und Loxone das mitbekommen
  soll.
* **Dynamics ignorieren** – schaltet weiche Übergänge für dieses Gerät ab. Bei
  reinen Ein/Aus-Geräten ohne Dimmfunktion ist die Option fest aktiv.
* **Bei unzuverlässiger Übertragung** – siehe [Zuverlässigkeit](Zuverlaessigkeit).

Unter **Szenen** werden die Stimmungs-IDs aus Loxone zugeordnet, siehe
[Lichtstimmungen](Lichtstimmungen). **Status** zeigt den aktuellen Zustand,
**Technik** die technischen Daten. Was die Bridge darüber hinaus weiß – Fähigkeiten, Zigbee-Angaben, Batterie, Rohdaten –,
wird beim Öffnen nachgeladen. Dasselbe Fenster öffnet sich in der Diagnose per
Klick auf ein Gerät; was es im Einzelnen zeigt, steht unter
[Diagnose](Diagnose-Troubleshooting#das-detailfenster).

---

## 6. Der „Alles"-Befehl
Die Namen `all` und `alles` sind reserviert.

* **Nativ:** `/all/0` oder `/all/1` nutzt die `bridge_home`-Funktion der Hue
  Bridge. Das gesamte Haus schaltet nahezu zeitgleich.
* **Ohne Mapping:** Der Befehl funktioniert auch, wenn du gar nichts angelegt
  hast. Willst du ihn trotzdem in der Liste sehen, wähle im Dropdown
  **🏠 Alle Lichter** – als Name wird dann `all` vorgeschlagen.
* **Ersatzweise:** Ist die native Funktion nicht verfügbar, schaltet die Bridge
  alle gemappten Lichter nacheinander mit 100 ms Abstand.

[Weiter geht's hier](Loxone-Integration)
