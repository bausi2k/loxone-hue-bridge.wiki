# Willkommen bei loxHueBridge V2.3 👋

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/bausi2k)

**loxHueBridge** ist die moderne Brücke zwischen deinem **Loxone Miniserver**, der **Philips Hue Bridge (V2)** und optional **MQTT**.

Im Gegensatz zu alten Lösungen, die ständig den Status abfragen müssen ("Polling"), nutzt diese Bridge die moderne **Hue Event API (SSE)**. Das bedeutet: Wenn du einen Lichtschalter drückst oder ein Bewegungsmelder auslöst, erfährt Loxone (oder dein MQTT Broker) das **in Echtzeit** (Push).

## Was kann die Bridge?

* 🚀 **Echtzeit:** Sofortige Rückmeldung von Bewegung, Tastern und Lichtstatus.
* 🎭 **Hue Effekte & Alerts (Neu in V2.3):** Nutze native Effekte wie Kerzenflackern, Feuer oder Regenbogen und lass Lichter bei Alarmierung blinken.
* 💾 **Persistenz:** Dank nativer **SQLite Datenbank** gehen Logs bei Neustarts nicht mehr verloren und sind extrem schnell durchsuchbar.
* 🛡️ **Backup & Restore:** Sichere deine Konfiguration und Mappings direkt über das Web-Interface.
* 📡 **MQTT Support:** Paralleles Senden von Statuswerten an Home Assistant, ioBroker oder Node-RED.
* 💡 **Smart Lighting:** Steuerung von Warmweiß, RGB und Dimmen mit automatischer Umrechnung und nativem "Alles Aus" Befehl.
* 🩺 **Erweiterte Diagnose (Neu in V2.3):** Detaillierte Übersicht über Zigbee-Verbindungen, Lampen-Fähigkeiten und Batteriestände.
* 🎛 **Hardware Support:** Unterstützt Hue Dimmer, Smart Buttons und den **Tap Dial Switch** (Drehring).
* 🛠 **Einfachheit:** Setup-Wizard, grafisches Dashboard mit Filtern und XML-Import für Loxone.
* 🐳 **Docker:** Läuft sauber gekapselt auf deinem Server (Raspberry Pi, NAS, etc.).

[Los geht's mit der Installation ➤](Installation)