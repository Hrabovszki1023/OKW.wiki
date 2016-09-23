## `Select( FN, Val )`

Keyword selects the given values of a GUI-Object. 
Select is mostly Used with List-Objects to slect one or more possible options.

**Hint:** 
1. If there is an allready selcted option, then the select-keyword will _add_ the given values to current sekection. 
To delete the current select first use `${INPUT}` as first value.
2. Select does not simulate the keyboardinput. See: TypeKeys



### Parameter

| Parameter | Description                     |
| ----------|:--------------------------------|
| `FN`      | Functionalname of the GUI-Object|
| `Val`     | Value to be entered.            |

### Reserved `Val` Values

| ```Val```                 | Description                                                    |
| --------------------------|:---------------------------------------------------------------|
| `""` and `${IGNORE}`      | Don´t execute the keyword! (For data-driven testing).<br/>[See List of OKW Constants...](https://github.com/Hrabovszki1023/OKW/wiki/List-of-OKW-Constants#ignore)          |
| `${DELETE}`               | Delete the value of the GUI-object.<br/>[See List of OKW Constants...](https://github.com/Hrabovszki1023/OKW/wiki/List-of-OKW-Constants#delete)  |
| `${_ENV_}`                | Set the value of GUI-object to value of given enviromentvar `_ENV_`    |
| `${_MEMKEY_}`             | Set the value of GUI-object to the memorized value with `_MEMKEY_` Key.|

##Examples

### Normal Usage
Add one value to the current selection:

```java
EN.SelectWindow( "Select" )
EN.SetValue( "Artist", "Frank Zappa" )
```

### Normal Usage With Multiple Values
Add three values to the current selection:

```java
EN.SelectWindow( "Select" )
EN.SetValue( "Artist", "Frank Zappa${SEP}Michael Jackson${SEP}Patti Smith" )
```

### Normal Usage With Multiple Values
Delete the Current Selction and add three values to the current selection:

```java
EN.SelectWindow( "Select" )
EN.SetValue( "Artist", "${DELETE}Frank Zappa${SEP}Michael Jackson${SEP}Patti Smith" )
```


### Delete the Value of a GUI-Object
```java
EN.SelectWindow( "Login" )
  EN.SetValue( "User", "${DELETE}" )
  EN.SetValue( "Password", "${DELETE}" )
  EN.ClickOn( "OK" )
```

### Ignoring SetValue
```java 
EN.SetValue( "name", "" )
EN.SetValue( "first name", "${IGNORE}" )
```