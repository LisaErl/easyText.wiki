<a name="english"></a>
# easyText - Documentation for users
Deutsche Version [below](#german)

## Introduction
easyText is a Python workbench for FreeCAD that offers a simpler way to create text.

easyText uses the font management system of the framework on which FreeCAD is built. This allows access to all installed fonts of the operating system without needing to know the physical location of the font's TTF file.

## Installation
- Download ZIP from https://github.com/LisaErl/easyText --> Code --> Download ZIP
- Unzip the downloaded file
- Rename the folder to easyText
- Copy this folder easyText into the FreeCAD user mod directory:
  - On Linux it is usually `/home/username/.local/share/FreeCAD/`
  - On Windows it is `%APPDATA%\FreeCAD\Mod\` which is usually `C:\Users\username\Appdata\Roaming\FreeCAD\`
  - On macOS it is usually `/Users/username/Library/Preferences/FreeCAD/`


### Features for text creation

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etStringIcon.svg">  - easyTextString
easyTextString is the right choice for creating a simple text string where no further letter-related processing takes place.

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etGlyphIcon.svg">  - easyTextGlyph
easyTextGlyph must be used if letter-related processing is to take place after the shape has been created, for example by easyText features for text display.

In both versions, text and font can be set in the [Task Panel](https://github.com/LisaErl/easyText/wiki/Task-Panel#easytext---task-panel-1) or in the [Font-Dialog](https://github.com/LisaErl/easyText/wiki/2-Formatting). The Font dialog allows you to format the font and add Unicode characters to the text. Since the operation of the Task Panel and Font dialog is largely the same in both versions, there is a single description for [Task Panel](https://github.com/LisaErl/easyText/wiki/Task-Panel#easytext---task-panel-1) und [Font-Dialog](https://github.com/LisaErl/easyText/wiki/2-Formatting). 

### Features for text display

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etTextOnPathIcon.svg"> easyTextAlongPath
[easyTextAlongPath](https://github.com/LisaErl/easyText/wiki/easyTextAlongPath#easytextalongpath---dokumentation-für-anwender) consists of two elements: the letters of an easyTextGlyph run along a FreeCAD wire, similar to Inkscape's text-along path function. 

<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextAlongPath_Detail.png">

### Features for text objects

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etTextRevolveIcon.svg"> easyTextRevolve
[easyTextRevolve](https://github.com/LisaErl/easyText/wiki/easyTextRevolve#easytextrevolve---dokumentation-für-anwender) creates a Revolve from an easyTextGlyph. 
- inspired by https://www.youtube.com/watch?v=jdfLeTEE4P8
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve.png">

<a name="German"></a>
# easyText - Dokumentation für Anwender
English version [above](#english)

## Einleitung
easyText ist eine Python-Workbench für FreeCAD, die eine einfachere Möglichkeit der Texterstellung bietet.

Hierfür wird die Fontverwaltung des Frameworks benutzt, auf dem FreeCAD aufbaut. Hierdurch kann auf alle installierten Fonts des Betriebssystems zugegriffen werden kann, ohne den physischen Speicherort der TTF-Datei des Fonts zu kennen.

## Installation
- Download ZIP von https://github.com/LisaErl/easyText --> Code --> Download ZIP
- Entpacke die heruntergeladene Datei
- Umbenennen des Ordners in easyText
- Kopieren dieses Ordners easyText in das FreeCAD-User-Mod-Verzeichnis:
  - Unter Linux ist es normalerweise `/home/username/.local/share/FreeCAD/`
  - Unter Windows ist es `%APPDATA%\FreeCAD\Mod\` ,normalerweise `C:\Users\username\Appdata\Roaming\FreeCAD\`
  - Unter macOS ist es normalerweise `/Users/username/Library/Preferences/FreeCAD/`

### Features zur Texterstellung

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etStringIcon.svg">  - easyTextString
easyTextString ist die richtige Auswahl zu Erstellung eines einfachen TextStrings, bei dem keine buchstabenbezogene weitere Verarbeitung stattfindet.

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etGlyphIcon.svg">  - easyTextGlyph
easyTextGlyph muss benutzt werden, wenn nach der Erstellung des Shapes eine buchstabenbezogene Verarbeitung stattfinden soll, beispielsweise durch Features von easyText zur Textdarstellung

Bei beiden Varianten können Text und Schriftart im [Task Panel](https://github.com/LisaErl/easyText/wiki/Task-Panel#easytext---task-panel-1) festgelegt werden oder im [Font-Dialog](https://github.com/LisaErl/easyText/wiki/2-Formatting). Im Font-Dialog kann die Schrift formatiert werden und der Text kann um Unicode-Zeichen ergänzt werden. Da die Bedienung von Task-Panel und Font-Dialog bei beiden Varianten weitgehend gleich ist, gibt es jeweils eine gemeinsame Beschreibung von [Task Panel](https://github.com/LisaErl/easyText/wiki/Task-Panel#easytext---task-panel-1) und [Font-Dialog](https://github.com/LisaErl/easyText/wiki/2-Formatting). 

### Features zur Textdarstellung

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etTextOnPathIcon.svg"> easyTextAlongPath
[easyTextAlongPath](https://github.com/LisaErl/easyText/wiki/easyTextAlongPath#easytextalongpath---dokumentation-für-anwender) besteht aus zwei Elementen: die Buchstaben eines easyTextGlyph laufen an einem FreeCAD-Wire entlang, in etwa so wie die Text-Along-Pfad Funktion von Inkscape. 

<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextAlongPath_Detail.png">

### Features für Text-Objekte

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etTextRevolveIcon.svg"> easyTextRevolve
[easyTextRevolve](https://github.com/LisaErl/easyText/wiki/easyTextRevolve#easytextrevolve---dokumentation-für-anwender) erstellt ein Revolve aus einem easyTextGlyph. 
- inspiriert durch https://www.youtube.com/watch?v=jdfLeTEE4P8
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve.png">


