Welcome to the FG-PIC wiki!
# Grundlageninformation
* Piktogramme werden hier als PIC bezeichnet.
* Die PIC werden in bis zu 5 Stück als Gruppe zusammen gefasst
* Einzelne PIC dürfen mehrfach verwendet werden
* Es gibt für die verschiedenen Zustände der Schalter ein Piktogramm 
* Schalter können gesetzt werden d.h. eine Gruppe PIC gilt für alle Fahrzeuge
* Es gibt eine Datenstruktur, die festlegt welche PIC angezeigt wird.

## Verwendete Darstellungsmittel
OLED 128x23
> wird für 2x Tastentyp verwendet   
Aufgeteilt in 63x23 2x23 63x23 
die 2x23 ist eine Begrenzungslinie

OLED 126x64
> wird für einen Umschalttyp verwendet

# Funktionsbeschreibung
##Piktogramm Sortierung 
_Damit die Piktogramme (PIC) beim richtigen Schalter angezeigt werden, wird ein Ordnerstruktur benötigt. Die Ordnerstruktur wird in einer XML Datei abgelegt und so der Anwendersoftware zur Verfügung gestellt._
### Ordnerstruktur
1. Fahrzeugtyp

    1.1 Schalternummer

        1.1.1 Schalter nach dem Laden
        1.1.2 Schalter Stellung 1
        1.1.3 Schalter Stellung 2
        1.1.4 Schalter Stellung 3
        1.1.5 Schalter Stellung inaktiv

