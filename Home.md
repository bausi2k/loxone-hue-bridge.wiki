# Willkommen bei loxHueBridge 👋

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/bausi2k)

**loxHueBridge** ist die moderne Brücke zwischen deinem **Loxone Miniserver**, der **Philips Hue Bridge (V2)** und optional **MQTT**.

Im Gegensatz zu alten Lösungen, die ständig den Status abfragen müssen ("Polling"), nutzt diese Bridge die neue **Hue Event API (SSE)**. Das bedeutet: Wenn du einen Lichtschalter drückst oder ein Bewegungsmelder auslöst, erfährt Loxone (oder dein MQTT Broker) das **in Echtzeit** (Push).

## Was kann die Bridge?

* 🚀 **Echtzeit:** Sofortige Rückmeldung von Bewegung, Tastern und Lichtstatus.
* 📡 **MQTT Support:** Paralleles Senden von Statuswerten an Home Assistant, ioBroker oder Node-RED.
* 💡 **Smart Lighting:** Steuerung von Warmweiß, RGB und Dimmen mit automatischer Umrechnung (z.B. RGB-Befehl auf Warmweiß-Lampe).
* 🎛 **Hardware Support:** Unterstützt Hue Dimmer, Smart Buttons und den **Tap Dial Switch** (Drehring).
* 🛠 **Einfachheit:** Setup-Wizard, grafisches Mapping und XML-Import für Loxone.
* 🐳 **Docker:** Läuft sauber gekapselt auf deinem Server (Raspberry Pi, NAS, etc.).

[Los geht's mit der Installation ➤](Installation)