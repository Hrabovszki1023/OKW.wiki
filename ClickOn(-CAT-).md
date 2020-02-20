## `ClickOn( CAT )`

Keyword executes a _single left-click_ on the GUI-Object with the catagory name `CAT`.

### Parameter

| Parameter | Description  |
| ----------|:-------------|
| `CAT`     | Category name of GUI-Object|

### Correspondences

| Abstruction Level         | Expression                  |
| ------------------------: | :---------------------------|
| OKW                       | `ClickOn( CAT )`            |
| Gherkin++                 | `CAT (I): #PRESSED`         |
| Called GUI-Adapter Method | `IGUIChildwindow.ClickOn()` |

The Coresponding Option is

## Examples

### OKW

```java
EN.SelectWindow( "Login" )
  EN.SetValue( "User"... )
  EN.SetValue( "Password"... )
  EN.ClickOn( "OK" )
```

### Gherkin++
```
Categories:
Page : Login
User (I): John
Password (I): ahjelpdqQ
OK (A): #PRESSED

Acceptance Criteria:
WHEN Page IS Login AND 
     User IS John AND
 Password IS ahjelpdqQ AND
       OK IS #PRESSED
....
```

