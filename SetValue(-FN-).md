## `SetValue( FN, Val )`

Keyword sets the text-content of a GUI-Object to the given `Val`.

**Hint:** 

1. The existing value of the will be overwritten with the execution of SetValue().
2. SetValue does not simulate the keyboard. See: TypeKeys



### Parameter

| Parameter | Description                     |
| ----------|:--------------------------------|
| `FN`      | Functionalname of the GUI-Object|
| `Val`     | Value to be entered.            |

### Reserved `ExpVal` Values

| Keyword                   | Description                                                    |
| --------------------------|:---------------------------------------------------------------|
| `""` and `${IGNORE}`      | Don´t execute the keyword. (For data-driven testing)           |
| `${DELETE}`               | Delete the value of the GUI-object -  |
| `${_ENV_}`                | Set the value of GUI-object to value of given enviromentvar   |
| `${_MEMKEY_}`             | Set the value of GUI-object to the Value of memorized to Key "_MEMKEY_" |

##Examples

### Normal Usage
```java
EN.SelectWindow( "Login" )
  EN.SetValue( "User", "Zoltan" )
  EN.SetValue( "Password", "Secret!" )
  EN.ClickOn( "OK" )
```

### Ignoring SetValue
```java 
EN.SetValue( "name", "" )
EN.SetValue( "first name", "${IGNORE}" )
```