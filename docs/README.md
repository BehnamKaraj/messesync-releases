# MesseSync – Dokumentation

> Messebeteiligungen planen, durchführen und abrechnen – ohne Cloud, ohne Konto,
> ohne Installation. Diese Seiten sind die ausführliche Anleitung: vom ersten
> Start über den Messe-Dialog bis zum Messekontakt-Import.
>
> **Die Freie Version kostet 0 € – dauerhaft, auch für Unternehmen.** Welche
> Funktionen die Pakete **Einzelplatz** und **Firmenlizenz** freischalten, steht
> unter [Lizenz eintragen](lizenz.md).

!> **Release Candidate 1.0.0-rc – Feature Freeze abgeschlossen.** MesseSync ist
mit `1.0.0-rc` **produktiv einsatzbereit** auf dem Weg zur finalen Version 1.0.0:
Funktionen und Datenformate stehen, geändert wird nur noch, was der Klicktest als
Fehler zeigt. Unabhängig davon gilt weiterhin: vor jedem Versionswechsel sichern
(Sicherung als ZIP). Was hier beschrieben ist, ist geprüft und beschreibt den
Stand von Version **1.0.0-rc** – der Rest kommt Schritt für Schritt.

!> **Diese Dokumentation ist noch nicht vollständig.** Sie deckt nicht alles ab,
was das Programm kann – fehlende Kapitel kommen Schritt für Schritt dazu. Wenn Sie
etwas vermissen oder nicht weiterkommen: kurz melden, dann wird es ergänzt.

## Entwicklungsstand

MesseSync ist mit `1.0.0-rc` ein **Release Candidate**: Feature Freeze
abgeschlossen, produktiv einsatzbereit auf dem Weg zur finalen Version 1.0.0. Das
heißt praktisch:

**Stand: Version 1.0.0-rc (Januar 2027)** – geändert wird nur noch, was der
Klicktest als Fehler zeigt; danach folgt die finale Version 1.0.0.

| Bereich | Stand |
| --- | --- |
| **Messen, Kosten, Budget, Personal, Ausstellungsstücke, Adressbuch, Katalog** | Kernfunktionen – hier ist nichts mehr im Umbau |
| **Druck und Excel-Export** | vollständig – inklusive Reise- und Spesenaufstellung |
| **Messekontakte, Reise & Spesen, Team-Infoblatt** | **fertig für den Alltag** (seit 0.9.6/0.9.7): Messekontakt-Import mit Spaltenzuordnung, Spesen mit Belegen, zweisprachiges Team-Infoblatt mit Eckdaten-Tab und Editor (automatisch aus den Messe-Daten gefüllt) |
| **KI-Assistent** | **arbeitet:** Nachfass-Mails an Messekontakte und an den Veranstalter, Prompt-Bibliothek, „Messen finden", Checklisten-/Budgetplan-/Team-Infoblatt-Vorschläge und **Reise- & Spesenpositionen** – auch **ohne** Schlüssel nutzbar (Prompt zum Kopieren) |
| **Firmenordner** *(seit 0.9.8, laufend erweitert)* | Messen **und** Stammdaten (Adressliste, Katalog, Jahresbudgets) auf den **eigenen Server** spiegeln – mit Versionen, Abgleich über den Dateiinhalt und einer Leiste direkt in Adressbuch, Budget und Katalog. Messen aus allen Jahren lassen sich im Dialog „Messen im Firmenordner“ ansehen und nach Jahr filtern; lokal zusätzlich gesicherte Messen tragen ein Wolken-Badge. Einzige Voraussetzung: ein Ordner als **Netzlaufwerk mit Schreibrecht** |
| **Kalender-Export mit Auswahl in 0.9.23** *(neu)* | **Daten → Kalender (.ics)** öffnet die **Kalender-Auswahl**: Jahr wählen, Messen an- und abhaken, **Aufbau/Abbau** und **Erinnerung 7 Tage vorher** an- oder abwählen, dann entsteht **eine** `.ics`-Datei für Outlook, Teams, Google oder Apple Kalender; jeder Termin hat eine feste Kennung – erneut exportieren **aktualisiert** den Kalendereintrag |
| **Dashboard mit Kacheln in 0.9.22** | **Hauptansicht mit Kacheln** in einem **6er-Raster** (Breite und Höhe 1–6): Kennzahlen, Diagramm, Fristen, Kontakte, Messen-Liste und Katalog; **fertige Layout-Vorlagen** mit Mini-Vorschau, **Meine Layouts**, **Leeres Layout**, **Als mein Layout speichern** (die aktive Vorlage ist blau); die Ansicht **Liste** bleibt – umgeschaltet wird über das Klappmenü **Ansicht** rechts neben der Suche (Tabellenansicht · Kartenansicht · Dashboard · Dashboard einrichten … · Anzeige & Filter … · Dark/Light Mode); im Status-Diagramm des Jahresberichts zählt **Bestätigt** als eigenes fünftes Segment, die Kopfzeile nennt „davon X bestätigt“ |
| **Jahresbericht in 0.9.21** | **Messen → Jahresbericht**: Kennzahlen-Kacheln, Auswahl einzelner Messen per Häkchen, **sechs Diagramme** (Plan/Ist, Status, Kontakte A/B/C, Kosten je Kontakt, Ist je Monat, Dach verplant/frei), **PDF** im App-Format (A4 quer, je Diagramm eine Seite); **eigenes Logo** für alle PDF-Ausgaben (Einstellungen → „Eigenes Logo (PDF)“, 600 × 168 px, einheitlicher Seitenkopf); **Entwurf im Speicher** (Reise & Spesen, Leads, Nachbearbeitung, Ausstellungsstücke, Checkliste, Adressbuch schreiben erst mit „Speichern“), Adressbuch-Löschen mit Rückgängig |
| **Kopfleiste seit 0.9.20** | **alle Aktionen in Klappmenüs im Kopf** – links **App** (Mit Beschriftung / Nur Symbole, Neu laden, Beenden), rechts **Messen**, **Daten**, **Adressen & Katalog**, **Ansicht**, **System**, **Hilfe**; die Werkzeugleiste ist entfallen, die Suche steht neben der Jahresauswahl, rechts daneben zwei Schnellzugriffe als Symbol (Sanduhr = **Fristenliste**, Kalender = **Kalender-Auswahl**, seit 0.9.23); der Erststart-Dialog fragt Sprache und Ansicht zweispaltig |
| **Oberfläche** | einheitliche Dialoggrößen, fester Kompakt-Standard (88 %), Fenster ab 960 × 560, Dark Mode, zwei Ansichten („Mit Beschriftung“ / „Nur Symbole“) mit gleicher Kopfhöhe – Feinschliff läuft weiter |
| **Sicherung, Import/Export, In-App-Update** | funktionieren – **vor jedem Versionswechsel sichern** |

**Was das für Ihre Daten bedeutet:** Legen Sie vor jedem Update ein Backup an –
Kopfleiste → **Backup Verwaltung** → *Neues Backup* – und führen Sie Ihre Messen
nicht ausschließlich hier. Alles, was die App speichert, liegt im Ordner
`messesync-data` neben der Programmdatei; dieser Ordner ist die Sicherung, die
zählt (kopieren genügt).

**Was das für Rückmeldungen bedeutet:** Der Release Candidate ist feature-fest –
bis zur finalen Version 1.0.0 wird nur noch nachgebessert, was auffällt. Fehlt
etwas oder hakt ein Ablauf, melden Sie es gern: Dafür gibt es die
[Diskussionen](https://github.com/BehnamKaraj/messesync-releases/discussions):
**„Fragen & Hilfe"** für alles, was mit „wie mache ich …" beginnt,
**„Ideen & Wünsche"** für Wünsche und Ideen. Der Bereich ist öffentlich – bitte
**keine** Kunden-, Kontakt- oder Zugangsdaten posten.

## Die zehn Bereiche

Dieselbe Reihenfolge wie auf [messesync.de](https://messesync.de) – ein Klick führt zur Seite:

| # | Bereich | Seite | Was Sie dort machen |
| --- | --- | --- | --- |
| 1 | **Dashboard** | [Dashboard](dashboard.md) | Tabelle, Karten oder Kacheln – Ihre Hauptansicht mit Statuszahlen, Fristen und Summen |
| 2 | **Budget & Kosten** | [Budget & Kosten](budget.md) | Jahresbudget mit Dach und Puffer, Budgetplan je Messe, Ist-Kosten |
| 3 | **Jahresbericht** | [Jahresbericht](jahresbericht.md) | das Messejahr in sechs Diagrammen – als PDF mit Ihrem Logo |
| 4 | **Messe** | [Der Messe-Dialog](messe-dialog.md) | die fünf Tabs: Messe, Veranstalter, Reise & Spesen, Messekontakte, Nachbearbeitung |
| 5 | **Team** | [Team](team.md) | Team-Adressbuch und Personalaufstellung je Messe |
| 6 | **Exponate** | [Exponate](exponate.md) | Exponatenkatalog (einmal pflegen) und die Ausstellungsstücke der Messe |
| 7 | **Firmenordner & Import** | [Firmenordner](server-ablage.md) · [Import & Export](import-export.md) | Messen im eigenen Netz sichern, abgleichen und austauschen (Excel, Kalender, Buchhaltung) |
| 8 | **KI-Assistent** | [KI-Assistent](ki-assistent.md) | Messen finden, E-Mails und Vorschläge – lokal oder mit eigenem Schlüssel, auch ganz ohne |
| 9 | **Infoblatt, Checklisten & Dokumente** | [Infoblatt, Checklisten & Dokumente](infoblatt.md) | Team-Infoblatt, Aufgaben mit Frist, Dokumente der Messe |
| 10 | **Einstellungen & Anzeige** | [Einstellungen & Anzeige](einstellungen.md) | Sprache, Firmenordner, eigenes Logo, Anzeige & Filter, Backup, Update |

| Ich möchte … | Seite |
| --- | --- |
| MesseSync zum ersten Mal starten | [Erste Schritte](erste-schritte.md) |
| eine Frage stellen oder eine Idee melden | [Diskussionen](https://github.com/BehnamKaraj/messesync-releases/discussions) |
| mit der Tastatur arbeiten | [Tastaturkürzel](tastaturkuerzel.md) |
| ein Problem lösen | [Fragen & Antworten](faq.md) |
| die aktuelle Version herunterladen | [Downloads](https://github.com/BehnamKaraj/messesync-releases/releases/latest) |

![Tabellenansicht: alle Messen des Jahres mit Status-Badges – oben die Statusleiste mit Statuszahlen, Fristen-Meldung und Jahresbudget](img/Dashboard_01.jpg)

*Das Hauptfenster: alle Messen des gewählten Jahres mit Status-Badges – oben die
Statusleiste mit Statuszahlen, Fristen-Meldung und Jahresbudget.*

## Was MesseSync kann

- **Messen planen:** Stammdaten, Status, Kosten, Checklisten mit Fristen, Notizen
- **Aufgeräumter Kopf:** alle Aktionen in Klappmenüs (App · Messen · Daten ·
  Adressen & Katalog · Ansicht · System · Hilfe), in Gruppen mit Trennlinie, Suche neben der Jahresauswahl,
  zwei Schnellzugriffe daneben (Fristen, Kalender), umschaltbar zwischen **Mit Beschriftung** und
  **Nur Symbole**
- **Erster Start:** Sprache und Ansicht in einem Dialog – links Deutsch, rechts English
- **Statusleiste über der Tabelle:** Statuszahlen der Jahresübersicht („12 geplant",
  „4 kommend", „8 bestätigt", „2 abgesagt" …), Meldungen (ausgeblendete Messen,
  Fristen, Firmenordner, Update) und Summen – Wechseltempo 10–60 s einstellbar
- **Fristen im Blick:** offene Aufgaben mit Datum über **alle** Messen des Jahres – die
  Statusleiste meldet „3 Aufgabe(n) überfällig · 5 Aufgabe(n) in den nächsten 14 Tagen",
  „Mehr …" oder **Messen → Fristen** öffnet die Fristenliste (auch ohne Meldung), ein Klick
  führt in die Checkliste der Messe
- **Jahresbericht:** **Messen → Jahresbericht** fasst das Messejahr mit Kennzahlen und
  **sechs Diagrammen** zusammen – einzelne Messen sind auswählbar, das Ganze geht als
  **PDF** (A4 quer, je Diagramm eine Seite); ein **eigenes Logo** für alle PDF-Ausgaben
  legen Sie in den Einstellungen fest
- **Messe-Dialog mit fünf Tabs:** Messe · Veranstalter · Reise & Spesen · Messekontakte · Nachbearbeitung
- **Reise & Spesen** als einzelne Positionen (Person, Datum, Kategorie, Betrag,
  Notiz, Beleg) – mit Summenzeile, Excel-Export, eigenem Abschnitt im PDF und
  **KI anwenden** für einen editierbaren Vorschlag (Summe automatisch in der
  Kostenaufstellung)
- **Messekontakte** erfassen und aus vorhandenen Excel-Listen importieren, inklusive
  Dublettenprüfung
- **Aussteller-Bereiche:** Personal, Ausstellungsstücke, Exponatenkatalog, Team-Infoblatt
- **Adressbuch**, **Sicherung als ZIP**, **Import/Export**, **Berichte als PDF**
- **Optionaler KI-Assistent** (lokal oder mit eigenem Schlüssel): Messen finden,
  E-Mail-Entwürfe an Messekontakte und Veranstalter mit umschaltbarem Anlass,
  Checklisten-, Budgetplan-, Team-Infoblatt- und Reise-&-Spesen-Vorschläge.
  Vorschläge werden nur nach Bestätigung übernommen – und ohne Einrichtung
  funktioniert jeder Ablauf über einen kopierten Prompt, komplett offline

## Stand dieser Dokumentation

Diese Anleitung beschreibt **Version 1.0.0-rc** (Januar 2027). Screenshots zeigen
den mitgelieferten Demo-Datensatz, nicht echte Kundendaten.

Im Kopfmenü **Hilfe** liegt **Hilfe** – die Anleitung im Programm (20 Kapitel,
zweisprachig). Sie funktioniert auch ohne Internet, weil sie mitgeliefert wird – diese
Website hier ist die ausführliche Fassung mit Screenshots und Beispielen. Dort stehen
auch die [Tastaturkürzel](tastaturkuerzel.md).

## Rechtliches

MesseSync ist proprietäre Software von Behnam Karaj / AI & Human Expertise
Venture. Mit dem Release Candidate `1.0.0-rc` gilt das Modell aus
[Lizenz eintragen](lizenz.md): die **Freie Version (0 €)** – dauerhaft kostenlos,
auch für Unternehmen – sowie die Jahreslizenzen **Einzelplatz** (450 € / Jahr) und
**Firmenlizenz** (690 € / Jahr, mit Firmenordner), jeweils auf Rechnung und ohne
automatische Verlängerung; dazu eine kostenlose Voll-Lizenz auf Antrag für
Privat, Vereine und Hochschulen sowie eine 14-tägige Testlizenz für Unternehmen
auf Anfrage.
Der vollständige Text steht unter *Lizenz & Nutzung* auf der
[Download-Seite](https://github.com/BehnamKaraj/messesync-releases#-lizenz--nutzung).

Keine Telemetrie, keine Cloud: Alle Daten bleiben im Ordner `messesync-data`
neben der Programmdatei.
