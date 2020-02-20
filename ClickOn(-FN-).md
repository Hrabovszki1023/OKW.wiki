## `ClickOn( FN )`

Keyword executes a _single left-click_ on the GUI-Object with the functional name `FN`.

### Parameter

| Parameter | Description  |
| ----------|:-------------|
| `CAT`     | Category name of GUI-Object|

### Harmony´s Gherkin++ option

| Parameter | Description  |
| ----------|:-------------|
| `#PRESSED`|    |


The Coresponding Option is

## Examples

### OKW Default Usage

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

