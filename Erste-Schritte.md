# Erste Schritte

Stand: 22.12.2026, getestet mit Ubuntu 26.04.1 LTS, TeX Live 2025 aus den Paketquellen, latexmk 4.87 und biber 2.21 auf der Kommandozeile. Der Weg über TeXstudio ist auf dieser Seite nicht getestet. Windows und macOS sind nicht getestet.

## Was LaTeX anders macht

In Word siehst du beim Schreiben schon das fertige Dokument. In LaTeX schreibst du Text mit Befehlen in eine Textdatei, zum Beispiel `\section{Methodik}` für eine Überschrift. Ein Programm setzt daraus ein PDF. Diesen Schritt nennt man Kompilieren.

Die Vorlage nimmt dir die Gestaltung ab. Titelseite, Verzeichnisse, Seitenzahlen und Literaturverzeichnis sind eingerichtet. Du kümmerst dich um den Inhalt.

## Welche Dateien du anfasst

| Datei oder Ordner | Was du dort machst |
|---|---|
| `metadata.tex` | Titel, Namen, Betreuung, Datum, Sprache und Literaturdatei eintragen |
| `main.tex` | Teile ein- und ausschalten, zum Beispiel Dank oder Abkürzungsverzeichnis |
| `chapters/` | deine Kapitel schreiben |
| `frontmatter/` | Zusammenfassung, Abstract, Dank, Abkürzungen |
| `figures/`, `tables/`, `code/` | Abbildungen, Tabellen und Code ablegen |
| `bib/` | Literaturdatei, siehe [Literatur mit Zotero](Literatur-mit-Zotero) |

Die Dateien in `preamble/` brauchst du am Anfang nicht. Dort stehen Pakete, Layout und eigene Befehle.

## Erster Probelauf

Mach den ersten Probelauf, **bevor** du etwas änderst. Dann weisst du, dass die Installation funktioniert. Tritt später ein Fehler auf, liegt er an deiner Änderung.

1. Installiere LaTeX und einen Editor, siehe [Installation](Installation).
2. Hole die Vorlage auf deinen Rechner, siehe [Versionierung mit Git](Versionierung-mit-Git). Ohne Git geht es auch: auf GitHub «Code», dann «Download ZIP» wählen und die Datei entpacken.
3. Öffne ein Terminal im Ordner der Vorlage und rufe `latexmk` auf. Mit TeXstudio öffnest du stattdessen `main.tex` und drückst «Kompilieren», siehe [TeXstudio](TeXstudio).
4. Danach liegt `main.pdf` neben `main.tex`. Die Hilfsdateien liegen im Ordner `build/`.

Die Beispielsammlung `beispiele.pdf` liegt schon fertig im Repository. Willst du sie selbst kompilieren, rufe `latexmk beispiele.tex` auf. Der erste Lauf dauert einige Minuten, weil latexmk mehrere Durchgänge braucht und viele Diagramme zeichnet.

## Erstes eigenes Kapitel

1. Trage in `metadata.tex` Titel und Namen ein und kompiliere. Prüfe die Titelseite.
2. Öffne `chapters/01_einleitung.tex` und ersetze den Platzhaltertext durch deinen Text. Kompiliere wieder.
3. `chapters/02_grundlagen.tex` zeigt Abbildung, Tabelle, Formel, Code, Zitat und Abkürzung je einmal. Schau dort nach, wie etwas geht, und ersetze den Inhalt später durch deinen.
4. Ein neues Kapitel legst du als neue Datei in `chapters/` an und bindest es in `main.tex` mit `\input{chapters/dateiname}` ein. Schreibe zuoberst `% !TeX root = ../main.tex`, dann kompiliert TeXstudio auch aus dem Kapitel heraus die ganze Arbeit.

Als Empfehlung: nach jeder kleinen Änderung kompilieren. Dann findest du einen Fehler sofort.

## Mustertexte ersetzen

Die Vorlage enthält Mustertexte und Musterzitate. Sie zeigen, wie etwas aussieht, und müssen vor der Abgabe weg. Die wichtigsten Stellen:

| Datei | Was ersetzt werden muss |
|---|---|
| `metadata.tex` | alle Angaben, auch der Untertitel «Forschungsplan» |
| `frontmatter/zusammenfassung.tex`, `abstract.tex`, `dank.tex` | Platzhaltertext |
| `frontmatter/abkuerzungen.tex` | Beispieleinträge |
| `frontmatter/parameterverzeichnis.tex` | Beispielparameter und das Musterzitat `Muster-2020-Lehrbuch` |
| `chapters/` | Platzhaltertext aller Kapitel, in `02_grundlagen.tex` auch die Musterzitate |
| `figures/`, `tables/`, `code/`, `bib/` | Beispielabbildung, Beispieltabelle, Beispielcode und Beispielliteratur |
| `backmatter/anhang.tex`, `hilfsmittel.tex` | Platzhalter |
| `backmatter/redlichkeitserklaerung.tex` | Wortlaut mit den Vorgaben deines Studiengangs vergleichen |

Die vollständige Liste vor der Abgabe steht in der [Abgabecheckliste](Abgabecheckliste).

## KI-Werkzeuge

Fragst du ein KI-Werkzeug um Hilfe, gib ihm `preamble/packages.tex` und das passende Beispiel aus der Beispielsammlung mit. Dann sieht es, welche Pakete schon geladen sind, und kann Befehle vorschlagen, die zur Vorlage passen. Als Empfehlung: Vorschläge immer kompilieren und im PDF prüfen.

Den Einsatz von KI-Werkzeugen deklarierst du im Anhang «Verwendete Hilfsmittel». Du schaltest ihn in `main.tex` mit `showaids` ein und füllst `backmatter/hilfsmittel.tex` aus. Welche Angaben dein Studiengang verlangt, klärst du mit der Betreuung.
