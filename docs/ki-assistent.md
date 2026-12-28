# KI-Assistent

Der KI-Assistent ist **optional und standardmäßig aus**. Ohne Einrichtung
funktioniert MesseSync vollständig – der Assistent ist eine Arbeitserleichterung,
keine Voraussetzung.

**Stand (0.9.18):** Aktiv sind die drei Tabs **„Messen finden“**,
**„Verbindung“** und **„Meine Prompts“** – je nach Knopf sind nur bestimmte zu sehen
(siehe unten). Die **Vorlagen** liegen als Galerie innerhalb von „Meine Prompts“.

**Welche Tabs Sie sehen, hängt vom Knopf ab:** **KI Einstellungen** in der Kopfleiste
(das KI-Symbol, Tooltip „KI Einstellungen“) öffnet nur **Verbindung** und **Meine Prompts**
(dort schalten Sie die KI ein).
**Mit KI Messen finden** – im Kopf-Menü **Messen** direkt unter **+ Neue Messe** (in beiden
Ansichten) und im Leerzustand der Startseite – öffnet denselben Dialog nur mit dem Tab
**„Messen finden“**.

**KI aus heißt: KI-Knöpfe grau.** Solange die KI nicht eingeschaltet (oder unvollständig
eingerichtet) ist, sind **alle** KI-Aktionen gesperrt: **Mit KI Messen finden**, die vier
KI-Knöpfe im Messe-Dialog (Team-Infoblatt, Checkliste, Status & Budget, „Mail entwerfen“),
**KI anwenden** im Tab „Reise & Spesen“ und der Sparkle-Knopf in der Messekontakt-Liste
(„Nachfass-Mail entwerfen“).
Der KI-Knopf in der Kopfleiste bleibt bedienbar – sonst käme man nicht mehr an die
Verbindung. Nach dem Speichern der Verbindung werden alle Knöpfe sofort neu bewertet.

## Verbindung einrichten

![KI-Verbindung: Anbieter, Modell und Schlüssel – lokal über Ollama oder LM Studio oder mit eigenem Schlüssel](img/KI_01.jpg)

*Der Tab „Verbindung“: Anbieter wählen, Base-URL und Modell eintragen, Schlüssel
hinterlegen – dann „Verbindung testen“.*

- **KI-Funktionen aktivieren** schaltet den Assistenten ein; solange das Häkchen
  fehlt, sendet die App keine Anfragen
- **Anbieter** wählen Sie aus den Voreinstellungen (lokale Modelle über Ollama
  oder LM Studio, oder ein Anbieter mit eigenem Schlüssel)
- Der **Schlüssel** wird zusammen mit dem SMTP-Passwort in `messesync-data/secrets.dat`
  abgelegt und unter Windows mit Ihrem Windows-Benutzerkonto verschlüsselt (DPAPI) – die
  Datei ist aus der Backup Verwaltung ausgeschlossen und geht nie auf den Firmenordner.
  Auf einem anderen Rechner oder Windows-Benutzer muss der Schlüssel neu eingegeben
  werden. Auf Rechnern, die geteilt werden, ist ein lokales Modell trotzdem die ruhigere
  Wahl

## Meine Prompts (mit Vorlagen)

![Meine Prompts: eigene Prompts mit Platzhaltern für Messe, Jahr und Stadt](img/KI_02.jpg)

*Eigene Prompts: einmal formuliert, mit Platzhaltern für Messe, Jahr und Stadt.*

Im Tab **„Meine Prompts“** lassen sich eigene Prompts anlegen, bearbeiten und
löschen. Unter **„Prompt anwenden“** wird eine Messe und optional ein
Messekontakt gewählt; die Platzhalter werden mit den echten Daten gefüllt und
in der Vorschau angezeigt. Der gefüllte Prompt lässt sich kopieren oder direkt
an die KI senden.

Nach dem Lauf öffnet sich ein **kleines Ergebnis-Fenster**. Dort lässt sich die
Antwort kopieren, als E-Mail im Mailprogramm öffnen oder – bei
Checklisten-Prompts – als einzeilige Aufgaben in die Checkliste der Messe
übernehmen.

In der Messekontakt-Liste gibt es je Zeile **einen** Sparkle-Knopf: Er öffnet den
eigenen **Nachfass-Mail-Dialog** (siehe „E-Mail-Entwürfe“). Eigene Prompts mit
vorausgewähltem Messekontakt laufen über den KI-Assistenten unter **Meine
Prompts → Prompt anwenden** (Messe und Kontakt dort wählen). Für Checklisten gibt
es im Messe-Tab direkt neben dem Checklisten-Knopf den eigenen kleinen Dialog
**„KI anwenden“** (siehe unten).

Über **„Vorlagen öffnen“** erscheint die Vorlagen-Galerie direkt in
„Meine Prompts“, nach Kategorien sortiert. Eine Vorlage wird als Entwurf in den
Editor übernommen und kann dort angepasst und gespeichert werden; alternativ
lässt sich ihr Text direkt kopieren. Ein eigener Vorlagen-Tab ist nicht mehr
nötig.

![Vorlagen: fertige Prompts für Nachfass-Mail, Terminbestätigung, Unterlagen anfordern, Standplanung und Absage](img/KI_03.jpg)

*Vorlagen: fertige Prompts für Nachfass-Mail, Terminbestätigung, Unterlagen anfordern,
Standplanung und Absage.*

## Messen finden

![Messen finden: Branche, Region und Zeitraum als Suchkriterien – der Prompt ist einsehbar und änderbar](img/KI_04.jpg)

*„Messen finden“: Suchkriterien, Ergebnisliste – nichts wird ohne Häkchen
übernommen.*

Der Assistent recherchiert Messen und legt sie als **Vorschläge** an. Übernommene
Messen gelten bewusst als *nicht bestätigt* und tragen die Notiz „KI-Recherche,
ungeprüft“ – Bestätigen bleibt Handarbeit.

Der Eintrag **Mit KI Messen finden** steht im Kopf-Menü **Messen** direkt unter
**+ Neue Messe** (in der kompakten Ansicht genauso – die Menüs sind dann nur kompakter) und
im Leerzustand der Startseite.
Er öffnet den KI-Assistenten mit **nur diesem Tab** – Verbindung und eigene Prompts
bleiben dabei ausgeblendet. Der
Prompt bittet die KI um einen **JSON-Codeblock** – ChatGPT, Gemini und Copilot
zeigen dafür einen Kopier-Knopf; die kopierte Antwort wird unten eingefügt und
ausgewertet, ohne dass die Liste von Hand markiert werden muss.

**Das Jahr steht schon richtig:** Beim Öffnen ist das **Jahr** mit dem gerade gewählten
Arbeitsjahr der Haupttabelle vorbelegt (ohne Auswahl das Kalenderjahr) – Sie können es
im Feld weiter ändern. Gibt es dieses Jahr noch nicht, wird sein Ordner beim
**Übernehmen** angelegt (wie bei „Jahr hinzufügen“), die übernommenen Messen landen
darin und die App wechselt direkt in dieses Jahr – es erscheint danach in der
Jahresauswahl. Ein **Jahr ohne Messen** entsteht nicht von selbst („Geisterjahr“);
dafür gibt es „＋ Jahr hinzufügen …“ im Jahres-Dropdown.

Die vier Suchkriterien stehen in einem eigenen Rahmen. **Branche** und **Region**
sind editierbare Vorschlagslisten: Beim Tippen erscheinen passende Branchen,
Überregionen und alle Länder; eine eigene Eingabe bleibt jederzeit möglich.

![Messen finden: die Vorschlagsliste – übernommen wird nur, was Sie anhaken](img/KI_05.jpg)

*Die Vorschlagsliste: übernommen wird nur, was Sie anhaken.*

**Automatisch suchen** erledigt Anfrage und Auswertung in einem Klick über die
eingerichtete KI-Verbindung. Ohne aktive Verbindung ist der Knopf gesperrt; die
kleine **?**-Hilfe daneben erklärt, was automatisch passiert, welche Vorteile das
hat und dass dabei beim Anbieter Guthaben anfallen kann.

## E-Mail-Entwürfe

Der Assistent schreibt Nachfass-Mails – an einen **Messekontakt** aus der Messekontakt-Liste
(Sparkle-Knopf je Zeile) oder an den **Veranstalter** im Tab „Veranstalter“ (Knopf
**KI anwenden** mit Sparkle-Symbol neben der E-Mail-Adresse). Den Prompt baut die App aus der Messe und dem
Kontakt: Messename, Zeitraum, Ort, Halle und Stand, beim Messekontakt zusätzlich die
Gesprächsnotiz. Ist die KI aus, sind diese Sparkle-Knöpfe grau (gesperrt) – eingeschaltet
werden sie im KI-Assistenten unter **Verbindung**.

![Der Mail-Dialog mit gefülltem Prompt](img/ki-mail-dialog.png)

*Der Mail-Dialog: Der Prompt ist mit Messe und Messekontakt gefüllt. Ohne eingerichtete
KI bleibt „KI anwenden“ grau – der Weg über die Zwischenablage funktioniert
trotzdem.*

- **Prompt kopieren** geht immer – ohne Schlüssel, ohne Konto. Der Prompt enthält
  bereits alle Daten; Sie fügen ihn in ChatGPT, Gemini oder Copilot ein und holen
  den Entwurf von dort zurück
- **KI anwenden** ist immer sichtbar, aber ohne eingerichtete Verbindung
  gesperrt – mit Tooltip, der die Sperre erklärt. Ein verschwundener Knopf wirft
  nur die Frage auf, wo die Funktion geblieben ist
- **Anlass umschaltbar** (beim Veranstalter): *Stand nachfragen*,
  *Terminbestätigung*, *Unterlagen anfordern*, *Standplanung klären* oder
  *Höfliche Absage*. Haben Sie den Prompt von Hand geändert, fragt der Wechsel
  vorher nach, statt Ihre Änderung still zu verwerfen
- **Wenige Knöpfe:** Der Fuß zeigt vor der Antwort *Prompt kopieren · KI
  anwenden · Schließen*, danach *KI anwenden · Als E-Mail senden · Schließen*.
  Den fertigen Entwurf kopieren Sie über das kleine Kopier-Symbol an seiner
  Beschriftung
- **Als E-Mail senden** öffnet das Mailprogramm mit Empfänger, Betreff und Text.
  **Gesendet wird dort, von Hand** – die App übergibt nur den Text

## Checklisten mit KI

Im Tab **„Messe“** steht in der Management-Spalte neben **Checkliste
erstellen/bearbeiten** der Knopf **„KI anwenden“**. Er öffnet denselben kleinen
Dialog wie bei den E-Mails:

- Der Prompt kommt aus der Vorlage *Checkliste für Messe vorschlagen* und wird
  mit Messe, Zeitraum, Ort und den vorhandenen Aufgaben gefüllt
- Ohne eingerichtete KI kopieren Sie den Prompt und holen die Aufgabenliste von
  Hand zurück; mit Verbindung schickt **KI anwenden** den Prompt direkt an das
  Modell
- Die Antwort wird in einzeilige Aufgaben aufgeteilt. Auf Klick auf **Aufgaben
  in Checkliste übernehmen** werden sie angehängt – bestehende Aufgaben bleiben
  erhalten, gleiche Texte werden übersprungen. Nichts wird ohne diesen Klick
  gespeichert

## Vorwort fürs Team-Infoblatt mit KI

Im Messe-Dialog steht in der Zeile **Team-Infoblatt** neben **Bearbeiten** der Knopf
**KI anwenden**. Er öffnet denselben kleinen Dialog wie bei den Checklisten:

- Der Prompt kommt aus der Vorlage *Vorwort fürs Team-Infoblatt* und wird mit Messe, Ort,
  Zeitraum, Halle/Stand und dem Team (Namen mit Rolle) gefüllt
- Die KI schreibt zwei Fassungen – **Deutsch** („Liebes Messeteam,“) und **Englisch**
  („Dear Trade Fair Team,“) –, ohne Zahlen, Namen oder Termine zu erfinden
- **Prompt kopieren** geht ohne eingerichtete KI; mit Verbindung schickt **KI anwenden**
  den Prompt direkt an das Modell
- **Vorwort ins Team-Infoblatt übernehmen** speichert beide Fassungen: beim nächsten
  Öffnen des Team-Infoblattes stehen sie im Entwurf, und ein schon vorhandenes Dokument
  bekommt **nur** das Vorwort ersetzt – alles andere bleibt, wie Sie es geschrieben haben.
- Nach der Übernahme heißt der Knopf in der Zeile **Team-Infoblatt** **Bearbeiten** statt
  **Erstellen** – wie bei der Checkliste, auch wenn noch kein Dokument gespeichert ist.

## Budgetplan mit KI vorschlagen

Im Messe-Dialog steht im Rahmen **Status & Budget** neben **Budgetplan** der Knopf
**KI anwenden**. Er öffnet einen kleinen Dialog nach demselben Muster:

- Der Prompt kommt aus der Vorlage *Budgetplan vorschlagen* und nennt Messe, Ort, Zeitraum,
  Halle/Stand, Teamgröße, bisherige Ist-Kosten und das bisher geplante Budget
- Die KI antwortet mit vier Kategorien (Standfläche & Gebühren, Standbau & Technik,
  Personal & Logistik, Marketing & Vertrieb), typischen Positionen und Netto-Beträgen in
  Euro plus Puffer; der Dialog zeigt vorab, wie viele Kategorien und Positionen erkannt
  wurden und welche Summe sie ergeben
- **In den Budgetplan übernehmen** speichert den Vorschlag (über den normalen Budgetplan,
  also auch für das Messe-PDF und die Jahresübersicht). Gibt es schon einen Plan, fragt die
  App vorher nach – der Vorschlag **ersetzt** ihn dann. Nichts wird ohne Klick gespeichert.

## Reise & Spesen mit KI vorschlagen

Im Tab **„Reise & Spesen“** steht in der Kopfleiste neben **Personal übernehmen** der Knopf
**KI anwenden**. Er öffnet einen kleinen Dialog nach demselben Muster:

- Zuerst legen Sie die Angaben fest: **Personen auf dem Stand** – ein Häkchen **Alle
  übernehmen** (vorbelegt mit dem Personal der Messe) und daneben das Dropdown **Einzelne
  übernehmen**, in dem Sie Personen einzeln oder mehrere per Häkchen auswählen (bei vielen
  Personen mit Suchfeld; der Zähler zeigt „x von y“) –, **Übernachtungen (Nächte)** und
  **Messetage** (vorbelegt aus dem Messenzeitraum), **Anreiseart** (Keine Angabe · Auto ·
  Bahn · Flug · Sonstiges) und eine freie **Notiz** (z. B. „Bahn 2. Klasse, Aufbau am
  Vortag“). Ohne ausgewählte Person bleibt **KI anwenden** gesperrt
- Der Prompt kommt aus der Vorlage *Reise- & Spesenpositionen vorschlagen* und nennt Messe,
  Ort, Zeitraum, Halle/Stand, Personal, Ihre Angaben und die bereits erfassten Positionen –
  damit die KI keine Dubletten vorschlägt. Wie bei „Messen finden“ steht er hinter **Prompt
  anzeigen** und lässt sich vor dem Senden bearbeiten
- Die KI antwortet mit Positionen je Person und Kategorie (*Anreise*, *Übernachtung*,
  *Verpflegung*, *Nebenkosten*) als JSON, jeweils mit Datum, geschätztem Betrag in Euro und
  Notiz, und nennt ihre **Annahmen** (z. B. „2 Nächte, Bahn 2. Klasse“). Steuer-Pauschalen
  (km-Geld, Verpflegungsmehraufwand) weist die Vorlage ausdrücklich nicht aus – es geht um
  geschätzte Ist-Kosten
- Der Dialog zeigt den Vorschlag als **editierbare Tabelle**: Zeilen lassen sich abwählen,
  **Betrag** und **Notiz** je Zeile anpassen; darunter stehen Anzahl und Summe
- **In Reise & Spesen übernehmen** hängt die gewählten Positionen an – bestehende Positionen
  bleiben unverändert (nichts wird überschrieben). Die Gesamtsumme wird dabei **automatisch**
  als **eine** Kostenposition „Reise & Spesen“ in die **Kostenaufstellung** übernommen
  (derselbe Weg wie der Knopf im Tab, ohne Häkchen und ohne Rückfrage). Gibt es dort schon
  eine Reise-Kostenposition aus dem Messe-Dialog, wird sie aktualisiert statt eine zweite
  anzulegen; Status, Dienstleister und Beleg der Zeile bleiben erhalten. Nichts wird ohne
  diesen Klick gespeichert
- **Prompt kopieren** geht ohne eingerichtete KI; mit Verbindung schickt **KI anwenden** den
  Prompt direkt an das Modell

## Was die KI nicht tut

- Sie **erfindet keine Fakten**. Was nicht in der App steht, bleibt offen und wird
  als Platzhalter markiert (`[Hotelname / Hotel name]`)
- Sie **übernimmt nichts ohne Ihre Bestätigung** – kein Eintrag, kein Versand
- Beim **Kopier-Weg** verlassen keine Daten den Rechner: Sie entscheiden, in
  welches Werkzeug Sie den Text einfügen

## Ohne KI arbeiten

![Messen finden ohne Einrichtung: Prompt kopieren, Antwort einfügen, auswerten](img/KI_06.jpg)

*Ohne Einrichtung: Prompt kopieren, Antwort einfügen, auswerten.*

Wer keine KI einrichten will, kopiert den fertigen Prompt in ChatGPT, Gemini,
Claude & Co. und fügt die Antwort wieder ein – der Import funktioniert genauso.
So verlassen keine Daten den Rechner.