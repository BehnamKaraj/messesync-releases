# Budget & Kosten

MesseSync plant Geld auf zwei Ebenen: ein **Jahresbudget** über alle Messen und je
Messe einen **Budgetplan** mit Kategorien. Die Ist-Seite kommt aus den
Kostenpositionen der Messe – Plan und Ist stehen dadurch immer nebeneinander.

## Jahresbudget

![Jahresbudget: Dach-Budget mit Puffer, verplant, Ist-Kosten, frei und Auslastung – darunter jede Messe des Jahres](img/Budget_01.jpg)

*Das Jahresbudget: Dach-Budget mit Puffer, verplant, Ist-Kosten, frei und Auslastung –
darunter jede Messe des Jahres.*

- **Dach (ohne Puffer)** ist der Betrag, den Sie im Jahr ausgeben möchten; der
  **Puffer** in Prozent ergibt den **Rahmen inkl. Puffer**
- **Verplant**, **Ist-Kosten**, **Frei** und **Auslastung** rechnen sich aus den
  Messen des Jahres
- Ein Klick auf eine Zeile öffnet den **Budgetplan dieser Messe**; abgesagte
  Messen stehen als „nicht geplant“ darin

Ist der **Firmenordner** eingeschaltet, steht über dem Jahresbudget dieselbe
Leiste wie im Adressbuch: Serverstand, **Auf dem Server sichern**, **Vom Server
holen** – damit liegen die Jahresbudgets auf mehreren Rechnern gleich. Nach dem
Holen rechnet der Dialog sofort neu. Siehe [Firmenordner](server-ablage.md).

## Budgetplan je Messe

![Budgetplan einer Messe: Kategorien mit geplanten Beträgen und den Positionen dahinter](img/Budget_02.jpg)

*Der Budgetplan der Messe: Kategorien mit geplanten Beträgen und die Positionen
dahinter.*

Den Budgetplan erreichen Sie aus dem Jahresbudget (Zeile anklicken) oder im
Messe-Dialog über **BUDGETPLAN** im Feld *Status & Budget*. Daneben steht **KI anwenden**:
Damit schlägt der KI-Assistent Kategorien, Positionen und Netto-Beträge aus den Messe-Daten
vor – übernommen wird nur auf Klick, ein vorhandener Plan erst nach Rückfrage (siehe
[KI-Assistent](ki-assistent.md)).

**Budgetplan erstellen** (die Vorlage) gibt es im Budgetplan nur, solange er leer ist.
Sobald Kategorien darin stehen – von Hand oder aus der KI –, ist der Knopf ausgeblendet;
dann bleibt **Budgetplan löschen** (rot, ganz links in der Fußzeile) und pro Kategorie
**Position hinzufügen**. Vor dem Löschen warnt ein Dialog, dass der **gesamte** Budgetplan
dieser Messe gelöscht wird – alle Kategorien und Positionen; das lässt sich nicht
rückgängig machen.

Einzelne Positionen löscht der Papierkorb an der Zeile. Unten erscheint 5 Sekunden lang
**„Gelöscht.“** mit **Rückgängig** – ein Klick setzt die Zeile an ihre alte Stelle zurück.
Gespeichert wird erst mit **Budget speichern**.

## Ist-Kosten

![Kostenaufstellung: die Ist-Kosten mit Dienstleister, Netto und Brutto, Status und Beleg](img/Budget_03.jpg)

*Kostenaufstellung: die Ist-Kosten mit Dienstleister, Netto und Brutto, Status und Beleg.*

Die tatsächlichen Kosten pflegen Sie im Messe-Dialog unter *Management → Kosten*
(**Details**). Jede Position hat Datum, Kategorie, Dienstleister, Beschreibung,
Netto- und Bruttobetrag; die Summe erscheint sofort im Feld *Kosten (Gesamt)* und
im Budget-Vergleich.
