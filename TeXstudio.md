# TeXstudio

Stand: 22.12.2026. Mit TeXstudio 4.9.1 unter Ubuntu 26.04.1 LTS getestet sind das Kompilieren, die Rückfrage zu latexmk und die Lage der Option zur Bibliographie. Nicht getestet sind der Sprung zwischen PDF und Quelltext und die Suchpfade für die Log-Datei. Menünamen können je nach Version und Sprache anders lauten.

## Dokument öffnen und kompilieren

1. TeXstudio starten und `main.tex` öffnen, nicht ein einzelnes Kapitel.
2. «Kompilieren» drücken (F6) oder «Erstellen & Anzeigen» (F5).

Am Anfang von `main.tex` stehen Zeilen, die mit `% !TeX` beginnen. Zwei davon legen fest, dass TeXstudio latexmk verwenden soll:

```
% !TeX TS-program = latexmk
% !TeX TXS-program:compile = txs:///latexmk
```

Die Kapiteldateien enthalten die Zeile `% !TeX root = ../main.tex`. Damit weiss TeXstudio, zu welcher Hauptdatei das Kapitel gehört, und du kannst auch aus einem Kapitel heraus kompilieren ([Handbuch, Advanced](https://texstudio-org.github.io/advanced.html)). Schreibe diese Zeile zuoberst in jede neue Kapiteldatei.

## Rückfrage zu latexmk

Beim ersten Kompilieren fragt TeXstudio nach, ob das Dokument den Befehl zum Kompilieren ersetzen darf. Auf Deutsch lautet die Rückfrage: «Das Dokument "…/main.tex" möchte das Kommando "quick" durch "latexmk" ersetzen. Möchten Sie dies erlauben und das neue Kommando ausführen?» Das ist eine Schutzfunktion. Ein fremdes Dokument könnte auf diesem Weg ein beliebiges Programm starten.

Die Rückfrage hat drei Antworten:

| Antwort | Wirkung |
|---|---|
| (a) Ja, erlaube es für dieses Dokument | Nur dieses Dokument darf latexmk starten. **Diese Antwort wählen.** |
| (b) Ja, erlaube es für alle Dokumente | Jedes Dokument darf seinen eigenen Befehl festlegen, auch ein fremdes. Nicht empfohlen. |
| (c) Nein, nutze das Standardkommando | TeXstudio nimmt seinen eigenen Befehl. Dann gelten die Einstellungen der Vorlage nicht. |

Wähle «Ja» nur, wenn in der Rückfrage wirklich latexmk steht.

TeXstudio merkt sich die Erlaubnis über die Zeile `% !TeX document-id = {…}` zuoberst in `main.tex`. Diese Zeile schreibt TeXstudio selbst. Als Empfehlung: Lösche sie nicht.

Die Texte der Rückfrage stammen aus dem Quelltext von TeXstudio (`src/texstudio.cpp` und die deutsche Übersetzung `texstudio_de.ts`, <https://github.com/texstudio-org/texstudio>). Die drei Knöpfe heissen in der deutschen Fassung «Nein», «Ja, alle» und «Ja». Für Antwort (a) drückst du «Ja».

## Automatische Bibliographie ausschalten

latexmk ruft biber selbst auf, wenn es nötig ist. TeXstudio kann zusätzlich vor jedem Kompilieren die Bibliographie aktualisieren. Ist latexmk der Standardcompiler, ist das doppelte Arbeit. Als Empfehlung schaltest du die Option deshalb aus:

1. «Optionen», dann «TeXstudio konfigurieren», dann «Erzeugen».
2. Unten links die erweiterten Optionen einschalten (englisch «Show advanced options»). Die Option ist nur in der erweiterten Ansicht sichtbar ([Handbuch, Configuration](https://texstudio-org.github.io/configuration.html)).
3. Im Abschnitt «Optionen fürs Erzeugen» bei «Bibliographie vor dem Übersetzen aktualisieren» das Häkchen entfernen. Englisch heisst die Option «Check and update bibliography before compiling».

## Zwischen PDF und Quelltext springen

| Richtung | So geht es |
|---|---|
| Vom Quelltext ins PDF | Ctrl und Linksklick auf ein Wort, oder Rechtsklick und «Gehe zu PDF» |
| Vom PDF in den Quelltext | Ctrl und Linksklick auf die Stelle im PDF, oder Rechtsklick und zum Quelltext springen |

Quelle: [Handbuch, Viewing](https://texstudio-org.github.io/viewing.html). Die dafür nötige Datei `main.synctex.gz` erzeugt die Vorlage bei jedem Lauf neben `main.pdf`.

## Meldungen und Log

Die Log-Datei liegt in `build/`, nicht neben `main.tex`. Zeigt TeXstudio nach dem Kompilieren keine Meldungen an, trage den Ordner `build` in der Konfiguration unter «Erzeugen» bei den zusätzlichen Suchpfaden für die Log-Datei ein (nicht getestet). Du kannst `build/main.log` auch direkt öffnen. Wie man die Meldungen liest, steht unter [Häufige Fehler](Haeufige-Fehler).
