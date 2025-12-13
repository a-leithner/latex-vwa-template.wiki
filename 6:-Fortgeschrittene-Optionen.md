## Was sind „Optionen“ für die „Dokumentenklasse“?

Die „Dokumentenklasse“ `vwa.cls` ist das Kernstück dieser Vorlage. Sie soll Ihnen mit Standardeinstellungen und hilfreichen Befehlen
(z.B. `\zit`) das Abfassen Ihrer Arbeit erleichtern.

Diese Dokumentenklasse können Sie über Optionen personalisieren. Die `vwa.tex` enthält ganz oben folgenden Block:
```latex
\documentclass[
	a4paper,
	12pt,
	oneside,
	BCOR=0mm,
	bibliography=totoc,
	parskip=half
]{vwa}
```
Das gibt LaTeX an, die Klasse `vwa.cls` zu laden und die *Optionen* in den eckigen Klammern an diese zu übergeben. So weiß die
Dokumentenklasse, wie Sie Ihre Arbeit gerne aussehen lassen würden.

Beachten Sie, dass jede Option durch ein Komma von anderen Optionen getrennt werden muss und dass die letzte Option kein Komma mehr zum Schluss haben darf. Sie können Optionen deaktivieren, indem Sie die Option aus der Angabe löschen oder der entspr. Zeile ein Prozentzeichen voranstellen. Dabei müssen Sie achten, dass die Kommata nach dem Löschen/Auskommentieren auch wieder stimmen!

Wollen Sie also zum Beispiel mehrere Fußnotennummern hintereinander durch ein Komma trennen lassen, sähe der `\documentclass`-Befehl so aus:
```latex
\documentclass[
	a4paper,
	12pt,
	oneside,
	BCOR=0mm,
	bibliography=totoc,
	parskip=half,
	footnotes=multiple
]{vwa}
```
Es wurde ein Komma nach `parskip=half` und `footnotes=multiple` in einer neuen Zeile eingefügt.

Dieses Einfügen von Optionen ist das, was auf den anderen Seiten dieses Wikis als „Einfügen in die eckigen Klammern des Kommandos `\documentclass` in der `vwa.tex`“ bezeichnet wird.

Die meisten Optionen stammen aus dem Paket [KOMA-Script](https://www.ctan.org/pkg/scrbook), die Dokumentenklasse selbst liefert aber noch ein paar eigene Optionen mit. Diese werden nachfolgend besprochen.

## Optionen der `vwa.cls`
### `vwastattaba`

Standardmäßig wird seit Version 1.1 der Vorlage die Bezeichnung „abschließende Arbeit“ auf dem Deckblatt und im Text der Selbstständigkeits- sowie der Gendererklärung verwendet. Möchten Sie stattdessen zum alten Verhalten, die Arbeit als „vorwissenschaftliche Arbeit“ zu bezeichnen, zurückkehren, so übergeben Sie der Klasse die Option `vwastattaba`.

### `umflussabbildungen`

Wird dazu verwendet, dass Sie Abbildungen im Fließtext setzen können. Der Text fließt dann um die Abbildungen herum, wie Sie es aus Textverarbeitungsprogrammen gewohnt sind.

Diese Option schaltet die Kommandos `\umflussabbildung`, `\umflussabbildung*`, `\Umflussabbildung` und `\Umflussabbildung*` zur Verwendung
frei und lädt das (damit erforderliche) Paket `wrapfig`.

### `gendererklaerung`

Setzt vor dem Abstract automatisch eine Gendererklärung, die dazu verwendet werden kann, die Verwendung des generischen Maskulinums
zu rechtfertigen. Im Sinne der gegenseitigen Respektsbekundung rate ich von der Verwendung ab.

Wenn Sie die Option nicht übergeben, steht Ihnen das Kommando `\gendererklaerung` zur beliebigen Platzierung der Gendererklärung innerhalb
der Arbeit zur Verfügung.

### `zahlenmengen`

Erzeugt für die natürlichen, ganzen, rationalen, reellen und komplexen Zahlen einfache Kommandos. Die Verwendung von `\R` erzeugt dann
zum Beispiel ℝ (sowohl in mathematischen Formeln als auch im Fließtext).

Weiters wird, für die abstrakte Bezeichnung 𝕂 für Körper, auch das Kommando `\K` zur Verfügung gestellt.

### `kopfleer` und Freund*innen

Standardmäßig wird der Titel Ihrer Arbeit in die Kopfzeile gesetzt. Die Dokumentenklasse bietet folgende Optionen, um das zu personalisieren:

|Option|Auswirkung|
|----|----|
|`kopfleer`|Leere Kopfzeile|
|`fusstitel`|Leere Kopfzeile und der Titel in der Fußzeile.|
|`fussschule`|Die Schule erscheint mit Ihrem Namen in der Fußzeile. Funktioniert nur, wenn `fusstitel` nicht gesetzt ist.|
|`kopftitelklein`|Title in der Kopfzeile, aber in Größe der Fußnoten. Funktioniert nur, wenn `kopfleer` nicht gesetzt ist.|