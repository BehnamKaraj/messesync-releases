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

Steht eine neue Version bereit, erscheint in der Kopfleiste ein blauer Knopf.
Darüber lässt sich das Update direkt in der App herunterladen, prüfen und nach
einem Neustart einspielen. Der bisherige Stand bleibt als Rollback-Kopie im
Ordner `messesync-updates`.

Ohne Update-Knopf ist die App aktuell – geprüft wird höchstens einmal pro Tag.

## Wo liegen meine Daten, und was muss ich sichern?

Alles liegt im Ordner `messesync-data` **neben** der Programmdatei. Eine Sicherung
ist eine Kopie dieses Ordners. Bequemer: **Backup Verwaltung** in der Kopfleiste
– dort lässt sich ein Backup anlegen, wiederherstellen und exportieren.

## Kann ich MesseSync auf zwei Rechnern gleichzeitig nutzen?

Es gibt keinen Server und keine Sperre, deshalb **nicht** gleichzeitig. Zwei
Rechner mit demselben Datenordner (etwa auf einem Netzlaufwerk) überschreiben
sich gegenseitig.

Sauberer Weg: pro Rechner ein eigener Datenordner, Austausch über **Export und
Import** einzelner Messen – oder eine Sicherung hinüberkopieren, wenn nur einer
arbeitet.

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
