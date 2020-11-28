Wenn 


OKW Definierte elementare technologieunabhängigen Interaktion.
Interaktionen sind für HTML/Selenium GUI-Objekte implementiert.

Folgende Synchronisation sind berücksichtigt 
* Warten das ein GUI-Objekt existiert
* Warten das ein GUI-Objekt für einer Interaktion bereit ist
* Scrollen + Warten bis ein Objekt im sichtbaren Bereich erscheint
* bei Verify*-Interaktionen ggf. auf den Sollwert warten, wenn z.B. eine Datenbank-Transaktion länger dauert.

Script-Synchronisation: Script-Ausführung und Anwendungsausführung laufen asynchron ab und müssen immer wieder synchronisiert werden:
So kann auf GUI Objekt beim Laden einer Seite nur geklickt werden, wenn im Browser das Objekt auch fertig aufgebaut Existiert. D.h. das Script muss hier ggf. warten bis die WEB-Anwendung soweit ist das einer Interaktion (hier ein Klick) verarbeitet werden kann.