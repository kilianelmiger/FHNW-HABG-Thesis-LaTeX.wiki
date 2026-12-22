# Literatur mit Zotero

Stand: 22.12.2026, nicht getestet für die Schritte in Zotero. Getestet mit Ubuntu 26.04.1 LTS, TeX Live 2025, latexmk 4.87 und biber 2.21 sind das Einbinden einer `.bib`-Datei und das Zitieren in LaTeX.

Zotero verwaltet deine Quellen, LaTeX setzt daraus Zitate und Literaturverzeichnis. Die Verbindung ist eine `.bib`-Datei im Ordner `bib/`.

## 1 Zotero installieren (nicht getestet)

Zotero gibt es für Windows, macOS und Linux auf der offiziellen Seite <https://www.zotero.org/download/>. Aktuell ist Zotero 11.

## 2 Better BibTeX installieren (Empfehlung, nicht getestet)

Die Erweiterung [Better BibTeX](https://retorque.re/zotero-better-bibtex/) hält die `.bib`-Datei automatisch aktuell und vergibt stabile Zitierschlüssel.

1. Die `.xpi`-Datei der neusten Version laden. Der Link steht in der [Installationsanleitung](https://retorque.re/zotero-better-bibtex/installation/).
2. In Zotero «Werkzeuge», dann «Plugins» öffnen ([Zotero-Dokumentation zu Plugins](https://www.zotero.org/support/plugins)).
3. Beim Zahnrad «Install Plugin From File…» wählen und die Datei angeben.

Prüfe vor der Installation, ob die Erweiterung zu deiner Zotero-Version passt. Am 22.12.2026 nannte Better BibTeX 9.0.81 «Zotero 10 and Zotero 11 beta» als kompatibel. Ob das auch für die fertige Version Zotero 11 gilt, ist offen.

## 3 Sammlung exportieren (nicht getestet)

1. Lege in Zotero eine eigene Sammlung für deine Arbeit an.
2. Rechtsklick auf die Sammlung, dann «Sammlung exportieren…».
3. Als Format «Better BibLaTeX» wählen. Ohne die Erweiterung nimmst du «BibLaTeX».
4. «Keep updated» anhaken. Neue Quellen landen dann von selbst in der Datei. Das gibt es nur mit der Erweiterung ([Anleitung](https://retorque.re/zotero-better-bibtex/exporting/auto/)).
5. Die Datei im Ordner `bib/` deiner Arbeit speichern, zum Beispiel als `bib/literatur.bib`.

Als Empfehlung: die exportierte Datei nicht von Hand bearbeiten, denn der nächste Export überschreibt sie. Fehler korrigierst du in Zotero.

## 4 Datei in der Vorlage eintragen (getestet)

Den Namen der Datei trägst du in `metadata.tex` ein, ganz unten:

```latex
\newcommand{\bibfile}{bib/literatur.bib}
```

`preamble/bibliography.tex` liest diese Angabe. Dort änderst du nur etwas, wenn du **mehrere** Dateien verwendest (nicht getestet). Ergänze dann eine Zeile:

```latex
\addbibresource{\bibfile}
\addbibresource{bib/normen.bib}
```

## 5 Musterzitate ersetzen

Die Vorlage zitiert Musterquellen aus `bib/beispiel.bib`. Stellst du auf deine eigene Datei um, fehlen diese Quellen. Dann meldet LaTeX `Citation '...' undefined` und im PDF steht an diesen Stellen der Schlüssel statt eines Zitats. Ersetze die Musterzitate an diesen beiden Stellen durch deine eigenen Quellen oder lösche sie:

| Datei | Stelle |
|---|---|
| `chapters/02_grundlagen.tex` | Zeilen 10 und 11, Zitate von `Muster-2020-Lehrbuch` und `Beispiel-2022-Artikel` |
| `frontmatter/parameterverzeichnis.tex` | Zeile 25, `\textcite{Muster-2020-Lehrbuch}` |

Die Zeilennummern gelten für den Stand vom 22.12.2026.

## 6 Zitieren (getestet)

| Eingabe | Ergebnis |
|---|---|
| `\parencite{Schluessel}` | (Name, Jahr) |
| `\parencite[12]{Schluessel}` | (Name, Jahr, S. 12) |
| `\textcite{Schluessel}` | Name (Jahr) |

Der Text in geschweiften Klammern ist der Zitierschlüssel aus der `.bib`-Datei. Weitere Formen zeigt die Beispielsammlung im Kapitel «Zitieren», siehe [Beispiele](Beispiele).

## Darauf achten

- **Angaben kontrollieren (Empfehlung):** Automatisch importierte Quellen sind oft unvollständig. Prüfe vor allem Namen, Jahr und Eintragstyp.
- **Organisationen als Autorschaft:** In der `.bib`-Datei steht der Name einer Organisation in doppelten geschweiften Klammern, zum Beispiel `{{Bundesamt für Landestopografie}}`. Sonst behandelt biblatex ihn wie Vor- und Nachnamen einer Person ([biblatex-Anleitung](https://ctan.org/pkg/biblatex)). In Zotero erfasst du sie als einteiligen Namen (nicht getestet).
- **Zitierschlüssel ändern sich:** Dann findet LaTeX die Quelle nicht mehr, siehe [Häufige Fehler](Haeufige-Fehler).
