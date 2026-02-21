<a name="english"></a>
# easyTextAlongPath - Documentation for users
Deutsche Version [below](#german)

<a name="German"></a>
# easyTextAlongPath - Dokumentation für Anwender
English version [above](#english)

# Beschreibung

Buchstaben eines Textes laufen an einem Wire entlang, in etwa so wie bei der Text-Along-Pfad Funktion von Inkscape.
<br/>
<br/>
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextAlongPath.png">  
<img src="https://github.com/LisaErl/easyText/blob/main/Images/easyTextAlongPath_Detail.png">  

## Voraussetzungen

für ein easyTextAlongPath-Objekt müssen zwei Objekte vorhanden sein:
- ein Wire-Objekt und
- ein easyTextGlyph-Objekt

Sind ein Wire- und ein easyTextGlyph-Objekt beim Aufruf der Funktion easyTextAlongPath bereits ausgewählt, werden diese übernommen, ansonsten können diese Objekte im Task Panel ausgewählt werden. Unter TextObject bzw. WireObject werden im Task Panel alle Wire- bzw. easyTextGlyph-Objekte zur Auswahl angeboten.

## Fehlermeldungen

Ist der ausgewählte Wire nicht lang genug für den ausgewählten Text, wird in der Report-View eine entsprechende Fehlermeldung angezeigt. 

## Positionierung des Textes auf dem Wire

Bei offenen Wires wird der Text immer in der Mitte des Wires zentriert, bei geschlossenen Wires kann der höchste bzw. niedrigste Punkt (jeweils Y-Richtung) des Wires als Mittelpunkt für den Text festgelegt werden.

## Abstand
Unter Distance kann ein gewünschter Abstand des Textes zum Pfad in Millimeter angegeben werden

## Vorschau

Eine Vorschau der aktuellen Einstellungen wird angezeigt, wenn man "show Preview" aktiviert.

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

