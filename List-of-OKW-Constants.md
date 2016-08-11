The following OKW constants are reserved.

| OKW constants  | Description  |
| ---------------|:-------------|
| ```${DELETE}```       | Clears the contents of a GUI object. Example: ```TypeKey( "Name", "${DELETE}" )``` |

* ```${DELETE}``` - Clears the contents of a GUI object. Example: ```TypeKey( "Name", "${DELETE}" )```
* ```${IGNORE}``` - Step over the Keyword (```TypeKey( "Name" = "${IGNORE}")```)
* ```${EMPTY}``` - für PrüfeWert: Das Objekt ist "leer" enthält also keinen/e Wert/e (= ""): 
                 Anmerkung: Prüfen ob ein "Leer-Auswahl" bei ComboBox und DropDownList notwendig ist. 
* ```${SEP}``` - delimiter for values,
* ```${VSEP}```, ```${HSEP}``` delimiter for tables

# ```${DELETE}```

Daten des GUI Objektes wird gelöscht. Wenn ein Wert im Objekt eingetragen ist, dann ist anschließend kein Wert im Objekt enthalten.

<pre>
EN.TypeKey( "Name", "${DELETE}" )
</pre>

Wenn mehrere Werte an ein GUI-Objekt übergeben werden sollen, dann 
werden ```${DELETE}``` der erste Wert sein.
<pre>
Select: ( "Artist", "${DELETE}" )
Select: ( "Artist", "Frank Zappa${SEP}Rex Gildo" )
</pre>


## Technische Anmerkung

Das Löschen selbst wird von der GUI-Klasse (z.B. ```SeTextField```, ```SeListBox```) umgesetzt.

Wenn ein GUI-Element das Löschen nicht ermöglicht, z.B. Auswahlliste besitzt nicht den Zustand ```${EMPTY}``` dann ist die Verwendung nicht möglich, 
bzw. wird vom GUI-Objekt nicht umgesetzt.


# ```${IGNORE}```

Das SchlüsselWort wird nicht ausgeführt. Die OKW-Konstante ist wichtig bei wiederverwendbaren Sequenzen, dadurch können bei datengetriebenen Tests die Aktivitäten der Schlüsselwörter abgeschaltet werden.

<pre>
Select ( "Artist", "${IGNORE}"
</pre>

Diese OKW-Konstante ist gleichwertig mit ```""```. 
D.h. das folgende Beispiel ist gleichwertig mit dem vorherigen Beispiel.

<pre>
Select ( "Künstler",  "" )
</pre>

${IGNORIEREN} darf nicht mit anderen Werten kombiniert werde. - es wird eine Exception ausgelöst und ein Testlauf beendet.

## Technische Anmerkung

Das ```${IGNORE}``` selbst wird von der Methoden der Klasse OK umgesetzt. Das auslösen der Exception erfolgt von den GUI-Adapterklassen.

# ```${EMPTY}```

Bei Prüfe Wert ist diese angezeigt/notwendig : 

<pre>
Verify Value( "Name", "${EMPTY}" )
</pre>

Hinweis: ```PrüfeWert( "Name", "${LEER}" )``` Ignoriert die Ausführung des Schlüsselwortes. D.h. Es wird kein Wert geprüft.

## Technische Anmerkung

Die Verwendung erfolgt in der Klasse OK. Hier wird ```${EMPTY}``` nach ```""``` umgesetzt und mit dem aktuellen Wert des Objektes verglichen.


# ```${SEP}```

Für Trennung der Werte in einem Objekt, z.B. Mehrfach-Auswahl in einer ListBox.

<pre>
WähleAus: "Künstler" = "Heino${SEP}Rex Gildo"
</pre>

## Technische Anmerkung

Die Trennung der Werte erfolgt in der Klasse OK. Die Werte werde in den GUI-Objekten als Liste weiterverarbeitet.
