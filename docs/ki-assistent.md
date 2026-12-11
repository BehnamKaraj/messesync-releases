# KI-Assistent

Der KI-Assistent ist **optional und standardmäßig aus**. Ohne Einrichtung
funktioniert MesseSync vollständig – der Assistent ist eine Arbeitserleichterung,
keine Voraussetzung.

## Verbindung einrichten

![KI-Assistent, Tab „Verbindung“ mit Anbieter, Modell und Schlüssel](img/ki-verbindungen.png)

*Der Tab „Verbindung“: Anbieter wählen, Base-URL und Modell eintragen, Schlüssel
hinterlegen – dann „Verbindung testen“.*

- **KI-Funktionen aktivieren** schaltet den Assistenten ein; solange das Häkchen
  fehlt, sendet die App keine Anfragen
- **Anbieter** wählen Sie aus den Voreinstellungen (lokale Modelle über Ollama
  oder LM Studio, oder ein Anbieter mit eigenem Schlüssel)
- Der **Schlüssel** liegt im Klartext in `messesync-data/settings.json` – wie das
  SMTP-Passwort. Auf Rechnern, die geteilt werden, ist das ein Argument für ein
  lokales Modell

## Meine Prompts und Vorlagen

![Eigene Prompts mit Platzhaltern](img/ki-meine-prompts.png)

*Eigene Prompts: einmal formuliert, mit Platzhaltern für Messe, Jahr und Stadt.*

![Vorlagen-Bibliothek nach Kategorien](img/ki-vorlagen.png)

*Die Vorlagen: fertige Prompts nach Kategorien, zum Übernehmen und Anpassen.*

## Messen finden

![KI-Dialog, Tab „Messen finden“ mit Prüftabelle](img/ki-messen-finden.png)

*„Messen finden“: Suchkriterien, Ergebnisliste – nichts wird ohne Häkchen
übernommen.*

Der Assistent recherchiert Messen und legt sie als **Vorschläge** an. Übernommene
Messen gelten bewusst als *nicht bestätigt* und tragen die Notiz „KI-Recherche,
ungeprüft“ – Bestätigen bleibt Handarbeit.

## E-Mail-Entwürfe

Der Assistent schreibt Nachfass-Mails – an einen **Lead** aus der Lead-Liste
(Blitz-Knopf je Zeile) oder an den **Veranstalter** im Tab „Veranstalter“
(Blitz neben der E-Mail-Adresse). Den Prompt baut die App aus der Messe und dem
Kontakt: Messename, Zeitraum, Ort, Halle und Stand, beim Lead zusätzlich die
Gesprächsnotiz.

![Der Mail-Dialog mit gefülltem Prompt](img/ki-mail-dialog.png)

*Der Mail-Dialog: Der Prompt ist mit Messe und Lead gefüllt. Ohne eingerichtete
KI bleibt „Entwurf erzeugen“ grau – der Weg über die Zwischenablage funktioniert
trotzdem.*

- **Prompt kopieren** geht immer – ohne Schlüssel, ohne Konto. Der Prompt enthält
  bereits alle Daten; Sie fügen ihn in ChatGPT, Gemini oder Copilot ein und holen
  den Entwurf von dort zurück
- **Entwurf erzeugen** ist immer sichtbar, aber ohne eingerichtete Verbindung
  gesperrt – mit Tooltip, der die Sperre erklärt. Ein verschwundener Knopf wirft
  nur die Frage auf, wo die Funktion geblieben ist
- **Anlass umschaltbar** (beim Veranstalter): *Stand nachfragen* oder
  *Terminbestätigung*. Haben Sie den Prompt von Hand geändert, fragt der Wechsel
  vorher nach, statt Ihre Änderung still zu verwerfen
- **Als E-Mail senden** öffnet das Mailprogramm mit Empfänger, Betreff und Text.
  **Gesendet wird dort, von Hand** – die App übergibt nur den Text

## Vorwort für den Staffguide

Über der Editor-Fläche des Mitarbeiterleitfadens steht die Zeile **Vorwort /
Preface**. Sie entwirft das Vorwort in **beiden Sprachen** – aus Messename,
Zeitraum, Halle und Team, im Ton eines Grußworts der Leitung.

Die KI bekommt dafür ausschließlich Fakten aus der App und soll **keine Zahlen,
Namen, Termine oder Orte erfinden**; fehlt eine Angabe, formuliert sie allgemein.
Eingesetzt wird nur das Vorwort – der übrige Text bleibt unangetastet.

## Was die KI nicht tut

- Sie **erfindet keine Fakten**. Was nicht in der App steht, bleibt offen und wird
  als Platzhalter markiert (`[Hotelname / Hotel name]`)
- Sie **übernimmt nichts ohne Ihre Bestätigung** – kein Eintrag, kein Versand
- Beim **Kopier-Weg** verlassen keine Daten den Rechner: Sie entscheiden, in
  welches Werkzeug Sie den Text einfügen

## Ohne KI arbeiten

Wer keine KI einrichten will, kopiert den fertigen Prompt in ChatGPT, Gemini,
Claude & Co. und fügt die Antwort wieder ein – der Import funktioniert genauso.
So verlassen keine Daten den Rechner.