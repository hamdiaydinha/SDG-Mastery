# SDG Mastery – Version 2.0 (Deutsch / English)
Individueller Lernpfad für Geographie und Geographie bilingual, Realschule Klasse 9 (Englisch: A2–B1).
Grundlage: Unterrichtsskizze vom 05.06.2024, Einheit „Eine Welt – ungleich verteilt“.
Die ursprüngliche Gruppenarbeit und der Gallery Walk wurden durch individuelle Fallbeispiele und einen persönlichen Action Plan ersetzt. Der umfangreichere Lernpfad ist für etwa zwei Unterrichtsstunden gedacht; je nach Klasse ggf. länger.

## Update von Version 1 auf Version 2
ZIP entpacken und alle enthaltenen Dateien einschließlich assets ins bestehende GitHub-Repository hochladen (Add file > Upload files). GitHub ersetzt gleichnamige Dateien und ergänzt den neuen Unterordner assets/sdg-de. Das Repository und der Link bleiben gleich. Commit changes drücken. Nach Aktualisierung der Pages-Website bei Bedarf Browser mit Strg+F5 neu laden.
Die Sprachwahl erfolgt auf der Startseite. Alle Aufgaben, Hinweise, Texte, Symbole, Menüs und Berichte sind in Deutsch und Englisch verfügbar. Die JSON-Datei enthält zusätzlich language: "de" oder "en". Beim Import wird die gespeicherte Sprache automatisch wiederhergestellt. Alte Dateien der Version 1 ohne Sprachangabe werden wie bisher auf Englisch geöffnet; alle vorhandenen Antworten bleiben erhalten. Die Dateinamen und PIN-Zuordnung bleiben unverändert.

## Starten – lokal (auch ohne Internet)
1. ZIP entpacken.
2. index.html im Browser öffnen.
3. Deutsch oder English auswählen. Zum Testen Klasse 9b und PIN 1001 eingeben. Jede vierstellige PIN ist zulässig; die Klasse und die PIN sind lediglich Zuordnungsmerkmale, keine geschützte Anmeldung.
4. Bearbeitung ausprobieren. Die nächste Phase wird erst freigeschaltet, wenn die vorherige formal vollständig ist.

## GitHub Pages
1. Auf GitHub ein neues Repository z. B. SDG-Mastery erstellen (für die einfache Veröffentlichung öffentlich).
2. Im entpackten Ordner alle Dateien UND den Ordner assets auswählen. Auf GitHub im Repository „Add file“ > „Upload files“ und die Dateien einschließlich Ordnerstruktur hineinziehen. Nicht die ZIP selbst hochladen.
3. Commit changes.
4. Settings > Pages > Build and deployment > Source: Deploy from a branch > Branch: main > / (root) > Save.
5. Die von GitHub unter Pages angezeigte Website-Adresse öffnen. Das Deployment kann etwas dauern. index.html muss im Repository-Hauptverzeichnis liegen.
   Beispiel-Adresse (noch nicht veröffentlicht): https://hamdiaydinha.github.io/SDG-Mastery/

## Ordnerstruktur
```
index.html           Startseite
style.css            Design und responsive Anpassung
data.js              Alle SDG-Texte, Fälle und Fragen
app.js               Lernlogik, Fortschritt, Import und Export
assets/
  sdg/
    goal-01.jpg
    ...
    goal-17.jpg
  sdg-de/            17 deutsche Symbole (goal-01.png bis goal-17.png)
  SOURCES.txt        Herkunft der Originalsymbole
README.md
```
Die 34 Bilddateien (je 17 pro Sprache) sind bereits enthalten. Sie werden über relative Pfade wie assets/sdg/goal-06.jpg eingebunden. Keine externen Bildlinks und keine nachträglichen Uploads in IServ nötig.

## Arbeitsablauf für Schülerinnen und Schüler
- Start mit Klasse und vierstelliger PIN (Lehrkraft vergibt diese; andere Klassen können dieselben PINs verwenden).
- Phase 1: Mindmap mit mindestens 5 Ideen.
- Phase 2: 17 Problem-Ziel-Zuordnungen mit sofortigem Feedback und Wiederholungsversuchen; Originalsymbole.
- Phase 3: 17 Ziele erkunden, vier verschiedene Ziele auswählen; erst Vermutung, dann Beispielmaßnahme und eigene Erklärung.
- Phase 4: Drei Fallbeispiele analysieren und Lösungen erklären.
- Phase 5: Drei verschiedene Ziele wählen und je vier Fragen im persönlichen SDG Action Plan beantworten.
- Jede Phase kann nach dem Freischalten erneut geöffnet werden. Texte in der gewählten Unterrichtssprache; Hilfen zuschaltbar (in Englisch mit deutschen Übersetzungen).
- Am Stundenende „Save progress“ wählen. Die Datei SDG_Progress_<Klasse>_<PIN>.json behalten (z. B. in Dateien auf iPad oder im persönlichen IServ-Dateibereich).
- In der nächsten Stunde „Open progress file“ wählen und die zuletzt gespeicherte JSON-Datei öffnen. Browser können bei wiederholtem Download eine Nummer an den Dateinamen anhängen; alte Dateien dürfen nach erfolgreicher Kontrolle gelöscht werden. Nicht verwechseln.
- Am Ende „Finish & view report“: Ergebnisbericht per „Print / Save PDF“ über den Browser als PDF sichern oder „Download report“ als eigenständige HTML-Datei speichern. Bericht über IServ abgeben. JSON dient dem Weiterarbeiten, nicht als alleiniger Bewertungsnachweis.

## Hinweise zur Bewertung (Vorschlag, frei anpassbar)
Der Fortschritt (fünf gleich gewichtete Phasen) misst ausschließlich die formale Vollständigkeit; er ist keine Note. Die offenen Antworten werden nicht automatisch bewertet. Ein Text von mindestens zehn Zeichen gilt technisch als begonnen/vollständig, nicht als qualitativ gut.
Der Ergebnisbericht enthält alle eigenen Antworten und das Quiz-Ergebnis. Als mögliches Raster bietet sich an:
- Sachkenntnis und korrekte Verwendung der SDGs (0–6)
- Deutung der Zielsetzung und Erklärung von Maßnahmen (0–8)
- Fallanalysen und begründete Lösungen (0–8)
- Eigenständiger, realistischer Action Plan (0–8)
Gesamt: 30 Punkte. Sprache kann bei Geographie bilingual unterstützend berücksichtigt werden, wenn dies den zuvor bekanntgegebenen Bewertungskriterien entspricht.

## Datenschutz und Grenzen
Dieses Projekt ist eine statische Website. Kein Account-System, keine Datenbank, keine Übermittlung von Eingaben an GitHub, keine Analyse- oder Tracking-Skripte. Die PIN ist kein Passwort. Die JSON-Datei ist nicht verschlüsselt, kann bearbeitet werden und enthält Klasse, PIN und Antworten; keinen Namen eingeben. Die Lehrkraft kann die Zuordnung separat verwalten. Die Schüler speichern ihre Antworten ausdrücklich als Datei; es gibt bewusst keine automatische Speicherung im Browser (auch bei gemeinsam genutzten Geräten / Privatmodus). Beim Neuladen ohne vorherigen Export geht der aktuelle Stand verloren. Beim Öffnen einer Datei wird der enthaltene Fortschritt wiederhergestellt.
Eine static GitHub-Seite hat keinen sicheren serverseitigen Leistungsnachweis. Bewertungen daher auf Grundlage des Lernprodukts und ggf. Unterrichtsbeobachtung treffen.

## Quelle
Originale UN-SDG-Symbole Englisch: https://sdgs.un.org/goals
Deutsche SDG-Symbole: https://open-sdg.org/translations-un-sdg/; genaue Bild-URLs siehe assets/SOURCES.txt.
UN-Materialien und Nutzungsrichtlinien: https://www.un.org/sustainabledevelopment/news/communications-material/
Die Symbole werden in einem nicht kommerziellen schulischen Lernkontext zur Darstellung der Ziele verwendet; kein UN-Emblem und keine offizielle UN-Unterstützung behauptet. Texte und Aufgaben sind eigene didaktische Formulierungen.
The content of this publication has not been approved by the United Nations and does not reflect the views of the United Nations or its officials or Member States.
