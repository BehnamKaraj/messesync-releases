# Erste Schritte

## Das brauchen Sie

- Windows 10 oder 11 (64 Bit) mit der **WebView2-Runtime** – auf aktuellen
  Windows-Versionen ist sie vorhanden, sonst einmalig kostenlos bei Microsoft
  nachinstallieren
- einen Ordner, in den Sie schreiben dürfen (z. B. `Dokumente\MesseSync\`)
- **kein** Konto, **keine** Installation, **keine** Administratorrechte

## Herunterladen und ablegen

1. Die [Release-Seite](https://github.com/BehnamKaraj/messesync-releases/releases/latest)
   öffnen und `MesseSync-win_x64.exe` herunterladen.
2. Die Datei in einen **eigenen Ordner** verschieben – zum Beispiel
   `Dokumente\MesseSync\MesseSync-win_x64.exe`.
3. Optional die Demo-Daten daneben entpacken (siehe unten).

> **Bitte nicht nach `C:\Program Files`.** Dort dürfen nur Administratoren
> schreiben. MesseSync legt seine Daten neben die Programmdatei und tauscht sich
> beim Update selbst aus – in einem geschützten Ordner geht beides nicht.

## Starten

Doppelklick auf die EXE. Windows zeigt beim ersten Start eventuell den
SmartScreen-Hinweis, weil die Datei (noch) nicht signiert ist:
**Weitere Informationen → Trotzdem ausführen**.

Beim ersten Start legt MesseSync den Ordner `messesync-data` neben der
Programmdatei an – dort liegen alle Ihre Daten.

## Wo liegen meine Daten?

| Ordner / Datei | Inhalt |
| --- | --- |
| `messesync-data\` | Ihre Messen (je Jahr und Messe ein eigener Ordner), Budgetpläne, `contacts.json` (Adressbuch), `settings.json` (Einstellungen), `app.log` (Protokoll) |
| `messesync-updates\` | nur beim In-App-Update: heruntergeladene Datei, Tausch-Helfer, Rollback-Kopie |
| `messesync-backups\` | Zwischenspeicher für Hilfsprogramme (z. B. 7-Zip) |
| `LIZENZ.txt` | Lizenztext – gehört bei jeder Weitergabe dazu |

Der komplette Ordner `messesync-data` ist Ihre Sicherung: kopieren, fertig.

## Demo-Daten ausprobieren

`MesseSync-Demo-Daten.zip` entpacken – darin liegt ein fertiger Ordner
`messesync-data` mit sechs erfundenen Messen samt Adressbuch, Checklisten und
Budgetplänen.

> **Tipp:** Fürs Ausprobieren eine **Kopie** der EXE in einen leeren Ordner legen
> und dort die Demo-Daten entpacken. So bleiben Ihre echten Daten unberührt.

## Die erste Messe anlegen

![Hauptfenster mit fünf Messen für 2027](img/hauptfenster.png)

*Nach dem ersten Start: die Tabelle mit dem gewählten Jahr, die Symbolleiste
darüber und rechts oben Gesamtsumme und Jahresbudget.*

1. Oben im Fenster das Jahr wählen (*Jahr wählen*).
2. In der Symbolleiste **Neue Messe** anklicken.
3. Name, Stadt, Land und Zeitraum eintragen, Status wählen, speichern.
4. **Details** in der Zeile der Messe öffnet den
   [Messe-Dialog](messe-dialog.md) – dort hängen Kosten, Personal, Reisepositionen
   und Leads an der Messe.

## Aktualisieren

> [!IMPORTANT]
> **Die Update-Prüfung in der App ist vorübergehend abgeschaltet (12.12.2026).**
> In der Kopfleiste gibt es **keinen Update-Knopf** und keine automatische
> Prüfung. Grund: Die Prüfung hing an einer Tages-Bremse – eine neue Version
> wurde dadurch erst am nächsten Tag sichtbar.
>
> **So aktualisieren Sie jetzt:** neue `MesseSync-win_x64.exe` von der
> [Download-Seite](https://github.com/BehnamKaraj/messesync-releases/releases/latest)
> laden, die App beenden und die alte Datei ersetzen. Der Datenordner
> `messesync-data` bleibt unberührt.

![Update-Dialog mit verfügbarer Version und Neuerungen](img/update.png)

*Der Update-Dialog (sobald die Prüfung wieder eingeschaltet ist): neue Version, Neuerungen
und die Datei, die geladen wird.*

Wenn die Prüfung wieder an ist, erscheint bei einer neuen Version in der Kopfleiste ein blauer
Update-Knopf. Ein Klick öffnet den Update-Dialog:

- **Herunterladen** lädt die neue Programmdatei nach `messesync-updates\`, prüft
  die Prüfsumme und tauscht sie nach **Jetzt neu starten** aus
- die bisherige Datei bleibt als Rollback-Kopie liegen
- ist der Ordner nicht beschreibbar oder fehlt die Prüfsumme, führt
  **Im Browser herunterladen** zur Release-Seite

## Sichern

![Backup Verwaltung mit Liste der Sicherungen](img/backup-verwaltung.png)

*Backup Verwaltung: Sicherung anlegen, wiederherstellen oder als Datei exportieren.*

**Backup Verwaltung** in der Kopfleiste legt Sicherungen an (`Neues Backup`) und
stellt sie wieder her. Vor jedem Update und vor größeren Umbauten: einmal
sichern.
