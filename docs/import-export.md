# Import & Export

## Eine Messe weitergeben

Im Messe-Dialog am Fuß:

- **Export Messe** schreibt die komplette Messe (Stammdaten, Kosten, Personal,
  Ausstellungsstücke, Checkliste, Dokumente) in eine Datei. Die Datei trägt ein
  eigenes **Manifest** (Format, Schema-Version, Programmversion, Dateiliste, Zeitpunkt) –
  daran erkennt der Import, ob eine Datei aus einer neueren MesseSync-Version stammt.
  Der Export verändert die gespeicherte Messe **nicht**: Der Exportstand und das Manifest
  entstehen in einem Arbeitsordner (`messesync-data/_temp_export`) und werden nach dem
  Packen wieder entfernt
- **Messe senden** verschickt sie per E-Mail – dafür muss in den Einstellungen
  **E-Mail-Versand aktivieren** angekreuzt und ein SMTP-Server hinterlegt sein (sonst geht
  der Versand über das Standard-Mailprogramm). Im Empfänger-Dialog stehen Personal, Veranstalter-Kontakte
  und Adressbuch zur Auswahl; weitere E-Mail-Adressen können von Hand eingetragen und auf
  Wunsch mit einem Häkchen ins Team-Adressbuch aufgenommen werden
- **In Folgejahr kopieren** legt dieselbe Messe im nächsten Jahr neu an

## Eine Messe hereinnehmen

Beim Import erscheint zuerst eine **Vorschau** der eingelesenen Messe, bevor
irgendetwas gespeichert wird – sie zeigt alle Felder, noch ohne Wirkung auf die
vorhandenen Daten.

Gibt es die Messe bereits, zeigt der Vergleich, was passieren würde:

![Import-Vergleich: welche Bereiche neu sind – Stammdaten, Checkliste, Reise & Spesen, Messekontakte, Budget, Team-Infoblatt](img/Import_01.jpg)

*Der Import-Vergleich: welche Bereiche neu sind – Stammdaten, Checkliste, Reise & Spesen,
Messekontakte, Budget, Team-Infoblatt.*

![Import-Vergleich aufgeklappt: Feld für Feld alt gegen neu – Sie entscheiden, was übernommen wird](img/Import_02.jpg)

*Der Vergleich aufgeklappt: Feld für Feld alt gegen neu – Sie entscheiden, was übernommen
wird.*

Neben den Stammdaten zeigt der Vergleich auch die weiteren Bereiche der Messe:
**Checkliste**, **Reise & Spesen**, **Messekontakte**, **Nachbearbeitung**, **Budget**,
**Team-Infoblatt-Angaben**, **Veranstalter-Dokumente**, **Reisebelege**, **Kostenbelege**
und **Ausstellungsstück-Bilder**. Dort stehen nur die Einträge, die im Import **neu**
sind (verglichen wird der Inhalt, nicht die laufende Nummer). „Zusammenführen“ ergänzt
sie, ohne etwas Vorhandenes zu überschreiben; „Ignorieren“ lässt den Bereich unberührt.
Alles, was nicht auf „Zusammenführen“ steht, bleibt beim Import unangetastet.

Steht in der Datei das Manifest einer **neueren MesseSync-Version**, wird der Import mit
einem Hinweis abgelehnt – bitte zuerst MesseSync aktualisieren. Ältere Dateien ohne
Manifest lassen sich weiterhin importieren.

## Excel und CSV

- **Excel exportieren** im Tab *Messekontakte* schreibt die Messekontakt-Tabelle als `.xlsx`-Datei
- **Excel Export** gibt es für Personal, Ausstellungsstücke und Reise & Spesen
- **Excel/CSV importieren** im Tab *Messekontakte* liest Ausstellerlisten ein (siehe
  [Der Messe-Dialog](messe-dialog.md))

## Kalender (.ics)

**Kalender (.ics)** im Kopf-Menü **Daten** (Eintrag „Kalender (.ics)“) speichert alle
Messen des gewählten Jahres als Kalenderdatei: je Messe ein Ganztags-Termin von Start bis
Ende, dazu **Aufbau** und **Abbau**, wenn die Zeiten im Messe-Dialog gepflegt sind. Abgesagte
Messen bleiben draußen. Die Datei lässt sich in Outlook, Teams oder Google Kalender
importieren – die Termine sind Ganztags-Ereignisse; die App bleibt die Quelle (erneut
exportieren, wenn sich Daten ändern). In der kompakten Ansicht („Nur Symbole“) steht der
Eintrag genauso im Menü.

## Buchhaltungs-Paket (ZIP)

**Buchhaltung (ZIP)** im Kopf-Menü **Daten** packt für alle Messen des gewählten Jahres ein
Paket für die Buchhaltung: je Messe ein Ordner `<Datum>_<Messe>` mit

- **Kosten.csv** (Datum, Kategorie, Dienstleister, Beschreibung, Netto, Währung, MwSt,
  Brutto, Status, Beleg) und – wenn Reisekosten erfasst sind – **Reise-Spesen.csv**
  (Person, Datum, Kategorie, Betrag, Notiz, Belege),
- **Belege/** mit Kopien der Kosten-PDFs und Reisebelege (`Kosten-01_…`, `Reise-01_…`).

Die CSV-Dateien öffnen sich in Excel (Semikolon als Trennzeichen, UTF-8 mit BOM). Fehlt ein
Beleg, entsteht das Paket trotzdem – der Hinweis nennt die Zahl der kopierten Belege. Der
Eintrag steht in beiden Ansichten im Kopf-Menü **Daten**.

## Sicherung

![Backup Verwaltung: Sicherung anlegen, wiederherstellen oder als Datei exportieren](img/Settings_Filter_etc_03.jpg)

*Backup Verwaltung: Sicherung anlegen, wiederherstellen oder als Datei exportieren.*

Für das Ganze gibt es die **Backup Verwaltung** (Kopfmenü **System**) – sie sichert den
kompletten Datenordner, nicht nur eine Messe.
