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

## Examples

### OKW

```java
EN.SetValue( "User"... )
EN.SetValue( "Password"... )
EN.ClickOn( "OK" )
```

### ![harmony-logo-black](https://user-images.githubusercontent.com/15831418/75094065-d292bf80-5587-11ea-9a32-595b8c45438b.png?v=4&s=200)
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