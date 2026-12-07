# PLAN: Rezept-Graph

Grundlage: `SPEC.md`. Werkzeuge: Python 3.9, nur Standardbibliothek, Tests mit `unittest` (siehe `CLAUDE.md`).
Nach jedem Paket laufen alle Tests grün und es wird lokal committet.

## Schnittstellen (damit Tests und Umsetzung zusammenpassen)

Paket `rezeptgraph/`, importierbar als `import rezeptgraph`:

- `rezeptgraph.RezeptFehler(Exception)` – alle Ablehnungen; die Meldung nennt den Grund auf Deutsch (z.B. betroffene ID).
- `rezeptgraph.laden(pfad) -> dict` – liest JSON, validiert, gibt das Rezept zurück.
- `rezeptgraph.validieren(rezept: dict) -> None` – wirft `RezeptFehler` bei Verstoß gegen `rezepte/FORMAT.md`.
- `rezeptgraph.layout(rezept: dict) -> list[dict]` – Zellen `{"zeile", "spalte", "rowspan", "colspan", "inhalt"}`, 0-basiert, Zeile 0 ist die erste Vorbereitungszeile, Spalte 0 die Zutaten. Leere Zellen haben `"inhalt": ""`. Sortiert nach (zeile, spalte).
- `rezeptgraph.seite(rezept: dict) -> str` – vollständige HTML-Rezeptseite.
- `rezeptgraph.startseite(rezepte: list[tuple[str, dict]]) -> str` – HTML-Startseite aus (slug, rezept).

## Paket 1: Datenmodell, Brownie-Referenz, Validierung

Inhalt: Brownie-Vorlage als Referenz-JSON, Validierung beim Laden. Das Format ist in `rezepte/FORMAT.md` festgelegt (von der Koordination geschrieben).

Abnahmekriterien:
- [x] `validieren` und `laden` setzen `rezepte/FORMAT.md` um.
- [x] `tests/fixtures/brownies.json` bildet `vorlage/brownies.png` ab (Englisch erlaubt).
- [x] Brownie-JSON wird als gültig geladen.
- [x] Nicht-Baum-Rezept (ein Zwischenprodukt geht in zwei Schritte ein) wird mit klarer Meldung abgelehnt.
- [x] Ebenso abgelehnt mit klarer Meldung: Zutat in zwei Schritten, Eingang verweist auf Unbekanntes, Pflichtfeld fehlt, Allergen nicht aus der EU-Liste der 14 Hauptallergene.
- [x] Ein Testrezept mit aufgeteilter Zutat (zwei Zutatenzeilen, siehe `FORMAT.md`) ist gültig.

## Paket 2: Layout (Zellraster)

Inhalt: Aus einem gültigen Rezept das Zellraster berechnen (Zeile, Spalte, rowspan, colspan, Inhalt), noch ohne HTML.

Abnahmekriterien:
- [x] Fixture `tests/fixtures/brownies_cells.json` mit der erwarteten Zellstruktur der Vorlage; berechnetes Raster stimmt exakt überein.
- [x] Spalten der Schritte: melt | mix | mix | fold in | bake.
- [x] Leere Zellen: Zucker bis Espresso 1 Spalte × 3 Zeilen, Eier 2 Spalten × 1 Zeile, Mehl bis Salz 3 Spalten × 4 Zeilen.
- [x] Vorbereitungsschritte als Zeilen über volle Breite oben.
- [x] Das Raster ist lückenlos und überlappungsfrei: jede Position der Tabelle gehört zu genau einer Zelle.
- [x] Stehen die Zutaten eines Schritts in der JSON nicht direkt untereinander, wird das Rezept trotzdem dargestellt: Die Zutatenzeilen werden so umsortiert, dass jeder Teilbaum zusammenhängt, wobei die angegebene Reihenfolge so weit wie möglich erhalten bleibt. Bereits zusammenhängende Rezepte (Brownies) bleiben unverändert.
- [x] Ein Rezept mit aufgeteilter Zutat (zwei Teilmengen in verschiedenen Schritten) wird lückenlos dargestellt.

## Paket 3: Rezeptseite (HTML)

Inhalt: Aus Rezept und Raster eine eigenständige HTML-Seite erzeugen.

Abnahmekriterien:
- [x] Die HTML-Tabelle, wieder eingelesen, ergibt genau die Zellstruktur aus der Fixture (Zeile, Spalte, rowspan, colspan, Inhalt).
- [x] Jede Zelle, auch jede leere, hat einen vollen Rahmen (`border-collapse`, Rahmen an allen `td`).
- [x] Seite enthält Titel, Allergen-Hinweis (aus der JSON), Hinweis auf Unvollständigkeit (Spuren und Herstellerangaben nicht erfasst, keine Gewähr), Tabelle, Quelle als Link (wenn vorhanden; fehlt sie, kein leerer Quellenabschnitt).
- [x] Mobil: Tabelle in einem horizontal scrollbaren Container, Zeilen brechen nicht um, `viewport`-Meta gesetzt.
- [x] Seitentexte auf Deutsch.
- [x] Review: Screenshot der Brownie-Seite sieht strukturell aus wie `vorlage/brownies.png`.

## Paket 4: Startseite und Build

Inhalt: `build.py` erzeugt aus allen Dateien in `rezepte/` die Seiten in `docs/`.

Abnahmekriterien:
- [x] `python3 build.py` erzeugt `docs/index.html` und je Rezept `docs/<slug>.html`.
- [x] Startseite listet alle Rezepte mit Titel und funktionierendem relativen Link.
- [x] Ein ungültiges Rezept bricht den Build mit Meldung (Dateiname und Grund) ab, statt still übersprungen zu werden.
- [x] Build ist deterministisch (zweimal hintereinander gleiche Ausgabe).

## Paket 5: Einlese-Ablauf in Claude Code

Inhalt: Anleitung für Claude Code (Foto → JSON → Vorschau → Bestätigung → Build) und ein Vorschau-Befehl.

Abnahmekriterien:
- [x] `python3 preview.py rezepte/<datei>.json` validiert die Datei und erzeugt eine lokale Vorschauseite, deren Pfad ausgegeben wird; Allergene werden in der Konsole aufgelistet.
- [x] Anleitung in `CLAUDE.md`: Foto lesen, JSON nach Format schreiben, Allergene ableiten, nach Quelle fragen falls nicht im Foto, Vorschau zeigen, erst nach Bestätigung bauen und committen.

## Paket 5b: Schmalere Tabelle (senkrechte Schrittzellen)

Wunsch von Michi (22.10.): Die Tabelle muss schmaler werden, Schritte senkrecht schreiben.

Abnahmekriterien:
- [x] Schrittzellen mit genug Höhe werden senkrecht geschrieben (von unten nach oben lesbar, wie Spaltenköpfe). Regel: senkrecht, wenn die Zelle mindestens 3 Zeilen überspannt; kürzere Schrittzellen bleiben waagrecht. Die Regel steht in der Seite als Klasse (z.B. `td.schritt.senkrecht`), damit sie testbar ist.
- [x] Senkrechte Zellen sind schmal: Text darf innerhalb der Zelle in mehrere senkrechte Zeilen umbrechen, wenn er länger als die Zellhöhe ist; die Tabelle wird dadurch nicht höher als nötig.
- [x] Zellstruktur, Rahmen und alle übrigen Kriterien aus Paket 3 bleiben erfüllt.
- [x] Review: Screenshot der Brownie-Seite und des Karottenkuchens bei 1000 px – die Tabelle ist deutlich schmaler als vorher, alle Linien schließen sauber, Text gut lesbar.

## Paket 5c: Leserichtung und Reihenfolge der Seite

Wunsch von Michi (22.10.).

Abnahmekriterien:
- [x] Senkrechte Schrittzellen werden von oben nach unten gelesen (`writing-mode: vertical-rl` ohne Drehung um 180°). Ersetzt die Vorgabe "von unten nach oben" aus Paket 5b.
- [x] Reihenfolge auf der Rezeptseite: Titel, Portionen, Tabelle, danach Allergen-Hinweis mit Unvollständigkeitshinweis, danach Quelle (falls vorhanden).
- [x] Alle übrigen Kriterien aus Paket 3 und 5b bleiben erfüllt.

## Paket 5d: Startseite im Stil von moinsdifficile.de, Hinweis auf Cooking for Engineers

Wunsch von Michi (23.10.): Startseite ansprechender, ein bisschen wie www.moinsdifficile.de, Motto "Rezepte, weniger schwer". Nach Recherche zu "Patent Pending" bei Cooking for Engineers: Bild der Vorlage aus dem öffentlichen Repo nehmen (nur ab jetzt, keine Historie umschreiben) und Hinweis auf der Startseite.

Abnahmekriterien:
- [x] `vorlage/brownies.png` ist nicht mehr im Repo (`.gitignore` enthält `vorlage/`), liegt aber lokal weiter.
- [x] Startseite zeigt Titel "Rezepte" und das Motto "Rezepte, weniger schwer" (im Seitentitel und als Überschrift), Gestaltung: weiß/schwarz, kräftig/leicht gesetzte Überschrift, Rezeptliste als große, gut antippbare Einträge mit Hover/Fokus-Zustand. Systemschrift (Plus Jakarta Sans nur als erste Wahl, kein Nachladen), alles inline.
- [x] Hinweis am Ende der Startseite: "Darstellung inspiriert von Cooking for Engineers" mit Link auf https://www.cookingforengineers.com/.
- [x] Rezeptseiten bleiben unverändert; Startseite weiter eigenständig, mobil lesbar, escaped, Links `<slug>.html`, sortiert nach Titel.
- [x] Review: Screenshot Desktop und Handybreite, Vergleich mit moinsdifficile.de im Geist (nicht kopiert: Logo und Texte von dort werden nicht übernommen).

## Paket 5e: Startseite entschlackt

Wunsch von Michi (23.10.): Den schwarzen Motto-Balken entfernen (das Motto steht nur noch in der Überschrift) und "meist mit QR-Code am Essen" aus dem Untertitel streichen (Untertitel: "Zutaten, Schritte und Allergene auf einen Blick.").

Abnahmekriterien:
- [x] Kein Motto-Balken (kein Element mit Klasse `motto`, keine Regel mit schwarzem Balken außer dem Hover-/Fokus-Zustand der Listeneinträge).
- [x] Das Motto "Rezepte, weniger schwer" steht in der Überschrift (h1, zwei Zeilen) und im `<title>`, nicht doppelt im Body sichtbar.
- [x] Untertitel lautet "Zutaten, Schritte und Allergene auf einen Blick." und erwähnt keinen QR-Code.
- [x] Übrige Kriterien aus Paket 5d bleiben erfüllt.

## Paket 5f: Rezeptseiten im Look der Startseite, Zurück-Button, einheitlicher Look

Wunsch von Michi (23.10.): Unterseiten im Stil der Startseite, Tabelle schwarz mit etwas dickeren Linien, Zurück-Button, und zukünftige Rezepte sollen immer in diesem Look erscheinen.

Abnahmekriterien:
- [x] Rezeptseiten nutzen denselben Look wie die Startseite: gleiche Schriftfamilie (Plus Jakarta Sans zuerst, dann Systemschriften, nichts nachladen), Text #111 auf Weiß, Überschrift kräftig (800), kein Grün mehr. Gemeinsame Basis-Styles (Schrift, Farben, Seitenbreite, Link-Stil) stehen an EINER Stelle in `rezeptgraph/seite.py` und werden von Startseite und Rezeptseite gemeinsam verwendet.
- [x] Tabelle schwarz (#111): Zellrahmen mindestens 3px (bisher 2px), Außenrahmen mindestens so dick wie die Zellrahmen (bisher 3px, jetzt z.B. 4px). Weiterhin voller Rahmen an jeder Zelle, `border-collapse: collapse`, keine Zelle ohne Rahmen. Senkrechte Schrittzellen, Umbruchregeln, Scrollcontainer bleiben.
- [x] Hinweiskasten (Allergene, Unvollständigkeit) im neuen Look: schwarzer statt grüner Akzent, helle neutrale Fläche.
- [x] Zurück-Button oben auf der Rezeptseite, vor der Überschrift: Link auf `index.html` mit Text "← Alle Rezepte", als gut antippbarer Button (mind. 44px hoch, Rahmen, Hover/Fokus invertiert wie die Listeneinträge der Startseite). Der Link ist relativ (`index.html`), kein externer.
- [x] Reihenfolge bleibt: Zurück-Button, Titel, Portionen, Tabelle, Allergen-/Unvollständigkeitshinweis, Quelle. Quelle bleibt Link; ohne Quelle gibt es außer dem Zurück-Link keinen weiteren Link.
- [x] Einheitlicher Look für alle künftigen Rezepte: Es gibt keine Möglichkeit, Style im Rezept-JSON zu setzen (Format unverändert); jede Seite in `docs/` verwendet dieselben Basis-Styles. Ein Test prüft alle `docs/*.html` (auch künftige) auf die gemeinsamen Merkmale (Schriftfamilie, Textfarbe, kein Grün, Zurück-Link bzw. bei der Startseite Hinweis). `CLAUDE.md` hat einen Abschnitt "Look" mit der Regel: Aussehen steht allein in `rezeptgraph/seite.py`, `docs/` nie von Hand ändern, Änderungen am Look immer mit Tests und für alle Seiten.
- [x] Review: Screenshots von Brownies und Karottenkuchen bei 1000 px und 375 px (iframe); alle Linien schließen sauber; Zurück-Button sichtbar und bedienbar.

## Paket 6: Veröffentlichung und echter Durchlauf

Inhalt: Push, GitHub Pages aus `main` / `docs`, ein echtes Rezept per Foto.

Abnahmekriterien:
- [x] Startseite und Brownie-Seite sind unter `https://mnkeller.github.io/rezepte/` erreichbar.
- [x] Ein echtes Rezept per Foto komplett durchgelaufen und online.

Paket 6 braucht Michi (`gh auth login`, Foto liefern, Freigabe zum Push). Pages wird danach per `gh` auf `main` / `docs` eingeschaltet.

## Paket 7: Umzug auf den Webspace, Rezepte aus der Claude-App

Wunsch von Michi (20.11.): Seiten unter `https://www.moinsdifficile.de/rezepte/` statt GitHub Pages, alte Adresse abschalten. Neue Rezepte bequem per Foto oder Link aus der Claude-App.

Lösung: GitHub bleibt Quelle der Wahrheit. Eine GitHub Action baut bei jedem Push auf `main` die Seiten, lässt die Tests laufen und spiegelt `docs/` per SFTP in den Ordner `rezepte/` neben der WordPress-Installation. Rezepte kommen über eine Claude-Code-Session in der Claude-App (Cloud-Session auf dem Repo), die den Ablauf aus `CLAUDE.md` abarbeitet.

Abnahmekriterien:
- [x] Workflow `.github/workflows/veroeffentlichen.yml`: bei Push auf `main` (und von Hand startbar) `build.py`, alle Tests, dann Upload. Schlägt ein Test fehl, wird nichts hochgeladen.
- [x] Upload per SFTP mit festem Host-Schlüssel (kein blindes Vertrauen), Passwort nur als GitHub-Secret, nie im Repo.
- [x] Der Upload löscht nur innerhalb des Zielordners; der Workflow bricht ab, wenn der Zielordner nicht auf `/rezepte` endet (Schutz der WordPress-Seite).
- [x] `https://www.moinsdifficile.de/rezepte/` zeigt die Startseite, Rezeptseiten und Zurück-Link funktionieren, WordPress bleibt unverändert.
- [x] GitHub Pages ist abgeschaltet, `mnkeller.github.io/rezepte/` liefert nichts mehr.
- [x] `CLAUDE.md`: neue URL, Ablauf in einer Cloud-Session (Screenshot ohne Mac-Chrome, Veröffentlichung über Branch und Pull Request).

Erledigt 20.11.: Secret `SFTP_PASSWORT` und Variable `SFTP_ZIEL` (`/clickandbuilds/moinsdifficile/rezepte`) angelegt. Python im Workflow ist das des Runners (3.9 gibt es auf ubuntu-latest nicht mehr); der Code bleibt 3.9-kompatibel.

## Paket 8: Marke "moins.rezepte" auf der Startseite

Wunsch von Michi (20.11.): Titel "moins.rezepte" ("moins" fett, ".rezepte" leicht), darunter "Rezepte weniger schwer" im gleichen Stil, kleiner.

Abnahmekriterien:
- [x] h1 `<strong>moins</strong>.rezepte`, h1 300, `strong` 800.
- [x] Direkt darunter `<p class="leitsatz"><strong>Rezepte</strong> weniger schwer</p>`, gleicher Schnitt, kleiner.
- [x] Browser-Titel "moins.rezepte – Rezepte, weniger schwer"; Untertitel, Liste und Hinweis bleiben.
- [x] Screenshot bei 1000 px und 375 px (iframe) geprüft.

## Paket 9: Tabelle auf dem Handy

Wunsch von Michi (7.12.): Auf dem Handy ist das Diagramm zu breit und schlecht lesbar.

Lösung: Unter 640 px Breite dürfen Zutaten, Vorbereitung und waagrechte Schritte umbrechen (mit Silbentrennung), die Schrift ist etwas kleiner (87,5 %), die Abstände sind enger. Die Tabelle passt so ohne seitliches Scrollen auf den Bildschirm. Das Grundlayout (Desktop) bleibt unverändert; der Scroll-Container bleibt als Reserve für sehr breite Rezepte.

Abnahmekriterien:
- [x] `@media (max-width: 640px)` in `rezeptgraph/seite.py`: `.tabelle td` mit `white-space: normal` und Silbentrennung; Rahmen unverändert.
- [x] Grundlayout außerhalb von `@media` weiterhin ohne Umbruch (bestehende Tests).
- [x] Screenshots bei 375 px: Karottenkuchen und Brownies passen in die Breite, Linien schließen sauber.

## Entscheidungen (Stopp 1, 22.10.)

- `gh` wird installiert, Pages per `gh` aktivieren.
- Nicht zusammenhängende Zutaten werden nicht abgelehnt, sondern umsortiert (Paket 2).
- Aufgeteilte Zutaten ("Hälfte jetzt, Hälfte später") werden als zwei Zutatenzeilen erfasst. Abgelehnt wird nur, wenn ein Zwischenprodukt (Ergebnis eines Schritts) aufgeteilt wird.
- Umsortieren: Teilbäume erscheinen in der Reihenfolge ihres ersten Auftretens (einfach und vorhersehbar; zusammenhängende Rezepte bleiben unverändert). Kein Optimieren auf minimale Verschiebung.
- Repo bleibt im Nextcloud-Ordner.
- Rezept für den echten Durchlauf: https://biancazapatka.com/en/moist-and-simple-carrot-cake-vegan/ (Screenshot der Seite als "Foto"; Quelle = dieser Link).

## Annahmen

- Die Brownie-Fixtures (Referenz-JSON und erwartete Zellen) schreibt der tester aus dem Bild und den Vorgaben in `SPEC.md`.
- Die Allergene leitet Claude beim Einlesen ab und schreibt sie in die JSON. Das Render-Skript zeigt sie nur an.
