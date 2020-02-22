## `VerifyHasFocus( CAT, ExpVal )`

Keyword verifies that the GUI object with the category name 'CAT' has the focus.

### Parameter

| Parameter | Description  |
| ----------|:-------------|
| `CAT`     | Category name of GUI-Object|
| `ExpVal`  | The Expected Value, Possible values: '"YES"', '"NO"', "${IGNORE}" or "" |

### Correspondences

| Abstraction Level         | Expression                      |
| ------------------------: | :-------------------------------|
| OKW                       | `VerifyHasFocus( CAT, ExpVal )` |
| Gherkin++ Category        | `CAT (O): #FOCUS YES`              |
| Gherkin++ AC              | `THEN CAT HAS #FOCUS YES`          |
| Called GUI-Adapter Method | `IGUIChildwindow.VerifyHasFocus()` |

## Opponent

See: [[SetFocus( CAT )|SetFocus( CAT )]],  [[LogHasFocus( CAT )|LogHasFocus( CAT )]]


## Examples

### OKW

```java
EN.SetValue( "User", "Peter" )
EN.SetFocus( "Password" )
EN.VerifyHasFocus( "PASSWORD", "YES" )
```

### <img src="https://user-images.githubusercontent.com/15831418/75094375-b47a8e80-558a-11ea-9959-41d2569c21e6.png" height="23">

```cucumber
Categories:
User (I): John
Password (IO): ahjelpdqQ; #FOCUS YES; #FOCUS NO
OK (A): #PRESSED

Acceptance Criteria:
WHEN User IS John AND
 Password HAS #FOCUS
THEN PASSWORD HAS #FOCUS

```