<a name="english"></a>
# easyText - Formatting dialog
German version [below](#german)

<a name="German"></a>
# easyText - Formatierungsdialog
English version [above](#english)

Für Formatierungen der Schrift und/oder das Einfügen von Unicode-Symbolen in den Text wird der easyText-Formatierungsdialog aufgerufen.

<img src="https://github.com/LisaErl/easyText/blob/main/Images/dlgFormat.png">

## Text

Der Text kann im Dialog jederzeit geändert werden und der geänderte Text wird in das easyText-Objekt übernommem

## Font Family

Die Schriftart kann sowohl über Tastatureingabe als auch durch Auswahl aus der Liste der installierten Schriften ausgewählt werden. 

## Formatierungen

### Short Format

Unter Short Format sind bei easyTextString Buttons für die folgenden Formatierungen vorhanden
- [Icon F_Bold.svg] Bold
- [Icon F_Italic.svg] Italic
- [Icon F_Underline.svg] Underline
- [Icon F_StrikeOut.svg] StrikeOut
- [Icon F_Overline.svg] Overline

Bei easyTextGlyph gibt es aufgrund der Buchstabenbezogenen Verarbeitung als Short Formats nur Bold und Italic.

Wenn die jeweilige Formatierung für das easyText-Objekt aktiv ist, ist das Symbol blau, wenn die Formatierung inaktiv ist, ist sie hellgrau.

### Extended formatting

Hier befinden sich weitergehende Formatierungsmöglichkeiten für den Text. Der Bereich für die weitergehenden Formatierungen kann über Pfeile links oben
neben der Überschrift ein- bzw. ausgeblendet werden.

#### Letter Spacing
der Abstand zwischen den einzelnen Buchstaben kann verringert (negative Werte) oder erhöht (positive Werte) werden

#### Word Spacing
der Abstand zwischen Worten kann verringert (negative Werte) oder erhöht (positive Werte) werden, ohne das sich der der Abstand zwischen den einzelnen Buchstaben eines Wortes verändert

#### Weight
die Schriftstärke des Textes genauer spezifiziert werden. Während über den Button nur Normal und Bold auswählbar sind, können hier 9 verschiedene Schriftstärken ausgewählt werden, sofern die Schriftart sie unterstützt.
Leider ist es derzeit nicht möglich, nur die von der jeweiligen Schriftart unterstützten Wahlmöglichkeiten in der Liste anzuzeigen.

#### Style
die Schrägstellung einer Schrift. Es kann hier zwischen Normal, Italic und Oblique ausgewählt werden, sofern die Schriftart das unterstützt.
Normal - keine Schrägstellung
Italic - vom Designer entworfene schräg gestellte Version der Schrift
Oblique - maschinell generierte schräge Version der geraden Version der Schrift

#### Capitalization
bezeichnet die automatische Umwandlung des gespeicherten Textes in Groß- und Kleinschreibung für die Anzeige. Es wird nur die Darstellung geändert, der gespeicherte Text bleibt in der eingegebenen Schreibweise erhalten
Auswahlmöglichkeiten:
Mixed-Case - Groß- und Kleinschreibung wie eingegeben
AllUpperCase - Umwandlung aller Buchstaben in Großbuchstaben
AllLowerCase - Umwandlung aller Buchstaben in Kleinbuchstaben
SmallCaps - Kleinbuchstaben als Kapitälchen 
Capitalize - Großschreibung des ersten Buchstabens jedes Wortes


## Einfügen von Unicode-Zeichen

zum Einfügen von Unicode-Zeichen wird der Cursor im Textfeld positioniert, das Zeichen wird hinter der aktuellen Cursorposition eingefügt.

Anschließend wird das gewünschte Zeichen über eine der folgenden Möglichkeiten eingefügt:

### Einfügen mittels Hex-Code
Der Hex-Code wird in das Textfeld von "Insert Hex" eingegeben. Nach Betätigung des Buttons "Insert Char" wird das ausgewählte Zeichen in den Text eingefügt.

<img src="https://github.com/LisaErl/easyText/blob/main/Images/InsertHex.gif">

### Einfügen mittels Auswahl-Dialog
Aus dem Format-Dialog wird durch Betätigung des Buttons "Glyph-Table" der Dialog zur Auswahl von Unicode-Zeichen aufgerufen. Die Pointsize ist die Anzeigegröße der Zeichen auf den Buttons. Unter Selected Text werden die bisher in diesem Dialog ausgewählten Zeichen angezeigt, die nach Betätigung des OK-Buttons in das Textfeld des Format übernommen werden. Es können mehrere Zeichen hintereinander ausgewählt werden.

<img src="https://github.com/LisaErl/easyText/blob/main/Images/InsertGlyph.gif">

### Ergebnis der beiden Einfügebeispiele
Das Task-Panel
<img src="https://github.com/LisaErl/easyText/blob/main/Images/TaskPanelmitUnicode.png">

Das easyTextString-Objekt als Extrusion mit 1mm Höhe

<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextStringUnicodeExtrusion.png">
