## `VerifyValue( "FN", "WCM", "ExpVal" )`

Keyword verifies the text-content of a GUI-Object

* wildcards - yes
* ~~regular expression~~ - no

### Parameter

| Parameter   | Description  |
| ------------|:-------------|
| `FN`        | Functionalname of the GUI-Object|
| `MatchType` | For wildcard-match set this option to `"WCM"`<br/> See also [[REGX|https://github.com/Hrabovszki1023/OKW/wiki/VerifyValue%28-%22FN%22,-%22REGX%22,-%22ExpVal%22-%29]]  |
| `ExpVal`    | Expected value. Wildcards are possible.|

### Reserved `ExpVal` Values

| Keyword                   | Description  |
| --------------------------|:-------------|
| `""` and `${IGNORE}`      | Don´t execute the keyword. Interesting for data-driven testing |
| `${EMPTY}`                | The Expected value is empty or "" |
| `${_ENV_}`                | Expected value is empty or "" |
| `${_MEMKEY_}`             | OKW Parser substitutes with the Value memorized to Key "_MEMKEY_" |

### Wildcards

| Wildcard | Description  |
| ---------|:-------------|
| `?`      | Masks exact one character. |
| `*`      | Masks 0-n character. |
| `#`      | Masks exact one numeric character [0-9]. |


##Examples

### Exact match

 1. `EN.SelectWindow( "Login" )` - Set context to the Window `Login` with the ChildObject you want to verify.
 2. **`EN.VerifyValue( "User", "WCM", "Zoltan" )`** - then Verify the GUI-Object with the `FN = "User"` matches exact to the given expected value.

### Wildcard match

`EN.SelectWindow( "Login" )` - Set context to the Window `Login` with the ChildObject you want to verify.

**`EN.VerifyValue( "User", "WCM", "?oltan" )`** - True with: `Zoltan`, `ooltan` Fail with `oltan`, `oltan` and `oltann`
**`EN.VerifyValue( "User", "WCM", "*ltan" )`** - True with: `Zoltan`, `ooltan` Fail with `tan`, `oltann


### Verify an Empty GUI-object

1. **`EN.VerifyValue( "User", "WCM", "${EMPTY}" )`** - Verifies that `User` is empty (= "") 


### Ignore VerifyValue(...)
There are two ways to ignore a Keyword: Set the Parameter `ExpVal` = `"${IGNORE}"` or simply `""` 

 1. `EN.SelectWindow( "Login" )`
 2. **`EN.VerifyValue( "User", "WCM", "" )`** - Don´t Verify the GUI-Object `FN = "User"`

### Enviroment Variables
On Windowssystems the Enviromentvar ´USERNAME` returns the name of the user who is currently logged on.
OKW resolves the Enviroment var `${USERNAME}` to currently logged on username and uses this as expected value (ExpVal). 

 1. `EN.SelectWindow( "Login" )`
 2. **`EN.VerifyValue( "User", "${USERNAME}" )`** - Don´t Verify the GUI-Object `FN = "User"`

## Late Bound Function Call

| Keyword                        |<->| Called GUI-Adapter Method  |
| ------------------------------:|---|:---------------------------|
| `EN.VerifyValue( FN, ExpVal )` |<->| `public ArrayList<String> VerifyValue( )` |
