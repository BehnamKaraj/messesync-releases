# MesseSync – Download & Updates

![MesseSync](logo_messesync.png)

### Messebeteiligungen planen, durchführen und abrechnen

**MesseSync** ist die leichtgewichtige Desktop-Anwendung für Ihr Messejahr –
Messen, Kosten, Budget, Personal, Ausstellungsstücke, Adressbuch und Nachbereitung
an einem Ort. **Ohne Cloud, ohne Konto, ohne Installation.**

| | |
| --- | --- |
| 🗂️ **Alles an einem Ort**<br>Messen, Kosten, Budget, Personal, Ausstellungsstücke, Adressbuch und Produktkatalog – ein Programm statt fünf Tabellen. | 📄 **Fertige Ausgaben**<br>Messebericht und Jahresbericht als PDF, Excel-Listen, Kalender (.ics) für Outlook und Google, Buchhaltungs-Paket als ZIP. |
| 🤖 **KI nur, wenn Sie sie wollen**<br>Lokal über Ollama oder LM Studio – oder mit eigenem Schlüssel. Ohne Einrichtung funktioniert jeder Ablauf über eine Kopiervorlage. | 🔒 **Ihre Daten bleiben bei Ihnen**<br>Kein Konto, kein Lizenzserver, keine Telemetrie. Sichern heißt hier: den Ordner kopieren. |

[![Herunterladen](https://img.shields.io/badge/Herunterladen-kostenlos%20%E2%80%93%200%20%E2%82%AC-10b981?style=for-the-badge&logo=github&logoColor=white)](../../releases/latest/download/MesseSync-win_x64.zip)
[![Dokumentation](https://img.shields.io/badge/Dokumentation%20%26%20Tutorials-ansehen-8b5cf6?style=for-the-badge&logoColor=white)](https://behnamkaraj.github.io/messesync-releases/)
[![Pakete & Preise](https://img.shields.io/badge/Pakete%20%26%20Preise-drei%20Pakete-0ea5e9?style=for-the-badge&logoColor=white)](#-lizenz--nutzung)

**Die Freie Version kostet 0 € – dauerhaft, auch für Unternehmen.** Für den
dauerhaften Einsatz in Unternehmen gibt es **Einzelplatz** und **Firmenlizenz**
(Jahreslizenz auf Rechnung, kein Abo) → [Pakete & Preise](#-lizenz--nutzung).

**Version `1.0.0-rc` (Release Candidate) · Windows 10 und 11 · portable, ca. 11 MB ·
keine Installation, keine Administratorrechte**

> [!IMPORTANT]
> **➡️ Die eine Datei, die Sie brauchen: `MesseSync-win_x64.zip`**
>
> Im ZIP liegen Programm, Ressourcen und Lizenzdateien: **`MesseSync-win_x64.exe`**,
> **`resources.neu`** (Oberfläche, Sprachen, 7zip), **`LIZENZ.txt`** und
> **`DRITTANBIETER-LIZENZEN.txt`**. Die beiden Programmdateien gehören in
> **denselben** Ordner – die App startet nur, wenn beide da sind; die Lizenzdateien
> gehören in denselben Ordner dazu.
>
> **⛔ `MesseSync-win-resources.neu` bitte NICHT von Hand herunterladen**
>
> Das ist das **Update-Paket der App**. Die lädt es selbst über den Knopf in der
> Kopfleiste und prüft dabei die Prüfsumme. Von Hand geladen passiert damit
> **nichts**: die Datei lässt sich weder öffnen noch starten – sie ist kein
> Programm. (Nur die App kann sie verarbeiten.)
>
> **Ihre Daten bleiben:** der Ordner **`messesync-data`** wird bei jedem Update
> **nicht** angefasst (Messen, Adressen, Katalog, Einstellungen). Trotzdem gilt:
> vor jedem Versionswechsel **sichern**.

<details>
<summary><strong>🔁 Sie haben MesseSync schon (Version bis 0.9.9)? Dann einmal von Hand umstellen</strong></summary>

Bis 0.9.9 steckten die Ressourcen **in** der EXE – deshalb kann sich eine solche
Installation nicht selbst auf den neuen Weg bringen. Das ist einmalig nötig,
danach läuft es automatisch:

1. **`MesseSync-win_x64.zip`** herunterladen.
2. **App schließen.**
3. **Beide** Programmdateien aus dem ZIP in den Programmordner legen – die alte
   `MesseSync-win_x64.exe` **und** die neue `resources.neu` (die alte EXE
   überschreiben); die Lizenzdateien `LIZENZ.txt` und `DRITTANBIETER-LIZENZEN.txt`
   gehören daneben.
4. **App starten** – im Info-Dialog muss die neue Version stehen.

**Ab dann:** Die App meldet sich selbst, wenn eine neue Version da ist (Knopf wird
blau), lädt nur noch **ca. 9 MB** und startet nach dem Austausch neu.

</details>

> [!NOTE]
> **Release Candidate – Version `1.0.0-rc`.** Die Funktionen stehen, die
> Feature-Liste ist abgeschlossen: Bis zur finalen Version **1.0.0** werden nur
> noch Fehler behoben, neue Funktionen kommen nicht mehr dazu. Der Stand ist
> **produktiv einsatzbereit** – und trotzdem gilt: **regelmäßig sichern**
> (Sicherung als ZIP) und die Daten nicht ausschließlich hier führen.
> Rückmeldungen sind genau jetzt wertvoll – sie entscheiden mit, was bis 1.0.0
> noch nachgebessert wird.

> [!TIP]
> **🛡️ Windows warnt beim ersten Start? Das ist normal – zwei Klicks weiter.**
>
> MesseSync ist eine junge Anwendung und **(noch) nicht mit einem kostenpflichtigen
> Zertifikat signiert**. Deshalb zeigt Windows beim **ersten** Start einen Hinweis.
> Es ist dieselbe Datei, die Sie hier herunterladen – prüfbar über die
> **SHA256-Summe** (Abschnitt *Integrität*).
>
> **1.** Im Hinweisfenster auf **„Weitere Informationen“** klicken.
> **2.** Jetzt erscheint der Knopf **„Trotzdem ausführen“** – darauf klicken.
> Fertig: ab dem zweiten Start kommt die Frage nicht wieder.
>
> *Wichtig:* „Trotzdem ausführen“ ist **erst nach Schritt 1** sichtbar. Vorher gibt
> es nur „Nicht ausführen“ – das verunsichert viele, deshalb steht es hier.

| 1 · „Weitere Informationen“ | 2 · „Trotzdem ausführen“ |
| --- | --- |
| ![Windows warnt beim ersten Start – Schritt 1: Weitere Informationen](smartscreen-1-weitere-informationen.png) | ![Windows warnt beim ersten Start – Schritt 2: Trotzdem ausführen](smartscreen-2-trotzdem-ausfuehren.png) |

Dieses Repository ist der **offizielle Download- und Update-Kanal** der App.
Es enthält ausschließlich veröffentlichte Release-Builds – der Quellcode ist
privat. Was die App im Einzelnen kann, steht in der
[Dokumentation](https://behnamkaraj.github.io/messesync-releases/) und in der
Chronik weiter unten.

**Wichtig:** Diese Seite ist der Kanal für **Version 1.0** – aktuell der Release
Candidate `1.0.0-rc`. **MesseSync läuft immer:** ohne Lizenz als **Freie Version**
(0 €, dauerhaft kostenlos, auch für Unternehmen). Die Pakete **Einzelplatz** und
**Firmenlizenz** schalten die weiteren Funktionen frei. Was wozu gehört, steht in
der Tabelle direkt darunter.

### Die drei Pakete – was läuft womit

**Stand: Version 1.0.0-rc (Januar 2027)**

| | **Freie Version** | **Einzelplatz** | **Firmenlizenz** |
| --- | --- | --- | --- |
| **Preis** | 0 € – dauerhaft kostenlos | 450 € / Jahr (zzgl. MwSt.) | 690 € / Jahr (zzgl. MwSt.) |
| **Für wen** | alle – auch gewerbliche Nutzung | ein Arbeitsplatz | mehrere Arbeitsplätze im Firmennetz |
| **Messen, Kosten, Personal, Ausstellungsstücke, Adressbuch, Exponatenkatalog, Dokumente, Back-up, Tabellen- und Kartenansicht** | ✓ | ✓ | ✓ |
| **Druck/PDF, Excel, Export/Import (ZIP)** | ✓ – PDF mit Aufdruck **„Freie Version“** | ✓ ohne Aufdruck | ✓ ohne Aufdruck |
| **Dashboard, Budget (Jahresbudget und Budgetplan), Statusleiste, Checklisten samt Fristen, Team-Infoblatt, Jahresbericht, Reise & Spesen, Messekontakte, Nachbearbeitung, KI-Assistent (eigener Schlüssel), eigenes Firmenlogo in PDFs, Kalender-Export (.ics)** | gesperrt (Schloss mit Hinweis) | ✓ | ✓ |
| **Firmenordner (Server-Ablage)** | gesperrt | gesperrt | ✓ |
| **Support** | Anleitung, FAQ und Videos | E-Mail-Support aus Stuttgart | priorisiert, Telefon/Rückruf, 1 Stunde 1:1 pro Jahr |

- **Testlizenz für Unternehmen** – 14 Tage voller Funktionsumfang (einschließlich
  Firmenordner), unverbindlich, auf Anfrage per E-Mail; je Unternehmen und Gerät
  einmal. Danach läuft die App wieder als Freie Version. Ein Abo gibt es nicht: eine
  gekaufte Lizenz gilt **ein Jahr** und verlängert sich **nicht** von selbst.
- **Kostenlose Voll-Lizenz auf Antrag** für Privatanwender, gemeinnützige Vereine,
  Hochschulen und Bildungseinrichtungen – per E-Mail an `kontakt@messesync.de`.
- **Lizenz eintragen:** Dialog **Hilfe ▸ Lizenz** – Text aus der Bestell-Mail
  einfügen oder `lizenz.json` wählen. Geprüft wird **offline** (signierte Datei);
  ohne gültige Lizenz läuft die App als Freie Version weiter, es wird nichts
  abgeschaltet. Anleitung: [Lizenz eintragen](https://behnamkaraj.github.io/messesync-releases/#/lizenz).

### Was in den Entwicklungsständen entstanden ist (0.9.12 – 0.9.24)

Die Tabelle bleibt als Chronik stehen: Die **Dateien** der Entwicklungsstände
`0.9.x` werden nicht mehr angeboten, die Funktionen sind aber alle in 1.0 enthalten.

| Bereich | Stand |
| --- | --- |
| **Messen, Kosten, Budget, Personal, Exponate, Adressbuch, Katalog** | Kernfunktionen; hier ist nichts mehr im Umbau |
| **Druck und Excel-Export** | vollständig – inklusive Reise- und Spesenaufstellung |
| **Leads, Reise & Spesen, Mitarbeiterleitfaden** | **fertig für den Alltag** (seit 0.9.6/0.9.7): Lead-Import mit Spaltenzuordnung, Spesen mit Belegen, zweisprachiger Leitfaden mit „Mit Daten füllen“ |
| **KI-Assistent** | **arbeitet:** Verbindung, Meine Prompts mit Vorlagen-Galerie, Prompt-Runner mit Ergebnis-Fenster, Nachfass-Mails an Messekontakte und Veranstalter, Checklisten-KI, „Messen finden“ – auch **ohne** Schlüssel nutzbar (Prompt zum Kopieren) |
| **Startbildschirm mit Kacheln in 0.9.22** *(neu)* | **Hauptansicht mit Kacheln** in einem **6er-Raster** (Breite und Höhe 1–6): Kennzahlen, Diagramm, Fristen, Kontakte, Messen-Liste und Katalog; **fertige Layout-Vorlagen** mit Mini-Vorschau, **Meine Layouts**, **Leeres Layout**, **Als mein Layout speichern** (die aktive Vorlage ist blau), der Editor öffnet als Werkbank im großen Dialog; die Ansicht **Liste** bleibt – umgeschaltet wird über den **Darstellungs-Knopf** rechts neben der Suche (Dialog mit Vorschau, das Menü „Darstellung“ entfällt); **Kopf-Menüs neu geordnet** (Ansicht, Dashboard, Adressen & Katalog, Team Adressbuch, Exponatenkatalog), **Anzeige & Filter …** ist im Dashboard gesperrt (Grund im Hilfe-Badge); im Status-Diagramm des Jahresberichts zählt **Bestätigt** als eigenes fünftes Segment, die Kopfzeile nennt „davon X bestätigt“ |
| **Person ins Adressbuch in 0.9.22** *(in place)* | Im Dialog **Person hinzufügen** der Personalaufstellung gibt es den Haken **„Diese Person auch ins Adressbuch übernehmen“** (Standard: aus, gilt je Person). Der Kontakt landet mit **Speichern** des Personal-Dialogs im **Team-Adressbuch** („Abbrechen“ schreibt nichts), bekannte Adressen (gleiche E-Mail oder gleicher Name) werden übersprungen und ein Hinweis meldet, wie viele Kontakte dazugekommen sind; die Personalaufstellung selbst bleibt unverändert (PDF, Excel, Reise & Spesen wie bisher) |
| **Jahresbericht & PDF-Logo in 0.9.21** | **Jahresbericht** (Menü **Messen**): acht Kennzahlen-Kacheln, Auswahl einzelner Messen per Häkchen, **sechs Diagramme** (Plan/Ist je Messe, Status, Kontakte A/B/C, Kosten je Kontakt, Ist je Monat, Dach verplant/frei) und **PDF** (A4 quer, je Diagramm eine Seite); **eigenes Logo für alle PDFs** (Einstellungen → „Eigenes Logo (PDF)“, 600 × 168 px, erscheint in allen zehn Ausgaben im einheitlichen Seitenkopf); **Entwurf im Speicher** für Reise & Spesen, Leads, Nachbearbeitung, Ausstellungsstücke, Checkliste und Adressbuch (geschrieben wird erst mit „Speichern“), Adressbuch-Zeile löschen mit **Rückgängig**; Dialoge öffnen beim ersten Klick; Statusleiste mit fester Höhe; Einstellungen → Daten: **Geisterjahre entfernen**; Update-Dialog aufgeräumt (kein Kanal-Text, „Was ist neu“ füllt den Dialog); behoben: Messename im Exponate-Dateinamen, Bilder beim Umhängen eines Produkts |
| **Menü „Daten“ & „Auf Server“ in 0.9.21** *(in place)* | **Exportieren und Importieren sind ein Menü „Daten“** – der Kopf hat rechts jetzt **sechs** Klappmenüs (Messen, **Daten**, Stammdaten, Darstellung, System, Hilfe): Excel Export, Kalender (.ics), Buchhaltung (ZIP) │ Trennlinie │ Import Messe, **Vom Server (n)**, **Auf Server (n)**; der Auslöser trägt die Zahl (vom Server offen **plus** lokal nicht gesichert) und wird blau, sobald etwas wartet; **„Auf Server (n)“** öffnet die Liste **„Messen auf Server sichern“** (lokale Messen mit Serverstand: „nur lokal“ mit **Jetzt sichern**, `SERVER` mit **Vergleichen**, dazu Jahr-Filter, Suche, **Jetzt alle sichern**); **Chart.js** steht in der Open-Source-Liste des Info-Dialogs |
| **Oberfläche in 0.9.20** | **Alle Aktionen in Klappmenüs im Kopf:** links **App** (Mit Beschriftung / Nur Symbole, Neu laden, Beenden), rechts **Messen**, **Exportieren**, **Importieren**, **Stammdaten**, **Darstellung**, **System**, **Hilfe** – die **Werkzeugleiste ist entfallen**, die **Suche** steht als Lupe neben der Jahresauswahl; in „Nur Symbole“ stehen dieselben Menüs als Symbol mit Pfeil (kein „Mehr …“ mehr), die beschriftete Ansicht steht in derselben Zeile wie die kompakte; **Erststart-Dialog zweispaltig** (links Deutsch, rechts English) mit Sprach- **und** Ansichtswahl samt Vorschau, gewählte Karte gelb / andere blau; dazu **Fristen** in der Statusleiste und als Eintrag im Menü **Messen**, **Kalender (.ics)**, **Buchhaltungs-Paket (ZIP)**, **Messeerfolg** mit Vorjahresvergleich, **Schemaversion** im Datenordner, ruhige Ansicht beim Fensterwechsel |
| **Statusleiste & Oberfläche in 0.9.19** | **Statusleiste** über der Tabelle: Statuszahlen der Jahresübersicht als Text („12 geplant", „4 kommend", „8 bestätigt", „2 abgesagt" …), Meldungen (ausgeblendete Messen, Firmenordner, Update) mit Punkten und Klapp-Knopf, Summen rechts – alles rollt im selben Takt, **Wechseltempo 10–60 s** einstellbar; **Anzeigeeinstellungen** mit drei Schaltern (Budget/Gesamtkosten, Nachrichten, Zahlen); **Kopf** in beiden Ansichten gleich hoch, weicher Ansichtwechsel (0,34 s), KI-Knopf heißt **„KI Einstellungen"**; **Firmenordner**: Abgleich erkennt Inhaltsänderungen zuverlässig, Badge „Firmenordner weiter", „Jetzt alle sichern", Suchfeld in der Server-Liste; **PDF-Tabellen** auf Prozent-Spalten (nichts läuft mehr über den Rand) |
| **Korrektur in 0.9.18** | **Reise & Spesen:** kein horizontaler Balken mehr in der Positionstabelle – Datum, Kategorie und Beleg wieder vollständig lesbar, Betrag kompakt, Notiz breit; Eingabezeile oben ausgewogen |
| **KI & Reise in 0.9.17** | **Reise & Spesen mit KI vorschlagen**: Positionen je Person und Kategorie, editierbare Vorschau, Personen-Auswahl (Alle übernehmen + Dropdown mit Suche), Prompt-Dropdown; **Übernahme hängt an, die Gesamtsumme wandert automatisch in die Kostenaufstellung** (vorhandene Reise-Kostenzeile wird aktualisiert); Betrag-Spalte kompakt, Notiz breiter; **Messekontakte:** nur noch **ein** KI-Knopf (Nachfass-Mail); **Veranstalter:** KI-Knopf mit Text „KI anwenden“; Kopf-Knopf **KI einstellen** mit eigenem Icon |
| **Firmenordner & Einstellungen in 0.9.17** | „Verbindung testen“ erkennt einen Marker ohne Namen; Wolken-Badge pulsiert bei neuerem Serverstand und öffnet die markierte Serverzeile; Fokus-Prüfung meldet fehlenden Ordner und räumt alte Server-Angaben auf; Warnung in den Einstellungen oben im Bereich „Firmenordner“; einheitliche Hinweisboxen; Schalter „Firmenordner verwenden“ sperrt die Felder, neuer Schalter **„E-Mail-Versand aktivieren“** (aus = Standard-Mailprogramm) |
| **KI in 0.9.16** | **Vorwort fürs Team-Infoblatt** und **Budgetplan-Vorschlag** mit KI (Vorschau, Übernahme nur auf Klick, vorhandener Plan erst nach Rückfrage); **„Mit KI Messen finden“** direkt neben „+ Neue Messe“ (Suchjahr = offenes Arbeitsjahr, fehlende Jahre werden beim Übernehmen angelegt); Kopf-Knopf heißt **„KI einstellen“** (nur Verbindung + Meine Prompts); ist die KI aus, sind **alle KI-Knöpfe grau** |
| **Aufgeräumt in 0.9.16** | Team-Infoblatt-Zeile wie Checklisten (Häkchen, kein Eingabefeld, „Bearbeiten“ nach der KI-Übernahme); „Budgetplan erstellen“ nur im Leerzustand; „Budgetplan löschen“ rot im Fuß links mit Warnung; **Rückgängig** auch für Budgetplan-Positionen und Veranstalter-Kontakte; „Gesamte Checkliste löschen“ entfernt (jede Aufgabe hat ihren Papierkorb mit Rückgängig); neue Texte stehen nach einem Neuladen sofort bereit |
| **E-Mail-Versand** *(neu in 0.9.13)* | SMTP mit Port 465/TLS und STARTTLS, Test-Mail mit aktuellen Formularwerten, MIME mit Anhang; Empfänger aus Personal, Veranstalter-Kontakten und Adressbuch plus manuelle Adressen (optional ins Team-Adressbuch) |
| **Server-Ablage** *(0.9.8, erweitert in 0.9.9)* | Messen **und** Stammdaten (Adressliste, Produktkatalog, Jahresbudgets) auf den **eigenen Server** spiegeln – mit Versionen, Abgleich über den Dateiinhalt, „Vom Server (n)“ und einer Leiste direkt in Adressbuch, Budget und Katalog. Voraussetzung: ein Ordner als **Netzlaufwerk mit Schreibrecht** |
| **Oberfläche** | einheitliche Dialoggrößen, fester Kompakt-Standard (88 %), Fenster ab 960 × 560, Dark Mode – Feinschliff läuft an vier Stellen |
| **In-App-Update** *(neu in 0.9.10)* | **läuft:** der Auslöser **System** in der Kopfleiste meldet neue Versionen (Prüfung beim Start und bei jedem Öffnen, höchstens **einmal pro Stunde**; erkennt auch ein **nachgebessertes Paket zur selben Version**), lädt **ca. 8 MB** (`resources.neu`), prüft die **SHA256-Prüfsumme** und startet nach dem Austausch neu – die EXE wird dabei **nicht** angefasst. Installationen **bis 0.9.9** einmalig von Hand (siehe oben) |
| **Sicherung, Import/Export** | funktionieren – **vor jedem Versionswechsel sichern**; der Import erhält Kundennummer/Vertragsnummer, überschreibt bestehende sowie neuere Bereiche nicht mehr und vergleicht seit 0.9.14 auch Checkliste, Reise & Spesen, Messekontakte, Nachbearbeitung, Budget, Team-Infoblatt und Belege (Inhalt statt laufender Nummer); Dateien einer **neueren** Version werden mit Hinweis abgelehnt |
| **Bedienung** *(neu in 0.9.11)* | **ruhiger:** Erfolgsmeldungen erscheinen als kurze Einblendung (kein Wegklicken), Löschen lässt sich **5 Sekunden zurücknehmen** („Rückgängig") statt vorher nachzufragen, **Leads sind im PDF**, der Status „bestätigt/abgesagt" bleibt zuverlässig gespeichert |
| **Einfach-Modus** *(neu in 0.9.12)* | **aufgeräumt:** Startbildschirm mit 6 statt 21 Bedienelementen (Rest über „Mehr …"), Messe-Dialog mit „Messe" + „Mehr …", neue Messe in 3 Feldern, Beispielmesse, Hilfe am Feld, 44-px-Knöpfe; Bestandsnutzer behalten „Alle Funktionen" |
| **PDF & Ausgabe** *(neu in 0.9.12)* | Ausgabe-Knöpfe (PDF, Excel, E-Mail) einheitlich im Dialogfuß; Checkliste als eigenes PDF und im Messebericht gleich sortiert; Team-Infoblatt-PDF mit Titel-Seite, Seite je Abschnitt und Logo-Zeile; seit 0.9.14 Logo überall in derselben Größe |
| **Start & Sprache** *(neu in 0.9.14)* | fragt beim ersten Start **zweisprachig** nach der Sprache (vorbelegt nach Windows-Sprache, Häkchen „nicht mehr fragen"); ruhigerer Start: Lade-Bildschirm sofort, bis die Tabelle wirklich steht |
| **Zugangsdaten** *(neu in 0.9.14, korrigiert in 0.9.15)* | KI-Schlüssel und SMTP-Passwort liegen getrennt in `messesync-data\secrets.dat`, unter Windows mit dem Windows-Benutzerkonto verschlüsselt (DPAPI); Backups enthalten sie nicht mehr (in 0.9.14 blieb die Datei leer – in 0.9.15 behoben) |

Das ist bewusst kein Kleingedrucktes: Die App ersetzt weder ERP noch
Buchhaltung. Sie nimmt Ihnen die Zettelwirtschaft rund um die Messe ab – und
soll dabei nachvollziehbar bleiben.

📖 **Dokumentation & Tutorials:** <https://behnamkaraj.github.io/messesync-releases/>
– Erste Schritte, Messe-Dialog mit seinen fünf Tabs, Lead-Import, Reise & Spesen,
Server-Ablage und Antworten auf häufige Fragen.

**Lizenz:** proprietäre Software, alle Rechte vorbehalten. Diese Fassung ist der
**Release Candidate `1.0.0-rc`**; es gilt die Regelung in § 3 der Lizenz: eine
**Freie Version (0 €)** – dauerhaft kostenlos, auch für Unternehmen – sowie die
Jahreslizenzen **Einzelplatz** (450 €/Jahr) und **Firmenlizenz** (690 €/Jahr, mit
Firmenordner), jeweils auf Rechnung (**kein** Abo); dazu eine kostenlose
Voll-Lizenz auf Antrag für Privatanwender, Vereine und Hochschulen, dazu eine
14-tägige Testlizenz für Unternehmen auf Anfrage. Details:
[Lizenz & Nutzung](#-lizenz--nutzung).

[![Download latest](https://img.shields.io/badge/Download-latest-10b981?logo=github)](../../releases/latest/download/MesseSync-win_x64.zip)

---

## 🧭 Inhalt

- **Loslegen:** [📖 Dokumentation](https://behnamkaraj.github.io/messesync-releases/) · [📥 Download](#-download) · [💻 Systemanforderungen](#-systemanforderungen) · [🚀 Installation](#-installation-windows) · [🧪 Demo-Daten](#-demo-daten-zum-ausprobieren)
- **Im Betrieb:** [🔄 Updates](#-updates) · [🔐 Integrität](#-integrität) · [🔒 Datenschutz](#-datenschutz)
- **Hintergrund:** [💬 Feedback](#-feedback--kontakt) · [📝 Changelog](#-changelog) · [📄 Lizenz & Nutzung](#-lizenz--nutzung) · [👤 Autor](#-autor) · [🇬🇧 English](#-english-short)

---

## 📥 Download

| Plattform | Datei | Hinweis |
|-----------|-------|---------|
| **Windows 11, Windows 10 (x64)** | [`MesseSync-win_x64.zip`](../../releases/latest/download/MesseSync-win_x64.zip) | ZIP mit Programm, `resources.neu` und Lizenzdateien (ca. 4,6 MB), keine Installation – setzt die **WebView2-Runtime** voraus (siehe *Systemanforderungen*) |
| **Alle** | [`LIZENZ.txt`](../../releases/latest/download/LIZENZ.txt) | Lizenztext zum Aufbewahren und Weitergeben – gehört laut Lizenz § 2 in jede Weitergabe |
| **Alle** | [`DRITTANBIETER-LIZENZEN.txt`](../../releases/latest/download/DRITTANBIETER-LIZENZEN.txt) | vollständige Copyright- und Lizenzhinweise der enthaltenen Open-Source-Komponenten |

- Immer die **neueste** Version: [Latest Release](../../releases/latest)
- Alle Versionen mit Änderungen: [Releases](../../releases)
- **Nur die aktuelle Version:** Die Dateien der Entwicklungsstände `0.9.x` werden
  nicht mehr angeboten; ihre Release-Notizen bleiben als Historie stehen.
- macOS- und Linux-Builds werden derzeit nicht veröffentlicht.

---

## 💻 Systemanforderungen

| | |
|---|---|
| **Betriebssystem** | Windows 11 oder Windows 10 (x64) |
| **WebView2-Runtime** | **erforderlich** – darin läuft die Oberfläche |
| **Rechte** | keine Administratorrechte, nur ein **beschreibbarer** Ordner |
| **Platz** | ca. 11 MB Programm (EXE + `resources.neu`) plus Daten; mit eigenem Produktkatalog entsprechend mehr |

MesseSync bringt **kein eigenes Chromium** mit – das ist der Grund, warum die App
unter 10 MB statt 100+ MB groß ist. Die Oberfläche läuft in der
**Microsoft Edge WebView2**-Komponente des Systems:

- **Windows 11:** ist bereits enthalten – nichts zu tun.
- **Windows 10:** in aller Regel über Microsoft Edge vorhanden, aber **nicht
  garantiert** (z. B. LTSC- oder Server-Images, Rechner ohne Edge, firmenseitig
  entfernte Komponenten).

**Prüfen, ob die Runtime vorhanden ist** – PowerShell, eine Zeile:

```powershell
(Get-ItemProperty 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\EdgeUpdate\Clients\{F3017226-FE2A-4295-8BDF-00C3A9A7E4C5}' -ErrorAction SilentlyContinue).pv
```

Kommt eine Versionsnummer (z. B. `158.0.4370.61`), ist alles in Ordnung. Bleibt die
Ausgabe leer, fehlt die Runtime – dann bitte einmalig nachinstallieren:

| Variante | Download | Wann |
|----------|----------|------|
| **Evergreen-Bootstrapper** | [MicrosoftEdgeWebview2Setup.exe](https://go.microsoft.com/fwlink/p/?LinkId=2124703) | ca. 2 MB, lädt den Rest nach – der Normalfall |
| **Standalone Installer (x64)** | [MicrosoftEdgeWebView2RuntimeInstallerX64.exe](https://go.microsoft.com/fwlink/p/?LinkId=2124701) | ca. 180 MB, für Rechner ohne Internetzugang oder zur Sammelinstallation |

Beides sind die **offiziellen Microsoft-Links**; die Installation braucht einmalig
Administratorrechte und wird danach automatisch aktuell gehalten. Hintergrund:
[WebView2 – Verteilung (Microsoft)](https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution).

> **Ohne WebView2 startet MesseSync nicht.** Eine Fehlermeldung aus der App kann
> es dabei nicht geben – die Oberfläche *ist* die fehlende Komponente. Deshalb
> steht der Hinweis hier auf der Download-Seite; das Fenster schließt sich
> stattdessen sofort oder bleibt leer.

Ältere Systeme (**Windows 7 / 8.1**, **Windows Server vor 2016**) werden von
WebView2 nicht mehr unterstützt und damit auch nicht von MesseSync.

---

## 🚀 Installation (Windows)

1. `MesseSync-win_x64.zip` herunterladen und **entpacken** – im ZIP liegen
   `MesseSync-win_x64.exe` und `resources.neu`. Beide Dateien gehören zusammen in
   denselben Ordner; die App startet nur, wenn beide da sind.
2. In einen **beschreibbaren** Ordner legen, z. B. `Dokumente\MesseSync\` oder
   `D:\MesseSync\`.
3. Doppelklick auf die EXE – die App startet ohne Setup, ohne Installation und ohne
   Administratorrechte.
4. Beim ersten Start legt die App ihre Datenordner selbst an.

**Warum ein beschreibbarer Ordner?** MesseSync speichert alle Daten relativ zum
Programmordner (Arbeitsverzeichnis):

```
MesseSync\                     ← hier liegt die EXE
├── MesseSync-win_x64.exe      ← Programm (ca. 2,4 MB)
├── resources.neu              ← Oberfläche, Sprachen, 7zip (ca. 9 MB)
├── LIZENZ.txt                 ← Lizenztext (bitte mitgeben)
├── DRITTANBIETER-LIZENZEN.txt ← Copyright/Lizenzen der Open-Source-Komponenten
├── messesync-data\            ← Messen, Katalog, settings.json
├── messesync-backups\         ← ZIP-Backups
└── .storage\                  ← Fenstergröße, Theme, Sprache
```

`LIZENZ.txt` gehört mit in diesen Ordner: § 2 der Lizenz erlaubt die Weitergabe
der Entwicklungsstände und der Freien Version nur unverändert und **zusammen mit
dem Lizenztext**. Die Datei
wird bei jedem Release neu aus der `LICENSE` des Projekts erzeugt – der Wortlaut
ist identisch, nur ohne Markdown-Zeichen, damit sie sich im Windows-Editor
lesen lässt. `DRITTANBIETER-LIZENZEN.txt` enthält die vollständigen Copyright- und
Lizenzhinweise der Open-Source-Komponenten und wird bei Updates automatisch
mit aktualisiert.

Unter `C:\Program Files\` fehlen dafür in der Regel die Schreibrechte. Beim
Aktualisieren wird nur die EXE ersetzt – diese Ordner bleiben unberührt.

> **Selbst-Update ab 0.9.5:** Liegt die EXE in einem beschreibbaren Ordner,
> lädt und tauscht die App ihr Update selbst (siehe *Updates*). Wer **0.9.4 oder
> älter** installiert hat, muss **einmal** manuell wechseln – diese Versionen
> kennen den In-App-Download noch nicht.

> **Windows warnt beim ersten Start:** Der Build ist nicht mit einem
> kostenpflichtigen Zertifikat signiert. Im Hinweisfenster **Weitere
> Informationen → Trotzdem ausführen** – beide Bildschirme stehen im Kasten
> ganz oben. Die Datei lässt sich vorher per SHA256 prüfen (siehe *Integrität*).

---

## 🧪 Demo-Daten zum Ausprobieren

Wer MesseSync erst kennenlernen will, muss nichts anlegen: das Demo-Paket
enthält einen fertigen Datenstand – Messen, Ausgaben, Personal, Budget und
Adressbuch – ausschließlich mit **fiktiven Beispieldaten**.

| Datei | Inhalt |
|-------|--------|
| [`MesseSync-Demo-Daten.zip`](../../releases/latest/download/MesseSync-Demo-Daten.zip) | ca. 20 KB, fertige `messesync-data\` mit Beispieldaten |

1. ZIP herunterladen.
2. **Neben die EXE** in denselben Ordner entpacken → es entsteht ein Ordner
   `messesync-data\`.
3. MesseSync starten – die Beispieldaten sind sofort da.

```
MesseSync\
├── MesseSync-win_x64.exe
├── resources.neu              ← gehört dazu (aus demselben ZIP)
├── messesync-data\            ← aus dem Demo-ZIP entpackt
└── messesync-backups\
```

> **Achtung, ersetzt eigene Daten:** Das ZIP bringt eine eigene `messesync-data\`
> mit. Wer schon mit echten Daten arbeitet, legt vorher ein Backup an
> (Download-Symbol → *Neues Backup*) – oder startet die Demo in einem
> **separaten** Ordner mit einer zweiten Kopie der EXE.

Zum Ausprobieren der KI-Funktionen ist ein eigener API-Schlüssel nötig
(Einstellungen → KI); im Demo-Paket ist keiner hinterlegt.

---


## 🔄 Updates

> [!IMPORTANT]
> **Seit 0.9.10 aktualisiert sich die App selbst – ohne die EXE zu ersetzen.**
> Der Update-Knopf in der Kopfleiste ist wieder da. Er lädt nur die
> `MesseSync-win-resources.neu` (ca. 9 MB), prüft sie gegen die SHA256-Summe aus
> dem Release und ersetzt damit die Ressourcen-Datei neben der EXE. Die App
> startet anschließend neu – `messesync-data` bleibt unberührt. Läuft die neue
> Oberfläche, entfernt sie die Rückfallkopie `resources.neu.bak` und den
> Update-Ordner selbst; es bleibt kein alter Stand liegen.
>
> **Einmalig von Hand:** Installationen bis 0.9.9 haben die Ressourcen noch **in**
> der EXE eingebettet und können das kleine Update nicht einspielen. Dort einmal
> das ZIP von hier laden und EXE **und** `resources.neu` in den Programmordner
> legen – danach laufen alle weiteren Updates automatisch.

**So aktualisieren Sie von Hand (drei Schritte):**

1. Oben das aktuelle `MesseSync-win_x64.zip` herunterladen (Prüfsumme steht beim
   Asset).
2. Die App beenden und **beide** Dateien in den Programmordner legen –
   `MesseSync-win_x64.exe` und `resources.neu` ersetzen die alten.
3. App starten. Im Info-Dialog steht die laufende Version mit Build-Kennung
   (z. B. `1.0.0-rc (Build 2027-01-01-1115)`).

**Nur die Ressourcen erneuern** (wenn die EXE schon aktuell ist, z. B. nach einem
abgebrochenen Download): [`MesseSync-win-resources.neu`](../../releases/latest/download/MesseSync-win-resources.neu)
herunterladen, die App beenden, die Datei als `resources.neu` neben die EXE legen
(die alte überschreiben) und die App neu starten.

**So funktioniert die Prüfung:**

MesseSync prüft selbst, ob eine neuere Version vorliegt:

- **Wann:** beim Start – höchstens einmal pro Stunde – und jederzeit über
  den **Update-Eintrag** (Download-Symbol) im Kopf-Menü **System**.
- **Wie:** ein einzelner HTTPS-Aufruf an die GitHub-API dieses Repositories
  (`releases/latest`), ohne Anmeldung und ohne Token, mit 8 Sekunden Deadline.
- **Anzeige:** Liegt eine neuere Version vor, färbt sich der Button **blau** und
  bekommt einen kleinen Punkt; der Tooltip nennt die Version, ein Klick öffnet
  den Update-Dialog mit Release-Notizen, Dateigröße und den Buttons
  **Herunterladen** / **Später**. Ohne Neuerung bleibt der Button ruhig – der
  Dialog zeigt dann die Notizen der laufenden Version.
- **Abschalten:** in `messesync-data\settings.json` →
  `"updateCheckEnabled": false`.
- **Anderer Kanal:** in derselben Datei → `"updateRepo": "eigentuemer/repo"`.

Ein Release mit **derselben Versionsnummer** wie die laufende App gilt nur dann nicht als
Update, wenn das Paket identisch ist: Wird ein Release in place nachgebessert (gleiches Tag,
neu gebaute `MesseSync-win-resources.neu`), meldet die App das **nachgebesserte Paket** wie
ein Update – sie vergleicht dafür die SHA256-Summe des Release-Pakets mit der eigenen
`resources.neu`. Nach dem Einspielen sind beide Summen gleich, der Hinweis verschwindet
also von selbst.

**Welches Paket läuft?** Seit dem nachgebesserten 0.9.21-Paket zeigt die App die
**Build-Kennung** des installierten Pakets (z. B. `1.0.0-rc (Build 2027-01-01-1115)`) und die
Kurzform der Paket-Prüfsumme (`Paket f992251`) – im **Info-Dialog** (dort mit dem Knopf
**Version kopieren** für die Support-Anfrage), im **Update-Dialog** unter „Installiert“ und
klein in der Fußzeile.

**Ablauf beim Aktualisieren in der App:**

1. Optional vorher ein Backup anlegen (Download-Symbol → *Neues Backup*).
2. Im Update-Dialog auf **Herunterladen** klicken – die Datei landet in
   `messesync-updates\` neben der EXE, der Fortschritt steht im Dialog. Die App
   bleibt bedienbar.
3. Die App prüft die Datei gegen die **SHA256-Summe des Releases**. Passt sie
   nicht, wird die Datei gelöscht und **nichts** installiert.
4. Auf **Jetzt neu starten** klicken – MesseSync beendet sich, der Helfer
   `apply-update.cmd` tauscht die EXE (die alte bleibt als Rollback-Kopie
   `MesseSync-win_x64-<alte Version>.exe` liegen) und startet die neue Version.
   Beim nächsten Start räumt die App Helfer, Log und alte Rollback-Kopien auf.

Das klappt nur in einem **beschreibbaren** Ordner. Ist der Ordner gesperrt, ein
Release ohne Prüfsumme veröffentlicht oder läuft die App aus einem
Entwicklungs-Build, bleibt der Weg über den Browser: der Button
**Im Browser herunterladen** öffnet die Release-Seite, dort wird die EXE
manuell ersetzt (App schließen → alte EXE ersetzen → neue starten).

---

## 🔐 Integrität

Jedes Release-Asset hat bei GitHub einen **SHA256-Digest** (`sha256:…`), sichtbar
auf der Release-Seite. Prüfen in PowerShell:

```powershell
Get-FileHash .\MesseSync-win_x64.zip -Algorithm SHA256
```

Der ausgegebene Hash muss mit dem Digest des Assets übereinstimmen. Die
`MesseSync-win-resources.neu` (Update-Paket der App) hat einen **eigenen** Digest –
er wird beim In-App-Update automatisch geprüft.

---

## 🔒 Datenschutz

- **Keine Telemetrie**, kein Tracking, keine Cloud-Anbindung.
- Der Update-Check überträgt ausschließlich die Anfrage an `api.github.com` –
  keine Kennungen, keine Inhalte aus der App.
- Alle Arbeitsdaten bleiben lokal im Programmordner, Backups als ZIP in
  `messesync-backups\`.
- Optionale KI-Funktionen sind standardmäßig **aus**. Wird eine KI aktiviert,
  laufen die Anfragen direkt zum eingestellten Anbieter – lokal (Ollama,
  LM Studio) oder mit dem selbst hinterlegten API-Schlüssel. Es gibt keinen
  Zwischenserver.

---

## 📝 Changelog

Jede Version ist mit ihren Änderungen auf der
[Releases-Seite](../../releases) dokumentiert – inklusive Datum, Notizen und
dem zugehörigen Build.

---

## 📄 Lizenz & Nutzung

MesseSync ist **proprietäre Software** von Behnam Karaj / AI & Human Expertise
Venture. **Alle Rechte vorbehalten.**

**1. Eigentum.** Alle Rechte am Quellcode, an der Programmlogik, am UI-Design und
an der Dokumentation liegen beim Entwickler, sofern nicht schriftlich anders
vereinbart.

**2. Entwicklungsstände bis Version 1.0 (0.9.x).** Die Entwicklungsstände `0.9.x`
(zuletzt 0.9.24) sind für alle Anwender – auch für Unternehmen – kostenlos zur
Nutzung, zum Ausprobieren und für Feedback freigegeben. Die vollständigen,
unveränderten Originaldateien dürfen **unentgeltlich** weitergegeben werden,
stets zusammen mit dieser Lizenzdatei (`LIZENZ.txt`) und allen
Copyright-Hinweisen. Nicht gestattet sind Verkauf, Vermietung, Bereitstellung
gegen Entgelt oder im Rahmen eines bezahlten Angebots, die Veränderung des
Programms, abgeleitete Werke sowie das Entfernen oder Verdecken von Copyright-
und Lizenzhinweisen. **Ab dem Release Candidate `1.0.0-rc` gilt Abschnitt 3**;
die Weitergabe-Regel dieses Abschnitts gilt für die Freie Version entsprechend.

**3. Ab Version 1.0 – Freie Version und Lizenzen.**

| Nutzung | Regelung |
|---------|----------|
| **Freie Version** – Messen, Kosten, Personal, Ausstellungsstücke, Adressbuch, Exponatenkatalog, Dokumente, Back-up, Tabellen- und Kartenansicht, Druck/PDF, Excel, Export/Import | **0 €**, dauerhaft kostenlos, **auch für Unternehmen**; PDF-Ausgaben tragen den Aufdruck „Freie Version“; die Funktionen der Bezahlpakete sind sichtbar, aber gesperrt |
| **Einzelplatz** – ein Arbeitsplatz, alle Funktionen außer dem Firmenordner, E-Mail-Support aus Stuttgart | **450 € / Jahr**, zzgl. MwSt., auf Rechnung |
| **Firmenlizenz** – mehrere Arbeitsplätze im Firmennetzwerk, Firmenordner (Server-Ablage), prioritierter Support, 1 Stunde 1:1-Einrichtung pro Jahr | **690 € / Jahr**, zzgl. MwSt., auf Rechnung |
| Privatanwender, gemeinnützige Vereine, Hochschulen und Bildungseinrichtungen | **kostenlose Voll-Lizenz auf Antrag** per E-Mail an `kontakt@messesync.de` |
| **Testlizenz für Unternehmen** | **14 Tage** voller Funktionsumfang (einschließlich Firmenordner), unverbindlich, auf Anfrage per E-Mail an `kontakt@messesync.de`; je Unternehmen und Gerät einmal |

**Laufzeit:** Jahreslizenz, **keine** automatische Verlängerung (kein Abo). Die
Lizenz wird **offline** auf dem Rechner geprüft (signierte Lizenzdatei
`lizenz.json`); ohne gültige Lizenz läuft die Anwendung als Freie Version weiter –
es wird nichts abgeschaltet.

**4. Lokal und offline.** Die App arbeitet vollständig auf dem Rechner des
Anwenders: kein Lizenzserver, keine Online-Aktivierung, keine Telemetrie. Der
Lizenzhinweis im Info-Dialog („Über“) beschreibt genau diese Regelung.

**5. Haftungsausschluss.** Die Software wird „wie besehen“ ohne jegliche
Gewährleistung bereitgestellt; für Datensicherungen ist der Anwender
verantwortlich (Backups legt die App als ZIP in `messesync-backups\` an).

Fragen zur Lizenz gerne als
[Issue](https://github.com/BehnamKaraj/messesync-releases/issues).

---

## 💬 Feedback & Kontakt

MesseSync 1.0 ist als Release Candidate veröffentlicht – Rückmeldungen sind jetzt
besonders wertvoll: egal ob Fehler, unklare Bedienung oder ein fehlender Wunsch.
Was bis zur finalen Version 1.0.0 gemeldet wird, wird geprüft und nachgebessert.

- **Am schnellsten:** [`MesseSync-Demo-Daten.zip`](../../releases/latest/download/MesseSync-Demo-Daten.zip)
  neben die EXE entpacken, mit erfundenen Messen ausprobieren – und dann schreiben,
  was gefehlt hat. Ohne Anmeldung, ohne dass Daten irgendwohin gehen.
- **Fragen und Ideen:** [Diskussionen](https://github.com/BehnamKaraj/messesync-releases/discussions).
  In **„Fragen & Hilfe“** gehört alles, was mit „wie mache ich …“ beginnt – eine passende
  Antwort lässt sich als **beste Antwort** markieren. In **„Ideen & Wünsche“** fehlende
  Funktionen, einen Vorschlag pro Thema, damit man dafür stimmen kann. Bitte **keine**
  Kunden-, Kontakt- oder Zugangsdaten posten – der Bereich ist öffentlich.
- **Fehler melden:** ebenfalls als Diskussion in **„Fragen & Hilfe“**. Hilfreich sind die
  **Version mit Build-Kennung** aus dem Info-Dialog (dort auch **Version kopieren**), das
  Betriebssystem und ein Satz dazu, was Sie gerade getan haben.
- **Protokoll mitschicken:** In der App unter **Einstellungen → Protokoll &
  Diagnose → „Protokoll speichern …“**. Die Datei bleibt auf Ihrem Rechner – Sie
  entscheiden, ob Sie sie anhängen.
- **Wünsche:** gern ebenfalls als Issue, am besten mit Anwendungsfall („wir haben
  12 Messen im Jahr und brauchen dafür …“). Genau solche Sätze fließen in die
  Planung ein.
- **Antwort:** in der Regel innerhalb von zwei Werktagen.

> Bitte **keine Zugangsdaten** (Passwörter, API-Schlüssel, SMTP-Zugänge) in Issues
> posten – für die Fehlersuche werden sie nie gebraucht.

---

## 👤 Autor

**Behnam Karaj** – Idee, UI-Design und Entwicklung

Fragen, Fehlerberichte und Wünsche gerne als
[Issue](https://github.com/BehnamKaraj/messesync-releases/issues) melden.

© 2026 MesseSync

---

## 🇬🇧 English (short)

**MesseSync** is a lightweight desktop app for managing trade-fair
participations: events, costs, staff, exhibits, an address book and a product
catalog – including printing and Excel export.

> **Release candidate – version `1.0.0-rc`.** The feature list is final: until
> version **1.0.0** only bugs are fixed, no new features are added. The build is
> **ready for productive use** – and still: **back up regularly** (backup as ZIP)
> and do not keep your only copy here.

**Download:** [`MesseSync-win_x64.zip`](../../releases/latest/download/MesseSync-win_x64.zip)
– Windows 10/11 (x64), portable, no installer, no admin rights. The ZIP contains
the program `MesseSync-win_x64.exe`, `resources.neu` (UI, languages, 7zip),
`LIZENZ.txt` and `DRITTANBIETER-LIZENZEN.txt`. Put the EXE and `resources.neu`
together into the same folder; keep the licence files alongside them.

> **Windows warns on first start – that is normal.** The build is not signed with
> a paid certificate. Click **More info**, then **Run anyway**; both screens are
> shown at the top of this page. (The "Run anyway" button appears **only after**
> clicking "More info".) The file can be verified by its SHA256 sum.

**Requires the Microsoft Edge WebView2 Runtime.** It is included in Windows 11; on
Windows 10 it is usually present through Edge but *not guaranteed* (LTSC or
Server images, machines without Edge). See *Systemanforderungen* for the
one-line PowerShell check and the official Microsoft installer links.

Put the EXE **and** `resources.neu` into a writable folder (e.g.
`Documents\MesseSync\`) and start the EXE. The app creates its data folders next
to the program:

```
MesseSync\
├── MesseSync-win_x64.exe  ← program (~2.4 MB)
├── resources.neu          ← UI, languages, 7zip (~9 MB)
├── LIZENZ.txt             ← licence text (please keep and pass it on)
├── DRITTANBIETER-LIZENZEN.txt ← third-party licences and copyright notices
├── messesync-data\        ← events, catalog, settings.json
├── messesync-backups\     ← ZIP backups
└── .storage\              ← window size, theme, language
```

Every release also ships `LIZENZ.txt`, the plain-text version of the project's
`LICENSE` – section 2 allows passing the development builds (and, by reference,
the Free version) on only unchanged and together with that licence text – and
`DRITTANBIETER-LIZENZEN.txt` with the full copyright and licence notices of all
bundled open-source components.

**Updating:** from 0.9.10 the app updates itself without touching the EXE – the
update dialog downloads the release's `MesseSync-win-resources.neu` (~9 MB) into
`messesync-updates\`, verifies it against the release's `sha256` digest, replaces
`resources.neu` (the previous one is kept as `resources.neu.bak` until the new version has
started; then the backup and the update folder are removed automatically) and
restarts via `restartProcess()`. If the folder is not writable, the release has no
checksum or the app runs as a development build, use **Download in browser**,
then close MesseSync, replace the files and start the new EXE – the data folders
stay untouched.
Installations **up to 0.9.9** embed their resources in the EXE and must switch to
the two-file layout manually **once** (download the ZIP, replace EXE and
`resources.neu`); afterwards they receive the small updates automatically.
This repository is the official update channel: the app checks
`releases/latest` at the start – at most once per hour (it can be disabled with
`"updateCheckEnabled": false` in `messesync-data\settings.json`) – and highlights
the header's update trigger when a genuinely newer version exists **or** when the
release of the same version ships a refreshed package (same tag, a `sha256` digest
that differs from the local `resources.neu`).

Every release asset ships with a `sha256` digest; verify it with
`Get-FileHash .\MesseSync-win_x64.zip -Algorithm SHA256` (the update payload
`MesseSync-win-resources.neu` has its own digest, checked by the app itself).

**Licence:** proprietary software, all rights reserved. Version 1.0 comes in three
packages: the **Free version** (€0, permanently free – including commercial use),
the **Single-workstation licence** (€450 per year, plus VAT) and the **Company
licence** (€690 per year, plus VAT, adding the company folder for server storage).
Both paid licences are yearly licences on invoice – no automatic subscription;
private users, non-profit clubs, universities and schools can request a **free full
licence** by e-mail (`kontakt@messesync.de`). There is no trial licence – the Free
version is the way to try it. Licences are verified offline (signed `lizenz.json`);
without a licence the app keeps running as the Free version. No licence server, no
telemetry, no tracking. © 2026 Behnam Karaj
