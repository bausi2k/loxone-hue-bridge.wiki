# Zuverlässigkeit

Manche Lampen führen einen Befehl gelegentlich nicht aus: Sie gehen an, bleiben
aber auf der untersten Helligkeit stehen. Oder sie schalten nicht ab. Das liegt
nicht an der Bridge, sondern an der Funkstrecke.

## Warum das passiert

Die Hue Bridge bestätigt einen Befehl **sofort** – noch bevor die Lampe ihn
ausgeführt hat. Kommt er per Funk nicht an, merkt das zunächst niemand: Loxone
hat längst einen Zustand gemeldet bekommen, den es nie gab.

Zigbee ist ein Mesh-Netz, in dem jedes Gerät Nachrichten weiterreicht. War eine
Lampe lange aus, ist ihr Weg im Netz veraltet. Das Einschalten wird so lange
wiederholt, bis es ankommt – der unmittelbar folgende Helligkeitswert fällt
aber genau in das Zeitfenster, in dem die Verbindung noch nicht steht. Er geht
verloren, und die Lampe bleibt auf ihrem gespeicherten Wert: nach dem
Ausschalten ist das die unterste Stufe.

## Die Option je Gerät

Im Detailfenster eines Geräts steht **Bei unzuverlässiger Übertragung** mit
vier Möglichkeiten. Sie schließen einander aus – gemeinsam aktiviert ließe sich
nicht mehr sagen, welche geholfen hat.

| Einstellung | Was passiert |
|---|---|
| **Keine** | Der Befehl geht einmal hinaus. Vorgabe. |
| **Zustand nachlesen und korrigieren** | 5, 60 und 120 Sekunden nach dem Befehl wird der tatsächliche Zustand abgefragt. Weicht er ab, geht **gezielt nur der fehlende Wert** erneut hinaus. |
| **Einschalten aufteilen** | Erst nur das Einschalten, 100 ms später Helligkeit und Farbe. |
| **Befehl wiederholen** | Der vollständige Befehl geht nach 300 ms ein zweites Mal hinaus. |

### Empfehlung: Nachlesen

**Zustand nachlesen** ist die Option, die nachweislich wirkt. Sie korrigiert
nicht blind, sondern sieht erst nach – und sendet dann nur das, was fehlt.
Stimmt allein die Helligkeit nicht, geht auch nur sie hinaus, ohne den
Einschaltbefehl. Die Lampe schaltet dadurch **nicht sichtbar ein zweites Mal**.

Die drei Prüfzeitpunkte sind nicht geraten. Über elf Tage gemessen trat der
Helligkeitseinbruch im Mittel nach rund 50 Sekunden auf, in Einzelfällen erst
nach 112. Die erste Stufe bei 5 Sekunden fängt dagegen ab, was der Funk schon
beim ersten Versuch verschluckt hat.

### Sofort nachsteuern bei Helligkeitseinbrüchen

Manche Lampen (etwa Paulmann 500.48) bestätigen einen Befehl gegenüber der Bridge
sofort und melden **10 bis 35 Sekunden später** ihre echte Helligkeit, etwa 0,4 %
statt 100 %. Bei eingeschaltetem **Nachlesen** reagiert die Bridge auf genau diese
Meldung: Sie sendet **sofort nur die Helligkeit** nach, ohne „ein" und ohne
Überblendzeit. Im Log steht:

```
kuechearbeitslicht weicht ab (bri=0.4 statt 100) - wird sofort nachgesteuert [Ereignis]
```

Das gilt zwischen 2 und 45 Sekunden nach dem Befehl, höchstens zweimal je Befehl,
nur für die Helligkeit und nicht für nicht erreichbare Lampen. Ein abweichender
Schaltzustand wird weiter bei der Prüfung nach 5, 60 und 120 Sekunden korrigiert.

### Zu den beiden anderen

Für **Einschalten aufteilen** und **Befehl wiederholen** ließ sich in einer
Messung über 46 Stunden **kein Nutzen nachweisen**. Entscheidend war die
Vergleichslampe ohne jede Maßnahme: Sie hat sich im selben Zeitraum genauso
verbessert.

Der vermutliche Grund: Die Wiederholung folgt bereits nach 300 ms und fällt
damit in dasselbe Störfenster. Ist der Funkweg veraltet, ist er es auch
300 ms später. Das Nachlesen setzt deshalb deutlich später an.

Beide Optionen bleiben erhalten, sind aber nicht mehr empfohlen.

**Überholte Nacharbeit wird verworfen.** Schaltet ein neuer Befehl die Lampe, bevor
die zweite Hälfte beim Aufteilen oder die Wiederholung hinausgegangen ist, sendet
die Bridge diese nicht mehr. Sonst käme ein veralteter Wert nach dem neuen an, und
die Lampe flackerte kurz aus und an. Im Debug-Log steht dann
`SKIP -> Hue (wcspiegel) [2/2]: ueberholt, nicht mehr gesendet [Warteschlange 52ms]`.
Die Prüfung des
Nachlesens ist davon nicht betroffen, sie entscheidet ohnehin neu. Primärbefehle
werden nie verworfen.

## Was es kostet

Ein Gerät mit eingeschaltetem Nachlesen erzeugt **drei zusätzliche Abfragen je
Befehl**. Sie laufen über dieselbe Warteschlange wie alle anderen Befehle.
Schalte die Option deshalb gezielt für auffällige Geräte ein, nicht für alle. Wie
lange Befehle dort warten, zeigt das Log – siehe
[Lichter reagieren verzögert](Diagnose-Troubleshooting).

Zwei Feinheiten:

* Ist die Bridge beim Nachlesen nicht erreichbar, wird **nicht** nachgesteuert.
  Ein fehlgeschlagener Abruf sagt nichts über die Lampe aus.
* Ein neuer Befehl verwirft die geplante Prüfung des vorherigen. Wer innerhalb
  von zwei Minuten erneut schaltet, bekommt für den ersten Befehl keine Prüfung
  mehr – der zweite bringt seine eigene mit.

## Wirkung ablesen

Im Bereich **🩺 Diagnose** zeigt der Untertab **📶 Zuverlässigkeit** je Lampe,
wie oft ein Befehl nicht ankam, und bei eingeschaltetem Nachlesen zusätzlich,
wie oft nachgesteuert werden musste – in der Form „2 / 14": zwei Abweichungen
bei vierzehn Prüfungen.

Bei Geräten ohne eingeschaltetes Nachlesen bleibt die Spalte leer. Eine 0 würde
dort fälschlich nahelegen, es sei geprüft worden.

Die Spalte **Nicht ausgeführt** ist etwas anderes als ein Widerspruch: Hier hat
die Bridge den Befehl selbst abgelehnt, meist weil die Lampe nicht erreichbar
ist. Solche Befehle werden nicht wiederholt, und der Zustand gilt nicht als
gesetzt.

## Wenn nichts hilft

Bleibt eine einzelne Lampe auffällig, während alle anderen sauber schalten, ist
die Ursache meist die Hardware oder ihr Standort:

* Prüfe im Untertab **🌐 Netzwerk**, ob das Gerät `connectivity_issue` meldet.
* Geräte von Drittanbietern halten sich seltener an das Zigbee-Verhalten als
  Hue-eigene. Die MAC-Adresse verrät den Hersteller.
* Ein Zwischengerät in Reichweite – eine dauerhaft eingeschaltete Lampe oder
  eine Steckdose – verbessert den Weg im Mesh spürbar.
* WLAN-Störungen lassen sich prüfen: Der Untertab **🌐 Netzwerk** zeigt den
  Zigbee-Kanal samt Frequenz. Zigbee und WLAN nutzen völlig verschiedene
  Kanalnummern; ein Vergleich der Nummern führt in die Irre, ein Vergleich der
  Frequenzen nicht.

[Weiter geht's hier](Diagnose-Troubleshooting)
