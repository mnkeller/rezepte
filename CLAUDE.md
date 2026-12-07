# Rezept-Graph

Rezeptseiten im Stil von "Cooking for Engineers" aus einer JSON-Beschreibung pro Rezept, veröffentlicht unter https://www.moinsdifficile.de/rezepte/ (Webspace, Upload per GitHub Action). Maßgeblich ist `SPEC.md`, der Arbeitsstand steht in `PLAN.md`.

## Aufbau

- `rezepte/` – eine JSON-Datei pro Rezept (Quelle der Wahrheit)
- `rezeptgraph/` – Python-Paket: Validierung, Layout (Zellraster), HTML-Rendering
- `build.py` – erzeugt die Seiten aus `rezepte/` nach `docs/`
- `docs/` – erzeugte Seiten, werden per SFTP auf den Webspace gespiegelt (nicht von Hand bearbeiten)
- `.github/workflows/veroeffentlichen.yml` – bei Push auf `main`: bauen, testen, `docs/` nach `moinsdifficile.de/rezepte/` hochladen
- `tests/` – Tests und Fixtures
- `vorlage/` – lokale Referenzbilder, nicht im Repo (Urheberrecht, steht in .gitignore)

## Werkzeuge

- Python 3.9, nur Standardbibliothek. Keine weiteren Abhängigkeiten.
- Tests: `python3 -m unittest discover -s tests -v`
- Seiten bauen: `python3 build.py` (aus `rezepte/` nach `docs/`)

## Regeln

- Das Render-Skript enthält keine KI. Der einzige KI-Schritt ist das Einlesen des Fotos in eine JSON-Datei.
- Seiten auf Deutsch und metrisch.

## Look

- Das Aussehen aller Seiten steht allein in `rezeptgraph/seite.py` (gemeinsame Basis plus Startseite/Rezeptseite): weiß/schwarz, Plus Jakarta Sans mit Systemschrift-Fallback, Tabellenlinien schwarz (Zellen 3px, außen 4px), Zurück-Button oben auf jeder Rezeptseite.
- Handy (unter 640 px): Zellen brechen um und die Schrift ist kleiner, damit die Tabelle ohne seitliches Scrollen passt (`@media` in `seite.py`, PLAN Paket 9).
- Neue Rezepte sind nur JSON (`rezepte/*.json`, ohne Style-Felder) und bekommen den Look automatisch über `build.py`.
- `docs/` wird nie von Hand geändert (erzeugt).
- Änderungen am Look werden immer in `seite.py` gemacht, mit Tests (`tests/test_seite.py`, `tests/test_rezepte.py`), und gelten für alle Seiten.
- Nach jeder Änderung am Look muss `python3 build.py` laufen, damit `docs/` mitzieht (sonst schlägt der Test fehl).
- Die Entscheidungen zum Look stehen in `PLAN.md` (Paket 5f).

## Rezept einlesen

Ablauf, wenn Michi ein Foto oder einen Screenshot eines Rezepts liefert:

1. Foto/Screenshot lesen (ggf. die Webseite dazu), Rezept nach `rezepte/FORMAT.md` als `rezepte/<slug>.json` schreiben (Slug-Regeln aus FORMAT.md: nur Kleinbuchstaben, Ziffern, Bindestrich; nicht `index`). Seiten auf Deutsch und metrisch: Zutaten und Schritte übersetzen, US-Maße (cups, oz, °F usw.) in g/ml bzw. °C umrechnen.
   - Titel und Portionen auf Deutsch.
   - Mengen mit Dezimalkomma ("2,5 ml", nicht "2.5 ml").
   - Stückzutaten bleiben Stück ("2 Eier", nicht in g umrechnen): menge "2", einheit "", name "Eier".
   - Zutaten in der Reihenfolge, in der sie verarbeitet werden.
   - Vorheizen und Form vorbereiten gehören nach `vorbereitung`, nicht in die Schritte.
2. Schritte als Baum: kurze Verben in den Schrittzellen (z.B. "schmelzen", "verrühren", "backen 170 °C, 30 min"). Aufgeteilte Zutaten ("Hälfte jetzt, Hälfte später") als zwei Zutatenzeilen. Zwischenprodukte dürfen nicht aufgeteilt werden – verlangt das Rezept das, Michi fragen. Warte- und Kühlzeiten sind eigene Schritte (z.B. "vollständig auskühlen lassen" vor dem Bestreichen, "kühl stellen, bis die Creme fest ist" danach) – auf die zeitliche Logik achten, nicht nur auf die Zutaten.
3. Allergene aus den Zutaten ableiten (14 EU-Hauptallergene, Schreibweise aus FORMAT.md). Im Zweifel aufnehmen und Michi darauf hinweisen.
4. Quelle: Link eintragen. Steht keiner im Foto, Michi danach fragen. Gibt es keine Quelle (z.B. Kochbuch ohne Link), das Feld `quelle` weglassen.
5. `python3 preview.py rezepte/<slug>.json` ausführen. Schlägt das fehl, JSON nach der Meldung korrigieren und erneut ausführen.
   Screenshot der Vorschau erstellen (`<tmp>` = Scratchpad/Temp-Ordner, `<pfad>` = von preview.py ausgegebener Pfad; `timeout` gibt es auf dem Mac nicht, daher `perl -e 'alarm 60; ...'`):

   ```
   perl -e 'alarm 60; exec @ARGV' "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --use-mock-keychain --user-data-dir=<tmp>/chrome --window-size=1200,900 --screenshot=<tmp>/vorschau.png file://<pfad>
   ```

   In einer Cloud-Session (Linux, kein Mac-Chrome): dasselbe mit `chromium`, `chromium-browser` oder `google-chrome` statt des Mac-Pfads, `timeout 60` statt `perl`. Gibt es keinen Browser, Michi Zutaten, Schritt-Baum und Allergene als Liste zeigen und sagen, dass der Screenshot fehlt.

   Das PNG selbst ansehen und gegen das Foto prüfen (Zutaten, Mengen, Baumstruktur), Fehler vorher beheben. Dann Michi den Screenshot (oder Pfad) und die Allergene zeigen und auf Bestätigung warten.
6. Erst nach Bestätigung: `python3 build.py`, Tests laufen lassen, committen. Push nur nach Michis Freigabe.
   - Am Mac: auf `main` pushen.
   - In einer Cloud-Session (Claude-App): den Arbeits-Branch pushen und einen Pull Request auf `main` anlegen; Michi merged ihn.
   Der Push auf `main` startet die Action, die nach ein bis zwei Minuten veröffentlicht. Danach die URL nennen: `https://www.moinsdifficile.de/rezepte/<slug>.html`.
