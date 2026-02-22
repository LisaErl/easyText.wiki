<a name="english"></a>
# easyTextRevolve - Documentation for users
Deutsche Version [below](#german)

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

Bei easyTextRevolve darf kein Buchstabe des easyTextGlyph-Objekts von der Grundlinie abweichen. Ist dies doch der Fall, wird der entsprechende Buchstabe auf die Grundlinie verschoben und der User bekommt eine Hinweismeldung

## Task-Panel
Task Panel bei offenem Wire
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextAlongPath_TaskPanel_OpenWire.png">  
<br/>
<br/>
<br/>
Task Panel bei geschlossenem Wire
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextAlongPath_TaskPanel_ClosedWire.png">  
<br/>
<br/>
<br/>
## Beispiel
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextAlongPath.gif">  
