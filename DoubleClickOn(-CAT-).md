## `DoubleClickOn( CAT )`

Keyword executes a _double left-click_ on the GUI-Object with the functional name `FN`.

### Parameter

| Parameter | Description  |
| ----------|:-------------|
| `CAT`      | Category name of the GUI-Object|

### Correspondences

| Abstruction Level         | Expression                  |
| ------------------------: | :---------------------------|
| OKW                       | `DoubleClickOn( CAT )`      |
| Gherkin++                 | _not implemented now_       |
| Called GUI-Adapter Method | `IGUIChildwindow.DoubleClickOn()` |

## Examples

### Default Usage

### OKW

```java
EN.SelectWindow( "Login" )
EN.DoubleClickOn( "User" )
```
