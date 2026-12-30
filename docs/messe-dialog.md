# Der Messe-Dialog

Der Messe-Dialog ist das Herz von MesseSync: Alles, was zu einer Messe gehört,
hängt hier an einem Ort. Sie öffnen ihn über **Details** in der Zeile einer
Messe.

Oben stehen Name, Ort und Zeitraum, darunter fünf Tabs:

| Tab | Inhalt |
| --- | --- |
| **Messe** | Stammdaten, Messedaten, Management, Zusatzinfos, Notizen – zusätzlich Status, Kostenrahmen und die PDF-Druckauswahl |
| **Veranstalter** | Ausrichter, Ansprechpartner, Dokumente des Veranstalters |
| **Reise & Spesen** | Reisepositionen je Person mit Datum, Kategorie, Betrag und Beleg – mit **KI anwenden** für einen Vorschlag |
| **Messekontakte** | Kontakte vom Messestand – erfassen, importieren, nachfassen |
| **Nachbearbeitung** | Messeziele (Soll) und Soll-Ist-Vergleich nach der Messe |

## Tab „Messe“

![Messe-Dialog, Tab „Messe“: Stammdaten, Halle und Stand, Management, Status & Budget und die PDF-Druckauswahl](img/Messe_01.jpg)

*Der Tab „Messe“: Stammdaten, Halle und Stand, Management und Notizen – rechts der Rahmen
mit Status, Budget und PDF-Druckauswahl.*

Der bisherige Dialog, unverändert vollständig:

- **Stammdaten:** Name, Stadt, Land, Zeitraum, Status
- **Messedaten:** Halle, Stand, Standgröße, Standnummer
- **Management:** Kosten, [Personal](team.md#personalaufstellung-einer-messe), [Ausstellungsstücke](exponate.md), [Team-Infoblatt](infoblatt.md#team-infoblatt), [Checkliste](infoblatt.md#checkliste-mit-fristen) – neben *Checkliste erstellen/bearbeiten* öffnet **KI anwenden** einen kleinen Dialog, der Aufgaben für die Checkliste vorschlägt (siehe [KI-Assistent](ki-assistent.md))
- **Zusatzinfos und Notizen**

Rechts neben den Notizen liegen **Status und Budget** (Plan · Ist · Rest) sowie
die **PDF-Druckauswahl**: Sie bestimmen mit Häkchen, welche Bereiche im Bericht
landen – zum Beispiel Kosten, Personal, Ausstellungsstücke oder der Reise-Abschnitt.

Der Rahmen steht rechts neben den Notizen (im Bild oben zu sehen): **Plan · Ist · Rest**
und die Häkchen der PDF-Druckauswahl – ohne die Seite zu strecken.

Der **Kopie-Knopf** im Fuß des Dialogs übernimmt die Messe in ein anderes Jahr
oder als Vorlage für die nächste Ausgabe.

## Tab „Veranstalter“

![Tab „Veranstalter“: Ausrichter mit Kontaktdaten, Ansprechpartner und Dokumente des Veranstalters](img/Messe_02.jpg)

*Der Tab „Veranstalter“: Ausrichter mit Kundennummer und Vertragsnummer, die
Ansprechpartner des Veranstalters und seine Dokumente.*

- **Ausrichter:** Name, Website, E-Mail, Adresse, Kundennummer, Vertragsnummer
- **E-Mail-Zeile mit zwei Knöpfen:** der Briefumschlag öffnet das Mailprogramm mit der Adresse und dem Messenamen als Betreff; der Knopf **KI anwenden** (Sparkle-Symbol) daneben entwirft die Nachfass-Mail aus den Daten der Messe (siehe [KI-Assistent](ki-assistent.md))
- **Ansprechpartner:** die Kontakte des Veranstalters, mit einem Klick aus dem
  Adressbuch übernommen
- **Dokumente:** Anmeldung, Standordnung, AGB – abgelegt in der eigenen Kategorie
  *Dokumente des Veranstalters*

Der **Dokumente-Dialog** führt Messedokumente, Design & Entwurf, Grafikdesign,
Veranstalter-Dokumente und die Belege getrennt – die Zahl in Klammern zeigt, wie viel dort
liegt (siehe [Infoblatt, Checklisten & Dokumente](infoblatt.md#dokumente)).

Bestellungen und Zahlungsstatus gibt es hier bewusst **nicht**: Diese Formulare
gehören dem Veranstalter und ändern sich von Messe zu Messe. Dafür sind die
Unterlagen des Veranstalters der richtige Platz.

## Tab „Reise & Spesen“

![Tab „Reise & Spesen“: Positionen je Person mit Datum, Kategorie, Betrag und Beleg](img/Messe_03.jpg)

*Der Tab „Reise & Spesen“: je Zeile Person, Datum, Kategorie, Betrag, Notiz und
Beleg – darüber die Summenzeile mit Anzahl, Anreise und Gesamtsumme.*

Jede Zeile ist eine **Position**: Person · Datum · Kategorie · Betrag · Notiz ·
Beleg. So lassen sich Anreise, Hotel, Verpflegung und Nebenkosten einzeln
nachvollziehen, statt nur eine Summe je Person zu führen.

- **Kopfleiste über den Eingaben:** **KI anwenden** (schlägt Positionen je Person und
  Kategorie vor – editierbare Vorschau, Übernahme nur auf Klick, die Gesamtsumme wandert
  automatisch in die Kostenaufstellung; siehe [KI-Assistent](ki-assistent.md)), Personal
  übernehmen, Belege öffnen, Excel-Export, Beträge in die Kosten übernehmen
- **Belege** werden als Dokumente in der Kategorie *Reisebelege* abgelegt – keine
  Bilddateien in der Datendatei
- **Duplizieren** je Zeile übernimmt eine Position ohne Betrag und Beleg
- die **Summenzeile** über der Tabelle zählt Positionen und Beträge
- im PDF-Bericht erscheint der Abschnitt *Reise & Spesen*, wenn das Häkchen in
  der Druckauswahl gesetzt ist

## Tab „Messekontakte“

![Tab „Messekontakte“: Kontakte vom Stand mit Qualität A–C, Nachbereitungsstatus und Excel-Import](img/Messe_04.jpg)

*Der Tab „Messekontakte“: oben Suche und Filter (Qualität, Nachbereitung, Reihenfolge),
darunter die Tabelle mit E-Mail, Telefon, Mitarbeiter und den Knöpfen Auge, Mail, Sparkle
und Löschen.*

Messekontakte sind Kontakte vom Messestand – Interessenten, mit denen Sie nachfassen
wollen. Sie liegen getrennt vom Adressbuch, damit ein Messekontakt kein Kundenkontakt
wird, nur weil er auf der Liste steht.

- **Import-Assistent:** Excel- oder CSV-Datei wählen, Blatt und Kopfzeile
  festlegen, Spalten einzeln einem Zielfeld zuordnen. Der Assistent prüft
  Dubletten, zeigt vorher, wie viele Zeilen übernommen werden, und überspringt
  Zeilen ohne Name und Firma
- **Tabelle:** E-Mail, Telefon und Mitarbeiter als eigene Spalten; der Mitarbeiter wird
  aus dem Personal der Messe gewählt, der Mail-Knopf steht je Zeile bereit und ein Klick
  aufs **Auge** öffnet die vollständige Notiz in einem beschreibbaren Fenster
- **Suche, Filter und Sortierung:** über alle Felder, nach Qualität (A–C) und
  Nachbereitungsstatus

- **Nachfass-Mail entwerfen:** das **Sparkle-Symbol** je Zeile baut aus Messe und Messekontakt einen fertigen Prompt – kopieren oder von der KI schreiben lassen; „Als E-Mail senden“ öffnet das Mailprogramm mit Empfänger, Betreff und Text (siehe [KI-Assistent](ki-assistent.md))

![Notiz-Fenster mit dem vollständigen Text eines Messekontakts](img/leads-notiz.png)

*Das Auge öffnet die ganze Notiz – in der Tabellenzelle wäre sie abgeschnitten. Seit dem
Nachtrag zu 0.9.24 steht der Text in einem beschreibbaren Feld: **Abbrechen** verwirft die
Eingabe, **Speichern** schreibt sie in `leads.json`.*

## Tab „Nachbearbeitung“

![Tab „Nachbearbeitung“: Messeziele, Soll-Ist-Vergleich und Messeerfolg (Kosten je Kontakt, Zielerreichung)](img/Messe_05.jpg)

*Tab „Nachbearbeitung“: Messeziele, Soll-Ist-Vergleich und Messeerfolg (Kosten je Kontakt,
Zielerreichung).*

Im Tab **Nachbearbeitung** halten Sie nach der Messe fest, was erreicht wurde:
Messeziele (Soll) und den automatischen **Soll-Ist-Vergleich** aus den
Messekontakten (Qualität A/B/C), den Ist-Kosten, manuell erfassten Terminen und
der Budget-Obergrenze. Dazu kommen qualitative Felder wie Wettbewerb, Logistik,
Fazit und Empfehlung. Gespeichert wird automatisch beim Ändern; der Bericht kann
über die Druckauswahl als eigener Abschnitt im Messe-PDF erscheinen.

Der Block **Messeerfolg** rechnet daraus drei Kennzahlen: **Kosten je Messekontakt**,
**Kosten je A-Kontakt** und die **Zielerreichung** (Ist-Kontakte gegen das Ziel in Prozent).
Steht im Vorjahr eine Messe mit demselben Namen, kommt der Vergleich dazu („Vorjahr
(Messe …): … € je Messekontakt“ samt Prozent zum Vorjahr). Fehlt eine Größe, steht dort „–“
statt einer erfundenen Null.

## Drucken und PDF

Am Fuß des Dialogs erzeugt **PDF erstellen** den Messebericht. Vorher wird er als
Vorschau gezeigt: oben die Messe-Details, darunter die Bereiche, die in der
Druckauswahl ein Häkchen haben – Budgetplan, Kosten, Personal, Ausstellungsstücke,
Checkliste und Reise & Spesen.

![PDF-Vorschau mit Messe-Details und Budgetplan](img/pdf-vorschau.png)

*Die PDF-Vorschau vor dem Speichern: Messe-Details, danach der Budgetplan mit
seinen Kategorien.*
