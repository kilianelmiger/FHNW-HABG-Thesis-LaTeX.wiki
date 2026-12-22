# Beispiele

Stand: 22.12.2026, getestet mit Ubuntu 26.04.1 LTS, TeX Live 2025 aus den Paketquellen, latexmk 4.87 und biber 2.21. Die Beispielsammlung kompiliert dort ohne Fehler.

Die Beispielsammlung `beispiele.pdf` zeigt 82 Beispiele, jedes mit Ergebnis, Quelltext und Hinweis auf das nötige Paket. Den Quelltext kopierst du in deine Arbeit und passt ihn an. Messwerte, Koordinaten und andere Daten in den Beispielen sind erfunden.

Auf den ersten Seiten steht eine **Bildübersicht** mit einem kleinen Bild jedes Beispiels. Ein Klick auf das Bild führt zum Beispiel.

## Themen

| Kapitel | Thema | Beispiele | Quelldatei |
|---|---|---|---|
| 1 | Wissenschaftlich schreiben mit LaTeX | Einführung, keine Beispiele | `beispiele/10_wissenschaftlich.tex` |
| 2 | Text und Formatierung | 10 | `beispiele/11_text.tex` |
| 3 | Abbildungen | 11 | `beispiele/01_abbildungen.tex` |
| 4 | Tabellen | 10 | `beispiele/02_tabellen.tex` |
| 5 | Formeln und Einheiten | 9 | `beispiele/03_formeln.tex` |
| 6 | Diagramme aus Daten | 10 | `beispiele/04_diagramme.tex` |
| 7 | Schemata und Skizzen | 8 | `beispiele/13_schemata.tex` |
| 8 | Code | 7 | `beispiele/05_code.tex` |
| 9 | Architektur, Bau und Geomatik | 6 | `beispiele/14_fachspezifisch.tex` |
| 10 | Zitieren | 3 | `beispiele/06_zitieren.tex` |
| 11 | Verweise und Verzeichnisse | 3 | `beispiele/07_verweise.tex` |
| 12 | Arbeiten im Entwurf | 3 | `beispiele/08_entwurf.tex` |
| 13 | Anhang | 2 | `beispiele/09_anhang.tex` |

Die Daten für Diagramme und Tabellen aus CSV-Dateien liegen in `beispiele/daten/`.

## Beispiel übernehmen

1. Im PDF das passende Beispiel suchen, am schnellsten über die Bildübersicht.
2. Den Quelltext unter «Quelltext» kopieren oder in der Quelldatei nachschlagen.
3. Unter «Paket» steht, ob das Paket in der Vorlage schon geladen ist. Steht dort ein Paket, das noch fehlt, ergänzt du es in `preamble/packages.tex`.
4. Kompilieren und das Ergebnis im PDF prüfen.

## Selbst kompilieren

`beispiele.pdf` liegt fertig im Repository. Willst du es nach einer Änderung neu erzeugen, rufe im Ordner der Vorlage `latexmk beispiele.tex` auf. Der erste Lauf dauert einige Minuten.

## Bilder

Bilder zu den einzelnen Themen folgen später auf dieser Seite.
