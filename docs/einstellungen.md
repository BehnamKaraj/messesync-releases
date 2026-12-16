# Einstellungen

![Einstellungen mit Währung, Darstellung, Sprache und SMTP](img/einstellungen.png)

*Die Einstellungen: Währung, Darstellung, Vorschauzeitraum, Sprache – rechts der
E-Mail-Versand.*

| Bereich | Wirkung |
| --- | --- |
| **Standard-Währung** | wird bei neuen Kostenpositionen vorausgewählt |
| **Dark Mode** | dunkle Oberfläche; wirkt sofort, nicht nur nach dem Neustart |
| **Vorschauzeitraum** | legt fest, ab wann eine Messe den Status „Kommend“ bekommt |
| **Sprache** | Deutsch oder Englisch für die gesamte Oberfläche |
| **E-Mail-Versand (SMTP)** | nötig für „Messe senden“ und „E-Mail an Team“; mit Test-E-Mail prüfbar |
| **Protokoll & Diagnose** | schreibt ein Protokoll für die Fehlersuche und speichert es als Datei |
| **Firmenordner** | optional: einen Ordner auf dem eigenen Server als Sicherung nutzen – nur als **Netzlaufwerk mit Laufwerksbuchstaben** und Schreibrecht, siehe [Firmenordner](server-ablage.md) |

## Anzeigeeinstellungen

![Anzeigeeinstellungen für die Messe-Tabelle](img/anzeigeeinstellungen.png)

*Anzeigeeinstellungen: welche Spalten die Tabelle zeigt und wie sie gefiltert
wird.*

Über **Anzeigeeinstellungen** in der Kopfleiste bestimmen Sie, welche Spalten die
Messe-Tabelle zeigt – praktisch, wenn auf einem kleinen Bildschirm nur Stand und
Kosten interessieren.

## Protokoll speichern

Unter **Protokoll & Diagnose** liegt der Knopf **Protokoll speichern …**. Die
Datei enthält Version, Systemangaben, die laufende Sitzung und den Schluss des
Protokolls – genau das, was bei einer Fehlermeldung gebraucht wird. Das Protokoll
bleibt auf dem Rechner; nichts wird automatisch verschickt.

## Darstellung des Fensters

Die Oberfläche nutzt fest den **Kompakt-Standard (88 %)**: derselbe Inhalt passt
auf große und kleine Monitore, Text und Symbole sind einen Tick größer als in der
früheren 85-%-Stufe. Eine Auswahl in den Einstellungen gibt es nicht mehr.

Das Fenster lässt sich bis 960 × 560 verkleinern; auf schmalen Fenstern brechen die
vier Spalten des Messe-Dialogs auf zwei Reihen um, ebenso die Einstellungen und die
Werkzeugleiste.

## Dialoggrößen

Dialoge, die nicht das ganze Fenster brauchen (Backup, Info, Anzeigeeinstellungen,
Update, Messe senden, E-Mail-Entwurf, Firmenordner, Beleg-Vorschau), haben **eine
gemeinsame Größe**: 1000 Pixel breit und mindestens 60 % der Fensterhöhe. Kleine
Bestätigungen bleiben schmal (520 Pixel).

**Die PDF-Druckvorschau ist die Ausnahme:** Sie öffnet **so groß wie die
Arbeitsflächen** – also praktisch im ganzen Fenster, mit demselben Abstand zum Rand und
denselben runden Ecken wie die anderen großen Dialoge – und **skaliert nicht mit** der
festen Kompakt-Darstellung (88 %): das PDF sieht immer gleich aus. Der
Grund ist technisch: Der PDF-Betrachter zeichnet die Seite selbst in Pixeln, ein
zusätzlicher Layout-Zoom würde sie doppelt verkleinern und unscharf machen.