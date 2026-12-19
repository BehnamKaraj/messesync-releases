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
irgendetwas gespeichert wird:

![Import-Vorschau einer Messe](img/import.png)

*Die Import-Vorschau: die eingelesene Messe mit allen Feldern, noch ohne Wirkung
auf die vorhandenen Daten.*

Gibt es die Messe bereits, zeigt der Vergleich, was passieren würde:

![Import-Vergleich mit neuen, geänderten und gleichen Einträgen](img/import-vergleich.png)

*Der Vergleich trennt neue von geänderten und gleichen Einträgen – Sie
entscheiden, was übernommen wird.*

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

## Sicherung

Für das Ganze gibt es die **Backup Verwaltung** im Hauptfenster – sie sichert den
kompletten Datenordner, nicht nur eine Messe.
