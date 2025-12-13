Ihre Arbeit hat einige grundlegende Daten, die sich vermutlich im Laufe der Bearbeitung nicht ändern werden. Diese können Sie in der Hauptdatei `vwa.tex` (oder `aba.tex`, falls Sie die Datei umbenannt haben) ändern.

## Titel

Den Titel Ihrer Arbeit geben Sie mit Hilfe des Kommandos `\title` an. Sie können, wenn Sie möchten, einen Untertitel festlegen, der mit dem Kommando `\subtitle` eingestellt wird. Hat Ihre Arbeit keinen Untertitel, können Sie das Kommando einfach löschen oder auskommentieren (durch Voranstellen eines Prozentzeichens).

Die Datei enthält den folgenden Block (Zeilen 62ff.):

```latex
%  Titel, Untertitel und Verfasser*in:
\title{}
\subtitle{}
\author{}
\klasse{}
```

Geben Sie hier auch Ihren eigenen Namen und Ihre Klasse ein. Alle dieser Daten erscheinen automatisch auf dem Deckblatt.

## Daten der Schule

Die Vorlage sieht vor, dass das Logo Ihrer Schule auf das Deckblatt übernommen wird. Es empfiehlt sich, die Datei als (nicht zu großes) PNG vorliegen zu haben. Ich empfehle eine Höhe von etwa 200&nbsp;px für beste Resultate.

Weiters ist eine Betreuungsperson zu hinterlegen. In Abstimmung mit dieser können Sie auch eine Bezeichnung für das Deckblatt vergeben. Standardmäßig wird „Betreuer*in: Vorname Nachname“ verwendet; beides lässt sich überschreiben.

Die Datei enthält folgenden Block (Zeilen 68ff.):
```latex
%  Betreuer*in und Schule:
%% Das Schullogo ist auf jeden Fall mit Dateiendung (am besten ".png") anzugeben!
%% Der Befehl "\schule" akzeptiert folgende Eingaben: [logo]{name}{adresse}
%% Der Befehl "\betreuungsperson" akzeptiert folgende Eingaben: [label]{name}. Das
%% Label wird auf dem Deckblatt dem Namen vorangestellt und ist standardmäßig
%% einfach "Betreuer*in".
\betreuungsperson{}
\schule[]{}{}
%  Ort der Schule, Abgabedatum:
%% Lt. Ministerium hat das Abgabedatum folgendes Format zu haben: "Monat Jahr"
%% Der Ort der Schule sollte mit der Postleitzahlangabe in der Adresse übereinstimmen.
\ort{}
\date{}
```

Möchten Sie eine andere Bezeichnung für die Betreuungsperson vergeben, so verwenden Sie stattdessen das Kommando
```latex
\betreuungsperson[Label für die Betreuungsperson]{Vorname Nachname}
```
In diesem Fall wird „Label für die Betreuungsperson: Vorname Nachname“ auf dem Deckblatt angezeigt werden.

Möchten Sie für Ihre Schule kein Logo angeben, so löschen Sie die eckigen Klammern des Kommandos `\schule` und verwenden stattdessen
```latex
\schule{Name}{Straße Hausnummer\\PLZ Stadt}
```
Alle Schullogos werden auf 3&nbsp;cm Höhe beschränkt, wobei die Seitenverhältnisse beibehalten werden.  
Die Adresse sollte jedenfalls wie gezeigt formatiert sein.

Mittels `\ort` und `\date` legen Sie den Ort Ihrer Schule und das Abgabedatum Ihrer VWA fest.

## Zeilenabstand

Formal wird ein eineinhalbzeiliger Zeilenabstand gefordert. Dieser wird mittels `\zeilenabstand{1.5}` in Zeile 86 festgelegt. Sie können natürlich einen anderen Zeilenabstand einstellen, sofern nötig, beachten Sie jedoch dabei, nicht das gewohnte Makro `\linespread` zu verwenden, da die Vorlage Vorkehrungen für den Zeilenabstand in Fußnoten trifft, die über die Verwendung von `\linespread` hinausgehen.

## Bibliographieresourcen

Wenn Sie, wie von dieser Vorlage gezeigt, BibLaTeX mit Biber für Ihre Quellenverwaltung verwenden, können Sie alle Ihre Quellen in `.bib`-Dateien, sog. Bibliographieresourcen, anführen. Die Vorlage stellt bereits eine Beispielresource, `vwa.bib` bereit, die schon eingebunden ist.

Die Datei enthält folgenden Block (Zeilen 88ff.):
```latex
% Bibliographie-Datenbanken (.bib Dateien) können hier dem Dokument angefügt werden. Es
% empfiehlt sich, eine generelle Datei für die gesamte Arbeit anzulegen, oder jede aus
% den diversen Bibliothekssystemen (bspw. Nationalbibliothek, Universitätsbibliothek Wien)
% mittels der Funktion "BibTeX exportieren" heruntergeladene Dateien hier anzufügen.
\addbibresource{vwa.bib}
```

Sie können natürlich weitere Dateien erstellen und ebenso mit dem Kommando `\addbibresource` einbinden.

## Weiter geht's

Haben Sie das alles eingestellt, ist es nun an der Zeit, mit dem Schreiben Ihrer Arbeit zu beginnen. Dazu geht es auf der nächsten Seite weiter.