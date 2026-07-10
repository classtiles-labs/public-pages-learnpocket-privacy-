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

## Aktuell veroeffentlichte URL

Das Repo heisst derzeit `public-pages-learnpocket-privacy-`, die Seite ist live unter:

`https://classtiles-labs.github.io/public-pages-learnpocket-privacy-/`

Genau diese URL muss in App Store Connect im Feld `Datenschutzrichtlinie-URL` stehen.
Wird das Repo spaeter auf `learnpocket-privacy` umbenannt, aendert sich die URL auf
`https://classtiles-labs.github.io/learnpocket-privacy/` und muss in App Store Connect
nachgezogen werden.

## Inhalt

`index.html` ist eine Kopie von `privacy.html` aus dem App-Repo. Beide Dateien muessen
identisch bleiben; nach jeder Aenderung an `privacy.html` erneut kopieren.
