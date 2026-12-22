# Installation

Stand: 22.12.2026, getestet mit Ubuntu 26.04.1 LTS, TeX Live 2025 aus den Paketquellen, TeXstudio 4.9.1, latexmk 4.87 und biber 2.21. Windows und macOS sind nicht getestet.

Du brauchst zwei Dinge:

- **[TeX Live](https://tug.org/texlive/)** mit pdfLaTeX, biber und latexmk. Das setzt aus deinen Textdateien das PDF.
- einen **Editor**. Dieses Wiki beschreibt TeXstudio.

Pro Betriebssystem steht hier ein empfohlener Weg. Für die Downloads verweist die Seite auf die offiziellen Seiten, weil sich die Schritte dort mit jeder Version ändern können.

## Ubuntu

Getestet ist die Vorlage mit den Paketen aus den Paketquellen von Ubuntu 26.04.1 LTS. Dort gibt es TeX Live 2025, TeXstudio 4.9.1, latexmk 4.87 und biber 2.21 ([Ubuntu-Paketsuche](https://packages.ubuntu.com/resolute/)). Empfohlen ist dieser Befehl im Terminal:

```
sudo apt install texlive-full latexmk biber texstudio
```

`texlive-full` enthält alle Pakete von TeX Live und braucht entsprechend viel Speicherplatz. Als Empfehlung nimmst du trotzdem dieses Paket, dann fehlt dir später kein LaTeX-Paket. Der Befehl selbst ist für diese Seite nicht neu ausgeführt worden.

latexmk liegt bei Ubuntu im Bereich «universe». Ist er auf deinem Rechner ausgeschaltet, meldet `apt`, dass es das Paket nicht findet (nicht getestet).

## Windows (nicht getestet)

1. TeX Live für Windows installieren. Die Anleitung und das Installationsprogramm stehen auf der offiziellen Seite <https://tug.org/texlive/windows.html>.
2. TeXstudio von <https://www.texstudio.org> installieren.

## macOS (nicht getestet)

1. MacTeX installieren. Es enthält TeX Live. Offizielle Seite: <https://tug.org/mactex/>.
2. TeXstudio von <https://www.texstudio.org> installieren.

## Prüfen, ob alles da ist

Öffne ein Terminal und rufe diese Befehle einzeln auf. Jeder muss eine Versionsnummer ausgeben. In der Ausgabe von `pdflatex` steht auch das Jahr von TeX Live.

```
pdflatex --version
biber --version
latexmk --version
```

Zum Vergleich, getestet wurde mit pdfTeX 1.40.28 (TeX Live 2025), biber 2.21 und latexmk 4.87.

## Freiwillig: Python und Pillow

Nur nötig, wenn du grosse Bilder verkleinern lassen willst (Schalter `smallimages`, siehe [Schalter und Sprache](Schalter-und-Sprache)). Ohne Python und Pillow funktioniert die Vorlage genauso, es entstehen nur keine neuen verkleinerten Kopien.

Unter Ubuntu ist Python 3 schon installiert. Pillow installierst du mit:

```
sudo apt install python3-pil
```

Der Befehl ist für diese Seite nicht neu ausgeführt worden. Prüfen kannst du so, es muss eine Versionsnummer erscheinen:

```
python3 -c "import PIL; print(PIL.__version__)"
```

Getestet mit Python 3.14.4 und Pillow 12.1.1. Unter Windows und macOS ist das nicht getestet. Unter Windows heisst der Befehl oft `python` oder `py` statt `python3`. Dann ruft latexmk das Skript nicht auf, und es entstehen keine neuen Kopien.

## Erster Probelauf

Wechsle im Terminal in den Ordner der Vorlage und rufe `latexmk` auf:

```
cd Pfad/zur/Vorlage
latexmk
```

Danach liegt `main.pdf` neben `main.tex`, die Hilfsdateien liegen in `build/`. Wichtig ist, dass du **im Ordner der Vorlage** bist. Sonst findet latexmk die Datei `.latexmkrc` mit den Einstellungen nicht, siehe [Häufige Fehler](Haeufige-Fehler).

Mit TeXstudio geht es auch ohne Terminal, siehe [TeXstudio](TeXstudio).
