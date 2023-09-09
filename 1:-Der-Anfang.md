Um diese Vorlage verwenden zu können, müssen Sie zunächst entweder das Projekt mittels Git klonen (wie das geht oder was das ist ist außerhalb des Rahmens dieser Dokumentation) oder alle Dateien gesammelt herunterladen. Dazu gibt es auf der [Hauptseite][1] den grünen Knopf „Code“; in dem dortigen Popup finden Sie auch den Link „Download as ZIP“.

Sind Sie hier auf GitHub registriert und angemeldet, können Sie alternativ auch ein eigenes Git-Repository für Ihre Arbeit erstellen, in dem Sie auf der [Hauptseite des Repositorys][1] den grünen „Use this template“-Knopf drücken.

Haben Sie die Dateien heruntergeladen und entpackt bzw. Ihr eigenes Repository auf Ihren Computer geklont, können Sie fortfahren.

## LaTeX startklar machen

Auf jeden Fall werden die folgenden Pakete für das Erstellen einer VWA mit dieser Vorlage benötigt:  
  * `xspace`
  * `inputenc`
  * `fontenc`
  * `lmodern`
  * `graphicx`
  * `koma-script`
  * `biblatex` und `biber`
  * `hyperref`
  * `wrapfig`,

wobei `wrapfig` optional ist, solange Sie keine im Text befindlichen Umflussabbildungen in Ihrer Arbeit setzen wollen.

Alle dieser Pakete finden sich in der [TeXLive-Distribution](https://tug.org/texlive/), von der der Installationsumfang „Medium“ ausreichen sollte. Wenn Sie planen, im weiteren Verlauf Ihrer Ausbildung LaTeX weiter zu verwenden, empfiehlt es sich allerdings, den Umfang „Full“ zu installieren.

Verwenden Sie TeXLive, so können Sie fehlende Pakete mittels `tlmgr` installieren, bspw.
```shell
tlmgr install biblatex biber
```
(Mit diesem Kommando würden Sie die Pakete `biblatex` und `biber` gleichzeitig installieren.) Alternativ gibt es auch graphische Oberflächen für `tlmgr`, diese können mit `tlmgr gui` (Linux und macOS) oder `tlshell` (Windows) gestartet werden.

## Das Ordnerlayout

Diese Vorlage kommt mit einem bestimmten Ordnerlayout daher. Die Hauptdatei, die Sie bearbeiten werden, ist `vwa.tex`. Alle Voreinstellungen und neue Funktionalität ist in der Datei `vwa.cls` enthalten, in der Sie nichts bearbeiten sollten; andernfalls kann meinerseits keine Hilfe geleistet werden, wenn etwas nicht mehr funktioniert.

Es empfiehlt sich, die Kapitel in einzelnen, nummerierten Dateien im Ordner „kapitel“ zu speichern. Weiters ist ein eigener Ordner, bspw. „abbildungen“ für Bilddateien empfehlenswert.

Haben Sie sich eingerichtet, können Sie mit der Einstellung der Grundlagen fortfahren.

[1]: https://github.com/a-leithner/latex-vwa-template