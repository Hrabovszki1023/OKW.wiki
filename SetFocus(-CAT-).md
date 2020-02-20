## `SetFocus( CAT )`

Keyword sets the focus to the GUI-Object with the Category name `CAT`.

### Parameter

### Correspondences

| Abstruction Level         | Expression                  |
| ------------------------: | :---------------------------|
| OKW                       | `SetFocus( CAT )`            |
| Gherkin++                 | `CAT (I): #FOCUS`         |
| Called GUI-Adapter Method | `IGUIChildwindow.Focus()` |

## Opponent

See: [[VerifyHasFocus( CAT, ExpVal )|VerifyHasFocus( CAT, ExpVal )]], [[LogHasFocus( CAT )|LogHasFocus( CAT )]]


##Examples

### Default Usage

```java
EN.SetFocus( "User" )
```

### Gherkin++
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