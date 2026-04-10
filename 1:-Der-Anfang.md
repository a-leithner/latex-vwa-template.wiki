Um diese Vorlage verwenden zu können, müssen Sie zunächst entweder das Projekt mittels Git klonen (wie das geht oder was das ist ist außerhalb des Rahmens dieser Dokumentation) oder alle Dateien gesammelt herunterladen. Dazu gibt es auf der [Hauptseite][1] den grünen Knopf „Code“; in dem dortigen Popup finden Sie auch den Link „Download as ZIP“.

Sind Sie hier auf GitHub registriert und angemeldet, können Sie alternativ auch ein eigenes Git-Repository für Ihre Arbeit erstellen, in dem Sie auf der [Hauptseite des Repositorys][1] den grünen „Use this template“-Knopf drücken.

Haben Sie die Dateien heruntergeladen und entpackt bzw. Ihr eigenes Repository auf Ihren Computer geklont, können Sie fortfahren.

## LaTeX-Starthilfe

Haben Sie noch nie mit LaTeX gearbeitet, kann dieses Programm bzw. seine Sprache sehr verwirrend sein. Ich empfehle Ihnen daher, sich zunächst mit ein paar einfachen Beispielen vertraut zu machen; speziell die Tutorials der Firma Overleaf, [hier abzurufen](https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes), sind sehr empfehlenswert. Natürlich wird in dieser Vorlage für Ihre ABA einiges anders gemacht als in den Tutorials gezeigt (insbesondere müssen Sie nicht den im Tutorial gezeigten Overleaf-Editor verwenden), doch alle nötigen Unterschiede oder Sonderfunktionen, die Ihnen diese Vorlage bietet, sind in diesem Wiki für Sie erklärt.

## LaTeX startklar machen

Auf jeden Fall werden die folgenden Pakete für das Erstellen einer ABA/VWA mit dieser Vorlage benötigt:  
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

> [!WARNING]  
> **Wichtig:** Diese Vorlage wurde erstellt, als „abschließende Arbeiten (ABA)“ noch „vorwissenschaftliche Arbeiten (VWA)“ hießen. Dies ist in den Dateinamen `vwa.cls`, `vwa.tex`, `vwa.bib` widergespiegelt. Diese Dateinamen haben nichts damit zu tun, ob Sie eine VWA oder eine ABA verfassen; die Bezeichnung kann separat eingestellt werden.
> 
> Wenn Sie unbedingt möchten, können Sie die Dateien `vwa.tex` und `vwa.bib` in `aba.tex` und `aba.bib` umbenennen (die Datei `vwa.cls` sollte jedoch so benannt bleiben). Dann müssen Sie nur darauf achten, auch den neuen Namen der Bibliographiedatenbank in der `vwa.tex`/`aba.tex` einzutragen, siehe [Grunddaten eingeben][2]!

Es empfiehlt sich, die Kapitel in einzelnen, nummerierten Dateien im Ordner „kapitel“ zu speichern. Weiters ist ein eigener Ordner, bspw. „abbildungen“ für Bilddateien empfehlenswert.

Haben Sie sich eingerichtet, können Sie mit der Einstellung der Grundlagen fortfahren.

[1]: https://github.com/a-leithner/latex-vwa-template
[2]: https://github.com/a-leithner/latex-vwa-template/wiki/2:-Die-Grunddaten-eingeben#bibliographieresourcen