<a name="english"></a>
# easyTextRevolve - Documentation for users
Deutsche Version [below](#german)

# Description

creates a Revolve from an easyTextGlyph object.
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve.png"> 

## Requirements

An easyTextGlyph object with a text shape ‘Faces’ must exist for an easyTextRevolve object.

If an easyTextGlyph object is already selected when the easyTextRevolve function is called, it is used, otherwise this object can be selected in the Task Panel. Under TextObject, all easyTextGlyph objects are offered for selection in the Task Panel.

## Text Object

### Degree
The degree for the revolution. For an object that is to be printed with a 3D printer, a degree of approximately 50° has proven to be a good choice. If the degree is too low, it is difficult to read the text from the front. If the degree is too high, overhangs can occur that cannot be printed without support structures

### Sunken
Under Sunken, a desired lowering of the text into the base can be specified. This avoids a gap between the base and the text. The smallest possible value should be selected, as otherwise the appearance of the text will be changed.

## Base

### makeBase
If activated, a baseplate is created for the text

### BaseHeight
The height of the baseplate in millimeters.

### Base Add X
The value by which the baseplate is longer in the X direction than the text object. Half of this value is therefore added to each side.

### Base Add Y
The value by which the baseplate is longer in the Y direction than the text object. Half of this value is therefore added to each side.

### Base Corner Fillet Radius
The radius of the rounded corners. A good value is the height of the base plate.

### Base Top Fillet Radius
The radius of the rounding of the top side. A good value is 20% of the base corner fillet radius.

## Notifications

There are combinations of text, font and formatting that cannot be revolved for technical reasons. In this case, changing the combination, for example changing the font, can help.

## Task Panel
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve_TaskPanel.png">  

## Example
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve.gif"> 

<a name="German"></a>
# easyTextRevolve - Dokumentation für Anwender
English version [above](#english)

# Beschreibung

erstellt ein Revolve von einem easyTextGlyph-Objekt.
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve.png"> 

## Voraussetzungen

für ein easyTextRevolve-Objekt muss ein easyTextGlyph-Objekt mit einem Text Shape 'Faces' vorhanden sein.

Ist ein easyTextGlyph-Objekt beim Aufruf der Funktion easyTextRevolve bereits ausgewählt, wird dieses übernommen, ansonsten kann dieses Objekt im Task Panel ausgewählt werden. Unter TextObject werden im Task Panel alle easyTextGlyph-Objekte zur Auswahl angeboten.

## Textobjekt

### Degree
Die Gradzahl für die Revolution. Für ein Objekt, das mit einem 3D-Drucker gedruckt werden soll, hat sich eine Gradzahl von ungefähr 50° bewehrt. Ist die Gradzahl zu niedrig, kann man den Text von vorne schlecht lesen. Ist die Gradzahl zu hoch, können Überhänge entstehen, die nicht ohne Stützstrukturen gedruckt werden können

### Sunken
Unter Sunken kann ein gewünschtes Absenken des Textes in die Basis angegeben werden. Hierdurch wird ein Absatz zwischen Base und Text vermieden. Es sollte ein möglichst kleiner Wert gewählt werden, da sonst das Erscheinungsbild des Textes verändert wird.

## Base

### makeBase
Wenn aktiviert, wird eine Basisplatte für den Text erzeugt

### BaseHeight
Die Höhe der Basisplatte in Millimetern.

### Base Add X
Der Wert, um den die Basisplatte in X-Richtung länger ist, als das Textobjekt. Es wird also auf jeder Seite die Hälfte dieses Wertes addiert.

### Base Add Y
Der Wert, um den die Basisplatte in Y-Richtung länger ist, als das Textobjekt. Es wird also auf jeder Seite die Hälfte dieses Wertes addiert.

### Base Corner Fillet Radius
Der Radius der Abrundung der Ecken. Ein guter Wert ist die Höhe der Basisplatte.

### Base Top Fillet Radius
Der Radius der Abrundung der Oberseite. Ein guter Wert sind 20% des Base Corner Fillet Radius.

## Hinweismeldungen

Es gibt Kombinationen von Text, Schriftart und Formatierung, bei denen aus technischen Gründen kein Revolve durchgeführt werden kann. In diesem Fall kann eine Änderung der Kombination, beispielsweise eine Änderung der Schriftart, Abhilfe schaffen.

## Task-Panel
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve_TaskPanel.png">  

## Beispiel
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve.gif">  
