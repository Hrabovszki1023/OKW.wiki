## `ClickOn( CAT )`

Keyword executes a _single left-click_ on the GUI-Object with the catagory name `CAT`.

### Parameter

| Parameter | Description  |
| ----------|:-------------|
| `CAT`     | Category name of GUI-Object|

### Correspondences

| Abstraction Level         | Expression                  |
| ------------------------: | :---------------------------|
| OKW                       | `ClickOn( CAT )`            |
| Gherkin++ Category        | `CAT (A): #PRESSED`         |
| Gherkin++ AC              | `WHEN CAT IS #PRESSED`      |
| Called GUI-Adapter Method | `IGUIChildwindow.ClickOn()` |

## Examples

### OKW

```java
EN.SetValue( "User"... )
EN.SetValue( "Password"... )
EN.ClickOn( "OK" )
```

### <img src="https://user-images.githubusercontent.com/15831418/75094375-b47a8e80-558a-11ea-9959-41d2569c21e6.png" height="23">
```
Categories:
User (I): John
Password (I): ahjelpdqQ
OK (A): #PRESSED

Acceptance Criteria:
WHEN User IS John AND
 Password IS ahjelpdqQ
WHEN OK IS #PRESSED

```