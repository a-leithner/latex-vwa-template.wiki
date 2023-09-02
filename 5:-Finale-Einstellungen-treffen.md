Bevor Sie Ihre Arbeit abgeben, ist es sinnvoll, noch einmal über alle typographischen Einstellungen drüberzusehen.

## Passt die Schriftgröße?

Sind Sie mit der Schriftgröße Ihrer Arbeit (standardmäßig 12&nbsp;pt) zufrieden, ist nichts weiter zu tun. Möchten Sie stattdessen eine andere Schriftgröße einstellen, können Sie dies in der `vwa.tex` in den eckigen Klammern des Befehls `\documentclass` tun. Ersetzen Sie die dort befindliche Anweisung `12pt` einfach durch Ihre gewünschte Schriftgröße in Punkt.

Beachten Sie, dass nicht alle Schriftgrößen verfügbar sein könnten. LaTeX wird Ihnen beim Kompilieren Ihrer Arbeit mitteilen, ob die gewählte Größe verfügbar war oder nicht, wird allerdings bei fehlenden Schriftgrößen nicht abbrechen sondern einfach mit einer nahen verfügbaren fortfahren.

## Passt der Bundsteg?

Wenn Sie Ihre Arbeit gebunden abgeben, ist darauf zu achten, dass Sie für das Binden einen eigenen Bereich am linken Seitenrand einrechnen müssen. Die Buchbinderei wird Ihnen Auskunft darüber geben, wieviel „Bindekorrektur“ Sie für Ihr Dokument einstellen müssen.

Diesen Wert müssen Sie dann der Anweisung `BCOR=` in den eckigen Klammern des Befehls `\documentclass` übergeben, am besten in Millimetern. Die Vorlagedatei stellt `BCOR=0mm` ein, also gar keine Bindekorrektur, was zur Folge hat, dass Ihre Arbeit ein anderes Layout aufweisen wird, sobald Sie den Wert für den Satz verändern. **Nehmen Sie deshalb typographisches Finetuning erst nach Einstellen der Bindekorrektur vor!** Der Satzspiegel (also der Bereich des Blattes, der für den Fließtext zur Verfügung steht) wird erst mit dem Einstellen der Bindekorrektur finalisiert und LaTeX könnte dadurch bewogen werden, neue Seitenumbrüche zu erzeugen.

## Passt der Absatzabstand?

Der Abstand zwischen zwei Absätzen wird durch die Einstellung `parskip` in den eckigen Klammern des Befehls `\documentclass`
geregelt. Standardmäßig würde LaTeX gar keinen Abstand machen, sondern die erste
Zeile des neuen Absatzes einrücken. In Rücksprache mit Ihrer Betreuungsperson und Ihrem Geschmack
können Sie die getroffene Einstellung auf `full` für einen ganzzeiligen Abstand oder
`off` für einen Einzug statt eines Abstandes ändern. Möchten Sie die Standardeinstellung wiederherstellen,
ändern Sie den Wert auf `half`.

## Ist es in Ordnung, das Literaturverzeichnis im Inhaltsverzeichnis zu haben?

Sie sollten in Ihrer Arbeit das Literaturverzeichnis im Inhaltsverzeichnis angeben. Soll das allerdings dort gar nicht aufscheinen,
können Sie die Anweisung `bibliography=totoc` in den eckigen Klammern des Befehls `\documentclass` entfernen. Dies sollte aber erst
nach Rücksprache mit Ihrer Betreuungsperson passieren.

Möchten Sie die Standardeinstellung wiederherstellen, fügen Sie `bibliography=totoc` einfach wieder in die eckigen Klammern ein (durch
ein Komma von anderen Optionen getrennt).

## Die Arbeit finalisieren

Haben Sie alle Einstellungen finalisiert, *vergessen Sie nicht auf das Kompilieren des Dokuments!* (Alle getroffenen Einstellungen werden selbstverständlich erst nach dem Kompilieren wirksam!) Vergewissern Sie sich (mehrmals), dass alles passt und laden Sie Ihre Arbeit (die gerade erzeugte PDF-Datei und keine alte Fassung) erst dann zur Abgabe in die VWA-Datenbank und zum Binden hoch!

Herzlichen Glückwunsch schon einmal zum Nehmen dieser Hürde!
