# Jahresbericht – das Messejahr in Zahlen

**Messen → Jahresbericht** fasst das ganze Messejahr in einem Dialog zusammen: Kennzahlen,
sechs Diagramme und eine Messauswahl per Häkchen. Der Bericht **liest nur** – er ändert
keine Daten – und lässt sich als PDF ausgeben.

![Jahresbericht: Kennzahlen und sechs Diagramme – links die Auswahl der Messen, hier das Diagramm „Plan & Ist“](img/Bericht_01.jpg)

*Jahresbericht: Kennzahlen und sechs Diagramme – links die Auswahl der Messen, hier das
Diagramm „Plan & Ist“.*

## Der Kopf: Kennzahlen und Auswahl

Oben sagt eine Zeile, wo das Jahr steht – zum Beispiel „4 von 6 Messen gelaufen ·
1 abgesagt · 2 geplant“, dazu „1 läuft gerade“ und „davon 2 bestätigt“, wenn es zutrifft.
Darunter stehen die Kennzahlen (Messen, Messetage, Kontakte, Termine, Plan, Ist,
Abweichung, Kosten je Kontakt, Dach, verplant, frei, Auslastung). Fehlt eine Größe, steht
dort „–“ – nie eine erfundene Null.

Links in der Häkchen-Leiste **Messen im Bericht** steht **Alle** und je Messe ein Häkchen;
der Zähler nennt „n von m Messen“. Jede Änderung rechnet Kennzahlen und Diagramme sofort
neu. Ohne Häkchen sagt der Dialog, dass oben mindestens eine Messe angehakt sein muss.

Gibt es Messen mit **Kampagnen Nr.**, steht daneben das Auswahlfeld **Kampagne**
(„Alle Kampagnen" plus jede vergebene Nummer, 0.9.24). Mit einer Kampagne zeigt der
Bericht nur deren Messen – die Messe-Auswahl folgt ihr, Kennzahlen und Diagramme rechnen
sich neu, und im PDF steht die Kampagne im Titel („Jahresbericht 2026 – Kampagne M-100").
Die Kampagnen Nr. vergeben Sie im Messe-Dialog unter *Stammdaten*.

## Die sechs Diagramme

| Reiter | Diagramm | Was es zeigt |
| --- | --- | --- |
| **Plan & Ist** | Balken je Messe | Budgetplan und Ist-Kosten nebeneinander |
| **Status** | Ring | Gelaufen · Läuft gerade · Abgesagt · **Bestätigt** · Geplant |
| **Kontakte** | gestapelte Balken | Kontakte je Messe, geteilt nach Qualität A, B und C |
| **Kosten je Kontakt** | Balken | welche Messe am teuersten war |
| **Monate** | Linie | Ist-Kosten je Monat |
| **Jahresbudget** | waagerechte Balken | verplant und frei |

Neben jedem Diagramm steht die **Info-Spalte** mit den wichtigsten Zahlen und einem
Farbpunkt je Reihe. Die Zahlen kommen aus demselben Rechenwerk wie die Tabelle und die
Kacheln des [Dashboards](dashboard.md).

![Jahresbericht – Status der Messen, inklusive der bestätigten](img/Bericht_02.jpg)

*Jahresbericht – Status der Messen, inklusive der bestätigten.*

![Jahresbericht – Kontakte je Messe, geteilt nach Qualität A, B und C](img/Bericht_03.jpg)

*Jahresbericht – Kontakte je Messe, geteilt nach Qualität A, B und C.*

![Jahresbericht – Kosten je Kontakt: zeigt, welche Messe am teuersten war](img/Bericht_04.jpg)

*Jahresbericht – Kosten je Kontakt: zeigt, welche Messe am teuersten war.*

![Jahresbericht – Ist-Kosten je Monat](img/Bericht_05.jpg)

*Jahresbericht – Ist-Kosten je Monat.*

![Jahresbericht – Jahresbudget: verplant und frei auf einen Blick](img/Bericht_06.jpg)

*Jahresbericht – Jahresbudget: verplant und frei auf einen Blick.*

## Als PDF

Im Fuß steht **PDF erstellen**. Das PDF hat das Format der übrigen Drucke (A4 quer) und
bekommt **je Diagramm eine eigene Seite**; davor stehen Titel, Kopfzeile und die
Kennzahlen. Was hinein soll, haken Sie vorher an – **Kennzahlen** und **Diagramme**.
Jede Seite trägt denselben Seitenkopf: Titel links, Ihr **eigenes Logo** rechts (siehe
[Einstellungen](einstellungen.md)), darunter eine feine Linie und rechtsbündig „by“ mit
dem MesseSync-Logo.

## Status: so wird gezählt

- **Abgesagt** gewinnt immer – auch nach dem Termin
- **Gelaufen**: das Ende liegt vor heute
- **Läuft gerade**: heute liegt zwischen Start und Ende
- sonst **Geplant**

**Bestätigt** ist keine eigene Kategorie neben „Geplant“, sondern eine **Teilmenge**
davon: die geplanten Messen mit Häkchen. Deshalb bleibt die Summe der Segmente die Zahl
der Messen.

## Gut zu wissen

- **Nichts wird verändert:** Der Jahresbericht liest die Daten der Messen (Kosten, Budget,
  Kontakte, Reise, Checkliste) und schreibt nichts
- **Ohne Messen im Jahr** steht dort ein Satz, was hier erscheinen wird, und der Weg
  dahin (Jahr hinzufügen oder eine Messe anlegen)
- Ein **Berichtstext mit KI** ist noch nicht eingebaut – der Dialog hat heute bewusst
  keinen KI-Knopf
