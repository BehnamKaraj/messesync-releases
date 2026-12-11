# Server-Ablage

MesseSync arbeitet **immer lokal** – ohne Server, ohne Internet, ohne Cloud. Die
Server-Ablage ist die optionale Zugabe: eine Messe lässt sich auf Wunsch in einen
Ordner auf dem Firmen-Server spiegeln, mit Versionsstand. Nichts passiert dabei
von selbst, und nichts verlässt den Rechner ungefragt.

| Was die Ablage **ist** | Was sie **nicht** ist |
| --- | --- |
| eine Sicherung auf dem eigenen Server | keine Cloud, kein Dienst eines Drittanbieters |
| ein Versionsarchiv (die letzten fünf Stände) | kein gemeinsames Bearbeiten derselben Messe |
| ein Weg, einen Stand auf einen anderen Rechner zu holen | kein Hintergrundabgleich |

## Einrichten

**Einstellungen → Server-Ablage**:

- **Server-Ablage verwenden** einschalten
- **Speicherort** eintragen – am besten den Netzwerkpfad (`\Server\Ordner`);
  Laufwerksbuchstaben sind auf jedem Rechner anders belegt. Der Knopf **Ordner
  wählen …** hilft beim Suchen.
- **Ihr Name für die Ablage** – damit auf dem Server nachvollziehbar ist, wer
  gesichert hat
- **Verbindung testen** prüft in einem Schritt: Pfad vorhanden, Server
  erreichbar, Ordner beschreibbar

Der Test schreibt eine kleine Probe und löscht sie sofort wieder. Ist der Ordner
nicht erreichbar, antwortet MesseSync nach wenigen Sekunden – das Fenster bleibt
bedienbar.

> **Tipp:** Der Speicherort wird **pro Rechner** gespeichert; zwei Kollegen können
> denselben Server nutzen, auch wenn sie ihn unterschiedlich ansprechen.

## Sichern

Messe öffnen → Tab **Messe** → Spalte **Messedaten** → **Server-Ablage …** →
**Jetzt sichern**.

Gesichert wird der **komplette Messe-Ordner**: Stammdaten, Kosten, Personal,
Exponate, Checkliste, Reise & Spesen, Leads, Staffguide, Dokumente, Pläne,
Belege und Bilder. Der vorherige Serverstand wird dabei **nicht überschrieben,
sondern als Version abgelegt**.

Ist der Server nicht erreichbar, sagt MesseSync das – der lokale Stand bleibt
unangetastet und es wird nichts gelöscht.

## Abgleichen und übernehmen

**Abgleichen** vergleicht Dateien und Größen (keine Zeitstempel – Netzwerkpfade
runden je nach Dateisystem):

| Anzeige | Bedeutung |
| --- | --- |
| „Lokal und Server sind gleich“ | nichts zu tun |
| „Unterschiede: 1 nur lokal · 0 nur auf dem Server · 2 mit anderer Größe“ | hier entscheiden **Sie** |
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

## Wo die Dateien liegen

```
\Server\Ordner\
├── _team.json                  Marker der Ablage (Firmenname)
├── events\{jahr}\{slug}\       Messe-Ordner, exakt wie lokal
├── _meta\{jahr}\{slug}.json    Version, wer/wann/Rechner, Dateiliste
└── _versionen\{jahr}\{slug}\{20261211-1432}\   Vorgängerstände
```

Alles sind gewöhnliche Dateien: Die IT kann den Ordner im Explorer ansehen, mit
jedem Werkzeug sichern und zur Not mit einem ZIP weitergeben. Es gibt keine
eigene Datenbank und kein Containerformat.

## Was **nicht** auf den Server geht

- `settings.json` – enthält den Schlüssel des KI-Assistenten und das
  SMTP-Passwort. Er wird **nie** kopiert.
- `app_config.json` – „zuletzt gewähltes Jahr“ ist pro Rechner sinnvoll.
- Adressbuch, Jahresbudget und Produktkatalog – sie gehören keinem einzelnen
  Messe-Ordner und bleiben vorerst lokal.

## Grenzen, die bewusst so sind

- **Keine Sperrdatei.** Niemand arbeitet auf dem Server, also kann niemand eine
  Sperre überfahren. Gesichert wird immer der lokale Stand.
- **Kein Hintergrundabgleich.** Wer zwei Rechner nutzt, sichert und übernimmt
  bewusst – dann weiß er auch, welcher Stand gilt.
- **Kein Zusammenführen.** Zwei verschiedene Stände werden nicht gemischt:
  entweder der Serverstand gilt oder der lokale.
- **Große Dateien** werden einzeln übertragen; bei sehr vielen oder sehr großen
  Dateien dauert eine Sicherung entsprechend.