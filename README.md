# Rot gegen Blau

Ein Tablet-Spiel für den Geschichtsunterricht zum Kalten Krieg. Zwei Spielende übernehmen die Staatsoberhäupter von Blau (angelehnt an die USA) und Rot (angelehnt an die Sowjetunion). In jeder Lage entscheiden sie gleichzeitig und geheim, ob sie kooperieren oder defektieren. So erleben sie die Dynamik von Misstrauen, Abschreckung und Entspannung.

**Status:** Prototyp. Funktionen können sich noch ändern. Das Projekt wurde mithilfe von KI erstellt.

## Inhalt

- Drei Phasen mit unterschiedlicher Spiellogik: Gefangenendilemma, Hirschjagd, Chicken Game
- Weltuntergangsuhr, Rotes Telefon, innenpolitischer Druck und ein Fehlalarm in der letzten Lage
- Übungslage zum Einstieg statt einer Regelseite
- Auswertung mit Epilog, Strategieprofil und realer Zeitleiste 1947–1991
- Einzelspielermodus gegen den Computer, z. B. bei ungerader Klassenstärke
- Drei Spiellängen: kurz (ca. 25–30 Min.), normal (ca. 35–40 Min.), lang (ca. 50–60 Min.)
- Glossar mit Erklärungen zu Fachbegriffen

## Nutzung

Das Spiel ist eine einzige Datei, `index.html`. Es braucht weder Server noch Installation noch Anmeldung.

- **Lokal:** `index.html` im Browser öffnen.
- **Im Netz:** die Datei auf einen Webserver legen, z. B. den Schulserver oder GitHub Pages.

Empfohlen sind Tablets im Querformat. Das Spiel läuft auch auf Smartphones und Laptops.

## Anpassen

Alle Inhalte stehen im **Bearbeitungsbereich** am Anfang von `index.html`. Dafür braucht man keine Programmierkenntnisse, ein Texteditor genügt. Dort lassen sich ändern:

- Lagen, Schlagzeilen und Epiloge
- Glossar und Zeitleiste
- Spiellängen und Punktwerte
- Feedback-Adresse und Name für die Lizenz
- Voreinstellung für den Datenschutz

## Datenschutz

- **Keine Daten an einen Server:** Das Spiel fragt keine Namen oder anderen persönlichen Daten ab. Es sendet keine Spieldaten an einen Server und enthält weder Tracking noch Werbung.
- **Speicherung nur auf dem Gerät:** Der Spielstand und die Datenschutz-Einstellung liegen im lokalen Speicher des Browsers (`localStorage`). „Beenden“ löscht den Spielstand. Das Löschen der Browserdaten entfernt alles.
- **Google Fonts:** Ist der Schalter „Sicherer Datenschutz“ auf der Startseite aus, lädt das Spiel Schriften von Google Fonts. Dabei erfährt Google die IP-Adresse des Geräts. Ist der Schalter an, gibt es keine Verbindung zu Google, und das Spiel nutzt die Schriften des Geräts.
- **Empfehlung für Schulen:** Im Bearbeitungsbereich `DATENSCHUTZ_STANDARD = true` setzen. Dann ist der sichere Modus von Anfang an eingeschaltet.
- **Bereitstellung:** Wer das Spiel im Netz bereitstellt, z. B. über GitHub Pages oder einen Schulserver, ist für die Zugriffsdaten des Servers verantwortlich (etwa IP-Adressen in Server-Logs).

## Lizenz

Rot gegen Blau © Julian Hofmann

Lizenziert unter [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de). Erlaubt ist, das Spiel zu teilen und zu bearbeiten, unter diesen Bedingungen:

- **Namensnennung:** Urheber und Lizenz angeben und Änderungen kenntlich machen.
- **Nicht kommerziell:** keine kommerzielle Nutzung.
- **Weitergabe unter gleichen Bedingungen:** Bearbeitungen nur unter derselben Lizenz weitergeben.

Die Schriften VT323, Courier Prime, Old Standard TT und UnifrakturMaguntia stehen unter der SIL Open Font License und sind nicht Teil dieser Lizenz.

Erstellt mit der Hilfe von Künstlicher Intelligenz.

## Feedback

Fehler und Verbesserungsvorschläge gern als [Issue](../../issues) oder per E-Mail an hofmann.julian@fosbos-wuerzburg.de.
