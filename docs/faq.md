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

**Derzeit manuell.** Die Update-Prüfung in der App ist **vorübergehend abgeschaltet**
(12.12.2026): Es gibt keinen Update-Knopf, und die App fragt nicht nach neuen Versionen. Grund:
Die Prüfung hing an einer Tages-Bremse, dadurch wurde eine neue Version erst am nächsten Tag
sichtbar (und ein fehlgeschlagener Versuch zählte wie ein erfolgreicher).

So geht es jetzt: die neue `MesseSync-win_x64.exe` von der
[Download-Seite](https://github.com/BehnamKaraj/messesync-releases/releases/latest) laden, die
App beenden, die alte Datei ersetzen, App starten. Der Datenordner `messesync-data` bleibt
unberührt – **vorher sichern** schadet trotzdem nie.

Sobald die Prüfung wieder eingeschaltet ist, erscheint bei einer neuen Version ein blauer Knopf
in der Kopfleiste: darüber lässt sich das Update in der App herunterladen, prüfen und nach einem
Neustart einspielen. Der bisherige Stand bleibt als Rollback-Kopie im Ordner
`messesync-updates`.

## Wo liegen meine Daten, und was muss ich sichern?

Alles liegt im Ordner `messesync-data` **neben** der Programmdatei. Eine Sicherung
ist eine Kopie dieses Ordners. Bequemer: **Backup Verwaltung** in der Kopfleiste
– dort lässt sich ein Backup anlegen, wiederherstellen und exportieren.

## Kann ich MesseSync auf zwei Rechnern gleichzeitig nutzen?

**Nicht** gleichzeitig an denselben Daten: Es gibt keine Sperre, zwei Rechner mit
demselben Datenordner (etwa auf einem Netzlaufwerk) überschreiben sich
gegenseitig.

Sauberer Weg: pro Rechner ein eigener Datenordner, Austausch über **Export und
Import** einzelner Messen – oder die **Server-Ablage**: Dort wird bewusst
gesichert und geholt, und vor jedem Überschreiben entsteht eine lokale Sicherung.
Die Ablage ist eine Sicherung, **kein Arbeitsplatz** – dieselben Daten also nicht
auf zwei Rechnern gleichzeitig bearbeiten.

## Muss ich im Firmennetz sein, um MesseSync zu benutzen?

Nein – die App arbeitet vollständig lokal, auch unterwegs ohne Netz. Nur die
**Server-Ablage** braucht den Zugang zum Firmennetz: im Büro über das verbundene
Netzlaufwerk, unterwegs über das VPN. Fehlt die Verbindung, sagt die Ablage-Leiste
amber „**Server nicht erreichbar**“ und bietet **Erneut prüfen** – gesichert und
geholt wird erst, wenn das Laufwerk wieder da ist. Nichts wird dabei gelöscht.
Siehe [Server-Ablage](server-ablage.md).

## Kann ich die Server-Ablage in OneDrive, SharePoint oder Dropbox legen?

Nein. Die Ablage braucht einen Ordner auf einer **Windows-Freigabe (SMB)**, der als
**Netzlaufwerk mit Laufwerksbuchstaben** verbunden ist – mit Lese- und
Schreibrecht. Sync-Ordner ersetzen bei Konflikten Dateien und sperren sie
zwischendurch; MesseSync würde dann gegen einen halbfertigen Stand sichern. Was
außerdem nicht geht und wie man es richtig einrichtet, steht unter
[Server-Ablage](server-ablage.md).

## Werden Daten ins Internet übertragen?

Nein. MesseSync arbeitet ohne Cloud und ohne Konto; es gibt keine Telemetrie.

Zwei Ausnahmen, beide nur auf Ihre Veranlassung:

- **Update-Prüfung:** Die App fragt bei GitHub nach der neuesten Version
  (abschaltbar in den Einstellungen).
- **KI-Assistent:** Nur wenn Sie ihn benutzen und eine Verbindung eingerichtet
  haben. Mit einem lokalen Modell (Ollama, LM Studio) verlassen die Daten den
  Rechner nicht – ohne eingerichtete KI lässt sich der Prompt stattdessen
  kopieren und die Antwort einfügen.

## Warum warnt Windows beim Start („SmartScreen“)?

Die Programmdatei ist noch nicht signiert (Code-Signing folgt). Windows zeigt
deshalb beim ersten Start eine Warnung: **Weitere Informationen → Trotzdem
ausführen**. Die Prüfsumme der Datei steht in den Release-Notizen, damit Sie sie
vergleichen können.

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
