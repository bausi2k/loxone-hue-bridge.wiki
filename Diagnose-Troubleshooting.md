
# Diagnose & Troubleshooting

## Der Diagnose Tab 🩺
Im Web-Dashboard findest du den Tab **Diagnose**.
Hier siehst du den Gesundheitsstatus deines Zigbee-Netzwerks, sortiert nach Dringlichkeit (Verbindungsfehler & leere Batterien zuerst).

## Server Logs & Suche 🔍 (Neu in V2.0)
Im Tab **⚙️ System** findest du die Server-Logs.
Dank der neuen **SQLite-Datenbank** kannst du:
* **Filtern:** Klicke auf die Icons (💡, 📡, ⚙️), um nur bestimmte Kategorien zu sehen.
* **Suchen:** Gib Text in das Suchfeld ein (z.B. "Wohnzimmer" oder "Error"), um gezielt Ereignisse zu finden.
* **Download:** Lade das vollständige Log als Datei herunter, um es zu analysieren oder zu teilen.

## Bekannte Fehler & Lösungen

### "Lichter reagieren verzögert"
Die Bridge nutzt eine **Smart Queue**. Wenn du viele Befehle gleichzeitig sendest (z.B. "Alles Aus" ohne den `/all` Befehl), werden diese gepuffert.
* **Lösung:** Nutze `/all/0` oder gruppiere Lampen in Hue.
* **Tipp:** Verringere die "Throttle" Zeit in den Einstellungen (Standard 100ms), wenn dein Netzwerk stabil ist.

### "Gerät wird im Dashboard nicht aktualisiert"
Wenn ein Gerät in Loxone funktioniert (UDP kommt an), aber im Dashboard der Status "hängt":
* Prüfe, ob du die neueste Version (V2.0+) verwendest.
* Drücke `F5` im Browser.
* Falls du einen Adblocker nutzt, deaktiviere ihn für die Bridge-IP.

