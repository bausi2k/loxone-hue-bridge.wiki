# Diagnose & Troubleshooting

## Der Diagnose Tab 🩺
Im Web-Dashboard findest du (wenn konfiguriert) den Tab **Diagnose**.
Hier siehst du den Gesundheitsstatus deines Zigbee-Netzwerks.

* **Grüner Punkt:** Alles OK.
* **Roter Punkt:** Verbindung zur Lampe verloren (Stromlos?) oder Batterie kritisch.
* **Intelligente Sortierung:** Die Liste sortiert automatisch nach Dringlichkeit:
    1.  Verbindungsfehler (Disconnected)
    2.  Niedriger Batteriestand (0% aufsteigend)
    3.  Alphabetisch

## Stabilitäts-Features 🛡️
Die Bridge arbeitet im Hintergrund mit zwei Mechanismen für maximale Stabilität:

1.  **Watchdog:** Überwacht den Datenstrom von der Hue Bridge. Werden länger als 60 Sekunden keine Daten (auch keine Heartbeats) empfangen, wird die Verbindung automatisch neu aufgebaut. Dies verhindert "Zombie-Verbindungen".
2.  **Smart Queue:** Befehle an Lampen werden intelligent eingereiht und gedrosselt (konfigurierbar), um den Fehler "429 Too Many Requests" der Hue Bridge zu vermeiden.

## Debug Modus 🐛
Im Tab **⚙️ System** kannst du den **Debug Modus** zur Laufzeit aktivieren.
Danach siehst du im Log-Fenster (unten) detaillierte Informationen:
* `IN: /kueche/100` -> Was Loxone sendet.
* `OUT -> Hue: {...}` -> Was wir an die Hue Bridge senden.

## Bekannte Fehler & Lösungen

### "Lichter reagieren verzögert / Popcorn-Effekt"
Die Bridge nutzt eine **Smart Queue**. Wenn du viele Befehle gleichzeitig sendest (z.B. "Alles Aus" ohne den `/all` Befehl zu nutzen), werden diese gepuffert, um die Hue Bridge nicht zu überlasten.
* **Lösung:** Nutze für Szenen den Befehl `/all/0` oder gruppiere Lampen in der Hue App zu einer Zone und mappe diese Zone.
* **Tipp:** Du kannst die Drosselung ("Throttle") im System-Tab verringern (z.B. auf 50ms), wenn deine Hue Bridge stabil läuft.