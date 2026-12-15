# Willkommen bei loxHueBridge V2.21 👋

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/bausi2k)

**loxHueBridge** ist die Brücke zwischen deinem **Loxone Miniserver**, der **Philips Hue Bridge (V2)** und optional **MQTT**.

Im Gegensatz zu Lösungen, die ständig den Status abfragen ("Polling"), nutzt diese Bridge die **Hue Event API (SSE)**. Drückst du einen Lichtschalter oder löst ein Bewegungsmelder aus, erfährt Loxone das **in Echtzeit**.

## Was kann die Bridge?

* 🚀 **Echtzeit:** Sofortige Rückmeldung von Bewegung, Tastern und Lichtstatus.
* 💡 **Smart Lighting:** Warmweiß, RGB und Dimmen mit automatischer Umrechnung, dazu ein nativer „Alles Aus"-Befehl über die `bridge_home`-Funktion.
* 🎬 **Lichtstimmungen (ab 2.21):** Die Stimmungs-ID der Loxone-Lichtsteuerung ruft Hue-Szenen, dynamische Szenen, Effekte oder ein schnelles Blinksignal ab. Siehe [Lichtstimmungen](Lichtstimmungen).
* 🎭 **Effekte & Alerts:** Kerzenflackern, Kaminfeuer, Regenbogen und ein zeitgesteuerter Sonnenaufgang. Blinken auf Zuruf für Türklingel oder Alarm.
* 📶 **Zuverlässigkeit je Gerät:** Für Lampen, die einen Befehl gelegentlich verschlucken, liest die Bridge den Zustand nach und sendet gezielt nach, was fehlt – ohne das Licht sichtbar ein zweites Mal zu schalten. Siehe [Zuverlässigkeit](Zuverlaessigkeit).
* 🩺 **Diagnose:** Zigbee-Verbindung und Funkkanal, Batteriestände, Lampen-Fähigkeiten und eine Statistik, wie zuverlässig jede Lampe schaltet. Ein Klick auf ein Gerät zeigt alle Informationen – vom Weißton-Bereich bis zu den Rohdaten der Bridge.
* ⏱️ **Wartezeit sichtbar:** Das Log nennt, wie lange ein Befehl in der Warteschlange stand, und warnt ab zwei Sekunden. So lässt sich klären, ob eine Verzögerung bei der Bridge oder woanders entsteht.
* 💾 **Persistenz:** Logs liegen in einer SQLite-Datenbank, überstehen Neustarts und sind durchsuchbar. Export wahlweise über einen Zeitraum bis 14 Tage.
* 🛡️ **Backup & Restore:** Konfiguration und Mappings über die Weboberfläche sichern und zurückspielen.
* 📡 **MQTT:** Paralleles Senden aller Statuswerte an Home Assistant, ioBroker oder Node-RED.
* 🎛 **Hardware:** Hue Dimmer, Smart Buttons und der **Tap Dial Switch** (Drehring).
* 🌗 **Oberfläche:** Hell- und Dunkelmodus, eine Navigationsspalte links, auf dem Handy ein Burgermenü und eine angeheftete Kopfzeile. Diagnose und System sind in Untertabs gegliedert. Die Bedienung folgt den Apple Human Interface Guidelines: große Tippflächen, Tastatur und VoiceOver, Safe Area, guter Kontrast.
* 🆕 **Neue Geräte melden (ab 2.17):** Unbekannte Gerätemodelle werden einmal gemeldet. Ein anonymisierter Bericht lässt sich als GitHub-Issue vorbereiten oder kopieren, nichts wird automatisch gesendet. Siehe [Diagnose](Diagnose-Troubleshooting).
* 🔮 **Gruppen als Kugeln:** In der Lichter-Liste zeigt jede Gruppe eine Kugel je Lampe – an, aus oder nicht erreichbar.
* ⚡ **Schnelle Szenen:** Bis zu drei Lichtbefehle gehen gleichzeitig an die Bridge, Gruppen haben nur 300 ms Abstand.
* 🛡️ **Selbstheilung:** Ein Watchdog überwacht die Ereignisverbindung zur Hue Bridge, die MQTT-Verbindung stellt sich nach einem Abriss selbst wieder her, und ein unbrauchbar gewordener UDP-Socket wird neu aufgebaut. Siehe [Diagnose](Diagnose-Troubleshooting).
* 🐳 **Docker:** Läuft gekapselt auf Raspberry Pi, NAS oder Linux-Server.

[Los geht's mit der Installation ➤](Installation)
