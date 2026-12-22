# Versionierung mit Git

Stand: 22.12.2026, nicht getestet. Die Seite beruht auf der Dokumentation von Git und GitHub.

Git speichert jeden Stand deiner Arbeit. Du kannst zu einem früheren Stand zurück, und auf GitHub liegt eine Kopie, falls dein Rechner ausfällt.

Git installierst du von der offiziellen Seite <https://git-scm.com/install/>.

## Hinweis zu SHA-256

Das Repository der Vorlage verwendet das Git-Objektformat SHA-256. Ältere Git-Versionen kennen nur das bisherige Format SHA-1.

- Laut GitHub brauchst du Git 2.30 oder neuer, um mit einem SHA-256-Repository zu arbeiten, und Git 2.41 oder neuer, um ein leeres SHA-256-Repository zu klonen ([GitHub-Dokumentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)). Deine Version zeigt `git --version`.
- Ein SHA-256-Repository und ein SHA-1-Repository können keine Stände untereinander austauschen ([Git-Dokumentation zu `git init`](https://git-scm.com/docs/git-init)).
- Auf GitHub sind SHA-256-Repositories seit dem 3.12.2026 als «public preview» verfügbar ([GitHub Changelog](https://github.blog/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/)). Funktionen können sich also noch ändern.

Ohne Git geht es auch: auf der Seite der Vorlage «Code», dann «Download ZIP» wählen ([GitHub-Dokumentation](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)). Dann fehlt dir aber die Sicherung, die diese Seite beschreibt.

## Einmalig einrichten

### 1 Privates Repository anlegen

1. Die Seite der Vorlage auf GitHub öffnen.
2. «Use this template», dann «Create a new repository» wählen ([GitHub-Dokumentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)).
3. Einen Namen eingeben und die Sichtbarkeit auf **«Private»** stellen.
4. Mit «Create repository» bestätigen.

Als Empfehlung nimmst du wirklich «Private». Deine Arbeit enthält Namen, Adressen und vielleicht vertrauliche Daten. Ein öffentliches Repository kann alle Welt lesen, auch alle früheren Stände. Kläre mit der Betreuung, ob vertrauliche Daten überhaupt auf GitHub liegen dürfen.

Ob «Use this template» mit einem SHA-256-Repository schon funktioniert, ist offen. Klappt es nicht, lade die Vorlage als ZIP, lege auf GitHub ein leeres privates Repository an und lade die Dateien dort hoch.

### 2 Name und Mailadresse setzen

Jeder gespeicherte Stand enthält einen Namen und eine Mailadresse. GitHub bietet eine Ersatzadresse an, die deine echte Adresse verbirgt. Du findest sie in den Einstellungen unter «Emails». Sie hat die Form `ID+BENUTZERNAME@users.noreply.github.com`.

```
git config --global user.name "Vorname Nachname"
git config --global user.email "ID+BENUTZERNAME@users.noreply.github.com"
```

### 3 Auf den Rechner holen

Die Adresse steht auf der Seite deines Repositorys unter «Code».

```
git clone https://github.com/BENUTZERNAME/meine-arbeit.git
```

Bei der ersten Verbindung musst du dich anmelden. Dein GitHub-Passwort funktioniert dafür nicht. Du brauchst zum Beispiel ein «Personal Access Token» ([GitHub-Dokumentation](https://docs.github.com/en/get-started/git-basics/about-remote-repositories)).

Als Empfehlung legst du den Ordner **nicht** in OneDrive, Dropbox oder einen anderen synchronisierten Ordner. Git und das Synchronisierprogramm ändern sonst gleichzeitig dieselben Dateien.

## Täglich sichern

Drei Befehle im Ordner deiner Arbeit, als Empfehlung mindestens einmal am Tag:

```
git add .
git commit -m "Kapitel Methodik ergänzt"
git push
```

| Befehl | Bedeutung |
|---|---|
| `git add .` | merkt alle Änderungen für den nächsten Stand vor |
| `git commit -m "..."` | speichert den Stand auf deinem Rechner, mit einer kurzen Beschreibung |
| `git push` | lädt den Stand auf GitHub |

Mit `git status` siehst du vorher, welche Dateien betroffen sind. Als Empfehlung schaust du hin, bevor du sicherst, damit keine vertraulichen oder sehr grossen Dateien dabei sind.

Der Ordner `build/`, die SyncTeX-Dateien und `main.pdf` werden nicht gesichert, das regelt die Datei `.gitignore`. Alles davon lässt sich jederzeit neu erzeugen.

## Wenn etwas schiefgeht

- **`git push` wird abgelehnt:** Auf GitHub liegt ein neuerer Stand, zum Beispiel von einem anderen Rechner. Zuerst `git pull`, dann nochmals `git push`.
- **«nothing to commit»:** Seit dem letzten Stand hat sich nichts geändert.
- **Frühere Stände ansehen:** `git log --oneline`, oder auf GitHub unter «Commits».
