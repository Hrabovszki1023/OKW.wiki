## `VerifyValue( "FN", "ExpVal" )`

Keyword verifies the text-content of a 
* no wildcards
* no 

### Parameter

| Parameter | Description   |
| ----------|:-------------:|
| `FN`      | Functionalname of the GUI-Object|
| `ExpVal`  | Expected value||

###Example

 1. `EN.SelectWindow( "Login" )` - Set context to the Window `Login` with the ChildObject you want to verify.
 2. **`EN.VerifyValue( "User", "Zoltan" )`** - then Verify the GUI-Object with the `FN = "User"`
