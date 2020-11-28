OpenKeyWord ist entstanden, um einen fertigen "Baukasten" für Testautomatisierungsprojekte anzubieten.
- Die Testautomatisierung kämpft die immer wieder mit den selben typischen technischen Probleme wie Objekt-Erkennung und Synchronisation und es wird jeweils eine individuelle mehr oder minder gute Lösung gebaut.

OKW liefert vordefinierte elementare technologieunabhängigen Interaktionen, wie Select, SetValue, TypeKey, VerifyValue.
Diese Interaktionen sind für HTML/Selenium GUI-Objekte bereits vollständig für die jeweiligen GUI-Objekt typen wie Textfelder, Buttons, Listen implementiert.

## Script-Synchronisation
Script-Ausführung und Anwendungsausführung laufen asynchron ab und müssen immer wieder synchronisiert werden:
So kann auf GUI Objekt beim Laden einer Seite nur geklickt werden, wenn im Browser das Objekt auch fertig aufgebaut existiert. D.h. das Script muss hier ggf. warten bis die WEB-Anwendung soweit ist, dass eine Interaktion (hier ein Klick) verarbeitet werden kann.

Neben der reinen Interaktion sind noch folgende Synchronisation sind berücksichtigt 
* Warten das ein GUI-Objekt existiert
* Warten das ein GUI-Objekt für einer Interaktion bereit ist
* Scrollen + Warten bis ein Objekt im sichtbaren Bereich erscheint
* bei Verify*-Interaktionen ggf. auf den Sollwert warten, wenn z.B. eine Datenbank-Transaktion länger dauert.
* setzten/wechseln des Fokus um trigger in andern Objekten auszulösen.

