# Team-Infoblatt & Exponatenkatalog

Beides sind Nachschlagewerke, die einmal gepflegt und dann je Messe genutzt
werden.

## Team-Infoblatt

Das Team-Infoblatt öffnen Sie im Messe-Dialog im Bereich *Management*
über den Knopf **Team-Infoblatt**. Es gehört zur Messe, wird also je Messe
gefüllt, und lässt sich als PDF ausgeben – so hat das Team am Stand ein Blatt
statt zehn Zurufe.

Die Zeile **Team-Infoblatt** trägt ein Häkchen wie die Checkliste. Solange nichts
gespeichert ist, heißt der Knopf **Erstellen**; sobald ein Dokument oder ein übernommenes
Vorwort vorliegt, **Bearbeiten**. Daneben steht **KI anwenden**: Damit schreibt der
KI-Assistent das **Vorwort** (Deutsch und Englisch) aus Messe, Zeitraum und Team; die
Übernahme ersetzt nur die Vorwort-Stelle, alles andere bleibt unverändert (siehe
[KI-Assistent](ki-assistent.md)).

![Das Team-Infoblatt mit dem zweisprachigen Aufbau](img/staffguide.png)

*Das Team-Infoblatt mit den Daten aus der Messe: Vorwort, Eckdaten, Unterkunft,
Anreise und Kontakte, zweisprachig angelegt. Der Hinweis nennt, welche Angaben
noch von Hand einzutragen sind.*

Der Dialog hat **zwei Tabs** – **Eckdaten** (Standard) und **Editor**. Beide zeigen
dieselben Daten, nur unterschiedlich aufbereitet – wie die Tab-Leisten der anderen
Dialoge. Er startet immer im Tab **Eckdaten**:

### Eckdaten (Standard) – das Formular

- **Grunddaten aus der Messe:** Messename, Zeitraum, Halle und Stand, Öffnungszeiten,
  **Booth Captain** (aus der Rolle „Standleitung“) und die Kontakt-Tabelle kommen
  automatisch aus der Messe.
- **Hotel, Anreise, Ausstellerausweise:** das Formular für alles, was nicht in der
  Messe steht (Hotelname, Adresse, Telefon, Check-in/Check-out, Besonderheiten;
  Auto, Zug, Bus; Ausweise). Leer lassen ist okay – fehlende Angaben bleiben als
  Platzhalter im Dokument. Einmal eingetragen, gelten sie auch beim Kopieren der
  Messe ins nächste Jahr.
- **Weiter zum Editor** (Fuß): speichert die Angaben und wechselt in den Editor;
  dort landen sie im Dokument.

Der frühere eigene Dialog **Messeangaben** ist in diesem Tab aufgegangen – ein
Dialog weniger.

### Editor (für Profis)

Der Editor bietet die volle Kontrolle über Text, Überschriften, Listen, Tabellen
und Bilder:

- **Werkzeugleiste oben:** **Löschen** (wenn ein Dokument existiert).
- **Fuß:** **Abbrechen**, **PDF erstellen** und **Speichern**.
- Der Editor ist **sofort gefüllt**: Ist noch kein Dokument gespeichert, baut er
  den Entwurf automatisch aus den Messe-Daten und den Angaben aus dem Tab
  **Eckdaten** – ein eigener „Mit Daten füllen“-Knopf ist nicht nötig.
- **Synchron:** Ändert man später eine Angabe im Tab **Eckdaten**, werden beim
  Wechsel in den Editor nur die betroffenen Werte (bzw. Platzhalter) im Dokument
  ersetzt – eigene Texte und Formatierungen bleiben erhalten.
- **Bilder:** einfügen über die Werkzeugleiste; ein Klick auf ein Bild zeigt einen
  **Ziehrahmen** für die Größe. Die Breite bleibt gespeichert und kommt im PDF an.

Die Vorlage ist **zweisprachig**: jeder Abschnitt steht auf Deutsch, die englische
Entsprechung direkt darunter. Die Reihenfolge: Vorwort & Vision, Eckdaten der Messe,
Unterkunft, Anreise & Transfer, Wichtige Kontakte.

Aus der Messe kommen Messename, Jahr, Gelände und Adresse, Zeitraum (ausgeschrieben,
z. B. „Dienstag, 3. November bis Freitag, 6. November 2026“), Halle und Stand,
Öffnungszeiten, der Booth Captain und die Kontakt-Tabelle; was fehlt, steht als
Platzhalter im Text und wird in der Hinweiszeile unter der Info-Leiste genannt.

![Der Tab „Eckdaten“ mit Grunddaten und Formular](img/staffguide-messeangaben.png)

*Der Tab „Eckdaten“: Grunddaten aus der Messe und das Formular für Hotel, Anreise
und Ausweise (früher ein eigener Dialog „Messeangaben“).*

### Platzhalter, Seiten und Drucken

Offene Angaben stehen als `[Hotelname / Hotel name]` im Text – sie zeigen, was
noch fehlt, statt es zu verstecken. **PDF erstellen** gibt das Dokument mit Logo aus.

Das PDF beginnt mit einer **Titel-Seite** (Messename, Untertitel, Bild) und gibt
danach jedem Abschnitt eine **eigene Seite**. Auf jeder Seite stehen das
**MesseSync-Logo** oben rechts und eine feine Trennlinie darunter; die Seitenränder
sind im Team-Infoblatt etwas großzügiger als in den anderen PDF-Ausgaben. Im Editor
trägt der Titel ganz oben den nicht druckbaren Hinweis **„⤓ Deckblatt“**; über jeder
Abschnitts-Überschrift steht **„⤓ Neue PDF-Seite · Seite 1“**, **„… Seite 2“** usw.:
jede weitere Überschrift 1 beginnt im PDF eine neue Seite – auch eine selbst
eingefügte. Formatierung, Tabellen und Bilder werden übernommen.

## Exponatenkatalog

![Exponatenkatalog mit Produktkarten](img/produktkatalog.png)

*Der Exponatenkatalog: Produkte mit Hersteller, Beschreibung und Bild – die Quelle
für Ausstellungsstücke.*

Der **Exponatenkatalog** ist Ihr zentraler Produkt-Pool (Masterdaten) – bewusst getrennt von den
**Ausstellungsstücken**, die für eine Messe ausgewählt werden. Er liegt im Hauptfenster und gilt für
alle Messen. Aus ihm übernehmen Sie Ausstellungsstücke über den Tab *Katalog durchsuchen* in der
Liste der Ausstellungsstücke – inklusive Bild, Maßen und Artikelnummer.

Bei eingeschaltetem **Firmenordner** steht oben im Katalog die Leiste mit dem
Serverstand und den Knöpfen **Auf dem Server sichern** und **Vom Server holen** –
so pflegt das Team denselben Katalog. Nach dem Holen zeigt die Tabelle sofort den
geholten Stand. Siehe [Firmenordner](server-ablage.md).
