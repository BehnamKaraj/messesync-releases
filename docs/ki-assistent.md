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

## Ohne KI arbeiten

Wer keine KI einrichten will, kopiert den fertigen Prompt in ChatGPT, Gemini,
Claude & Co. und fügt die Antwort wieder ein – der Import funktioniert genauso.
So verlassen keine Daten den Rechner.
