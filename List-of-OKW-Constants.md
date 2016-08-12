The following OKW constants are reserved.

| OKW constants      | Description  |
| -------------------|:-------------|
| [[${DELETE}|List-of-OKW-Constants#delete]] | Clears the contents of a GUI object.|
| [[${IGNORE}|List-of-OKW-Constants#ignore]] | Ignore or Step over the keyword.|
| [[${EMPTY} |List-of-OKW-Constants#empty]]  | The object is "empty". |
| [[${SEP}   |List-of-OKW-Constants#sep]]    | Delimiter for values. |  
| [[${VSEP}, ${HSEP}|List-of-OKW-Constants#vsep]] | Delimiter for tables. | 

# ```${DELETE}```

The value of the GUI object will be deleted/cleared.

<pre>
TypeKey( "Name", "${DELETE}" )
</pre>

Wenn mehrere Werte an ein GUI-Objekt übergeben werden sollen, dann 
werden ```${DELETE}``` der erste Wert sein.
<pre>
Select: ( "Artist", "${DELETE}" )
Select: ( "Artist", "Frank Zappa${SEP}Rex Gildo" )
</pre>


## Technical Note

Das Löschen selbst wird von der GUI-Klasse (z.B. ```SeTextField```, ```SeListBox```) umgesetzt.

Wenn ein GUI-Element das Löschen nicht ermöglicht, z.B. Auswahlliste besitzt nicht den Zustand ```${EMPTY}``` dann ist die Verwendung nicht möglich, 
bzw. wird vom GUI-Objekt nicht umgesetzt.


# ```${IGNORE}```

A OKW-keyword is skipped when ```${IGNORE}``` is entered as a value. This constant is important when re-usable sequences. With this, the activities of the OKW-keywords can be turned off in data-driven test.

<pre>
Select ( "Artist", "${IGNORE}" )
TypeKey ( "Artist", "${IGNORE}" )
VerifyValue ( "Artist", "${IGNORE}" )
</pre>

**Important:** ```""``` (empty string) is equivalent to ```${IGNORE}```.
The following example is equivalent to the previous example.

<pre>
Select ( "Artist", "" )
TypeKey ( "Artist", "" )
VerifyValue ( "Artist", "" )
</pre>

${IGNORIEREN} darf nicht mit anderen Werten kombiniert werde. - es wird eine Exception ausgelöst und ein Testlauf beendet.

## Technical Note

Das ```${IGNORE}``` selbst wird von der Methoden der Klasse OK umgesetzt. Das auslösen der Exception erfolgt von den GUI-Adapterklassen.

# ```${EMPTY}```

Bei Prüfe Wert ist diese angezeigt/notwendig : 

<pre>
VerifyValue( "Name", "${EMPTY}" )
</pre>

**Note:** ```VerifyValue( "Name", "" )``` ignores the execution of the keyword. In other words, nothing is checked.

## Technical Note

Die Auswertung erfolgt in der Klasse ```OK```. Hier wird ```${EMPTY}``` nach ```""``` umgesetzt und mit dem aktuellen Wert des Objektes verglichen.


# ```${SEP}```

```${SEP}``` is used to separate values. E.g. multiple selection in a ListBox.

<pre>
Select: "Artist" = "Frank Zappa${SEP}Rex Gildo"
</pre>

## Technische Anmerkung

Die Trennung der Werte erfolgt in der Klasse ```OK```. Die Werte werde in den GUI-Objekten als Liste weiterverarbeitet.
