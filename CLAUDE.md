# Projektkonventionen: streamdeck

## Icon-Übersichtstabellen in README.md pflegen

Die README.md enthält pro Icon-Kategorie (`ai-work/`, `presentation/`, `sound/`,
`system/`, `workspace/`, `misc/`) eine Tabelle mit kleiner Bildvorschau
(`<img width="24" height="24">`) und Dateiname als Link auf die jeweilige
SVG-Datei.

- Wird eine SVG-Datei in einem dieser Verzeichnisse hinzugefügt, umbenannt
  oder gelöscht, muss die zugehörige Tabelle in der README.md im selben
  Schritt aktualisiert werden – nicht als separate Nachbesserung.
- Tabellenformat (eine Zeile pro Icon):
  `| <img src="<verzeichnis>/<datei>.svg" width="24" height="24" alt="<datei>"> | [<datei>.svg](<verzeichnis>/<datei>.svg) |`
- Verzeichnisse, die in der `.gitignore` stehen (aktuell: `proprietary/`,
  `blog/`), dürfen in der README **nicht** als Icon-Quelle aufgeführt oder
  verlinkt werden, da ihr Inhalt nicht im Repository enthalten ist.
