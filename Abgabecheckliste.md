# Abgabecheckliste

Stand: 22.12.2026, nicht getestet als Ablauf. Die Liste ist eine Empfehlung. Massgebend sind die Vorgaben deines Studiengangs und deiner Betreuung.

Geh die Punkte mit dem fertigen PDF durch, nicht nur im Quelltext.

## 1 Kommentare und Entwurfsmodus aus

- [ ] In `main.tex` steht `\settoggle{showcomments}{false}`.
- [ ] In `main.tex` steht `\settoggle{draftmode}{false}`. Im PDF stehen die Bilder statt Rahmen und oben kein Vermerk «Entwurf».
- [ ] Danach neu kompiliert und im PDF geprüft, dass keine Kommentare, Markierungen und Symbole am Rand mehr zu sehen sind.
- [ ] Im Quelltext gesucht, ob noch `\ToDo`, `\Fixme` oder `\Question` mit offenem Inhalt stehen. Mit dem Schalter sind sie nur unsichtbar, nicht erledigt.

## 2 Keine offenen Verweise

- [ ] Im PDF steht nirgends `??`. Das ist ein Verweis ohne passendes `\label`.
- [ ] Im PDF steht kein fett gesetzter Zitierschlüssel statt eines Zitats.
- [ ] `build/main.log` enthält keine Warnungen `undefined` und `multiply defined`. `build/main.blg` enthält keine Meldung `I didn't find a database entry`.
- [ ] Das letzte Kompilieren endete ohne Fehler. latexmk hat alle nötigen Durchläufe gemacht.

Wie man diese Meldungen liest, steht unter [Häufige Fehler](Haeufige-Fehler).

## 3 Seitenumbrüche

- [ ] Jede Seite einmal durchgeblättert.
- [ ] Keine Überschrift steht allein am Seitenende.
- [ ] Abbildungen und Tabellen stehen in der Nähe der Stelle, an der sie erwähnt werden.
- [ ] Keine Zeile ragt sichtbar in den Rand.
- [ ] Inhaltsverzeichnis, Abbildungs- und Tabellenverzeichnis nennen die richtigen Seiten.

## 4 PDF-Eigenschaften

Die Vorlage füllt die Eigenschaften des PDF aus `metadata.tex`: Titel, Autorschaft, Thema und Stichwörter (`preamble/layout.tex`).

- [ ] In `metadata.tex` stehen Titel, Name und Stichwörter der eigenen Arbeit.
- [ ] Im PDF-Betrachter unter «Dokumenteigenschaften» geprüft, dass dort keine Platzhalter stehen.
- [ ] Die Sprache des Dokuments (`\doclanguage`) stimmt.

## 5 Mustertexte ersetzt

- [ ] `metadata.tex`: alle Angaben, auch Untertitel, Abgabeort, Abgabedatum, Personen und Mailadressen. Ein leerer Name lässt die ganze Person weg.
- [ ] Schalter `showsubtitle`, `showmselogo`, `showabstract`, `showthanks`, `showabbreviations` und `showaids` in `main.tex` passen zur Arbeit.
- [ ] `frontmatter/zusammenfassung.tex`, `abstract.tex` und `dank.tex` enthalten eigenen Text.
- [ ] `frontmatter/abkuerzungen.tex` und `frontmatter/parameterverzeichnis.tex` enthalten keine Beispieleinträge mehr.
- [ ] Alle Kapitel in `chapters/` enthalten eigenen Text. In `02_grundlagen.tex` und `parameterverzeichnis.tex` sind die Musterzitate ersetzt, siehe [Literatur mit Zotero](Literatur-mit-Zotero).
- [ ] Beispielabbildung, Beispieltabelle, Beispielcode und `bib/beispiel.bib` sind entfernt oder nicht mehr eingebunden.
- [ ] `backmatter/anhang.tex` enthält den eigenen Anhang.
- [ ] Wurden Hilfsmittel wie KI-Werkzeuge verwendet, ist `showaids` eingeschaltet und `backmatter/hilfsmittel.tex` ausgefüllt.
- [ ] Der Wortlaut in `backmatter/redlichkeitserklaerung.tex` entspricht den Vorgaben deines Studiengangs.
- [ ] Logos auf der Titelseite: geklärt, ob du sie verwenden darfst.

## 6 Zum Schluss

- [ ] Das PDF unter einem eindeutigen Namen gespeichert.
- [ ] Den Stand mit Git gesichert, siehe [Versionierung mit Git](Versionierung-mit-Git).
