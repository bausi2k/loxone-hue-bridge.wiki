# Integration in Loxone

Du hast zwei Möglichkeiten: Den komfortablen Import (empfohlen) oder die manuelle Einrichtung.

## Variante A: Smart Import (Empfohlen) 🏆

1.  Öffne das **Dashboard** (Hauptansicht).
2.  Klicke rechts oben bei der Liste "Aktiv" auf den Button **"📥 XML Exportieren"**.
3.  Wähle im Popup die gewünschten Geräte aus (oder "Alles markieren").
4.  Klicke auf **"Exportieren"**.
    * Bist du im Tab **💡 Lichter**, erhältst du `lox_outputs.xml`.
    * Bist du im Tab **📡 Sensoren** oder **🔘 Schalter**, erhältst du `lox_inputs.xml`.

**In Loxone Config:**
1.  Gehe zum Reiter **Miniserver** -> **Gerätevorlagen** -> **Vorlage importieren**.
2.  Importiere die XML-Dateien.
3.  Erstelle nun unter "Virtuelle Ausgänge" bzw. "Virtuelle UDP Eingänge" ein neues Gerät aus der Vorlage (**Vordefinierte Geräte** im Menüband).

---

## Variante B: Manuelle Einrichtung

### Lichter steuern (Virtueller Ausgang)
Adresse: `http://<IP-DER-BRIDGE>:8555`

| Befehl | Syntax | Beschreibung |
|---|---|---|
| Ein/Aus | `/name/1` bzw. `/name/0` | Schaltet hart. |
| Dimmen | `/name/<v>` | Werte 2-100%. |
| Warmweiß | `/name/<v>` | Nutzt Loxone Smart Actuator Logik (z.B. `201002700`). |
| Farbe | `/name/<v>` | Nutzt Loxone RGB Logik. |

**⚠️ WICHTIG: Analogmerker verwenden!**
Verbinde den Ausgang deines Lichtbausteins **immer** zuerst mit einem **Analogmerker** und diesen dann mit dem Virtuellen Ausgangsbefehl.

---

### Sensoren empfangen (Virtueller UDP Eingang)
Empfangsport: `7000` (oder dein eingestellter Port).

Die Befehlserkennung folgt dem Muster: `hue.<dein_name>.<typ> \v`

| Typ | Befehl | Werte |
|---|---|---|
| **Bewegung** | `hue.flur.motion \v` | 1 (Bewegung), 0 (Keine) |
| **Kontakt** | `hue.tuer.contact \v` | 1 (Offen), 0 (Zu) |
| **Helligkeit** | `hue.flur.lux \v` | Lux-Wert |
| **Temperatur** | `hue.flur.temp \v` | Grad Celsius |
| **Taster** | `hue.taster.button \v` | `short_release`, `long_press` |

```

---

### 5. `Diagnose-Troubleshooting.md` (Logs Update)

*Änderungen:* Hinweis auf die neue Log-Suche und SQLite.

