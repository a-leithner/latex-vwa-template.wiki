## Abstract und Vorwort

Im Ordner "kapitel" befinden sich bereits die Dateien "_abstract.tex" und "_vorwort.tex", die für die entsprechenden nicht-nummerierten Kapitel verwendet werden können. Diese sind bereits in der Hauptdatei "vwa.tex" korrekt eingebunden und übertitelt (Zeilen 109ff.).

Haben Sie kein Vorwort, so können Sie die Zeilen 113&mdash;115 löschen oder durch Voranstellen eines Prozentzeichens auskommentieren.

## Neues Kapitel

Eigene Kapitel können in separaten, der Übersichtlichkeit zuliebe nummerierten, Dateien abgefasst und in die Hauptdatei eingebunden werden. Das sollte nach dem Kommando `\mainmatter`, also nach Zeile 121, passieren.

Wie in der Hauptdatei gezeigt, können Sie eine Datei mit Hilfe ihres relativen Pfades (d.h. von "vwa.tex" aus sind Ordner und Dateinamen anzugeben, es muss nicht der ganze Pfad von `/` bzw. `C:\` weg angegeben werden) einbinden.

Das geht über folgendes Kommando:
```latex
\input{kapitel/1_einleitung.tex}
```

Beachten Sie, dass die Nummerierung der Dateien keinen Einfluss auf die Nummerierung der in ihnen enthaltenen Kapitel hat. Das wird alleine durch die Reihenfolge des Einbindens in die Datei "vwa.tex" entschieden.

Ein neues Kapitel sollte immer mit dem Kommando `\chapter{Titel}` beginnen. Die Nummerierung wird dabei von LaTeX automatisch anhand der Position im Dokument ermittelt.

## Appendizes

Haben Sie Kapitel, die Sie gerne in den Anhang schieben möchten (Glossare, Transskripte, Versuchsprotokolle und dergleichen), können Sie noch nach dem Kommando `\appendix` (Z. 127) Dateien einbinden. Optimalerweise tun Sie dies nach der Zeile 129, damit diese Abschnitte auch unter „Anhang“ gesetzt werden.

Haben Sie hingegen keine Appendizes, so können Sie die Zeile 129 auch löschen oder durch Voranstellen eines Prozentzeichens auskommentieren.

Ebenso können Sie, wenn das von Ihrer\*m Betreuer\*in nicht vorgeschrieben wird, die automatisch erzeugte Selbstständigkeitserklärung (Z. 138) unterbinden, indem Sie die Zeile löschen oder auskommentieren.

## Gliederung

Es sollte, wie in den Richtlinien zur VWA angegeben, nicht mehr als 3 Gliederungsebenen geben. D.h., dass höchstens das Kommando `\subsection{}` auftreten sollte. Es gilt die Gliederungskette `\chapter` &gt; `\section` &gt; `\subsection`. Die Gliederungszahlen werden dabei automatisch, wo gebraucht, verzweigt und auch automatisch bei jedem neuen Gliederungsabschnitt erhöht.

## Zitieren

Diese Vorlage stellt eine einfache Abkürzung zum Zitieren zur Verfügung, das Kommando `\zit`. Dieses kann in 4 Formen verwendet werden:
```latex
\zit{id}
\zit[S. 45]{id}
\zit[vgl.][S. 45]{id}
\zit[vgl.][]{id}
```
wobei die Beispiels-Bibliographieresource `vwa.bib` den folgenden (auskommentierten) Eintrag mit der Bezeichnung `id` enthält:
```bibtex
@book{id,
    author = {Max Mustermann},
    title = {Die Mutter aller Bücher},
    year = {2000},
    publisher = {Dudenverlag}
}
```
Würde man diesen Eintrag in seiner Bibliographieresource haben, würden von den obigen Befehlen die folgenden Zitatfußnoten erzeugt:
  1. Mustermann, 2000
  2. Mustermann, 2000, S. 45
  3. vgl. Mustermann, 2000, S. 45
  4. vgl. Mustermann, 2000

Hinter den Kulissen ist das Kommando `\zit` nur ein Alias für das BibLaTeX-Kommando `\autocite`. Alle weiteren Kommandos des BibLaTeX-Pakets stehen natürlich ebenso zur Verfügung.