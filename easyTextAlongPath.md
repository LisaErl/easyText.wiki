# Beschreibung
Buchstaben eines Textes laufen an einem Wire entlang, in etwa so wie bei der Text-Along-Pfad Funktion von Inkscape

## Bestandteile
ein easyTextAlongPath-Objekt wird aus zwei Objekten erstellt:
- ein Wire-Objekt und
- ein easyTextGlyph-Objekt

besteht aus zwei Elementen: die Buchstaben eines easyTextGlyph laufen an einem FreeCAD-Wire entlang, in etwa so wie die Text-Along-Pfad Funktion von Inkscape. Sind ein Wire und ein easyTextGlyph beim Aufruf der Funktion ausgewählt, werden diese übernommen, ansonsten können sie im TaskPanel ausgewählt werden. Bei offenen Wires wird der Text immer in der Mitte des Wires zentriert, bei geschlossenen Wires kann der höchste bzw. niedrigste Punkt (jeweils Y-Richtung)