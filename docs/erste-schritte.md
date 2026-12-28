# Erste Schritte

## Das brauchen Sie

- Windows 10 oder 11 (64 Bit) mit der **WebView2-Runtime** – auf aktuellen
  Windows-Versionen ist sie vorhanden, sonst einmalig kostenlos bei Microsoft
  nachinstallieren
- einen Ordner, in den Sie schreiben dürfen (z. B. `Dokumente\MesseSync\`)
- **kein** Konto, **keine** Installation, **keine** Administratorrechte

## Herunterladen und ablegen

1. Die [Release-Seite](https://github.com/BehnamKaraj/messesync-releases/releases/latest)
   öffnen und `MesseSync-win_x64.zip` herunterladen.
2. Das ZIP in einen **eigenen Ordner** entpacken – zum Beispiel
   `Dokumente\MesseSync\`. Darin liegen zwei Dateien, die zusammengehören:
   `MesseSync-win_x64.exe` (Programm) und `resources.neu` (Oberfläche, Sprachen).
3. Optional die Demo-Daten daneben entpacken (siehe unten).

> **Bitte nicht nach `C:\Program Files`.** Dort dürfen nur Administratoren
> schreiben. MesseSync legt seine Daten neben die Programmdatei und tauscht sich
> beim Update selbst aus – in einem geschützten Ordner geht beides nicht.

## Starten

Doppelklick auf die EXE. **Windows warnt beim ersten Start** – das ist normal,
weil die Datei (noch) nicht signiert ist: **Weitere Informationen → Trotzdem
ausführen**. Der Knopf „Trotzdem ausführen“ erscheint **erst**, nachdem Sie
„Weitere Informationen“ angeklickt haben.

![Windows warnt beim ersten Start – nach „Weitere Informationen“ erscheint „Trotzdem ausführen“](img/smartscreen-2-trotzdem-ausfuehren.png)

Beim ersten Start legt MesseSync den Ordner `messesync-data` neben der
Programmdatei an – dort liegen alle Ihre Daten.

## Sprache beim ersten Start

Beim ersten Start fragt MesseSync nach der Sprache der Oberfläche – der Dialog
ist zweisprachig (Deutsch und Englisch nebeneinander) und zeigt Version und
Lizenzhinweis. Vorbelegt ist die Sprache Ihres Windows: Deutsch nur bei deutscher
Anzeigesprache, sonst Englisch. **Weiter** übernimmt die Auswahl, **Später**
startet in der vorbelegten Sprache. Das Häkchen **„Beim nächsten Start nicht mehr
fragen“** schaltet die Frage dauerhaft ab – ohne Häkchen erscheint sie beim
nächsten Start wieder. Die Sprache lässt sich jederzeit in den **Einstellungen**
ändern.

## Wo liegen meine Daten?

| Ordner / Datei | Inhalt |
| --- | --- |
| `messesync-data\` | Ihre Messen (je Jahr und Messe ein eigener Ordner), Budgetpläne, `contacts.json` (Adressbuch), `settings.json` (Einstellungen), `secrets.dat` (Zugangsdaten, unter Windows verschlüsselt), `app.log` (Protokoll) |
| `messesync-updates\` | nur während des In-App-Updates: heruntergeladene Datei, Tausch-Helfer, Rollback-Kopie – wird nach dem ersten erfolgreichen Start der neuen Version automatisch geleert |
| `messesync-backups\` | Zwischenspeicher für Hilfsprogramme (z. B. 7-Zip) |
| `LIZENZ.txt` | Lizenztext – gehört bei jeder Weitergabe dazu |
| `DRITTANBIETER-LIZENZEN.txt` | vollständige Copyright- und Lizenzhinweise der Open-Source-Komponenten |

Der komplette Ordner `messesync-data` ist Ihre Sicherung: kopieren, fertig.

## Demo-Daten ausprobieren

`MesseSync-Demo-Daten.zip` entpacken – darin liegt ein fertiger Ordner
`messesync-data` mit sechs erfundenen Messen samt Adressbuch, Checklisten und
Budgetplänen.

> **Tipp:** Fürs Ausprobieren eine **Kopie** der EXE in einen leeren Ordner legen
> und dort die Demo-Daten entpacken. So bleiben Ihre echten Daten unberührt.

## Die erste Messe anlegen

![Tabellenansicht: alle Messen des Jahres mit Status-Badges – oben die Statusleiste mit Statuszahlen, Fristen-Meldung und Jahresbudget](img/Dashboard_01.jpg)

*Nach dem ersten Start: die Tabelle mit dem gewählten Jahr, darüber die Statusleiste mit
Statuszahlen, Fristen-Meldung und Jahresbudget – rechts oben das Budget.*

1. Oben im Fenster das Jahr wählen (*Jahr wählen*).
2. Im Menü **Messen** den Eintrag **+ Neue Messe** anklicken.
3. Name, Stadt, Land und Zeitraum eintragen, Status wählen, speichern.
4. **Details** in der Zeile der Messe öffnet den
   [Messe-Dialog](messe-dialog.md) – dort hängen Kosten, Personal, Reisepositionen
   und Messekontakte an der Messe.

## Fristen im Blick

Offene Aufgaben mit Datum aus **allen** Messen des Jahres sammelt die Statusleiste über der
Tabelle: Sie meldet zum Beispiel „3 Aufgabe(n) überfällig · 5 Aufgabe(n) in den nächsten
14 Tagen“ (14 Tage ist das Fenster für „bald“). Der Knopf **Mehr …** an der Meldung öffnet
die **Fristenliste** – ebenso der Eintrag **Fristen** ganz unten im Kopfmenü **Messen**.
Die Liste zeigt Messe, Aufgabe, Fälligkeit und Restzeit, Überfälliges amber hinterlegt. Ein
Klick auf eine Aufgabe schließt die Liste und öffnet die
[Checkliste](infoblatt.md#checkliste-mit-fristen)
dieser Messe – dort wird abgehakt, danach zählt die Statusleiste sofort neu. Die Meldung
in der Statusleiste erscheint nur, wenn es offene Fristen gibt; die Liste über das Menü
**Messen → Fristen** ist immer erreichbar.

## Aktualisieren

> [!IMPORTANT]
> **Seit 0.9.10 aktualisiert sich die App selbst.** Der Update-Knopf in der
> Kopfleiste ist wieder da: Er lädt nur die `resources.neu` (ca. 7,9 MB), prüft die
> Prüfsumme und startet nach dem Austausch neu. Der Datenordner `messesync-data`
> bleibt unberührt.
>
> **Einmalig von Hand:** Versionen bis 0.9.9 tragen ihre Ressourcen noch in der EXE
> und können das kleine Update nicht einspielen. Dort einmal das ZIP von der
> [Download-Seite](https://github.com/BehnamKaraj/messesync-releases/releases/latest)
> laden, die App beenden und **beide** Dateien (`MesseSync-win_x64.exe` und
> `resources.neu`) in den Programmordner legen – danach läuft es automatisch.

![Update: MesseSync prüft selbst und zeigt, was neu ist](img/Settings_Filter_etc_04.jpg)

*Der Update-Dialog: neue Version, Neuerungen und die Datei, die geladen wird
(`MesseSync-win-resources.neu`).*

Die App prüft beim Start höchstens einmal pro Stunde. Liegt eine neue Version vor – oder ein
**nachgebessertes Paket zur selben Version** –, wird der Auslöser **System** in der Kopfleiste
blau und bekommt einen Punkt; der Update-Eintrag steht in diesem Menü. Ein Klick öffnet den
Update-Dialog:

- **Herunterladen** lädt die neue Programmdatei nach `messesync-updates\`, prüft
  die Prüfsumme und tauscht sie nach **Jetzt neu starten** aus
- die bisherige Datei wird bis zum ersten erfolgreichen Start der neuen Version als
  `resources.neu.bak` aufbewahrt (Rückweg bei Startproblemen) und danach zusammen mit
  dem Update-Ordner automatisch gelöscht
- ist der Ordner nicht beschreibbar oder fehlt die Prüfsumme, führt
  **Im Browser herunterladen** zur Release-Seite

Welches Paket installiert ist, steht im **Info-Dialog**: Version mit Build-Kennung
(z. B. `0.9.22 (Build 2026-12-27-1033)`) und die Paket-Kurzform (`Paket f992251`); der Knopf
**Version kopieren** legt beides in die Zwischenablage.

## Sichern

![Backup Verwaltung: Sicherung anlegen, wiederherstellen oder als Datei exportieren](img/Settings_Filter_etc_03.jpg)

*Backup Verwaltung: Sicherung anlegen, wiederherstellen oder als Datei exportieren.*

**Backup Verwaltung** in der Kopfleiste (Menü **System**) legt Sicherungen an (`Neues Backup`)
und stellt sie wieder her. Vor jedem Update und vor größeren Umbauten: einmal sichern.

> **Gut zu wissen:** Der Update-Knopf sitzt im Menü **System** (blau mit Punkt, sobald etwas
> wartet), das **Backup** ebenfalls – siehe [Einstellungen & Anzeige](einstellungen.md).
