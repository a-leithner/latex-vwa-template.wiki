## Abstract und Vorwort

Im Ordner "kapitel" befinden sich bereits die Dateien "_abstract.tex" und "_vorwort.tex", die für die entsprechenden nicht-nummerierten Kapitel verwendet werden können. Diese sind bereits in der Hauptdatei "vwa.tex" korrekt eingebunden und übertitelt (Zeilen 110ff.).

Haben Sie kein Vorwort, so können Sie die Zeilen 114&ndash;116 löschen oder durch Voranstellen eines Prozentzeichens auskommentieren.

## Neues Kapitel

Eigene Kapitel können in separaten, der Übersichtlichkeit zuliebe nummerierten, Dateien abgefasst und in die Hauptdatei eingebunden werden. Das sollte nach dem Kommando `\mainmatter`, also nach Zeile 122, passieren.

Wie in der Hauptdatei gezeigt, können Sie eine Datei mit Hilfe ihres relativen Pfades (d.h. von "vwa.tex" aus sind Ordner und Dateinamen anzugeben, es muss nicht der ganze Pfad von `/` bzw. `C:\` weg angegeben werden) einbinden.

Das geht über folgendes Kommando:
```latex
\input{kapitel/1_einleitung.tex}
```

Beachten Sie, dass die Nummerierung der Dateien keinen Einfluss auf die Nummerierung der in ihnen enthaltenen Kapitel hat. Das wird alleine durch die Reihenfolge des Einbindens in die Datei "vwa.tex" entschieden.

Ein neues Kapitel sollte immer mit dem Kommando `\chapter{Titel}` beginnen. Die Nummerierung wird dabei von LaTeX automatisch anhand der Position im Dokument ermittelt.

## Appendizes

Haben Sie Kapitel, die Sie gerne in den Anhang schieben möchten (Glossare, Transskripte, Versuchsprotokolle und dergleichen), können Sie noch nach dem Kommando `\appendix` (Z. 128) Dateien einbinden. Optimalerweise tun Sie dies nach der Zeile 129, damit diese Abschnitte auch unter „Anhang“ gesetzt werden.

Haben Sie hingegen keine Appendizes, so können Sie die Zeile 130 auch löschen oder durch Voranstellen eines Prozentzeichens auskommentieren.

Ebenso können Sie, wenn das von Ihrer\*m Betreuer\*in nicht vorgeschrieben wird, die automatisch erzeugte Selbstständigkeitserklärung (Z. 139) unterbinden, indem Sie die Zeile löschen oder auskommentieren.

## Gliederung

Es sollte, wie in den Richtlinien zur ABA angegeben, nicht mehr als 3 Gliederungsebenen geben. D.h., dass höchstens das Kommando `\subsection{}` auftreten sollte. Es gilt die Gliederungskette `\chapter` &gt; `\section` &gt; `\subsection`. Die Gliederungszahlen werden dabei automatisch, wo gebraucht, verzweigt und auch automatisch bei jedem neuen Gliederungsabschnitt erhöht.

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

Der Befehl `\zit` (sowie alle Kommandos des BibLaTeX-Pakets) sorgen auch dafür, dass die entsprechende Quelle im Literaturverzeichnis der Arbeit angeführt wird. Nicht verwendete Quellen erscheinen nicht im Literaturverzeichnis; haben Sie also Quellen verwendet, die Sie bisher nicht zitiert haben, so müssen Sie zumindest ein Zitat dieser Quelle einfügen.

### Einträge in Bibliographieresourcen

Beim Anlegen der Quellen in der Bibliographieresource ist zu beachten, dass jedes Kürzel (welches hinter der öffnenden geschwungenen Klammer nach dem Typ der Quelle steht) einmalig sein muss. Weiters können (und sollten) Sie einige Anpassungen vornehmen, wenn Sie Einträge aus Bibliothekssystemen (wie jene des Österreichischen Bibliothekenverbandes, die selbsttätig BibTeX-Einträge für den gesamten Bestand erzeugen können) übernehmen: Beispielsweise wird für `@thesis` automatisch "Diplomarbeit" im Literaturverzeichnis verwendet; das ist nur korrekt, wenn es sich nicht um eine Bachelor- oder Masterarbeit handelt. Weiters erscheint für `@phdthesis` nur "Diss." im Literaturverzeichnis, was mitunter störend sein könnte. In diesen Fällen können Sie dem Eintrag eine weitere Eigenschaft, `type` hinzufügen, um selbst eine Bezeichnung zu vergeben. Ein solcher Eintrag könnte dann also bspw. `type = {Masterarbeit}` besitzen.

### Zitierstil

Diese Vorlage verwendet standardmäßig den (gut zu lesenden und nicht störenden) Stil `authoryear-icomp` des BibLaTeX-Paketes gemeinsam mit der Funktion `autocite=footnote`. D.h., standardmäßig werden für Zitate Fußnoten im Format „Nachname et al., 1999“ (wobei „et al.“ nur bei mehreren Autor\*innen verwendet wird) erzeugt, bei mehreren aufeinanderfolgenden Zitaten aus derselben Quelle wird stattdessen nur „ebd.“ (ebenda) verwendet.

#### Keine Fußnote erzeugen

Möchten Sie (einmalig) keine Fußnote erzeugen, sondern stattdessen im Fließtext zitieren, können Sie eines der anderen Kommandos des BibLaTeX-Paketes, zum Beispiel `\cite` (erzeugt „... Nachname et al. 1999 ...“)  oder `\parencite` (erzeugt „... (Nachname et al. 1999) ...“) verwenden. Gerade `\cite` ist dabei hilfreich, wenn Sie auf eine Quelle im Text verweisen möchten.

Verlangt Ihr Zitatstil, dass Sie im gesamten Dokument keine Fußnoten zum Zitieren verwenden, können Sie das Kommando `\zit` dazu bringen, statt `\autocite` Ihr präferiertes Kommando aufzurufen. Dazu können Sie **vor der Anweisung `\begin{document}`** folgenden Befehl einfügen:
```latex
\renewcommand{\zit}{\parencite}
```
wobei Sie `\parencite` durch Ihr Kommando ersetzen sollten.

#### Zitierstil verändern

**Sie können den Zitierstil nicht für das gesamte Dokument ändern.**

Für weitere Informationen zum Zitieren können Sie die [Dokumentation des BibLaTeX-Paketes](http://mirrors.ctan.org/info/translations/biblatex/de/biblatex-de-Benutzerhandbuch.pdf) konsultieren.

## Fußnoten

Selbstverständlich lassen sich wie in allen LaTeX-Dokumenten selbst Fußnoten mit dem Kommando `\footnote` erzeugen.

Sowohl beim Zitieren (was standardmäßig auch eine Fußnote erzeugt) als auch bei eigenen Fußnoten sollten Sie darauf achten, dass die Zahl der Fußnote immer erst *nach* Satzzeichen erscheint. LaTeX erzeugt die Zahl immer an der Stelle, an der das erzeugende Kommando im Text auftritt. Damit ist gemeint, dass statt `Satzende\zit{}.` lieber `Satzende.\zit{}` verwendet werden sollte. Möchten Sie einen ganzen Absatz als (sinngemäßes) Zitat markieren, so stellen Sie `\zit` an das Ende des letzten Satzes.

### Konsekutive Fußnoten

Möchten Sie mehrere Fußnoten an einer Stelle erzeugen (bspw. durch `\zit{...}\footnote{...}`), so sieht das standardmäßig verwirrend aus, da die Zahlen der Fußnoten direkt hintereinander erzeugt werden.

Sie können LaTeX ein Trennzeichen zwischen mehreren Fußnoten-Zahlen erzeugen lassen, indem Sie `footnotes=multiple` als Option an die Dokumentenklasse übergeben. Das geschieht in der `vwa.tex` in den eckigen Klammern des `\documentclass`-Befehls.

Diese Option erzeugt standardmäßig ein (hochgestelltes) Komma. Möchten Sie das Trennzeichen ändern, konsultieren Sie bitte §3.14 (derzeit auf S. 94) der [Dokumentation des KOMA-Script-Paketes](http://mirrors.ctan.org/macros/latex/contrib/koma-script/doc/scrguide-de.pdf).

## Anführungszeichen

Zum Setzen von korrekten deutschen Anführungszeichen können Sie eine der folgenden drei Möglichkeiten verwenden:
  - entweder zwei Beistriche als öffnende und zwei Backticks (links neben der
    „Löschen“-Taste [Backspace] auf den meisten Tastaturen) als schließende
    Anführungszeichen:
    ```tex
    unter ,,Anführungszeichen``
    ```
  - oder das Kommando `\enquote`, wie folgt:
    ```tex
    unter \enquote{Anführungszeichen}
    ```
    Dies Kommando kommt aus dem Paket `csquotes`, das für das Literaturverzeichnis
    schon auf korrekte Anführungszeichen konfiguriert ist.
  - Ist Ihnen das zu kompliziert, nehmen Sie einfach `"`, also die
    Gänsefüßchen, die mit Shift + 2 erzeugt werden, vorne und hinten:
    ```tex
    unter "Anführungszeichen"
    ```

Die Funktion der dritten Option wird durch `\MakeOuterQuote{"}` in Zeile 44 der `vwa.tex` bereitgestellt. Löschen Sie diese Zeile oder ändern Sie sie (oder wird sie durch ein Paket, das Sie laden, unwirksam gemacht), werden sämtliche Anführungszeichen in der Arbeit, die durch Gänsefüßchen erzeugt wurden, falsch dargestellt.

Daher ist eine der ersten beiden Optionen zu empfehlen. Nach ein bisschen Gewöhnung ist sicherlich Option 1 am einfachsten.

Einfache Anführungszeichen sind jedenfalls durch Beistrich und Backtick wie in
```latex
unter ,Anführungszeichen`
```
zu erzeugen.

## Abbildungen

### Passend platzieren lassen

Möchten Sie einfach ein Bild einbinden, so verwenden Sie, um die Datei `funktion1.png` in das Dokument zu übernehmen:
```tex
\abbildung{Lineare Funktion ersten Grades (Abb.: Verf.)}{funktion1.png}
```

Standardmäßig ist damit auf die Abbildung mithilfe von `\ref{abb:funktion1.png}`
zu verweisen, es wird im Label also immer der Dateiname mit vorangestelltem 
Präfix `abb:` verwendet.

Ist Ihnen das aber nicht flexibel genug und möchten Sie stattdessen auch noch die
Beschriftung im Abbildungsverzeichnis und das Label, mit dem man auf die Figur
verweisen kann, anpassen, so verwenden Sie folgendes Kommando:

```tex
\abbildung*{Lineare Funktion ersten Grades (Abb.: Verf., erstellt mittels GeoGebra)}{Lineare Funktion ersten Grades (Abb.: Verf.)}{abb:funktionLinearErsterGrad}{funktion1.png}
```

Somit wird im Abbildungsverzeichnis für diese Abbildung der Text „Lineare
Funktion ersten Grades (Abb.: Verf., erstellt mittels GeoGebra)“ angedruckt und
auf diese Abbildung lässt sich mit `\ref{abb:funktionLinearErsterGrad}`
verweisen. Wichtig ist, dass hier, um konsistent zu bleiben, der Präfix `abb:`
mit eingegeben werden muss, sonst würde er schlichtweg fehlen (ist kein Fehler,
erschwert aber die Handhabung, wenn man beide Varianten mischt).

### Im Text platzieren

Möchten Sie, wie in Word, LibreOffice und Co., Ihre Abbildungen stattdessen lieber von Text umfließen lassen (was sich nur bei besonders kleinen Abbildungen empfiehlt), so können Sie der [Dokumentenklasse die Option `umflussabbildungen` übergeben](../6:-Fortgeschrittene-Optionen) und anschließend vom Text umflossene Abbildungen erzeugen durch
```latex
\umflussabbildung{Lineare Funktion ersten Grades (Abb.: Verf.)}{funktion1.png}
```

Wie bereits bei normalen Abbildungen können Sie die gesternte Version des Kommandos wie folgt verwenden, um mehr Daten selbst einzugeben:
```latex
\umflussabbildung*{Lineare Funktion ersten Grades (Abb.: Verf., erstellt mittels GeoGebra)}{Lineare Funktion ersten Grades (Abb.: Verf.)}{abb:funktionLinearErsterGrad}{funktion1.png}
```

*Anmerkung:* Ist das Paket `wrapfig` nicht installiert und werden dennoch
Umflussabbildungen verwendet, bricht die Vorlage das Zusammenbauen der Arbeit
nicht ab: Es wird ein Fehler angezeigt und die Graphik stattdessen mit der der
verwendeten Variante von `\umflussabbildung` oder `\Umflussabbildung`
äquivalenten Version von `\abbildung` oder `\Abbildung` fortgefahren, Sie können
also dennoch auf die Abbildung mittels `\ref` verweisen.

Es bleibt noch zu bemerken, dass LaTeX sich viel Mühe gibt, die Abbildungen möglichst passend am Rande von Text zu platzieren. Sie sollten also stets überlegen, ob Sie LaTeX dabei wirklich zwingen wollen, die Abbildung im Fließtext zu platzieren, vor allem, wenn Sie noch nicht alle finalen typographischen Anpassungen vor der Abgabe getroffen haben.

### Abbildungen skalieren

Um Ihre Abbildung zu skalieren, können Sie den ersten Buchstaben des Kommandonamens aller obigen Kommandos groß schreiben und als letztes Argument einen Skalierungsfaktor übergeben. Lautet dieser, wie folgend gezeigt, zum Beispiel `height=2cm`, so wird die Abbildung auf 2&nbsp;cm Höhe skaliert, wobei die Seitenverhältnisse beibehalten werden:
```latex
\Abbildung{Lineare Funktion ersten Grades (Abb.: Verf.)}{funktion1.png}{height=2cm}
% oder
\Abbildung*{Lineare Funktion ersten Grades (Abb.: Verf., erstellt mittels GeoGebra)}{Lineare Funktion ersten Grades (Abb.: Verf.)}{abb:funktionLinearErsterGrad}{funktion1.png}{height=2cm}
```

Bei den Kommandos für Umflussabbildungen muss man allerdings ein bisschen
aufpassen: Die „normale“ Version definiert die Breite des Abbildungsbereiches
mit `0.5\textwidth`, also 50&nbsp;% des Bereiches, der für Fließtext zur Verfügung
steht, und die Breite der Graphik mit `0.48\textwidth`, sodass links und rechts
der Graphik je 1&nbsp;% des Textbereiches Abstand gehalten wird. Die skalierbare
Version der Umflussabbildungen behält jedoch die Größe der Abbildung mit 50&nbsp;%
bei! Es ist daher unmöglich, die Graphik größer als 50&nbsp;% des Textbereiches zu
skalieren. Es
sollten bei skalierten Umflussabbildungen allerdings **immer** dynamisch berechnete Größen verwendet werden,
also quasi `faktor mal \textwidth`, wie in den folgenden Beispielen gezeigt:

```tex
\Umflussabbildung{Lineare Funktion ersten Grades (Abb.: Verf.)}{funktion1.png}{width=0.3\textwidth}
% oder
\Umflussabbildung*{Lineare Funktion ersten Grades (Abb.: Verf., erstellt mittels GeoGebra)}{Lineare Funktion ersten Grades (Abb.: Verf.)}{abb:funktionLinearErsterGrad}{funktion1.png}{width=0.3\textwidth}
```

Weitere Skalierungsmöglichkeiten über die großgeschriebenen Varianten sind
alle, die das Paket `graphicx` unterstützt; überdies können auch alle anderen
optionalen Parameter des Kommandos `\includegraphics`, die in der
[Dokumentation von `graphicx`](http://mirrors.ctan.org/macros/latex/required/graphics/grfguide.pdf)
auf Seite 9 angegeben sind, verwendet werden.