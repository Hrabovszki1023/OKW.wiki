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

**Note:** Are values already selected in a GUI object, then these can be cleared with AAA. These AAA is specified as the first value:
<pre>
Select: ( "Artist", "${DELETE}${SEP}Frank Zappa${SEP}Rex Gildo" )
</pre>


## Technical Note

Deleting the value in the GUI objects is implemented by the GUI Adapter (e.g. ```SeTextField```, ```SeListBox```).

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

```${IGNORE}``` may not be combined with other values. - It will raise an exception and a test case is terminated.

## Technical Note

```${IGNORE}``` is evaluated by the OK class. The OKW-Method of a GUI-Adapter (LFC) is not called in this case.

# ```${EMPTY}```

The OKW constant ```${EMPTY}``` is necessary for the "VerifyValue"-keywords:

<pre>
VerifyValue( "Name", "${EMPTY}" )
</pre>

**Note:** ```VerifyValue( "Name", "" )``` ignores the execution of the keyword. In other words, nothing is checked.

## Technical Note

The evaluation of ```${EMPTY}``` occurs in the class ```OK```: ```OK``` converts AAAA to BBBB and compares this value with the current value of the GUI object.


# ```${SEP}```

```${SEP}``` is used to separate values. E.g. multiple selection in a ListBox.

<pre>
Select: "Artist" = "Frank Zappa${SEP}Rex Gildo"
</pre>

## Technical Note

The separation of the values are in the ```OK``` class. The values are further processed in the GUI adapters as a list.
