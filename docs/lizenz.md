# Lizenz eintragen

MesseSync läuft **immer** – ohne Lizenz als **Freie Version**. Eine Lizenz
schaltet die gesperrten Funktionen frei; die PDF-Ausgaben tragen dann keinen
Aufdruck mehr.

## Die drei Pakete (ab Version 1.0)

| | **Freie Version** | **Einzelplatz** | **Firmenlizenz** |
| --- | --- | --- | --- |
| Preis | 0 € – dauerhaft kostenlos | 450 € / Jahr (zzgl. MwSt.) | 690 € / Jahr (zzgl. MwSt.) |
| Für wen | alle – auch gewerbliche Nutzung | ein Arbeitsplatz | mehrere Arbeitsplätze im Firmennetz |
| Kernfunktionen (Messen, Kosten, Personal, Ausstellungsstücke, Adressbuch, Exponatenkatalog, Dokumente, Back-up, Kartenansicht) | ✓ | ✓ | ✓ |
| Druck/PDF, Excel, Export/Import (ZIP) | ✓ – PDF mit Aufdruck **„Freie Version“** | ✓ ohne Aufdruck | ✓ ohne Aufdruck |
| Budget (Jahresbudget & Budgetplan, Spalte und Summen in Tabelle, Statusleiste und PDF), Statusleiste (Zahlen, Meldungen, Summen, Wechseltempo), Checklisten (samt Fristenliste), Team-Infoblatt, Dashboard (8 Layouts), Reise & Spesen, Messekontakte, Nachbearbeitung, Jahresbericht, KI-Assistent, eigenes Firmenlogo | gesperrt (Schloss) | ✓ | ✓ |
| Firmenordner (Server-Ablage) | gesperrt | gesperrt | ✓ |
| Support | Anleitung, FAQ und Videos | E-Mail-Support | priorisiert, Telefon/Rückruf, 1 Stunde 1:1 pro Jahr |

Mit dem Release Candidate **1.0.0-rc** sind die Sperren aktiv; in den
Entwicklungsständen `0.9.x` war alles offen.

## Lizenz eintragen

1. **Hilfe ▸ Lizenz** öffnen. Oben steht eine Statuskarte: **„Freie Version“**
   oder **„Lizenz aktiv“** (mit Name, Stufe und Gültigkeit).
2. **Der Normalfall:** **„Lizenzdatei wählen …“** drücken und die `lizenz.dat`
   aus der Bestell-Mail auswählen. Alternativ unter *„oder Lizenztext
   einfügen“* den Text einfügen (es darf auch die **ganze Bestell-Mail** sein –
   der Lizenzblock wird herausgesucht) und **„Lizenz übernehmen“** drücken; der
   Knopf ist erst aktiv, wenn Text im Feld steht.
3. Der Dialog meldet „Lizenz gültig – gespeichert. Die Funktionen sind sofort
   freigeschaltet – beim Schließen wird die App neu geladen.“ Der Hinweis
   **„Freie Version“** in der Kopfzeile, die Schlösser an den Funktionen, die
   Budget-Spalte und der PDF-Aufdruck schalten **sofort** um, und mit
   **„Fertig“** lädt die App neu (wie Menü *App ▸ Neu laden*) – **„Lizenz
   entfernen“** erscheint nur, wenn es etwas zu entfernen gibt und lädt beim
   Schließen ebenso neu.

## Wo liegt die Lizenzdatei?

`lizenz.dat` **neben der EXE** (Programmordner); die alte `lizenz.json` wird weiter
gelesen. Sie wird **offline** geprüft
(signierte Datei, Ed25519) – **kein Konto, kein Lizenzserver, keine
Internetverbindung, keine Telemetrie**. Ein Update der App fasst die Datei nicht
an.

## Warum eine Binärdatei – und was sie schützt

Die Lizenzdatei `lizenz.dat` ist ein **Binärcontainer**: vier Byte Kennung (`MSLZ`), eine
Versionsnummer, Längen, der **maskierte** Inhalt (XOR) und die Ed25519-Signatur. Name,
Paket und Ablaufdatum stehen damit nicht mehr im Klartext in der Datei.

**Das ist Verschleierung, keine Verschlüsselung** – die Maske steht im Programm. Der Schutz
kommt allein aus der Signatur: Wer ein Feld ändert, macht sie ungültig; ohne den privaten
Schlüssel (nur auf dem Rechner des Inhabers) lässt sich keine gültige Lizenz erzeugen.

Für die Bestell-Mail gibt es zusätzlich den **Lizenzcode** `MSLZ1.…` – dieselbe Datei als
Text zum Einfügen. Beides wird angenommen: die Datei (`lizenz.dat`, auch die alte
`lizenz.json`) und der Code.

## Warum asymmetrisch (und kein Geheimnis in der App)?

Die App enthält **nur den öffentlichen Prüfschlüssel**. Damit lässt sich eine
Lizenz prüfen, aber **nichts** ausstellen – der private Schlüssel bleibt auf dem
Rechner des Inhabers. Deshalb darf der Quellcode offen liegen: Wer den
öffentlichen Schlüssel liest, kann keine gültige Lizenz erzeugen.

Nicht so bei einem Geheimnis in der App (ob eigener „Enigma“-Algorithmus,
obfuskierter 1024-Bit-Wert oder gemeinsamer Kundenschlüssel): Die App muss es
kennen, um zu prüfen – und die App hat der Kunde. Ein Skript findet den Wert,
danach kann jeder Lizenzen erzeugen, und echte Lizenzen sind nicht mehr von
gefälschten zu unterscheiden. Größe und Verschleierung ändern daran nichts.

Eine Lizenzdatenbank in der Cloud würde funktionieren, kostet aber das
Versprechen „keine Cloud, kein Konto“ und verlangt Internet beim Aktivieren,
Datenverarbeitungsvertrag, laufende Kosten und einen Zugang in der App (der
wieder auslesbar wäre). Für MesseSync: **kein Server** – die Datei ist die
Lizenz.

## Einmalige Einrichtung (Inhaber)

1. **Schlüssel erzeugen** in der Lizenz-Stelle (`licence_generator`):
   `daten\schluessel\messesync-lizenz.key` (Primär) und über **„Reserve-Schlüssel
   erzeugen“** zwei Reserven (`messesync-reserve-1.key`, `-2.key`).
2. **Backup:** die drei `.key`-Dateien an **zwei Orten** aufbewahren (USB,
   Passwortmanager, Cloud) – Knopf **„Schlüssel sichern …“** kopiert die aktive
   Datei an einen Ort der Wahl. Sie liegen außerhalb des Repos (gitignored).
3. **Öffentliche Teile in die App:** `src/resources/js/services/licenseFileService.js`
   → `LIZENZ_PUBLIC_KEYS` (Primär zuerst, dann die beiden Reserven). Die App
   einmal bauen/veröffentlichen – **alle Kunden bekommen dieselbe App**.
4. **Pro Kunde:** Reiter **Kunden** → *Kunde anlegen* (Ansprechpartner, Anschrift,
   E-Mail – bleibt lokal) → *Neue Lizenz* → *Lizenz ausstellen* → Datei/Text per
   E-Mail. Nichts wird kompiliert, kein Server, kein Internet. Die Stammdaten
   stehen in `daten\kunden\kontakte.json`; die Lizenzdatei selbst trägt weiterhin
   nur Name, Art, Arbeitsplätze und Laufzeit.
5. **Verlängerungen im Blick:** Der Reiter **Termine** der Lizenz-Stelle zeigt die
   Ablaufdaten im Kalender (ein Klick auf einen Tag filtert die Liste) und legt
   Erinnerungs-E-Mails bereit – als Entwurf (`.eml`), im Mailprogramm (`mailto:`)
   oder in der Zwischenablage. Gesendet wird von Hand; die App verschickt nichts.

**Regeln:**

- **Alte öffentliche Schlüssel werden nie aus der App entfernt** – sonst würden
  ausgestellte Lizenzen ungültig. Neue kommen nur hinten dazu.
- **Primärschlüssel verloren?** Mit einer Reserve ausstellen (Auswahl in der
  Lizenz-Stelle). Die App kennt sie bereits: kein neues Programm, bestehende
  Lizenzen laufen weiter.
- **Nur wenn alle drei Schlüssel verloren gehen**, wäre ein neues Programm mit
  neuem Schlüssel nötig – deshalb: Backup an zwei Orten.

## Ohne Lizenz

- Die App startet ganz normal als **Freie Version** – kein Start-Block, kein
  Popup, keine Kaufaufforderung.
- Funktionen der Bezahlpakete bleiben **sichtbar**, sind aber ausgegraut, mit
  Schloss-Symbol und Hinweis (z. B. „Ab Einzelplatz-Lizenz“).
- Die **Statusleiste** unter dem Kopf (Zahlen, Meldungen, Summen) ist in der
  Freien Version ausgeblendet; im Abschnitt „Budget, Gesamtkosten und
  Statusleiste“ der Anzeigeeinstellungen sind ihre Schalter gesperrt.
- **PDF-Ausgaben** tragen auf jeder Seite den hellgrauen Aufdruck **„Freie
  Version“** (schon in der Vorschau sichtbar).
- **Daten bleiben erhalten:** Wer eine Lizenz nicht verlängert, verliert nichts.
  Die Daten der gesperrten Bereiche bleiben auf dem Rechner und sind mit gültiger
  Lizenz sofort wieder da.

## Kostenlose Voll-Lizenz

Privatpersonen, gemeinnützige Vereine und Hochschulen erhalten auf Antrag eine
**kostenlose Lizenzdatei mit vollem Funktionsumfang** – eine kurze E-Mail an
`kontakt@messesync.de` genügt.

## Testlizenz für Unternehmen (14 Tage)

Unternehmen können vor dem Kauf eine **unverbindliche Testlizenz** anfragen –
ebenfalls per E-Mail an `kontakt@messesync.de`. Sie gilt **14 Tage** ab
Ausstellung und schaltet den vollen Funktionsumfang frei, einschließlich
Firmenordner. Danach läuft die App wieder als Freie Version; Ihre Daten bleiben
dabei erhalten.

Die Testlizenz gibt es **je Unternehmen und Gerät einmal**. Der Rechner merkt
sich das in der Registry (`HKCU\Software\MesseSync`) – lokal, ohne dass etwas an
den Entwickler geht. Gekaufte Lizenzen und die kostenlose Voll-Lizenz sind davon
nicht betroffen.

## Lizenz entfernen

**Hilfe ▸ Lizenz ▸ „Lizenz entfernen“** löscht die Lizenzdatei und schaltet
zurück auf die Freie Version.
