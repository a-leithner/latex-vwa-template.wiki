Die Standardvorlage geht davon aus, dass Sie Ihre Arbeit auf Deutsch abfassen. Ist das nicht der Fall, müssen Sie ein paar Abänderungen treffen.

## Silbentrennung

Da Ihre Arbeit im Blocksatz gesetzt wird, ist Silbentrennung zwingend erforderlich. Dafür ist das Paket [`babel`](https://www.ctan.org/pkg/babel) zuständig, das mit folgendem Kommando (Z. 39) geladen wird:
```latex
\usepackage[naustrian]{babel}
```
Wie dort erklärt, ist die letzte angeführte Sprache die Standardsprache des Dokuments. Sie können weitere Sprachen laden, ohne das gesamte Dokument in diesen Sprachen silbentrennen zu lassen, indem Sie diese **vor** der Standardsprache angeben.

Zwei Beispiele:
```latex
\usepackage[naustrian,english]{babel} % 1.
% oder
\usepackage[english,naustrian]{babel} % 2.
```

  1. Hier wird die Arbeit auf Englisch abgefasst und stückweise kann nach Deutsch (neue österreichische Rechtschreibung) gewechselt werden.
  2. Hier wird die Arbeit auf Deutsch (neue österreichische Rechtschreibung) abgefasst und stückweise kann nach Englisch gewechselt werden.

Sie können dann einzelne Passagen Ihrer Arbeit in der Zweitsprache abfassen, indem Sie mittels `\selectlanguage` die Sprache für die Silbentrennung ändern. Nehmen wir den Fall 2. von oben an, haben Sie hier ein Beispiel, wie Sie eine Passage auf Englisch setzen lassen:
```latex
Dieser Text ist auf Deutsch abgefasst und wird mit der
Sprache ,,naustrian`` des ,,babel``--Paketes gesetzt
und silbengetrennt.

\selectlanguage{english}

But this paragraph, on the other hand, is written in
English and will by hyphenated using the ``english''
language of the ``babel'' package.
```

Beachten Sie, dass Sie natürlich nach einer Passage in der Zweitsprache wieder in die Erstsprache (auf demselben Wege) zurückwechseln müssen. Insbesondere müssen Sie sicherstellen, dass die korrekte Sprache (also die Erstsprache) aktiv ist, wenn der Appendix mit Literaturverzeichnis usw. anfängt. D.h., am Ende Ihres letzten Kapitels sollten Sie sicherheitshalber noch einmal mittels `\selectlanguage` auf Ihre Erstsprache zurückwechseln! Ansonsten werden die verbleibenden, automatisch erstellten Kapitelüberschriften, falsch gesetzt!

Haben Sie einzelne Satzteile, die Sie in einer anderen Sprache setzen möchten, können Sie das Kommando `\foreignlanguage` verwenden,
das eine Sprache und den zu setzenden Satzteil übernimmt:
```latex
% In der Präambel:
\usepackage[french,naustrian]{babel}

% Nach \begin{document}:
Der Name der französischen Sprache auf Französisch
lautet \foreignlanguage{french}{français}.
```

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

Das von dieser Vorlage (mittels `\maketitle`) erzeugte Deckblatt ist stets auf Deutsch abgefasst. Sie müssten, wenn Sie ein eigenes Deckblatt haben wollten, dieses Kommando in der `vwa.tex` entfernen und stattdessen ein eigenes Deckblatt basteln. Beachten Sie, dass Sie dadurch Vorzüge wie die automatisch gesetzte Gendererklärung (auch nur auf Deutsch verfügbar, da nur für Deutsch relevant) oder die automatisch korrekte Bezeichnung Ihrer Arbeit („vorwissenschaftliche“ oder „abschließende“) verlieren!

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
	\@ensuretypelabelset
	\thispagestyle{empty}
	\chapter*{Selbstständigkeitserklärung}
	Ich, \@author, erkläre hiermit, dass ich diese \typelabel
	Arbeit selbstständig und ohne Hilfe Dritter verfasst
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
Beachten Sie, dass `\@ensuretownset`, `\@ensuretypelabelset` (beide außerhalb der `vwa.cls` de facto irrelevant) und `\@author` nur innerhalb der `vwa.cls` zur Verfügung stehen! (Das Kommando `\typelabel` setzt automatisch die Korrekte Bezeichnung Ihrer Arbeit, also entweder „abschließende“ oder „vorwissenschaftliche“, und steht nur zur Verfügung, wenn zuvor `\@ensuretypelabelset` aufgerufen worden ist; das Kommando `\theort` setzt den Ort Ihrer Schule, wie er für das Deckblatt angegeben wurde und kann nur verwendet werden, wenn `\@ensuretownset` zuvor aufgerufen worden ist.)

Wenn Sie eine eigene Selbstständigkeitserklärung setzen wollen, müssen Sie das Kommando `\selbststaendigkeitserklaerung` aus der `vwa.tex` entweder löschen oder auskommentieren.