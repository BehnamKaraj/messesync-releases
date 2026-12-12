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
| **Darstellung** | Größe der Oberfläche: Kompakt (85 %), Normal, Groß, automatisch |
| **E-Mail-Versand (SMTP)** | nötig für „Messe senden“ und „E-Mail an Team“; mit Test-E-Mail prüfbar |
| **Protokoll & Diagnose** | schreibt ein Protokoll für die Fehlersuche und speichert es als Datei |
| **Server-Ablage** | optional: einen Ordner auf dem eigenen Server als Sicherung nutzen – nur als **Netzlaufwerk mit Laufwerksbuchstaben** und Schreibrecht, siehe [Server-Ablage](server-ablage.md) |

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

## Darstellung (Bildschirmgröße)

Unter **Darstellung** legen Sie fest, wie groß die Oberfläche erscheint – praktisch,
wenn derselbe Rechner mal an einem kleinen Notebook und mal an einem großen Monitor
hängt:

| Stufe | Wirkung |
| --- | --- |
| **Kompakt (85 %)** | Standard – dieselbe Menge Inhalt wie auf einem großen Monitor |
| **Normal (100 %)** | unveränderte Größe |
| **Groß (115 %)** | größere Schrift und Abstände |
| **Automatisch nach Fensterbreite** | verkleinert nur; Referenz sind 1600 px Fensterbreite |

Die Einstellung wirkt sofort und bleibt auf diesem Rechner gespeichert. Das Fenster
lässt sich bis 1100 × 700 verkleinern; auf schmalen Fenstern brechen die vier Spalten
des Messe-Dialogs auf zwei Reihen um, ebenso die Einstellungen und die Werkzeugleiste.

## Dialoggrößen

Dialoge, die nicht das ganze Fenster brauchen (Backup, Info, Anzeigeeinstellungen,
Update, Messe senden, E-Mail-Entwurf, Staffguide-Messeangaben, Server-Ablage,
Beleg-Vorschau), haben **eine gemeinsame Größe**: 860 Pixel breit und mindestens 60 %
der Fensterhöhe. Kleine Bestätigungen bleiben schmal (520 Pixel).

**Die PDF-Druckvorschau ist die Ausnahme:** Sie öffnet **so groß wie die
Arbeitsflächen** – also praktisch im ganzen Fenster, mit demselben Abstand zum Rand und
denselben runden Ecken wie die anderen großen Dialoge – und **skaliert nicht mit** der
Darstellung: das PDF sieht bei *Kompakt (85 %)*, *Normal* und *Groß* gleich aus. Der
Grund ist technisch: Der PDF-Betrachter zeichnet die Seite selbst in Pixeln, ein
zusätzlicher Layout-Zoom würde sie doppelt verkleinern und unscharf machen.