# easyText
## Einleitung
easyText ist eine Python-Workbench für FreeCAD, die eine einfachere Möglichkeit der Texterstellung bietet.

Hierfür wird die Fontverwaltung des Frameworks benutzt, auf dem FreeCAD aufbaut. Hierdurch kann auf alle installierten Fonts des Betriebssystems zugegriffen werden kann, ohne den physischen Speicherort der TTF-Datei des Fonts zu kennen.

## Installation
- Download ZIP from https://github.com/LisaErl/easyText --> Code --> Download ZIP
- Entpacke die heruntergeladene Datei
- Umbenennen des Ordners in easyText
- Kopieren dieses Ordners easyText in das FreeCAD-User-Mod-Verzeichnis:
  - On Linux it is usually `/home/username/.local/share/FreeCAD/`
  - On Windows it is `%APPDATA%\FreeCAD\Mod\` which is usually `C:\Users\username\Appdata\Roaming\FreeCAD\`
  - On macOS it is usually `/Users/username/Library/Preferences/FreeCAD/`

### Features zur Texterstellung

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etStringIcon.svg"> easyTextString
easyTextString ist eine einfache Umsetzung der von QPainterPath gelieferten Linien in Wires. Dies ist die schnellere Methode und es können als Formatierung auch ein durchgestrichener Text und Unterstreichung bzw. Überstreichung benutzt werden. Die einzelnen Elemente des PainterPath werden als Compound zusammengefasst dargestellt. 
Die Auswahl von Text und Fonts können im Taskpanel erfolgen oder im Font-Dialog, siehe separater Punkt.

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etGlyphIcon.svg"> easyTextGlyph
- der Text wird wieder als Compound dargestellt. Allerdings besteht das Compound aus Subshapes, die jeweils einem Buchstaben entsprechen und wieder aus einem oder auch mehreren Wires bestehen. Hierdurch können auch weitergehende Features auf Basis der einzelnen Buchstaben erstellt werden, beispielsweise easyTextAlongPath.
Die Auswahl von Text und Fonts können im Taskpanel erfolgen oder im Font-Dialog, siehe separater Punkt.

### Features zur Textdarstellung

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etTextOnPathIcon.svg"> easyTextAlongPath
- besteht aus zwei Elementen: die Buchstaben eines easyTextGlyph laufen an einem FreeCAD-Wire entlang, in etwa so wie die Text-Along-Pfad Funktion von Inkscape.
Sind ein Wire und ein easyTextGlyph beim Aufruf der Funktion ausgewählt, werden diese übernommen, ansonsten können sie im TaskPanel ausgewählt werden.
Bei offenen Wires wird der Text immer in der Mitte des Wires zentriert, bei geschlossenen Wires kann der höchste bzw. niedrigste Punkt (jeweils Y-Richtung)

### Features für Text-Objekte

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etTextRevolveIcon.svg"> easyTextRevolve
- erstellt ein Revolve aus einem easyTextGlyph. Mit der Option "makeBase" kann eine Basisplatte erzeugt werden und damit ein Namensschild erzeugt werden
- inspiriert durch https://www.youtube.com/watch?v=jdfLeTEE4P8
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve.png">


