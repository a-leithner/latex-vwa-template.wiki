Die Standardvorlage geht davon aus, dass Sie Ihre Arbeit auf Deutsch abfassen. Ist das nicht der Fall, müssen Sie ein paar Abänderungen treffen.

## Silbentrennung

Da Ihre Arbeit im Blocksatz gesetzt wird, ist Silbentrennung zwingend erforderlich. Dafür ist das Paket [`babel`](https://www.ctan.org/pkg/babel) zuständig, das mit folgendem Kommand (Z. 38) geladen wird:
```latex
\usepackage[naustrian]{babel}
```
Wie dort erklärt, ist die letzte angeführte Sprache die Standardsprache des Dokuments. Sie können weitere Sprachen laden, ohne das gesamte Dokument in diesen Sprachen silbentrennen zu lassen, indem Sie diese **vor** der Standardsprache angeben.

Zwei Beispiele:
```latex
\usepackage[naustrian,english]{babel}
% oder
\usepackage[english,naustrian]{babel}
```

  1. Hier wird die Arbeit auf Englisch abgefasst und stückweise kann nach Deutsch (neue österreichische Rechtschreibung) gewechselt werden.
  2. Hier wird die Arbeit auf Deutsch (neue österreichische Rechtschreibung) abgefasst und stückweise kann nach Englisch gewechselt werden.

Für weitere Informationen konsultieren Sie bitte die oben verlinkte Dokumentation des Babel-Paketes.

## Anführungszeichen

Um die magischen Gänsefüßchen zu deaktivieren, kommentieren Sie in der `vwa.tex` folgende Zeile aus oder löschen sie:
```latex
\MakeOuterQuote{"}
```

Jede Sprache hat ihre eigenen korrekten Anführungszeichen. Für englischsprachige Texte verwenden Sie bspw.
```latex
in double ``quotes''
in single `quotes'
```

## Deckblatt

Das von dieser Vorlage (mittels `\maketitle`) erzeugte Deckblatt ist stets auf Deutsch abgefasst. Sie müssten, wenn Sie ein eigenes Deckblatt haben wollten, dieses Kommando in der `vwa.tex` entfernen und stattdessen ein eigenes Deckblatt basteln. Beachten Sie, dass Sie dadurch Vorzüge wie die automatisch gesetzte Gendererklärung (auch nur auf Deutsch verfügbar, da nur für Deutsch relevant) verlieren!

Der folgende (unter LPPL-1.3c stehende, da Teil der `vwa.cls`) Code erzeugt in der `vwa.cls` das Deckblatt:
```latex
% SPDX-License-Identifier: LPPL-1.3c
% Author: Alexander Leithner
% https://github.com/a-leithner/latex-vwa-template
\begingroup 
	\begin{center}
		\vspace*{\baselineskip}
		{\Huge \@title}\,\\[\baselineskip]%
		{\Large \@subtitle}\par\,\\[2\baselineskip]%
		{\large Vorwissenschaftliche Arbeit\\verfasst von\\\textbf{\@author},\\Klasse \theklasse}\\[2\baselineskip]%
		\includegraphics[height=3cm,keepaspectratio]{\theschullogo}\\[\baselineskip]
		{\large \thebetreuungslabel: \thebetreuung}\\[2\baselineskip]
		{\large \theschule}\\
		{\theschuladresse}\\[\baselineskip]
		{\theort, \@date}
	\end{center}
\endgroup
```
Beachten Sie, dass die Kommandos `\@title`, `\@subtitle`, `\@author` und `\@date` **ausschließlich** innerhalb der `vwa.cls` zur Verfügung stehen. Sie müssten sich also selbst darum kümmern, wie Sie Titel, Untertitel, Autor*in und Abgabedatum auf dem Deckblatt setzen wollen.

## Selbstständigkeitserklärung

Auch die Selbstständigkeitserklärung ist nur auf Deutsch verfügbar. Sollten Sie eine englische Fassung benötigen (sprechen Sie zunächst mit Ihrer Betreuungsperson, ob überhaupt eine nötig ist), müssen Sie selbst dafür sorgen, dass an der richtigen Stelle eine entspr. Erklärung gesetzt wird. Als Anhaltspunkt ist dies der (unter LPPL-1.3c stehende) Code, der in der `vwa.cls` die Selbstständigkeitserklärung setzt:
```latex
% SPDX-License-Identifier: LPPL-1.3c
% Author: Alexander Leithner
% https://github.com/a-leithner/latex-vwa-template
\newcommand*{\selbststaendigkeitserklaerung}{
	\@ensuretownset
	\thispagestyle{empty}
	\chapter*{Selbstständigkeitserklärung}
	Ich, \@author, erkläre hiermit, dass ich diese
	vorwissenschaftliche Arbeit selbstständig und ohne Hilfe Dritter verfasst
	habe. Insbesondere versichere ich, dass ich alle wörtlichen und sinngemäßen
	Übernahmen aus anderen Werken als Zitate kenntlich gemacht und alle
	verwendeten Quellen angegeben habe.\\[2\baselineskip]\par
	
	\noindent%
	\begin{tabular}{rll}
	\theort, am & \makebox[3cm]{\hrulefill} & \,\makebox[6cm]{\hrulefill}\\
	& Datum & Unterschrift
	\end{tabular}
}
```
Beachten Sie, dass `\@ensuretownset` (außerhalb der `vwa.cls` de factor irrelevant) und `\@author` nur innerhalb der `vwa.cls` zur Verfügung stehen!

Wenn Sie eine eigene Selbstständigkeitserklärung setzen wollen, müssen Sie das Kommando `\selbststaendigkeitserklaerung` aus der `vwa.tex` entweder löschen oder auskommentieren.