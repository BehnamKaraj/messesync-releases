# Firmenordner

MesseSync arbeitet **immer lokal** – ohne Server, ohne Internet, ohne Cloud. Der
Firmenordner ist die optionale Zugabe: eine Messe lässt sich auf Wunsch in einen
Ordner auf dem Firmen-Server spiegeln, mit Versionsstand. Nichts passiert dabei
von selbst, und nichts verlässt den Rechner ungefragt.

!> **Das brauchen Sie – sonst gibt es keinen Firmenordner:** einen Ordner auf
!> einer **Windows-Freigabe (SMB)**, verbunden als **Netzlaufwerk mit
!> Laufwerksbuchstaben** und **Lese- und Schreibrecht**. In MesseSync steht am Ende
!> dieser Laufwerksbuchstabe. Kein Laufwerksbuchstabe, kein Schreibrecht – kein
!> Firmenordner.

| Was der Firmenordner **ist** | Was er **nicht** ist |
| --- | --- |
| eine Sicherung auf dem eigenen Server | keine Cloud, kein Dienst eines Drittanbieters |
| ein Versionsarchiv (die letzten fünf Stände) | kein gemeinsames Bearbeiten derselben Messe |
| ein Weg, einen Stand auf einen anderen Rechner zu holen | kein Hintergrundabgleich |

## Das brauchen Sie

Drei Dinge, mehr nicht:

1. **Eine Freigabe.** Ein Ordner, den ein Rechner im Netz bereitstellt – ein
   Server, ein NAS oder ein Büro-PC, der läuft. Er muss im Explorer erreichbar
   sein (`\\Rechner\Ordner`). Zum Ausprobieren genügt ein Ordner auf dem
   **eigenen** PC, den man freigibt – es ist derselbe Weg.
2. **Einen Laufwerksbuchstaben.** Die Freigabe wird **einmal** als Netzlaufwerk
   verbunden (zum Beispiel `M:`). Dabei merkt sich Windows die Anmeldung – nur so
   kann MesseSync schreiben, ohne nach einem Passwort zu fragen (das könnte es
   nicht).
3. **Schreibrecht.** Sie dürfen in dem Ordner Dateien anlegen und löschen. Genau
   das prüft **Verbindung testen** in einem Schritt.

Der Laufwerksbuchstabe darf auf jedem Rechner anders heißen – der Speicherort wird
**pro Rechner** gespeichert.

## Was nicht geht

| Weg | Warum nicht |
| --- | --- |
| OneDrive, SharePoint, Dropbox, Google Drive | Das sind Sync-Ordner: Bei Konflikten ersetzt der Dienst Dateien und sperrt sie zwischendurch – MesseSync würde gegen einen halbfertigen Stand sichern |
| WebDAV, FTP, SFTP | MesseSync spricht nur Ordner an, die Windows als Laufwerk zeigt |
| NAS-Apps (Synology Drive, Qsync …) | Sie synchronisieren, statt einen Ordner bereitzustellen – siehe erste Zeile |
| USB-Stick oder E-Mail als „Firmenordner“ | Ein Stick ist kein Server: Zwei Rechner sehen nie denselben Stand |

> **Ein Satz zum Merken:** Ein Netzlaufwerk mit Schreibrecht **ist** der Firmenordner.
> Alles andere ist keiner.

## Einrichten

### Wenn Sie es selbst machen (kleines Team, Verein, Büro)

1. **Ordner freigeben** – auf dem Rechner, der immer läuft: Rechtsklick auf den
   Ordner → *Eigenschaften* → *Freigabe* → *Erweiterte Freigabe* → „Diesen Ordner
   freigeben“ → Berechtigungen: **Ändern** (nicht nur „Lesen“).
2. **Als Laufwerk verbinden** – im Explorer: *Dieser PC* → *Netzlaufwerk
   verbinden* → Buchstabe wählen (z. B. `M:`) → Ordner `\\Rechner\Ordner` →
   Häkchen bei „Verbindung bei Anmeldung wiederherstellen“.
   Meldet Windows „Zugriff verweigert“: *Verbindung mit anderen
   Anmeldeinformationen herstellen* und die Zugangsdaten der Freigabe eintragen.
3. **In MesseSync eintragen** – *Einstellungen → Firmenordner*: Schalter
   **Firmenordner verwenden** einschalten, **Speicherort** über **Ordner
   wählen …** auf das Laufwerk zeigen lassen (z. B. `M:\MesseSync`), **Ihr Name für
   den Firmenordner** eintragen, dann **Verbindung testen** – es muss **beschreibbar**
   melden.

### Für die IT

- **Freigabe:** `\\Server\MesseSync`, eine Gruppe (z. B. `MesseSync-Team`) mit
  **Ändern**; Vollzugriff ist nicht nötig.
- **Laufwerk:** per Gruppenrichtlinie zuordnen (`M:`), damit niemand einen Pfad
  tippen muss. Der Buchstabe darf je Rechner abweichen.
- **Offline-Dateien („Immer offline verfügbar“) ausschalten.** Sonst schreibt
  Windows in einen lokalen Cache: Der Abgleich sieht einen falschen Stand, und
  zwei Rechner überschreiben sich.
- **SMB2/3 genügt**, SMB1 wird nicht gebraucht. DFS-Namen funktionieren, solange
  Windows sie als Laufwerk verbindet.
- **Kein Dienst, keine Sperrdatei:** Der Firmenordner ist ein Ordner mit Dateien. Ein
  Virenscanner, der neue Dateien kurz blockiert, kann eine Sicherung scheitern
  lassen – MesseSync meldet das, statt still weiterzulaufen.

Der Test schreibt eine kleine Probe und löscht sie sofort wieder. Ist der Ordner
nicht erreichbar, antwortet MesseSync nach wenigen Sekunden – das Fenster bleibt
bedienbar.

> **Tipp:** Ist der Schalter **Firmenordner verwenden** aus, bleibt der Firmenordner
> überall unsichtbar: kein Knopf „Firmenordner …“ am Messedatensatz, kein
> „Vom Server (n)“ über der Tabelle und keine Leiste in Adressbuch, Jahresbudget
> und Produktkatalog. Eine gespeicherte Adresse allein schaltet nichts frei.

## Im Büro, unterwegs, mit VPN

Der Firmenordner liegt im **Firmennetz**. Daraus folgen drei Zustände – und die Leiste
sagt, welcher gerade gilt:

| Zustand | Was die Leiste zeigt | Was Sie tun können |
| --- | --- | --- |
| Im Büro, Laufwerk verbunden | „Server: Version 4 · …“ | sichern, holen, abgleichen |
| Laufwerk weg (kein Netz, VPN aus) | amber „Server nicht erreichbar – ist das Laufwerk verbunden?“ | **Erneut prüfen** drücken, sobald die Verbindung steht – der Dialog bleibt offen |
| Verbindung da, aber zu langsam | amber „Server antwortet nicht (Zeitlimit) – Verbindung prüfen“ | Verbindung prüfen, dann erneut |

**Ohne Netz arbeitet MesseSync normal weiter** – alles ist lokal. Nur Sichern und
Holen sind gesperrt; es wird nichts gelöscht und nichts überschrieben.

> **Falle beim Anmelden:** Windows verbindet Laufwerke beim Anmelden. Steht das
> VPN da noch nicht, fehlt das Laufwerk (rotes Kreuz) – der Firmenordner ist dann „nicht
> erreichbar“, obwohl alles richtig eingerichtet ist. Zwei Auswege: das Laufwerk
> **nicht** automatisch verbinden, sondern nach dem VPN per Verknüpfung oder
> Skript – oder ein **Always-On-VPN**, das vor der Anmeldung steht. Das klärt die
> IT.

## Sichern

Messe öffnen → Tab **Messe** → Spalte **Messedaten** → **Firmenordner …** →
**Jetzt sichern**.

Gesichert wird der **komplette Messe-Ordner**: Stammdaten, Kosten, Personal,
Ausstellungsstücke, Checkliste, Reise & Spesen, Messekontakte, Team-Infoblatt, Dokumente, Pläne,
Belege und Bilder. Der vorherige Serverstand wird dabei **nicht überschrieben,
sondern als Version abgelegt**.

Ist der Server nicht erreichbar, sagt MesseSync das – der lokale Stand bleibt
unangetastet und es wird nichts gelöscht.

## Abgleichen und übernehmen

**Abgleichen** vergleicht Dateien **und ihren Inhalt** – kein Datum (Netzwerkpfade
runden je nach Dateisystem), sondern ein **Prüfwert je Datei**. Dadurch fällt auch
ein Stand auf, der genauso lang ist, aber anders lautet: `1.000,00 €` → `1.250,00 €`.
Ältere Sicherungen ohne Prüfwert vergleicht MesseSync weiter über die Größe.

| Anzeige | Bedeutung |
| --- | --- |
| „Lokal und Server sind gleich“ | nichts zu tun |
| „Unterschiede: 1 nur lokal · 0 nur auf dem Server · 2 mit anderem Inhalt“ | hier entscheiden **Sie** |
| „Auf dem Server liegt noch keine Sicherung“ | zuerst sichern |

**Vom Server übernehmen** ersetzt den lokalen Messe-Ordner durch den Serverstand.
Vorher legt MesseSync **automatisch eine lokale Sicherung** an
(`messesync-data/.server-mirror/backup/…`, drei Generationen). Danach schließt
sich der Messe-Dialog und die Tabelle lädt neu – so kann kein „Speichern“ aus dem
alten Stand die übernommenen Daten überschreiben.

## Versionen

Unter **Gesicherte Versionen auf dem Server** stehen die letzten fünf Stände mit
Datum und Uhrzeit. **Wiederherstellen** holt einen davon zurück – ebenfalls erst
nach einer lokalen Sicherung.

## Messen vom Server holen

Über der Tabelle sitzt der Knopf **Vom Server (n)**. Die Zahl nennt die Messen, die
im Firmenordner liegen und hier fehlen (oder älter sind als der Server). Ohne
Firmenordner, ohne erreichbaren Ordner oder bei abgeschalteter Liste bleibt der Knopf
aus – ein Knopf, der nichts tun kann, wäre nur Lärm.

Der Dialog zeigt die Messen im Firmenordner mit Termin, Version und Datum.
**Übernehmen** holt eine Messe nach Rückfrage; auf dem Server wird dabei **nur
gelesen**. Liegt dieselbe Messe schon lokal, führt der Weg über **auch lokal –
vergleichen** in den Abgleich – mit lokaler Sicherung vor jedem Überschreiben.
Nach dem Übernehmen bleibt der Dialog offen und nennt das Ergebnis;
**Aktualisieren** liest die Liste neu.

## Eigener Abgleich-Stand

MesseSync merkt sich pro Messe und Jahr, bis zu welcher Version dieser Rechner
abgeglichen hat (`messesync-data/.server-mirror/state/…`). Ist der Server weiter,
steht das amber in der Firmenordner-Zeile („Server-Version 8 · bei dir 6“). Ein frisch
eingerichteter Rechner behauptet nichts, was er nicht weiß – dort fehlt der
Vergleichswert und es wird nicht gewarnt.

## Stammdaten: Adressliste, Katalog, Jahresbudgets

Diese drei Daten gehören keinem einzelnen Messe-Ordner. Sie liegen deshalb
eigenständig im Firmenordner (unter `stammdaten/`) und lassen sich aus zwei
Stellen sichern und holen: **Einstellungen → Firmenordner → Stammdaten …**
oder über die **Leiste** oben in Adressbuch, Jahresbudget und Produktkatalog.
Die Leiste erscheint **nur**, wenn der Firmenordner in den Einstellungen
eingeschaltet ist – ist der Schalter aus, sieht man in diesen Dialogen nichts
vom Firmenordner. Eingeschaltet, aber ohne Speicherort, bleibt sie sichtbar und
gesperrt.

| Anzeige | Bedeutung |
| --- | --- |
| „Server: Version 4 · 12.12.2026 · Behnam“ | letzter Stand im Firmenordner |
| amber „Server-Version 5 · bei dir Version 4“ | der Server ist weiter als dieser Rechner |
| „noch nicht gesichert“ | auf dem Server liegt nichts – **Holen** ist gesperrt |

**Vom Server holen** ersetzt den lokalen Stand (vorher entsteht automatisch eine
lokale Sicherung) und lädt den offenen Dialog sofort neu. **Auf dem Server
sichern** fragt nur nach, wenn der Serverstand nachweislich neuer ist – er
bliebe dann als ältere Version erhalten.

Auch hier gilt der Grundsatz: MesseSync arbeitet **lokal**. Der Firmenordner ist eine
Sicherung, kein Arbeitsplatz – dieselben Stammdaten bitte nicht gleichzeitig auf
zwei Rechnern bearbeiten.

## Wo die Dateien liegen

```
\\Server\MesseSync\
├── _team.json                          Marker des Firmenordners (Firmenname)
├── _index\{jahr}.json                  Messeliste des Jahres (Cache, wird neu gebaut)
├── events\{jahr}\{slug}\               Messe-Ordner, exakt wie lokal
├── _meta\{jahr}\{slug}.json            Version, wer/wann/Rechner, Dateiliste mit Prüfwert
├── _versionen\{jahr}\{slug}\{20261211-1432}\   Vorgängerstände
├── stammdaten\contacts\contacts.json   Adressliste (eine Datei)
├── stammdaten\catalog\…                Produktkatalog (Ordner)
├── stammdaten\budget\{jahr}.json       Jahresbudgets
├── _meta\stammdaten\{slug}.json        Version, wer/wann, Dateiliste
└── _versionen\stammdaten\{slug}\{…}\   Vorgängerstände
```

`_index\{jahr}.json` ist **nur** eine Abkürzung, damit die Messeliste schnell
erscheint. Fehlt sie, baut MesseSync sie aus den `_meta`-Dateien neu auf.

Alles sind gewöhnliche Dateien: Die IT kann den Ordner im Explorer ansehen, mit
jedem Werkzeug sichern und zur Not mit einem ZIP weitergeben. Es gibt keine
eigene Datenbank und kein Containerformat.

## Was **nicht** auf den Server geht

- `settings.json` – enthält den Schlüssel des KI-Assistenten und das
  SMTP-Passwort. Er wird **nie** kopiert.
- `app_config.json` – „zuletzt gewähltes Jahr“ ist pro Rechner sinnvoll.
- `messesync-data\.server-mirror\` – der lokale Abgleich-Stand und die lokalen
  Sicherungen beschreiben genau diesen Rechner.
- Adressliste, Produktkatalog und Jahresbudgets gehen als **eigener Bereich**
  (`stammdaten\…`, siehe oben) in den Firmenordner – nicht in einen Messe-Ordner.

## Grenzen, die bewusst so sind

- **Kein Arbeitsplatz.** Gesichert und geholt wird bewusst; gearbeitet wird immer
  lokal. Dieselben Daten also nicht gleichzeitig auf zwei Rechnern bearbeiten –
  es gibt keine Sperre, die das verhindern könnte.
- **Keine Sperrdatei.** Niemand arbeitet auf dem Server, also kann niemand eine
  Sperre überfahren. Gesichert wird immer der lokale Stand.
- **Kein Hintergrundabgleich.** Wer zwei Rechner nutzt, sichert und übernimmt
  bewusst – dann weiß er auch, welcher Stand gilt.
- **Kein Zusammenführen.** Zwei verschiedene Stände werden nicht gemischt:
  entweder der Serverstand gilt oder der lokale.
- **Nur dieser eine Weg.** Ein Laufwerk mit Schreibrecht. Für Sync-Ordner,
  WebDAV, FTP oder Cloud-Speicher ist MesseSync nicht gebaut – dort wäre nicht
  nachvollziehbar, welcher Stand gerade gilt.
- **Große Dateien** werden einzeln übertragen; bei sehr vielen oder sehr großen
  Dateien dauert eine Sicherung entsprechend. Fällt die Verbindung weg, bricht
  MesseSync nach wenigen Sekunden ab und sagt es – lokal wird nichts gelöscht.