## `ClickOn( FN )`

Keyword executes a `single left-click` on the GUI-Object with the functional name `FN`

### Parameter

| Parameter | Description  |
| ----------|:-------------|
| `FN`      | Functionalname of the GUI-Object|

##Examples

### Default Usage

```java
EN.SelectWindow( "Login" )
  EN.SetValue( "User"... )
  EN.SetValue( "Password"... )
  EN.ClickOn( "OK" )
```