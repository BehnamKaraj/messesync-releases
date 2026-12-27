# Fragen & Antworten

## „Der Programmordner ist nicht beschreibbar“

Diese Meldung kommt, wenn MesseSync seine Update-Datei nicht neben die
Programmdatei legen darf. Meist liegt die EXE dann in einem geschützten Ordner
(z. B. `C:\Program Files`) oder auf einem Laufwerk ohne Schreibrecht.

**Lösung:** Die EXE in einen eigenen Ordner verschieben (z. B.
`Dokumente\MesseSync\`) und von dort starten. Der Ordner `messesync-data` zieht
mit. Alternativ im Update-Dialog **Im Browser herunterladen** wählen und die
Programmdatei von Hand ersetzen – Ihre Daten bleiben dabei unberührt.

Seit Version 0.9.6 nennt die Meldung den betroffenen Ordner und den technischen
Grund klein darunter. Das hilft, wenn die Ursache eine Richtlinie der
Firmen-IT ist.

## Wie aktualisiere ich MesseSync?

**Seit 0.9.10 über den Knopf in der App.** Ist eine neuere Version da, färbt sich der
Update-Knopf (Download-Symbol) in der Kopfleiste blau. Ein Klick öffnet den Dialog:
Die App lädt die `MesseSync-win-resources.neu` (ca. 7,9 MB), prüft sie gegen die
SHA256-Summe aus dem Release, ersetzt die Ressourcen-Datei neben der EXE und startet
neu. Sobald die neue Oberfläche läuft, räumt MesseSync selbst auf: die Rückfallkopie
`resources.neu.bak` und der Update-Ordner `messesync-updates` werden gelöscht – es bleibt
kein alter Stand liegen. Der Datenordner `messesync-data` wird nicht angefasst – **vorher
sichern** schadet trotzdem nie.

**Einmalig von Hand** (Installationen bis 0.9.9, deren Ressourcen noch in der EXE
stecken): das ZIP von der
[Download-Seite](https://github.com/BehnamKaraj/messesync-releases/releases/latest) laden,
die App beenden, `MesseSync-win_x64.exe` **und** `resources.neu` in den Programmordner
legen und die App neu starten. Danach kommen alle weiteren Updates automatisch.

Die Prüfung läuft beim Start höchstens einmal pro Stunde (abschaltbar über
`"updateCheckEnabled": false` in `messesync-data\settings.json`). Ein fehlgeschlagener
Versuch blockiert die nächste Prüfung nicht mehr.

Liegt eine neue Version vor – oder ein **nachgebessertes Paket zur selben Version** (gleiches
Release, neu gebaute `resources.neu`) –, erscheint im Menü **System** ein blauer Auslöser mit
Punkt und in der Statusleiste die Update-Meldung: Ein Klick öffnet den Update-Dialog, darüber
lässt sich das Update in der App herunterladen, prüfen und nach einem Neustart einspielen.
Startet die neue Oberfläche nicht, bleibt die bisherige Datei als `resources.neu.bak` neben
der EXE liegen und kann von Hand zurückkopiert werden; läuft sie, entfernt MesseSync die
Sicherung und den Update-Ordner beim Start selbst.

**Welches Paket läuft?** Der **Info-Dialog** nennt unter der Version die Build-Kennung
(z. B. `0.9.21 (Build 2026-12-21-1540)`) und die Kurzform der Paket-Prüfsumme
(`Paket a3f8c12`) – der Knopf **Version kopieren** legt beides für eine Support-Anfrage in
die Zwischenablage.

## Wo liegen meine Daten, und was muss ich sichern?

Alles liegt im Ordner `messesync-data` **neben** der Programmdatei. Eine Sicherung
ist eine Kopie dieses Ordners. Bequemer: **Backup Verwaltung** in der Kopfleiste
– dort lässt sich ein Backup anlegen, wiederherstellen und exportieren.

## Bleiben meine Daten bei einem Update erhalten?

Ja. Der Datenordner `messesync-data` wird beim Update nicht angefasst. Beim Start
hält die App seinen Stand in `messesync-data\schema.json` fest
(`"schemaVersion": 2`); ist ein Ordner älter, holt sie ihn beim nächsten Start
nach und lässt dabei keine Datei liegen. Vor einem großen Versionswechsel trotzdem
**Backup Verwaltung → Neues Backup** anklicken.

## Wo liegen KI-Schlüssel und SMTP-Passwort?

Nicht in `settings.json`, sondern in der eigenen Datei `messesync-data\secrets.dat`.
Unter Windows verschlüsselt Windows (DPAPI) den Inhalt mit Ihrem Benutzerkonto – wer die
Datei kopiert, kann sie auf einem anderen Rechner nicht lesen; dort muss der Schlüssel neu
eingegeben werden. Die Backup Verwaltung lässt `secrets.dat` bewusst draußen, und auf den
Firmenordner geht sie nie. Wer den Datenordner von Hand weitergibt, sollte die Datei
vorher löschen.

## Kann ich MesseSync auf zwei Rechnern gleichzeitig nutzen?

**Nicht** gleichzeitig an denselben Daten: Es gibt keine Sperre, zwei Rechner mit
demselben Datenordner (etwa auf einem Netzlaufwerk) überschreiben sich
gegenseitig.

Sauberer Weg: pro Rechner ein eigener Datenordner, Austausch über **Export und
Import** einzelner Messen – oder der **Firmenordner**: Dort wird bewusst
gesichert und geholt, und vor jedem Überschreiben entsteht eine lokale Sicherung.
Der Firmenordner ist eine Sicherung, **kein Arbeitsplatz** – dieselben Daten also nicht
auf zwei Rechnern gleichzeitig bearbeiten.

## Muss ich im Firmennetz sein, um MesseSync zu benutzen?

Nein – die App arbeitet vollständig lokal, auch unterwegs ohne Netz. Nur der
**Firmenordner** braucht den Zugang zum Firmennetz: im Büro über das verbundene
Netzlaufwerk, unterwegs über das VPN. Fehlt die Verbindung, sagt die Firmenordner-Leiste
amber „**Server nicht erreichbar**“ und bietet **Erneut prüfen** – gesichert und
geholt wird erst, wenn das Laufwerk wieder da ist. Nichts wird dabei gelöscht.
Siehe [Firmenordner](server-ablage.md).

## Kann ich den Firmenordner in OneDrive, SharePoint oder Dropbox legen?

Nein. Der Firmenordner braucht einen Ordner auf einer **Windows-Freigabe (SMB)**, der als
**Netzlaufwerk mit Laufwerksbuchstaben** verbunden ist – mit Lese- und
Schreibrecht. Sync-Ordner ersetzen bei Konflikten Dateien und sperren sie
zwischendurch; MesseSync würde dann gegen einen halbfertigen Stand sichern. Was
außerdem nicht geht und wie man es richtig einrichtet, steht unter
[Firmenordner](server-ablage.md).

## Werden Daten ins Internet übertragen?

Nein. MesseSync arbeitet ohne Cloud und ohne Konto; es gibt keine Telemetrie.

Zwei Ausnahmen, beide nur auf Ihre Veranlassung:

- **Update-Prüfung:** Die App fragt bei GitHub nach der neuesten Version
  (abschaltbar in den Einstellungen).
- **KI-Assistent:** Nur wenn Sie ihn benutzen und eine Verbindung eingerichtet
  haben. Mit einem lokalen Modell (Ollama, LM Studio) verlassen die Daten den
  Rechner nicht – ohne eingerichtete KI lässt sich der Prompt stattdessen
  kopieren und die Antwort einfügen.

## Windows warnt beim ersten Start („SmartScreen“) – was tun?

Die Programmdatei ist **nicht signiert** – ein Zertifikat kostet jährlich Geld,
das Signieren ist eingeplant. Windows zeigt deshalb beim **ersten** Start einen
Hinweis. Das ist kein Fund und kein Virus, es ist die fehlende Unterschrift.
Zwei Klicks genügen:

**1.** Im Fenster „Der Computer wurde durch Windows geschützt“ auf
**„Weitere Informationen“** klicken.

![Windows warnt beim ersten Start – Schritt 1: Weitere Informationen](img/smartscreen-1-weitere-informationen.png)

**2.** Jetzt erscheint der Knopf **„Trotzdem ausführen“** – dort klicken.

![Windows warnt beim ersten Start – Schritt 2: Trotzdem ausführen](img/smartscreen-2-trotzdem-ausfuehren.png)

**Warum ist „Trotzdem ausführen“ nicht sofort da?** Microsoft blendet den Knopf
absichtlich erst nach dem Aufklappen ein. Wer ihn nicht findet, sucht meist an
der falschen Stelle – im ersten Bild gibt es ihn noch nicht.

**Variante 2 – „Windows hat den Start dieser App verhindert“ (blockiert):** Hier
fehlt der Link. Dann: **Rechtsklick auf die Datei → Eigenschaften → unten
„Zulassen“ ankreuzen → Übernehmen**. Danach startet die EXE normal.

**Prüfen statt vertrauen:** Die SHA256-Summe jeder Datei steht in den
Release-Notizen und im Abschnitt *Integrität* der Download-Seite.

**Variante 3 – es passiert gar nichts:** Meist fehlt dann die
**WebView2-Runtime** – siehe Seite *Erste Schritte*.

## Der Import erkennt meine Spalten nicht

Im Import-Assistenten:

1. **Kopfzeile** prüfen – sie liegt meist in Zeile 1, manchmal darunter (etwa bei
   Messelisten mit Titelzeile).
2. In der **Spaltenliste** die Häkchen setzen und rechts das Zielfeld wählen.
   Vorschläge erscheinen automatisch, lassen sich aber überschreiben.
3. Mit **nur ausgewählte** blenden Sie den Rest aus – hilfreich bei breiten
   Listen mit vielen leeren Spalten.

Zeilen ohne Name und Firma werden übersprungen; der Zähler zeigt vor dem
Übernehmen, wie viele Zeilen es betrifft.

## Ich habe versehentlich eine Messe gelöscht

Löschen entfernt die Daten sofort. Wenn eine Sicherung vorhanden ist: **Backup
Verwaltung → Wiederherstellen**. Deshalb vor großen Änderungen einmal sichern.
