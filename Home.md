<a name="english"></a>
# easyText - Documentation for users
Deutsche Version [below](#german)

<a name="German"></a>
# easyText - Dokumentation für Anwender
English version [above](#english)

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

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etStringIcon.svg">  - easyTextString
easyTextString ist die richtige Auswahl zu Erstellung eines einfachen TextStrings, bei dem keine buchstabenbezogene weitere Verarbeitung stattfindet.

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etGlyphIcon.svg">  - easyTextGlyph
easyTextGlyph muss benutzt werden, wenn nach der Erstellung des Shapes eine buchstabenbezogene Verarbeitung stattfinden soll, beispielsweise durch Features von easyText zur Textdarstellung

Bei beiden Varianten können Text und Schriftart im [Task Panel](https://github.com/LisaErl/easyText/wiki/Task-Panel#easytext---task-panel-1) festgelegt werden oder im [Font-Dialog](https://github.com/LisaErl/easyText/wiki/2-Formatting). Im Font-Dialog kann die Schrift formatiert werden und der Text kann um Unicode-Zeichen ergänzt werden. Da die Bedienung von Task-Panel und Font-Dialog bei beiden Varianten weitgehend gleich ist, gibt es jeweils eine gemeinsame Beschreibung von [Task Panel](https://github.com/LisaErl/easyText/wiki/Task-Panel#easytext---task-panel-1) und [Font-Dialog](https://github.com/LisaErl/easyText/wiki/2-Formatting). 

### Features zur Textdarstellung

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etTextOnPathIcon.svg"> easyTextAlongPath
- besteht aus zwei Elementen: die Buchstaben eines easyTextGlyph laufen an einem FreeCAD-Wire entlang, in etwa so wie die Text-Along-Pfad Funktion von Inkscape.
Sind ein Wire und ein easyTextGlyph beim Aufruf der Funktion ausgewählt, werden diese übernommen, ansonsten können sie im TaskPanel ausgewählt werden.
Bei offenen Wires wird der Text immer in der Mitte des Wires zentriert, bei geschlossenen Wires kann der höchste bzw. niedrigste Punkt (jeweils Y-Richtung)

### Features für Text-Objekte

#### <img src="https://github.com/LisaErl/easyText/blob/main/Icons/etTextRevolveIcon.svg"> easyTextRevolve
- erstellt ein Revolve aus einem easyTextGlyph. Mit der Option "makeBase" kann eine Basisplatte erzeugt werden und damit ein komplettes Namensschild mit wenig Aufwand für den Bediener.
- inspiriert durch https://www.youtube.com/watch?v=jdfLeTEE4P8
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextRevolve.png">


