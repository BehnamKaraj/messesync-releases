# Einstellungen & Anzeige

![Einstellungen: Währung, Dark Mode, Sprache, Firmenordner, eigenes Logo für alle PDFs und E-Mail-Versand](img/Settings_Filter_etc_01.jpg)

*Die Einstellungen: links Programm-Optionen und E-Mail-Versand, rechts Firmenordner,
Eigenes Logo und Protokoll.*

| Bereich | Wirkung |
| --- | --- |
| **Standard-Währung** | wird bei neuen Kostenpositionen vorausgewählt |
| **Dark Mode** | dunkle Oberfläche; wirkt sofort, nicht nur nach dem Neustart |
| **Hilfetexte an Knöpfen** | erklärt die beschrifteten Knöpfe und Menüs im Kopf beim Überfahren per Tooltip; in der kompakten Ansicht („Nur Symbole“) sind die Tooltips immer an |
| **Vorschauzeitraum** | legt fest, ab wann eine Messe den Status „Kommend“ bekommt |
| **Sprache** | Deutsch oder Englisch für die gesamte Oberfläche |
| **Eigenes Logo (PDF)** | Kundenlogo für **alle** PDF-Ausgaben (seit 22.12.2026, eigener Bereich in der rechten Spalte zwischen Firmenordner und Protokoll): Vorschau in der Kopfzeilen-Optik, **Logo wählen …** (PNG, JPG oder SVG – wird rechtsbündig in den festen Kasten 150 × 42 pt eingepasst, nichts wird verzerrt) und **Entfernen**. Jede PDF-Seite trägt denselben Kopf: Titel links, Logo rechts, darunter eine feine Linie und rechtsbündig „by“ mit dem MesseSync-Logo; ohne eigenes Logo steht an der Logostelle das MesseSync-Logo groß. Abgelegt als `messesync-data\branding\logo.png` (im Backup enthalten); übernommen erst mit **Speichern**, „Abbrechen“ lässt alles, wie es war |
| **E-Mail-Versand (SMTP)** | Schalter **E-Mail-Versand aktivieren**: aus → alle SMTP-Felder und der Test-Knopf sind gesperrt (Werte bleiben gespeichert; „Messe senden“ nutzt dann das Standard-Mailprogramm). Alte Einstellungen ohne Schalter gelten als an, sobald Server und Absender eingetragen sind. SMTP ist nötig für „Messe senden“ und „E-Mail an Team“; mit Test-E-Mail prüfbar (prüft die aktuell eingetragenen Werte, Speichern nicht nötig, zeigt während des Versands einen Lade-Hinweis), Felder stehen zweispaltig; Port 465 nutzt implizites SSL/TLS, andere SSL-Ports STARTTLS. Das **Passwort** liegt nicht in `settings.json`, sondern in `messesync-data\secrets.dat` (unter Windows mit dem Benutzerkonto verschlüsselt, **nicht** im Backup) |
| **Protokoll & Diagnose** | schreibt ein Protokoll für die Fehlersuche und speichert es als Datei |
| **Firmenordner** | optional: einen Ordner auf dem eigenen Server als Sicherung nutzen – nur als **Netzlaufwerk mit Laufwerksbuchstaben** und Schreibrecht, siehe [Firmenordner](server-ablage.md); „Server-Messen anzeigen“ steuert Liste und Wolken-Badge. Schalter **Firmenordner verwenden** aus → Speicherort, Name, Knöpfe und „Server-Messen anzeigen“ sind gesperrt (Werte bleiben gespeichert). Beim Öffnen der Einstellungen wird der Ordner nur lesend geprüft; fehlt er, warnt der Bereich ganz oben (vor den Feldern, mit Warn-Icon), die Angaben bleiben gespeichert |

## Anzeigeeinstellungen

![Anzeige & Filter: Spalten der Tabelle, Filter und die Schalter der Statusleiste](img/Settings_Filter_etc_02.jpg)

*Anzeige & Filter: Spalten der Tabelle, Filter und die Schalter der Statusleiste.*

Über **Ansicht → Anzeige & Filter …** im Kopfmenü bestimmen Sie, welche Spalten die
Messe-Tabelle zeigt – praktisch, wenn auf einem kleinen Bildschirm nur Stand und
Kosten interessieren. Im Dashboard ist der Eintrag gesperrt (dort gibt es keine Tabelle;
der Tooltip sagt das).

Der Bereich **Budget, Gesamtkosten und Statusleiste** hat **drei** Schalter:
**Budget und Gesamtkosten anzeigen** steuert die Spalte „Budget“ und die
Gesamtkosten (Summen in der Statusleiste und im PDF), **Nachrichten in der
Statusleiste anzeigen** die Nachrichten (ausgeblendete Messen, Firmenordner,
Update) und **Zahlen in der Statusleiste anzeigen** die Statuszahlen der
Jahresübersicht links („12 geplant“, „4 kommend“, „8 bestätigt“, „2 abgesagt“ …
– alle Messen des Jahres nach derselben Badge-Logik wie in der Tabelle,
unabhängig von Tabellenfilter und Suche). Darunter stellt der Schieberegler
**Wechseltempo der Statusleiste** ein, wie lange jede Zeile stehen bleibt
(10–60 s, Vorgabe 10 s); das Tempo gilt gemeinsam für Zahlen, Meldungen und
Summen. Was aus ist, wird nicht angezeigt und nichts erzeugt – ohne
Budget/Gesamtkosten fehlen Spalte und Summenzeile im PDF, die Nachrichten
bleiben; ohne Nachrichten bleiben Summen und Zahlen; ohne Zahlen bleibt der
linke Ausgleichsplatz; sind **alle drei** aus, fehlt die Statusleiste samt
Abstand. Das Speichern hier lässt die übrigen Einstellungen (Firmenordner,
SMTP, Sprache, Darstellung, Währung, Vorschauzeitraum) unangetastet.

## Protokoll speichern

Unter **Protokoll & Diagnose** liegt der Knopf **Protokoll speichern …**. Die
Datei enthält Version, Systemangaben, die laufende Sitzung und den Schluss des
Protokolls – genau das, was bei einer Fehlermeldung gebraucht wird. Das Protokoll
bleibt auf dem Rechner; nichts wird automatisch verschickt.

## Dokumentation im Programm

![Dokumentation: die Anleitung steckt im Programm und funktioniert auch ohne Internet](img/Settings_Filter_etc_05.jpg)

*Die Anleitung steckt im Programm und funktioniert auch ohne Internet.*

Im Kopfmenü **Hilfe** liegen **Hilfe** (die Anleitung im Programm, 20 Kapitel, zweisprachig)
und **App Info**. Die Hilfe wird mitgeliefert und braucht kein Netz; sie ist die Kurzfassung
– diese Website hier ist die ausführliche Fassung mit Screenshots und Beispielen. **App
Info** nennt Version, Build-Kennung und Paket (`Version kopieren` legt alles für eine
Support-Anfrage in die Zwischenablage) sowie die Open-Source-Liste.

## Darstellung des Fensters

Die Oberfläche nutzt fest den **Kompakt-Standard (88 %)**: derselbe Inhalt passt
auf große und kleine Monitore, Text und Symbole sind einen Tick größer als in der
früheren 85-%-Stufe. Eine Auswahl in den Einstellungen gibt es nicht mehr.

Das Fenster lässt sich bis 960 × 560 verkleinern; auf schmalen Fenstern brechen die
vier Spalten des Messe-Dialogs auf zwei Reihen um, ebenso die Einstellungen.

## Dialoggrößen

Dialoge, die nicht das ganze Fenster brauchen (Backup, Info, Anzeigeeinstellungen,
Update, Messe senden, E-Mail-Entwurf, Checklisten-KI, Firmenordner, Beleg-Vorschau),
haben **eine gemeinsame Größe**: 1000 Pixel breit und mindestens 60 % der
Fensterhöhe. Kleine Bestätigungen bleiben schmal (520 Pixel).

**Die PDF-Druckvorschau ist die Ausnahme:** Sie öffnet **so groß wie die
Arbeitsflächen** – also praktisch im ganzen Fenster, mit demselben Abstand zum Rand und
denselben runden Ecken wie die anderen großen Dialoge – und **skaliert nicht mit** der
festen Kompakt-Darstellung (88 %): das PDF sieht immer gleich aus. Der
Grund ist technisch: Der PDF-Betrachter zeichnet die Seite selbst in Pixeln, ein
zusätzlicher Layout-Zoom würde sie doppelt verkleinern und unscharf machen.