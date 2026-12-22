# Schalter und Sprache

Stand: 22.12.2026. Die Wirkungen sind aus dem Quelltext der Vorlage beschrieben. Nicht jede Kombination ist einzeln getestet.

Die Vorlage hat zwei Stellen, an denen eine kleine Änderung viel bewirkt:

- die **Schalter** in `main.tex`, die Teile des Dokuments ein- und ausschalten
- die **Sprache** in `metadata.tex`, die viele Einstellungen gleichzeitig umstellt

Diese Seite zeigt, was jede Änderung nach sich zieht.

## Wie ein Schalter funktioniert

Die Schalter stehen zuoberst in `main.tex`. Jeder hat zwei Werte: `true` ist ein, `false` ist aus.

```latex
\newtoggle{showthanks}        \settoggle{showthanks}{true}        % Dank
```

Du änderst nur das Wort in der letzten Klammer, also `true` oder `false`. Danach kompilierst du neu. Seitenzahlen und Inhaltsverzeichnis passen sich an, dafür braucht latexmk manchmal mehrere Durchgänge.

## Die Schalter im Einzelnen

| Schalter | Standard | Ein (`true`) | Aus (`false`) |
|---|---|---|---|
| `showsubtitle` | ein | Untertitel auf der Titelseite, Zeile «Dokument» im Impressum | beides fehlt |
| `showmselogo` | ein | MSE-Logo rechts oben auf der Titelseite | nur das Logo der Hochschule links |
| `showabstract` | ein | zweite Zusammenfassung in der anderen Sprache | nur die Zusammenfassung in der Sprache der Arbeit |
| `showthanks` | ein | Seite «Dank» | Seite fehlt |
| `showabbreviations` | ein | Abkürzungsverzeichnis, Abkürzungen im Text sind anklickbar | kein Verzeichnis, `\gls{...}` setzt weiterhin den Text, aber ohne Verweis |
| `showaids` | aus | Anhang «Verwendete Hilfsmittel» | Anhang fehlt |
| `showcomments` | ein | Kommentare wie `\ToDo{...}` sichtbar als Symbol und PDF-Notiz | Kommentare unsichtbar, der Text dazwischen rückt zusammen |
| `draftmode` | aus | Entwurfsmodus, siehe unten | normales Dokument |
| `smallimages` | aus | verkleinerte Kopien grosser Bilder, siehe unten | Bilder in voller Auflösung |

### Was dabei mitläuft

- **`showsubtitle`:** Den Text des Untertitels trägst du in `metadata.tex` unter `\thesissubtitle` ein. In der Vorlage steht dort «Forschungsplan». Für die Abschlussarbeit schaltest du ihn aus oder ersetzt den Text.
- **`showmselogo`:** Schreibst du eine Bachelorarbeit oder willst du das Logo nicht, stelle den Schalter auf `false`. Passe dann auch `\thesistype` und `\studyprogram` in `metadata.tex` an, sonst steht dort weiterhin «Masterarbeit» und «MSE».
- **`showabstract`:** Welche Fassung zuerst steht, bestimmt die Sprache, siehe unten. Die Texte selbst stehen in `frontmatter/zusammenfassung.tex` und `frontmatter/abstract.tex`.
- **`showabbreviations`:** Hat `frontmatter/abkuerzungen.tex` keine Einträge, entfällt das Verzeichnis von selbst, auch wenn der Schalter auf `true` steht.
- **`showaids`:** Einschalten allein genügt nicht. Du füllst die Tabelle in `backmatter/hilfsmittel.tex` aus.
- **`showcomments`:** Für die Abgabe auf `false`. Die Kommentare bleiben im Quelltext stehen und sind nur im PDF unsichtbar.

### Leere Angaben wirken wie Schalter

In `metadata.tex` lässt eine leere Angabe `{}` die Zeile im Impressum weg. Ein leerer Name lässt die ganze Person samt Rolle weg. Hast du zum Beispiel keine Co-Betreuung, schreibst du:

```latex
\newcommand{\cosupervisorname}{}
```

## Entwurfsmodus

`draftmode` bietet Hilfen während des Schreibens. In der Vorlage ist damit kein Zeitgewinn messbar. Was er bewirkt, stellst du zuoberst in `preamble/draft.tex` ein:

| Unterschalter | Standard | Wirkung |
|---|---|---|
| `draftimages` | ein | Bilder erscheinen nur als Rahmen mit Dateiname, gleich gross wie das Bild |
| `draftoverfull` | aus | schwarzer Balken am Rand bei zu langen Zeilen |
| `draftmark` | aus | roter Vermerk «Entwurf» mit Datum oben auf jeder Seite |
| `draftcode` | aus | Codeauszüge nur mit Beschriftung, ohne Code. Seitenumbrüche können sich verschieben |
| `draftlinks` | aus | keine anklickbaren Verweise, keine Lesezeichen, keine PDF-Angaben wie Titel und Autor |
| `draftmicrotype` | aus | kein Randausgleich, Zeilen- und Seitenumbrüche können sich verschieben |

Steht `draftmode` auf `false`, haben die Unterschalter keine Wirkung. Mit den Standardwerten sind nur die Bilder betroffen, auch die Logos auf der Titelseite. Diagramme, die LaTeX selbst zeichnet (TikZ, pgfplots), werden weiterhin berechnet.

Für die Abgabe gehört `draftmode` auf `false`.

## Grosse Bilder verkleinern

pdfLaTeX bettet jedes Foto und jedes PNG in voller Auflösung ins PDF ein, auch wenn es klein auf der Seite steht. Mit `smallimages` auf `true` legt das Skript `tools/bilder_verkleinern.py` verkleinerte Kopien in `build/klein/` an, passend zur Grösse, in der das Bild gesetzt ist. Beim Einbetten ins PDF nimmt LaTeX dann die Kopie. Die Originale bleiben unverändert. An `\includegraphics` änderst du nichts.

- **Voraussetzung:** Python 3 und Pillow, siehe [Installation](Installation). latexmk ruft das Skript selbst auf, aber nur, wenn du `latexmk` im Ordner der Vorlage aufrufst. Von ausserhalb: `latexmk -r Pfad/zur/Vorlage/.latexmkrc -cd Pfad/zur/Vorlage/main.tex`. Fehlen Python oder Pillow, entsteht das PDF trotzdem. Es kommen dann keine neuen Kopien dazu, vorhandene gültige Kopien verwendet LaTeX weiter. Für alle anderen Bilder nimmt es das Original.
- **Satz unverändert:** Grösse und Lage jedes Bildes kommen immer vom Original. Seitenumbrüche sind mit `true` und `false` gleich.
- **Nur passende Kopien:** LaTeX nimmt eine Kopie nur, wenn ihr Stempel zum Original passt. Ersetzt du ein Bild, steht sofort das neue Original im PDF, bis die neue Kopie da ist.
- **Was verkleinert wird:** PNG und JPG mit mindestens 1.5-mal so vielen Pixeln, wie für die Zielauflösung von 300 dpi auf dem Papier nötig sind. Vergrösserst du ein Bild nachträglich, mit `\resizebox`, `\scalebox` oder mit `scale` vor `width`, kennt das Skript die Endgrösse nicht, und die Kopie hat zu wenig Pixel. Setze die Grösse direkt mit `width` oder trage das Bild in `EXCLUDE` ein.
- **Kameradaten:** Die Kopien enthalten keine EXIF-Angaben, also auch keine GPS-Position. Steht das Original im PDF, können solche Angaben mit hineingelangen, je nach Format. Das Original steht im PDF, wenn `smallimages` auf `false` steht, wenn das Bild in den Ausnahmen steht (standardmässig die Logos in `figures/logos/`), bei `trim`, `clip`, `viewport`, `bb`, `natwidth`, `decode`, `interpolate` oder `angle` (je Verwendung), bei Formaten, die nicht verkleinert werden (Vektorgrafiken, Palettenbilder, PNG mit 16 Bit, CMYK-JPG), wenn sich eine Kopie nicht lohnt, und solange es keine Kopie mit gültigem Stempel gibt. Prüfe vor einer Veröffentlichung die Angaben in deinen Quellbildern, zum Beispiel mit `exiftool`.
- **Einstellungen** stehen zuoberst in `tools/bilder_verkleinern.py`: Zielauflösung, Faktor, Ausnahmen und eine höhere Zielauflösung für einzelne Dateien. Eine Änderung wirkt beim nächsten `latexmk`. Die Tabelle dazu steht im README.
- **Aufräumen:** `latexmk -C` lässt die Kopien in `build/klein/` liegen. Willst du sie entfernen, lösche den Ordner `build/klein/`.
- **Keine symbolischen Links in `build/` anlegen:** LaTeX überschreibt deren Ziel, auch mit `smallimages` auf `false`.
- **Nach einem Update von TeX Live** einmal mit `true` kompilieren und die Bilder im PDF ansehen.
- **Mit `draftmode`:** Zeigt der Entwurfsmodus nur Rahmen, bleiben die Kopien liegen, wie sie sind.
- **Gemessen** in einem Testdokument mit einem PNG von 7633 × 8912 Pixeln (273 MB) und einem Foto von 8000 × 6000 Pixeln (18 MB, dreimal verwendet): PDF 19.2 MB ohne und 1.1 MB mit `smallimages`. Ein einzelner pdfLaTeX-Durchgang war mit den Kopien schneller. Ob ein ganzer Lauf mit latexmk schneller ist, ist nicht belegt.

Im Test war bei 100 % und 300 % Zoom kein Unterschied zum Original zu sehen. Bei 600 % wirkte sehr feine Schrift im Bild weicher. Für die Abgabe darf der Schalter auf `true` bleiben. Windows und macOS sind nicht getestet.

## Sprache

Die Sprache stellst du an einer einzigen Stelle ein, zuoberst in `metadata.tex`:

```latex
\newcommand{\doclanguage}{ngerman}
```

Erlaubt sind zwei Werte: `ngerman` für Deutsch und `british` für Englisch. Andere Werte unterstützt die Vorlage nicht.

### Was sich mit der Sprache ändert

Diese eine Zeile stellt alles Folgende um. Du musst nichts davon einzeln anpassen.

| Bereich | Deutsch (`ngerman`) | Englisch (`british`) |
|---|---|---|
| Silbentrennung | deutsche Trennregeln | englische Trennregeln |
| Automatische Überschriften | Inhaltsverzeichnis, Abbildungsverzeichnis, Tabellenverzeichnis | Contents, List of Figures, List of Tables |
| Überschriften der Vorlage | Dank, Parameterverzeichnis, Abkürzungsverzeichnis, Literaturverzeichnis, Verwendete Hilfsmittel, Redlichkeitserklärung | Acknowledgements, List of Parameters, List of Abbreviations, References, Aids Used, Declaration of Authorship |
| Titelseite und Impressum | Einreichung, Titel, Projekt, Studienprogramm, Datum, Matrikel-Nr. | Submission, Title, Project, Degree programme, Date, Matriculation No. |
| Rollen | Verfasst von, Betreuung, Co-Betreuung, Expertise | Written by, Supervision, Co-supervision, Expert assessment |
| Logo der Hochschule | `fhnw_habg_de.png` | `fhnw_habg_en.png` |
| Beschriftungen | Abb. 2.1, Tab. 2.1, Codeauszug 2.1 | Fig. 2.1, Tab. 2.1, Listing 2.1 |
| Verweise mit `\cref` | Abbildung 2.1, Tabelle 2.1, Codeauszug 2.1 | Figure 2.1, Table 2.1, Listing 2.1 |
| Zahlen mit `\num` und `\qty` | Dezimalkomma: 3,14 | Dezimalpunkt: 3.14 |
| Anführungszeichen mit `\enquote` | «Schweizer Form» | englische Form |
| Literatur und Zitate | deutsche Kürzel, zum Beispiel «o. D.» | englische Kürzel, zum Beispiel «n.d.» |
| Reihenfolge im Vorspann | zuerst «Zusammenfassung», dann «Abstract» | zuerst «Abstract», dann «Zusammenfassung» |
| Sprache in den PDF-Eigenschaften | de-CH | en-GB |

Drei Dinge bleiben gleich: Die Überschrift «Zusammenfassung» steht immer auf Deutsch, «Abstract» immer auf Englisch. Das MSE-Logo ist in beiden Sprachen dieselbe Datei. Das Datum von `\today` erscheint in beiden Sprachen in der Form 2026-12-22, auch im Vermerk des Entwurfsmodus.

### Der Befehl `\langtext`

Hinter der Umschaltung steht ein einziger Befehl. Er hat zwei Klammern und setzt je nach Sprache den ersten oder den zweiten Text:

```latex
\langtext{deutscher Text}{englischer Text}
```

In `metadata.tex` sind alle Angaben so eingetragen:

```latex
\newcommand{\thesistype}{\langtext{Masterarbeit}{Master's Thesis}}
```

Schreibst du nur in einer Sprache, kannst du den Text auch direkt eintragen:

```latex
\newcommand{\thesistype}{Masterarbeit}
```

### Was sich nicht von selbst ändert

- **Dein eigener Text.** Kapitel, Zusammenfassung, Bildunterschriften und Tabelleninhalte schreibst du in der Sprache der Arbeit. Die Mustertexte der Vorlage sind mit `\langtext` zweisprachig, das brauchst du für deine Arbeit nicht.
- **Zahlen, die du von Hand tippst.** Nur `\num{3.14}` und `\qty{3.14}{\metre}` folgen der Sprache. Ein getipptes «3.14» bleibt, wie es ist. Schreibe Zahlen im Quelltext immer mit Punkt und in `\num` oder `\qty`.
- **Anführungszeichen, die du von Hand tippst.** Nur `\enquote{...}` folgt der Sprache.
- **Die Rechtschreibprüfung im Editor.** In `main.tex` steht zuoberst `% !TeX spellcheck = de_CH`. Für eine englische Arbeit änderst du die Zeile auf `en_GB`.
- **Angaben in `metadata.tex`, die du direkt eingetragen hast.** Ohne `\langtext` bleibt der Text in beiden Sprachen gleich.
- **Die Einträge deiner Literaturdatei.** Titel und Verlagsorte stehen so im Verzeichnis, wie sie in der `.bib`-Datei stehen.

### Nach dem Umschalten

Kompiliere nach einem Sprachwechsel neu. Bricht der Lauf mit einer Fehlermeldung ab, räume zuerst auf und kompiliere dann nochmals (nicht getestet):

```
latexmk -C
latexmk
```

Die Hilfsdateien in `build/` stammen dann noch vom Lauf in der anderen Sprache. Mehr dazu unter [Häufige Fehler](Haeufige-Fehler).

## Für die Abgabe

- `showcomments` auf `false`
- `draftmode` auf `false`
- Sprache und Rechtschreibprüfung passen zur Arbeit

Die ganze Liste steht in der [Abgabecheckliste](Abgabecheckliste).
