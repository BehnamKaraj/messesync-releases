# MesseSync – Dokumentation

> Messebeteiligungen planen, durchführen und abrechnen – ohne Cloud, ohne Konto,
> ohne Installation. Diese Seiten sind die ausführliche Anleitung: vom ersten
> Start über den Messe-Dialog bis zum Lead-Import.

!> **Vorabversion in Entwicklung.** MesseSync ist mit `0.9.x` noch **keine fertige
Software**: Funktionen kommen hinzu und können sich ändern, Datenformate können
sich zwischen Versionen anpassen. Wenn Sie schon echte Messen damit führen,
sichern Sie regelmäßig (Sicherung als ZIP). Was hier beschrieben ist, ist geprüft
und beschreibt den Stand von Version **0.9.6** – der Rest kommt Schritt für
Schritt.

!> **Diese Dokumentation ist noch nicht vollständig.** Sie deckt nicht alles ab,
was das Programm kann – fehlende Kapitel kommen Schritt für Schritt dazu. Wenn Sie
etwas vermissen oder nicht weiterkommen: kurz melden, dann wird es ergänzt.

## Wo fange ich an?

| Ich möchte … | Seite |
| --- | --- |
| MesseSync zum ersten Mal starten | [Erste Schritte](erste-schritte.md) |
| wissen, was die vier Tabs im Messe-Dialog machen | [Der Messe-Dialog](messe-dialog.md) |
| Budget und Kosten planen | [Budget & Kosten](budget.md) |
| Personal und Exponate pflegen | [Personal & Exponate](personal-exponate.md) |
| eine Messe in ein anderes Jahr übernehmen | [Import & Export](import-export.md) |
| den KI-Assistenten einrichten | [KI-Assistent](ki-assistent.md) |
| ein Problem lösen | [Fragen & Antworten](faq.md) |
| die aktuelle Version herunterladen | [Downloads](https://github.com/BehnamKaraj/messesync-releases/releases/latest) |

![Hauptfenster von MesseSync mit der Messetabelle für 2027](img/hauptfenster.png)

*Das Hauptfenster: alle Messen des gewählten Jahres mit Status, Kosten, Budget und
Standleitung – oben rechts Gesamtsumme und Jahresbudget.*

## Was MesseSync kann

- **Messen planen:** Stammdaten, Status, Kosten, Checklisten mit Fristen, Notizen
- **Messe-Dialog mit vier Tabs:** Messe · Veranstalter · Reise & Spesen · Leads
- **Reise & Spesen** als einzelne Positionen (Person, Datum, Kategorie, Betrag,
  Notiz, Beleg) – mit Summenzeile, Excel-Export und eigenem Abschnitt im PDF
- **Leads** erfassen und aus vorhandenen Excel-Listen importieren, inklusive
  Dublettenprüfung
- **Aussteller-Bereiche:** Personal, Exponate, Produktkatalog, Mitarbeiterleitfaden
- **Adressbuch**, **Sicherung als ZIP**, **Import/Export**, **Berichte als PDF**
- **Optionaler KI-Assistent** (lokal oder mit eigenem Schlüssel) – Vorschläge
  werden nur nach Bestätigung übernommen

## Stand dieser Dokumentation

Diese Anleitung beschreibt **Version 0.9.6** (Dezember 2026). Screenshots zeigen
den mitgelieferten Demo-Datensatz, nicht echte Kundendaten.

Im Programm selbst gibt es unter **Dokumentation** (Fragezeichen-Symbol) eine
Kurzfassung. Sie funktioniert auch ohne Internet, weil sie mitgeliefert wird –
diese Website hier ist die ausführliche Fassung mit Screenshots und Beispielen.

## Rechtliches

MesseSync ist proprietäre Software von Behnam Karaj / AI & Human Expertise
Venture. Die Vorabversion `0.9.x` ist kostenlos zum Testen; ab Version 1.0 gilt
für den dauerhaften produktiven Einsatz in Unternehmen eine Jahres-Firmenlizenz.
Der vollständige Text steht unter *Lizenz & Nutzung* auf der
[Download-Seite](https://github.com/BehnamKaraj/messesync-releases#-lizenz--nutzung).

Keine Telemetrie, keine Cloud: Alle Daten bleiben im Ordner `messesync-data`
neben der Programmdatei.
