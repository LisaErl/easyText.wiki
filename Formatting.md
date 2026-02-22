<a name="english"></a>
# easyText - Formatting dialog
German version [below](#german)

The easyText formatting dialog is called for formatting the font and/or inserting Unicode symbols into the text.

<img src="https://github.com/LisaErl/easyText/blob/main/Images/dlgFormat.png">

## Text

The text can be changed at any time in the dialog and the changed text is taken over into the easyText object

## Font Family

The font can be selected both via keyboard input and by selecting it from the list of installed fonts. 

## Formatting

### Short Format

For quick formatting, buttons for the following formatting are available under ‘Short Format’ for easyTextString objects
- [Icon F_Bold.svg] Bold
- [Icon F_Italic.svg] Italic
- [Icon F_Underline.svg] Underline
- [Icon F_StrikeOut.svg] StrikeOut
- [Icon F_Overline.svg] Overline

For easyTextGlyph objects, only Bold and Italic are available as ‘Short Formats’ due to the character-based processing.

If the respective formatting is active for the easyText object, the icon is blue; if the formatting is inactive, it is light gray.

### Extended formatting

Further formatting options for the text can be found here. The area for further formatting can be shown or hidden using the arrows at the top left
next to the heading.

#### Letter Spacing
the space between the individual letters can be reduced (negative values) or increased (positive values)

#### Word Spacing
the distance between words can be reduced (negative values) or increased (positive values) without changing the distance between the individual letters of a word

#### Weight
the font weight of the text can be specified more precisely. While only Normal and Bold can be selected via the button, 9 different font weights can be selected here, provided the font supports them.
Unfortunately, it is currently not possible to display only the options supported by the respective font in the list.

#### Style
the slant of a font. Here you can choose between Normal, Italic and Oblique, provided the font supports this.
Normal - no slant
Italic - slanted version of the font created by the designer
Oblique - machine-generated slanted version of the straight version of the font

#### Capitalization
This is the automatic conversion of the saved text into upper and lower case for display. Only the display is changed, the saved text is retained in the spelling entered.
Options:
Mixed-Case - Upper and lower case as entered
AllUpperCase - Conversion of all letters to capital letters
AllLowerCase - Conversion of all letters to lowercase
SmallCaps - Small letters as small caps 
Capitalize - Capitalize the first letter of every word


## Inserting Unicode characters

To insert Unicode characters, the cursor is positioned in the text field and the character will be inserted after the current cursor position.

The desired character is then inserted using one of the following options:

### Insert using hex code
The hex code is entered in the “Insert Hex” text field. After pressing the “Insert Char” button, the selected character is inserted into the text.

<img src="https://github.com/LisaErl/easyText/blob/main/Images/InsertHex.gif">

### Insert via selection dialog
The dialog for selecting Unicode characters is called from the format dialog by pressing the 'Glyph table' button. The Pointsize is the display size of the characters on the buttons. Under Selected Text, the characters selected so far in this dialog are displayed, which are transferred to the text field of the format after pressing the OK button. Several characters can be selected in succession.

<img src="https://github.com/LisaErl/easyText/blob/main/Images/InsertGlyph.gif">

### Result of the two insert examples
The Task-Panel
<img src="https://github.com/LisaErl/easyText/blob/main/Images/TaskPanelmitUnicode.png">

The easyTextGlyph-Object as Extrusion with 1mm height

<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextStringUnicodeExtrusion.png">

<a name="english"></a>
# easyText - Formatting dialog
German version [below](#german)

The easyText formatting dialog is called for formatting the font and/or inserting Unicode symbols into the text.

<img src="https://github.com/LisaErl/easyText/blob/main/Images/dlgFormat.png">

## Text

The text can be changed at any time in the dialog and the changed text is taken over into the easyText object

## Font Family

The font can be selected both via keyboard input and by selecting it from the list of installed fonts. 

## Formatting

### Short Format

For quick formatting, buttons for the following formatting are available under ‘Short Format’ for easyTextString objects
- [Icon F_Bold.svg] Bold
- [Icon F_Italic.svg] Italic
- [Icon F_Underline.svg] Underline
- [Icon F_StrikeOut.svg] StrikeOut
- [Icon F_Overline.svg] Overline

For easyTextGlyph objects, only Bold and Italic are available as ‘Short Formats’ due to the character-based processing.

If the respective formatting is active for the easyText object, the icon is blue; if the formatting is inactive, it is light gray.

### Extended formatting

Further formatting options for the text can be found here. The area for further formatting can be shown or hidden using the arrows at the top left
next to the heading.

#### Letter Spacing
the space between the individual letters can be reduced (negative values) or increased (positive values)

#### Word Spacing
the distance between words can be reduced (negative values) or increased (positive values) without changing the distance between the individual letters of a word

#### Weight
the font weight of the text can be specified more precisely. While only Normal and Bold can be selected via the button, 9 different font weights can be selected here, provided the font supports them.
Unfortunately, it is currently not possible to display only the options supported by the respective font in the list.

#### Style
the slant of a font. Here you can choose between Normal, Italic and Oblique, provided the font supports this.
Normal - no slant
Italic - slanted version of the font created by the designer
Oblique - machine-generated slanted version of the straight version of the font

#### Capitalization
This is the automatic conversion of the saved text into upper and lower case for display. Only the display is changed, the saved text is retained in the spelling entered.
Options:
Mixed-Case - Upper and lower case as entered
AllUpperCase - Conversion of all letters to capital letters
AllLowerCase - Conversion of all letters to lowercase
SmallCaps - Small letters as small caps 
Capitalize - Capitalize the first letter of every word


## Inserting Unicode characters

To insert Unicode characters, the cursor is positioned in the text field and the character will be inserted after the current cursor position.

The desired character is then inserted using one of the following options:

### Insert using hex code
The hex code is entered in the “Insert Hex” text field. After pressing the “Insert Char” button, the selected character is inserted into the text.

<img src="https://github.com/LisaErl/easyText/blob/main/Images/InsertHex.gif">

### Insert via selection dialog
The dialog for selecting Unicode characters is called from the format dialog by pressing the 'Glyph table' button. The Pointsize is the display size of the characters on the buttons. Under Selected Text, the characters selected so far in this dialog are displayed, which are transferred to the text field of the format after pressing the OK button. Several characters can be selected in succession.

<img src="https://github.com/LisaErl/easyText/blob/main/Images/InsertGlyph.gif">

### Result of the two insert examples
The Task-Panel
<img src="https://github.com/LisaErl/easyText/blob/main/Images/TaskPanelmitUnicode.png">

The easyTextGlyph-Object as Extrusion with 1mm height

<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextStringUnicodeExtrusion.png">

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

Ein easyTextGlyph -Objekt als Extrusion mit 1mm Höhe

<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextStringUnicodeExtrusion.png">
