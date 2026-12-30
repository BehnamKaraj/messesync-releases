# Dashboard – Liste, Karten und Kacheln

> Sie entscheiden, was Sie beim Start von MesseSync sehen: die gewohnte **Liste**
> (Tabelle oder Karten) oder ein **Dashboard** aus Kacheln, die Sie selbst
> zusammenstellen. Das Dashboard hieß bis 23.12.2026 „Startbildschirm“ – gemeint ist
> dasselbe.

![Tabellenansicht: alle Messen des Jahres mit Status-Badges – oben die Statusleiste mit Statuszahlen, Fristen-Meldung und Jahresbudget](img/Dashboard_01.jpg)

*Tabellenansicht: alle Messen des Jahres mit Status-Badges – oben die Statusleiste mit
Statuszahlen, Fristen-Meldung und Jahresbudget.*

## Die Ansicht öffnen

Im Kopf steht **rechts neben der Lupe (Suche) und den beiden Schnellzugriffen (Sanduhr =
Fristen, Kalender = Kalender-Auswahl)** das Klappmenü **Ansicht** (mit
Beschriftung wie die übrigen Menüs). Ein Klick öffnet es; darin stehen:

| Eintrag | Was er tut |
| --- | --- |
| **Tabellenansicht** | die gewohnte Tabelle aller Messen (Standard) |
| **Kartenansicht** | dieselben Messen als Karten |
| **Dashboard** | Ihre eigenen Kacheln (siehe unten) |
| **Dashboard einrichten …** | öffnet den Editor für die Kacheln |
| **Anzeige & Filter …** | die bekannten Anzeigeeinstellungen (Spalten der Tabelle, Filter, Schalter der Statusleiste, Druckoptionen) – **im Dashboard gesperrt**: der Tooltip sagt „Nur in Tabellen- und Kartenansicht aktiv“ |
| **Dark Mode** / **Light Mode** | hell/dunkel umschalten – der Text nennt, wohin der Klick führt |

Die Einträge stehen in **drei Gruppen**, getrennt durch dünne Linien: oben die drei
Ansichten (Tabellenansicht, Kartenansicht, Dashboard), darunter **Dashboard einrichten …**,
unten **Anzeige & Filter …** und Dark/Light Mode.

Ein Klick auf eine Ansicht wirkt sofort und wird gespeichert.

![Kartenansicht: dieselben Messen als Karten mit Status, Zeitraum, Halle/Stand und Budget](img/Dashboard_02.jpg)

*Kartenansicht: dieselben Messen als Karten mit Status, Zeitraum, Halle/Stand und
Budget.*

## Das Dashboard einrichten

![„Dashboard einrichten“: acht fertige Layouts, eigene Layouts und rechts die Kacheln mit Breite und Höhe](img/Dashboard_04.jpg)

*„Dashboard einrichten“: acht fertige Layouts, eigene Layouts und rechts die Kacheln mit
Breite und Höhe.*

Der Editor öffnet sich als große Arbeitsfläche mit zwei Spalten: **links „Fertige Layouts“**
(darunter **„Meine Layouts“**), **rechts „Ihre Kacheln“**. In schmalen Fenstern stehen die
Spalten untereinander.

Links stehen acht **Fertige Layouts** – jede Vorlage mit Vorschaubild, Name und einem Satz,
aus denen Sie eines anklicken können:

| Vorlage | Enthält |
| --- | --- |
| **Übersicht** | Kennzahlen, Status-Diagramm, Messen (Standard) |
| **Messen im Fokus** | Messen oben, darunter Plan & Ist und die nächsten Fristen |
| **Zahlen & Diagramme** | Kennzahlen und fünf Diagramme in vier Spalten |
| **Arbeitsplatz** | Kontakte, Fristen und Firmenordner über den Messen als Karten |
| **Alles auf einen Blick** | Kennzahlen, zwei Diagramme, Messen, Fristen, Kontakte, Firmenordner, Exponatenkatalog |
| **Katalog & Kontakte** | Exponatenkatalog, Kontakte, Fristen und Messen |
| **Budget im Blick** | Kennzahlen und drei Diagramme zu Budget und Kosten |
| **Drittel-Raster** | sechs Spalten: Kennzahlen und zwei Diagramme in Dritteln, Messen darunter |

Die Vorlage, die Ihrem aktuellen Entwurf entspricht, ist **blau hinterlegt** – so sehen Sie
sofort, welche Vorlage gerade gilt. Sobald Sie eine Kachel ändern, verschwindet die
Markierung. Die Vorlage wird in den Entwurf übernommen – Sie können danach rechts jede
Kachel einzeln verschieben, in der Breite ändern oder entfernen, bevor Sie mit
**Speichern** übernehmen.

### Meine Layouts

Unter den fertigen Layouts steht **Meine Layouts** mit Ihren **eigenen Layouts**: jede Karte
zeigt **Name und Beschreibung** (z. B. „3 Spalten · 4 Kacheln“), das Layout, das Ihrem
Entwurf entspricht, ist **blau hinterlegt**. Ein Klick übernimmt es in den Entwurf
(gespeichert wird weiterhin mit **Speichern**); der Papierkorb an der Karte löscht es.

Darunter steht das **Leere Layout** – ein großes leeres Rechteck. Ein Klick leert den
Entwurf: Sie fangen bei null an und fügen rechts unter **Kachel hinzufügen** Ihre Kacheln
zusammen.

**Eigenes Layout speichern:** Unten rechts unter **Ihre Kacheln** stehen ein Textfeld und
der Knopf **Als mein Layout speichern**. Name eintippen, Knopf drücken – das Layout liegt
sofort in `messesync-data/layouts/` (eine Datei je Layout) und erscheint links unter
**Meine Layouts**. Derselbe Name ersetzt das Layout.

Rechts sehen Sie die **Spaltenzahl** (2, 3, 4 oder 6) und jede Kachel mit:

- **Breite** – 1 bis zur Spaltenzahl (beim **Diagramm** und bei den **Kennzahlen**, dort
  mit Standard 2; die Kachel **Messen** ist immer über die ganze Breite, dort steht
  „Ganze Breite“, und die festen Kärtchen zeigen „Feste Größe: 2 × 1“),
- **Höhe** – beim **Diagramm** und bei den **Kennzahlen** 1 bis 6 Zeilen („1 Zeile“,
  „2 Zeilen“ … – dieselbe Skala wie die Breite), bei der Kachel **Messen** 2 bis 6 Zeilen,
- **Diagramm** – bei der Diagramm-Kachel die Auswahl des Diagramms,
- **Nach oben / Nach unten** – Reihenfolge ändern,
- **Kachel entfernen** – die letzte Kachel bleibt stehen,
- bei der Kachel **Messen**: **Darstellung** (Tabelle oder Karten) und **Umfang**
  (Nächste 6 / Dieses Quartal / Alle).

Darunter steht **Kachel hinzufügen** mit allen verfügbaren Kacheln. Mit **Speichern** gilt
Ihre Auswahl sofort; **Abbrechen** verwirft die Änderungen. In schmalen Fenstern ordnen sich
die Kacheln automatisch einspaltig an.

## Die Kacheln

![Dashboard mit Kacheln: Kennzahlen, Diagramm, nächste Fristen, Kontakte und die Messen-Liste – frei zusammengestellt](img/Dashboard_03.jpg)

*Dashboard mit Kacheln: Kennzahlen, Diagramm, nächste Fristen, Kontakte und die
Messen-Liste – frei zusammengestellt.*

| Kachel | Zeigt | Klick |
| --- | --- | --- |
| **Kennzahlen** | Messen gesamt / gelaufen / geplant / bestätigt, Messetage, Kontakte, Termine, Plan, Ist und freies Jahresbudget | – |
| **Diagramm** | frei wählbar: Plan & Ist je Messe, Status, Kontakte je Messe, Kosten je Kontakt, Ist-Kosten je Monat oder Jahresbudget – Sie können mehrere Diagramm-Kacheln nebeneinander legen. Die **Legende** steht unten; ist die Kachel **zwei oder mehr Zeilen hoch**, kommen die wichtigsten Zahlen als Zeile darunter („Plan: … · Ist: …“). Lange Messenamen kürzt die Achse mit „…“ (der Tooltip zeigt den ganzen Namen) | öffnet den Jahresbericht |
| **Messen** | Ihre Messen in **derselben Liste wie die Hauptansicht** (Spalten aus Ihren Anzeige-Einstellungen, Status-Badges, Wolke für Server-Messen) als Tabelle oder Karten, bündig über die ganze Breite, kommende zuerst; **Leiste** darüber mit **Suchfeld** (Name, Ort oder Kürzel) und **Umfang** (Nächste 6 · Dieses Quartal · Alle – „Dieses Quartal“ meint das laufende Quartal); Tabellenzeilen auch per Tastatur (Tab, dann Enter oder Leertaste); die Liste scrollt **in der Kachel selbst** (Kopf und Leiste bleiben stehen) | öffnet die Messe |
| **Nächste Fristen** | bis zu fünf offene Aufgaben – überfällig, heute oder „in n Tagen“; oben rechts im Kachelkopf der Knopf **Fristen aktualisieren** (nur das Symbol) | öffnet die Fristenliste |
| **Kontakte** | Adressbuch-Schnellzugriff mit Suchfeld | öffnet das Adressbuch |
| **Firmenordner** | „Vom Server offen“ und „Lokal nicht gesichert“ | öffnet die Server-Liste bzw. „Messen auf Server sichern“ |
| **Exponatenkatalog** | Produkte und Hersteller im Katalog | „Exponatenkatalog öffnen“ |

Leere Kacheln sagen freundlich, warum dort nichts steht (z. B. „Noch keine Messen im Jahr
2026“ oder „Keine Fristen in den nächsten 14 Tagen“).

## Bauteil-Regeln – die festen Größen

Jede Kachel belegt einen **festen Platz** im Raster: eine bestimmte Zahl Spalten × Zeilen.
Die Größe hängt **nie** davon ab, wie viel drin steht – bei viel Inhalt scrollt die Kachel
in sich, und Diagramme wachsen mit ihrer Kachel mit. Eine Zeile ist rund 190 px hoch.

| Kachel | Breite | Höhe | Verhalten bei viel Inhalt |
| --- | --- | --- | --- |
| **Kennzahlen** | **wählbar** 1 bis Spaltenzahl (Standard 2) | **wählbar** 1 bis 6 Zeilen (Standard 1) | Zahlenraster scrollt in der Kachel |
| **Diagramm** | wählbar 1 bis Spaltenzahl (Standard 1) | wählbar 1 bis 6 Zeilen (Standard 1) | Diagramm passt sich der Kachel an |
| **Messen** | **immer über die ganze Breite** (wie die Haupttabelle) | **wählbar** 2 bis 6 Zeilen (Standard 2) | Tabelle bzw. Karten scrollen in der Kachel |
| **Nächste Fristen** | fest 1 Spalte | fest 1 Zeile | Liste scrollt in der Kachel |
| **Kontakte** | fest 1 Spalte | fest 1 Zeile | Suche bleibt oben, Liste scrollt darunter |
| **Firmenordner** | fest 1 Spalte | fest 1 Zeile | – (zwei Zahlen) |
| **Exponatenkatalog** | fest 1 Spalte | fest 1 Zeile | – (zwei Zahlen und ein Knopf) |

Damit sind gleich hohe Kacheln garantiert, ohne dass eine lange Liste ihre Nachbarn
mitzieht. **Ein-Zeilen-Diagramme** passen in jede Zeile; ein **Zwei-Zeilen-Diagramm** steht
neben zwei einzeiligen Kacheln (Beispiel: Vorlage „Budget im Blick“). Auch die
**Kennzahlen** dürfen mehrere Zeilen hoch (und seit 23.12.2026 auch breiter) werden; so
passen mehr Zahlen nebeneinander, ohne dass die Kachel zu hoch wird.

**Das Zahlenraster der Kennzahlen richtet sich nach der Kachelbreite:** eine Spalte →
die Zahlen stehen untereinander, zwei → zwei Spalten, drei → drei, ab vier → vier Spalten
nebeneinander (in schmalen Fenstern so viele, wie hineinpassen). **Rot** stehen „Ist“ über
Plan und ein negatives „Jahresbudget frei“ – dieselbe Warnfarbe wie an anderen Stellen der
App; fehlt eine Vergleichszahl (kein Plan), bleibt alles neutral.

**Sechs Spalten (seit 23.12.2026):** Das Raster kennt 2, 3, 4 oder **6** Spalten, und für
die Kachelhöhe gilt dieselbe Skala **1 bis 6** wie für die Breite. In sechs Spalten passen
drei Kacheln nebeneinander, die je ein Drittel belegen (Vorlage „Drittel-Raster“). Ist eine
Kachel breiter gewählt, als das Raster hergibt, nimmt sie alle Spalten; in schmalen Fenstern
steht ohnehin jede Kachel in einer eigenen Zeile.

**Klickbar heißt sichtbar:** Jede Fläche, die auf Klick reagiert, zeigt das beim Überfahren
mit der Maus – hellere Fläche, dunklerer Rand, leichter Schatten. Das gilt für die Zeilen der
Fristen- und Kontaktlisten, die Messen-Karten und die beiden Felder der Firmenordner-Kachel.
Die **Exponatenkatalog-Kachel** ist als Ganzes klickbar: ein Klick irgendwo darauf öffnet den
Katalog. Kacheln ohne Klickziel (Kennzahlen) reagieren bewusst nicht.

## Fristen im Blick

![Fristen: alle offenen Aufgaben des Jahres mit Messe, Fälligkeit und Restzeit](img/Dashboard_05.jpg)

*Fristen: alle offenen Aufgaben des Jahres mit Messe, Fälligkeit und Restzeit.*

Die Kachel **Nächste Fristen** zeigt bis zu fünf offene Aufgaben. Die vollständige Liste
öffnet sich per Klick auf die Kachel – oder immer über **Messen → Fristen** (ganz unten im
Menü). Steht etwas an, meldet es auch die Statusleiste über der Tabelle
(„3 Aufgabe(n) überfällig · 5 Aufgabe(n) in den nächsten 14 Tagen“) mit dem Knopf
**Mehr …**. Ein Klick auf eine Zeile öffnet die [Checkliste](infoblatt.md#checkliste-mit-fristen)
der Messe – dort wird abgehakt, danach zählt die Liste sofort neu.

Oben rechts im Kachelkopf sitzt der Knopf **Fristen aktualisieren** (nur das Symbol, der
Tooltip nennt den Namen): Er liest die Checklisten der Messen neu, die Kachel zeigt sofort
den neuen Stand und die Meldung in der Statusleiste zieht mit. Praktisch, wenn Sie gerade in
einer Messe eine Aufgabe abgehakt haben und der Startbildschirm offen geblieben ist.

## Gut zu wissen

- **Ihre Einstellungen bleiben bei Ihnen:** Layout und Kacheln stehen in `settings.json`
  (Schlüssel `startLayout`) – Backup und Einstellungs-Export nehmen sie automatisch mit.
  Ihre **eigenen Layouts** liegen im Ordner `messesync-data/layouts/` (eine Datei je
  Layout) und wandern mit Backup und Wiederherstellung ebenfalls mit.
- **Nichts geht verloren:** Ohne eigene Wahl bleibt es bei der Liste mit Tabelle oder
  Karten, genau wie bisher. Tabelle/Karten und Dashboard wechseln Sie jederzeit über
  das Menü **Ansicht**.
- **Jahreswechsel:** Wechseln Sie oben das Jahr, laden die Kacheln still die Daten des neuen
  Jahres – Kennzahlen und Diagramme kommen aus demselben Rechenwerk wie der Jahresbericht.
