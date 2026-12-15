# Lichtstimmungen aus Loxone (ab 2.21)

Die **Lichtsteuerung** von Loxone meldet über ihren Ausgang **M** die gerade gewählte Stimmung als Zahl. Die Bridge ruft dazu eine Hue-Szene, einen Effekt oder ein Blinksignal ab. So lassen sich in Loxone Hue-Szenen wählen, die mit Sollwerten allein nicht gehen, zum Beispiel dynamische Szenen oder Kerzenflackern.

## 1. In Loxone verbinden

1. Den Ausgang **M** der Lichtsteuerung mit einem **Analogmerker** verbinden.
2. Einen **Virtuellen Ausgangsbefehl** anlegen: `/<name>/id/<v>`, z. B. `/kueche/id/<v>`.
3. Den Analogmerker mit diesem Befehl verbinden.

Die bisherigen Befehle für die Lichtkreise (`/kueche/<v>`) bleiben, wie sie sind.

## 2. IDs zuordnen

Ein Klick auf das Licht oder die Gruppe in der Liste **Zugeordnet** öffnet den Gerätedialog. Die Zuordnung steht im Reiter **Szenen**.

* Oben steht die **zuletzt empfangene ID**, darunter alle IDs, die Loxone schon geschickt hat und die noch keine Zuordnung haben. **Zuordnen** übernimmt die ID ins Formular.
* Jede Zeile hat einen **Test**-Knopf. Im Log steht ein Test mit `[Test]`.

| Zielart | Wofür | Hinweis |
|---|---|---|
| Szene | gespeicherte Hue-Szene | nur Gruppen |
| Dynamische Szene | Szene mit Farbverlauf | nur Gruppen, nur Szenen mit Farbpalette |
| Smart Scene | tageszeitabhängige Szene | nur Gruppen |
| Effekt | `candle`, `fire`, `sparkle` … | was die Lampen können |
| Zeit-Effekt | z. B. `sunrise` mit Dauer | Dauer in Sekunden, Standard 180 |
| Signal (schnelles Blinken) | Glocke, Hinweis | 1–600 s, weiß oder in Farbe |
| Fester Wert | beliebiger Loxone-Wert | z. B. `201003000` |

## 3. Feste IDs

| ID | Bedeutung |
|---|---|
| 0 | Aus |
| 98 | Wecker. Ohne Zuordnung ein Sonnenaufgang über 3 Minuten. |
| 99 | Viel Licht: 100 % bei 4000 K (auch bei Alarm) |
| −1, −3 | Benutzerdefiniert / gemischt: Die Sollwerte von Loxone gelten |

## 4. Stimmung vor Sollwert

Loxone schickt mit jeder Stimmung auch die Sollwerte der Lichtkreise. Würde die Bridge sie umsetzen, wäre eine Szene sofort wieder überschrieben. Deshalb gilt:

* Solange eine **zugeordnete Stimmung** aktiv ist, ignoriert die Bridge Sollwerte für das Licht bzw. die Gruppe **und deren Lampen**.
* **0, 99, −1 und −3** geben die Sollwerte wieder frei.
* **99 und Signale sperren nicht.** Ein Signal kehrt nach seiner Dauer von selbst in den vorigen Zustand zurück.

Ein Effekt über den direkten Befehl `/kueche/candle` hat diesen Schutz nicht. Er endet, sobald Loxone den nächsten Sollwert schickt.

## 5. Gut zu wissen

* Die Zuordnungen liegen in `data/stimmungen.json` und sind Teil des Backups.
* Wird ein Loxone-Name umbenannt, muss die Zuordnung neu angelegt werden.
* Ein Signal geht nur an Lampen, die es laut Bridge können. Welche Effekte und Signale eine Lampe beherrscht, steht in der Diagnose.
