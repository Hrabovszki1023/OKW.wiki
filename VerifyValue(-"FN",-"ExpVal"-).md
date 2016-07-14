## `VerifyValue( "FN", "ExpVal" )`

Keyword verifies the text-content of a 
* no wildcards
* no 

### Parameter

>
`FN` - Functionalname of the GUI-Object<br/>
`ExpVal` - Expected value

###Example

1. `EN.SelectWindow( "" )` - Set context to the Window with the ChildObject you want to verify<br/>
1. `EN.VerifyValue( "Name", "Zoltan" )` - then Verify the GUI-Object with the `FN = "Name"`
