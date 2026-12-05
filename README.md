# MesseSync – Download & Updates

![MesseSync](logo_messesync.png)

**MesseSync** ist eine leichtgewichtige Desktop-Anwendung zur Verwaltung von
Messebeteiligungen: Messen, Kosten, Personal, Exponate, Adressbuch und
Produktkatalog – inklusive Druck- und Excel-Export.

Dieses Repository ist der **offizielle Download- und Update-Kanal** der App.
Es enthält ausschließlich fertige Release-Builds – der Quellcode ist privat.

[![Neueste Version](https://img.shields.io/github/v/release/BehnamKaraj/messesync-releases?label=neueste%20Version&color=0284c7)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/BehnamKaraj/messesync-releases/total?label=Downloads&color=10b981)](../../releases)

---

## ⬇️ Download

| Plattform | Datei | Hinweis |
|-----------|-------|---------|
| **Windows 10 / 11 (x64)** | [`MesseSync-win_x64.exe`](../../releases/latest/download/MesseSync-win_x64.exe) | eine Datei, ca. 18 MB, keine Installation |

- Immer die **neueste** Version: [Latest Release](../../releases/latest)
- Alle Versionen mit Änderungen: [Releases](../../releases)
- macOS- und Linux-Builds werden derzeit nicht veröffentlicht.

---

## 🚀 Installation (Windows)

1. `MesseSync-win_x64.exe` herunterladen.
2. In einen **beschreibbaren** Ordner legen, z. B. `Dokumente\MesseSync\` oder
   `D:\MesseSync\`.
3. Doppelklick – die App startet ohne Setup, ohne Installation und ohne
   Administratorrechte.
4. Beim ersten Start legt die App ihre Datenordner selbst an.

**Warum ein beschreibbarer Ordner?** MesseSync speichert alle Daten relativ zum
Programmordner (Arbeitsverzeichnis):

```
MesseSync\                     ← hier liegt die EXE
├── MesseSync-win_x64.exe
├── messesync-data\            ← Messen, Katalog, settings.json
├── messesync-backups\         ← ZIP-Backups
└── .storage\                  ← Fenstergröße, Theme, Sprache
```

Unter `C:\Program Files\` fehlen dafür in der Regel die Schreibrechte. Beim
Aktualisieren wird nur die EXE ersetzt – diese Ordner bleiben unberührt.

> **SmartScreen-Hinweis:** Der Build ist nicht mit einem kostenpflichtigen
> Zertifikat signiert. Windows zeigt beim ersten Start eventuell „Windows hat
> den Start dieser App verhindert“ → **Weitere Informationen** →
> **Trotzdem ausführen**. Die Datei lässt sich vorher per SHA256 prüfen
> (siehe *Integrität*).

---

## 🧪 Demo-Daten zum Ausprobieren

Wer MesseSync erst kennenlernen will, muss nichts anlegen: das Demo-Paket
enthält einen fertigen Datenstand – Messen, Ausgaben, Personal, Budget und
Adressbuch – ausschließlich mit **fiktiven Beispieldaten**.

| Datei | Inhalt |
|-------|--------|
| [`MesseSync-Demo-Daten.zip`](../../releases/latest/download/MesseSync-Demo-Daten.zip) | ca. 0,6 MB, fertige `messesync-data\` mit Beispieldaten |

1. ZIP herunterladen.
2. **Neben die EXE** in denselben Ordner entpacken → es entsteht ein Ordner
   `messesync-data\`.
3. MesseSync starten – die Beispieldaten sind sofort da.

```
MesseSync\
├── MesseSync-win_x64.exe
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

MesseSync prüft selbst, ob eine neuere Version vorliegt:

- **Wann:** beim Start – höchstens einmal pro 24 Stunden – und jederzeit über
  den **Update-Button** (Download-Symbol) in der Kopfleiste.
- **Wie:** ein einzelner HTTPS-Aufruf an die GitHub-API dieses Repositories
  (`releases/latest`), ohne Anmeldung und ohne Token, mit 8 Sekunden Deadline.
- **Anzeige:** Liegt eine neuere Version vor, zeigt der Button einen kleinen
  Punkt; der Tooltip nennt die Version, ein Klick öffnet den Update-Dialog mit
  Release-Notizen und Download-Link. Ohne Neuerung bleibt der Button ruhig.
- **Abschalten:** in `messesync-data\settings.json` →
  `"updateCheckEnabled": false`.
- **Anderer Kanal:** in derselben Datei → `"updateRepo": "eigentuemer/repo"`.

Ein Release mit derselben Versionsnummer wie die laufende App gilt **nicht** als
Update – ein Hinweis erscheint erst bei einer echt höheren Version.

**Ablauf beim Aktualisieren:**

1. Vorher ein Backup anlegen (Download-Symbol → *Neues Backup*).
2. Neue EXE herunterladen und im **gleichen Ordner** wie die alte speichern.
3. App schließen.
4. Alte EXE ersetzen (oder umbenennen) und die neue starten.

---

## 🔐 Integrität

Jedes Release-Asset hat bei GitHub einen **SHA256-Digest** (`sha256:…`), sichtbar
auf der Release-Seite. Prüfen in PowerShell:

```powershell
Get-FileHash .\MesseSync-win_x64.exe -Algorithm SHA256
```

Der ausgegebene Hash muss mit dem Digest des Assets übereinstimmen.

---

## 🛡️ Datenschutz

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

MesseSync ist **proprietär**. Alle Rechte vorbehalten.

- Die bereitgestellten Builds dürfen für den vorgesehenen Zweck genutzt werden.
- Weitergabe, Verkauf, Veränderung oder Dekompilierung der Binärdateien ist
  ohne vorherige Zustimmung nicht gestattet.
- Die Nutzung erfolgt auf eigene Verantwortung; für Datensicherungen ist der
  Anwender verantwortlich (siehe *Backup* in der App).

---

## 👨‍💻 Autor

**Behnam Karaj** – Idee, UI-Design und Entwicklung

Fragen, Fehlerberichte und Wünsche gerne als
[Issue](https://github.com/BehnamKaraj/messesync-releases/issues) melden.

© 2026 MesseSync

---

## 🇬🇧 English (short)

**MesseSync** is a lightweight desktop app for managing trade-fair
participations: events, costs, staff, exhibits, an address book and a product
catalog – including printing and Excel export.

**Download:** [`MesseSync-win_x64.exe`](../../releases/latest/download/MesseSync-win_x64.exe)
– Windows 10/11 (x64), a single portable file, no installer, no admin rights.

Put the EXE into a writable folder (e.g. `Documents\MesseSync\`) and start it.
The app creates its data folders next to the EXE:

```
MesseSync\
├── MesseSync-win_x64.exe
├── messesync-data\        ← events, catalog, settings.json
├── messesync-backups\     ← ZIP backups
└── .storage\              ← window size, theme, language
```

**Updating:** create a backup in the app, download the new EXE, close MesseSync,
replace the old EXE and start the new one – the data folders stay untouched.
This repository is the official update channel: the app checks
`releases/latest` at most once per day (it can be disabled with
`"updateCheckEnabled": false` in `messesync-data\settings.json`) and only shows
a small dot on the header's update button when a genuinely newer version exists.

Every release asset ships with a `sha256` digest; verify it with
`Get-FileHash .\MesseSync-win_x64.exe -Algorithm SHA256`.

All rights reserved. No telemetry, no tracking. © 2026 Behnam Karaj
