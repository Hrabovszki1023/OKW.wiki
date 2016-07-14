## `VerifyValue( "FN", "ExpVal" )`

Keyword verifies the text-content of a 
* no wildcards
* no 

### Parameter

| Parameter | Description  |
| ----------|:-------------|
| `FN`      | Functionalname of the GUI-Object|
| `ExpVal`  | Expected value|

### Reserved `ExpVal` Values

| Keyword                   | Description  |
| --------------------------|:-------------|
| `""` and `${IGNORE}`      | Don´t execute the keyword|
| `${EMPTY}`                | Expected value is empty or "" |
| `${_ENV_}`                | Expected value is empty or "" |
| `${_MEMKEY_}`             | OKW Parser substitutes with the Value memorized to Key "_MEMKEY_" |

###Example

 1. `EN.SelectWindow( "Login" )` - Set context to the Window `Login` with the ChildObject you want to verify.
 2. **`EN.VerifyValue( "User", "Zoltan" )`** - then Verify the GUI-Object with the `FN = "User"`
