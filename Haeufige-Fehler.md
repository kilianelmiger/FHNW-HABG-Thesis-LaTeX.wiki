# Häufige Fehler

Stand: 22.12.2026, getestet mit TeX Live 2025 unter Linux. Die Meldungen in den Tabellen sind dort tatsächlich aufgetreten, die meisten in kleinen Testdateien mit absichtlichen Fehlern. Ausnahmen tragen den Vermerk «nicht getestet». Die Abhilfen sind nicht einzeln getestet.

## So liest du eine Fehlermeldung

- **Fang mit dem ersten Fehler an.** Die folgenden sind oft nur Folgefehler.
- Ein Fehler beginnt mit `!`. Die Zeile darunter mit `l.` nennt die Zeilennummer, zum Beispiel `l.42`. Der Fehler liegt dort oder etwas davor.
- Die Meldungen von LaTeX stehen in `build/main.log`. Die Meldungen von biber zum Literaturverzeichnis stehen getrennt davon in `build/main.blg`.
- Eine Warnung («Warning») verhindert das PDF nicht, ein Fehler («Error» oder `!`) oft schon.

## Fehler

| Meldung | Bedeutung | Abhilfe |
|---|---|---|
| `Undefined control sequence` | LaTeX kennt den Befehl nicht. | Schreibweise prüfen (`\includegrafics` statt `\includegraphics`). Sonst fehlt das Paket in `preamble/packages.tex`. |
| `Missing $ inserted` | Ein Zeichen für Formeln steht im normalen Text, meist `_` oder `^`. | Formel in `$...$` setzen. Einen normalen Unterstrich schreibst du als `\_`. |
| `Extra alignment tab has been changed to \cr` | Eine Tabellenzeile hat mehr Spalten als angegeben. | Zahl der `&` prüfen, oder am Ende der Zeile davor fehlt `\\`. |
| `Runaway argument?` und `File ended while scanning use of ...` | Eine geschweifte Klammer wurde nicht geschlossen. | Der Text nach «Runaway argument?» zeigt, wo die Klammer aufging. |
| `File '...' not found` | Bild oder Datei fehlt am angegebenen Ort. | Pfad und Schreibweise prüfen. Pfade gelten ab dem Ordner von `main.tex`, unter Linux zählt auch Gross- und Kleinschreibung. |
| `File '... .sty' not found` | Das Paket ist nicht installiert. | Namen prüfen, sonst Paket nachinstallieren. |
| `\begin{itemize} on input line ... ended by \end{document}` | Eine Umgebung wurde nicht beendet. | Das passende `\end{...}` ergänzen. |
| `Unicode character ... not set up for use with LaTeX` | LaTeX weiss nicht, wie es dieses Zeichen setzen soll. Ob die Schrift das Zeichen enthält, sagt die Meldung nicht. Oft ist es ein kopierter griechischer Buchstabe oder ein seltenes Sonderzeichen. | Als Befehl schreiben, zum Beispiel `$\alpha$`, oder das Zeichen durch ein gewöhnliches ersetzen. |
| `Invalid UTF-8 byte sequence` | Eine Datei ist nicht als UTF-8 gespeichert, oder in einem Codeauszug steht ein Zeichen, das der Stil nicht kennt. | Datei als UTF-8 speichern. Code aus einer Datei mit `\codefile` einbinden. |
| `Too many unprocessed floats` (nicht getestet) | Zu viele Abbildungen und Tabellen warten auf einen Platz. | `\clearpage` einfügen oder weniger Abbildungen direkt hintereinander setzen. |

## Warnungen

| Meldung | Bedeutung | Abhilfe |
|---|---|---|
| `Reference '...' undefined`, im PDF steht `??` | Zu diesem `\cref` gibt es kein `\label`. | Schreibweise von `\label` und `\cref` vergleichen. |
| `Label '...' multiply defined` | Zwei Stellen haben denselben Namen. | Eines der `\label` umbenennen. |
| `Citation '...' undefined`, im PDF steht der Schlüssel fett | Die Quelle fehlt in der `.bib`-Datei. | Schlüssel prüfen, Gross- und Kleinschreibung zählt. Steht die richtige Datei in `metadata.tex`? Nach dem Wechsel auf eine eigene Literaturdatei: Musterzitate ersetzen, siehe [Literatur mit Zotero](Literatur-mit-Zotero). |
| `I didn't find a database entry for '...'` | dasselbe, gemeldet von biber in `build/main.blg` | wie oben |
| `Label(s) may have changed. Rerun` | LaTeX braucht noch einen Durchlauf. | latexmk macht das selbst. |
| `Overfull \hbox (...pt too wide)` | Eine Zeile ragt über den Rand hinaus. | Bei wenigen Punkten meist unsichtbar. Sonst Satz umstellen, Tabelle schmaler machen oder Bild verkleinern. |

## Diese Meldungen sind harmlos

- `hyperref`: `Option 'pdftex' has already been used`, sowie `soulutf8`: `This package is obsolete`. Beide kommen vom Kommentarpaket `pdfcomment`. Die Vorlage lädt es immer, deshalb erscheinen die beiden Warnungen auch dann, wenn `showcomments` auf `false` steht.
- `ignored error: Infinite glue shrinkage found in box being split` bei langen Tabellen. Die Tabelle ist trotzdem richtig gesetzt.
- In der Beispielsammlung zusätzlich `Ignoring command \setcapwidth` beim Beispiel «Beschriftung neben dem Bild».

## Es kompiliert, aber etwas stimmt nicht

- **latexmk startet lualatex, oder Hilfsdateien liegen neben `main.tex`:** Du bist nicht im Ordner der Vorlage. Dann liest latexmk die Datei `.latexmkrc` nicht. Wechsle in den Ordner und starte neu.
- **Eine Änderung erscheint nicht im PDF:** Mit `latexmk -C` aufräumen und neu kompilieren (nicht getestet). Verkleinerte Bilder in `build/klein/` bleiben dabei liegen. Um auch sie zu entfernen, den Ordner löschen. Deine Texte bleiben erhalten, das PDF wird neu erzeugt.
- **Ein neues Kapitel fehlt:** Es muss in `main.tex` mit `\input` eingebunden sein. `\include` funktioniert in dieser Vorlage nicht.
- **Eine Abkürzung fehlt im Verzeichnis:** Dort steht nur, was im Text mit `\gls{...}` vorkommt.
- **Kommentare sind im abgegebenen PDF sichtbar:** `showcomments` in `main.tex` auf `false` stellen und neu kompilieren.
- **Ein Bild wirkt unscharf:** Steht `smallimages` auf `true`, zeigt das PDF eine verkleinerte Kopie mit einer Zielauflösung von 300 dpi. Bei starkem Zoom am Bildschirm wirkt feine Schrift im Bild dann weicher. Abhilfe: das Bild zuoberst in `tools/bilder_verkleinern.py` unter `EXCLUDE` eintragen oder ihm unter `DPI_PER_FILE` eine höhere Zielauflösung geben und neu kompilieren. Ist das Bild auch mit `smallimages` auf `false` unscharf, hat schon das Original zu wenig Pixel.
- **latexmk meldet `smallimages: Pillow fehlt` oder `python3 nicht gefunden`:** Das PDF ist trotzdem vollständig. Es entstehen nur keine neuen Kopien, vorhandene gültige Kopien verwendet LaTeX weiter. Pillow installieren, siehe [Installation](Installation), oder `smallimages` auf `false` stellen.
- **latexmk meldet `smallimages: ... ist ein symbolischer Link oder hat den falschen Typ`:** Das Skript bricht aus Sicherheitsgründen ab. Die Meldung sagt, ob vorher schon etwas geschrieben wurde. Den Link in `build/` von Hand entfernen und neu kompilieren. Lege in `build/` keine symbolischen Links an, LaTeX überschreibt deren Ziel.
- **Die Bilder werden trotz `smallimages` nicht verkleinert:** Rufst du `latexmk` ausserhalb des Ordners der Vorlage auf, liest latexmk die Datei `.latexmkrc` nicht und ruft das Skript nicht auf. Im Ordner der Vorlage aufrufen, oder mit `latexmk -r Pfad/zur/Vorlage/.latexmkrc -cd Pfad/zur/Vorlage/main.tex`.
