# LearnPocket Privacy Pages

Dieses Verzeichnis ist fuer ein separates, oeffentliches GitHub-Repo gedacht, damit nur
die Datenschutzerklaerung veroeffentlicht wird und das App-Repo privat bleiben kann.

## Empfohlener Ablauf

1. Neues oeffentliches Repo anlegen, zum Beispiel `learnpocket-privacy`
2. Den Inhalt dieses Ordners in das Root des neuen Repos kopieren
3. Das neue Repo pushen
4. In GitHub `Settings -> Pages` oeffnen
5. `Deploy from a branch` waehlen
6. Branch `main` und Ordner `/ (root)` waehlen

## Aktuell veroeffentlichte URLs

Das Repo heisst derzeit `public-pages-learnpocket-privacy-`, die Seiten sind live unter:

- Datenschutz: `https://classtiles-labs.github.io/public-pages-learnpocket-privacy-/`
- Support: `https://classtiles-labs.github.io/public-pages-learnpocket-privacy-/support.html`

Die erste URL gehoert in App Store Connect in das Feld `Datenschutzrichtlinie-URL`,
die zweite in das Feld `Support-URL`. Beide Felder sind Pflicht.
Wird das Repo spaeter auf `learnpocket-privacy` umbenannt, aendern sich beide URLs auf
`https://classtiles-labs.github.io/learnpocket-privacy/...` und muessen in App Store
Connect nachgezogen werden.

## Inhalt

`index.html` ist eine Kopie von `privacy.html` aus dem App-Repo. Beide Dateien muessen
identisch bleiben; nach jeder Aenderung an `privacy.html` erneut kopieren.

`support.html` existiert nur hier und hat keine Entsprechung im App-Repo. Die dort
genannte Kontaktanschrift muss mit dem Abschnitt `Verantwortlicher` in `privacy.html`
uebereinstimmen.
