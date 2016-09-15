# GUI-adapter SeLink

```html
<p>
  <label for="ID_Google">Label Google:</label>
  <a id="ID_Google" 
     href="http://www.google.de"
     title="Title: Google" name="Google_Link">Google...</a><br/>
    <label for="ID_Yahoo">Label Yahoo:</label>
  <a id="ID_Yahoo"  
     href="http://www.yahoo.de"
     title="Title: Yahoo"
     name="Yahoo_Link">Yahoo...</a><br/>
</p>
```

# Reference
* [SELFHTML-Wiki input](https://wiki.selfhtml.org/wiki/Referenz:HTML/input)
* <tt>public class [SeLink](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeLink.java) extends [SeAnyWin](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeAnyWin.java)</tt>

## Application Specific Keywords
| KeyWord                     | Note        |
| ----------------------------| :---------- |
| ~~StartApp( AN )~~          |             |
| ~~StopApp( AN )~~           |             |

## User Activities

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| [[ClickOn( FN )]]           |             |
| [[DoubleClickOn( FN )]]     |             |
| [[SetFocus( FN )]]          |             |
| [[SetValue( FN, Val )]]     |             |
| ~~Select( FN, Val )~~       |             |
| ~~SelectMenu( FN )~~        |             |
| ~~SelectMenu( FN, Val )~~   |             |
| [[TypeKey( FN, Val )]]      |             |


## Window Specific Keywords

| KeyWord                         | Note        |
| --------------------------------| :---------- |
| ~~SelectWindow( FN )~~          | SeLink is not a window type |
| ~~Sequence( FN, SQN, SEQ_ID )~~ | SeLink is not a window type |

## Verifying, Memorizing, Logging Values
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

###Exists

| KeyWord                                 | Note        |
| ----------------------------------------| :---------- |
| <tt>[[VerifyExists( FN, ExpVal)]]</tt>  |             |
| <tt>[[MemorizeExists( FN, MemKey)]]</tt>|             |
| <tt>[[LogExists( FN )]]</tt>            |             |

### HasFocus Keywords

| KeyWord                                   | Note        |
| ------------------------------------------| :---------- |
| <tt>[[VerifyHasFocus( FN, ExpVal )]]</tt> |             |
| <tt>[[MemorizeHasFocus( FN, MemKey)]]</tt>|             |
| <tt>[[LogHasFocus( FN )]]</tt>            |             |

### IsActive Keywords

| KeyWord                                   | Note        |
| ------------------------------------------| :---------- |
| <tt>[[VerifyIsActive( FN, ExpVal )]]</tt> |             |
| <tt>[[MemorizeIsActive( FN, MemKey)]]</tt>|             |
| <tt>[[LogIsActive( FN )]]</tt>            |             |

### Caption Keywords

| KeyWord                                     | Note        |
| --------------------------------------------| :---------- |
| <tt>[[VerifyCaption( FN, ExpVal )]]</tt>    |           |
| <tt>[[VerifyCaptionWCM( FN, ExpVal )]]</tt> |           |
| <tt>[[VerifyCaptionREGX( FN, ExpVal )]]</tt>|           |
| <tt>[[MemorizeCaption( FN, ExpVal )]]</tt>  |           |
| <tt>[[LogCaption( FN, ExpVal )]]</tt>       | - The Caption is the Visible Text |

### Label Keywords

| KeyWord                                   | Note        |
| ------------------------------------------| :---------- |
| <tt>[[VerifyLabel( FN, ExpVal )]]</tt>    |           |
| <tt>[[VerifyLabelWCM( FN, ExpVal )]]</tt> |           |
| <tt>[[VerifyLabelREGX( FN, ExpVal )]]</tt>|           |
| <tt>[[MemorizeLabel( FN, ExpVal )]]</tt>  |           |
| <tt>[[LogLabel( FN, ExpVal )]]</tt>       | label-tag: `<label for="ID of InputField">Vorname:</label>` |

### Tooltip Keywords

| KeyWord                                     | Note      |
| --------------------------------------------|:----------|
| <tt>[[VerifyTooltip( FN, ExpVal )]]</tt>    |           |
| <tt>[[VerifyTooltipWCM( FN, ExpVal )]]</tt> |           |
| <tt>[[VerifyTooltipREGX( FN, ExpVal )]]</tt>|           |
| <tt>[[MemorizeTooltip( FN, ExpVal )]]</tt>  |           |
| <tt>[[LogTooltip( FN, ExpVal )]]            |           |

### Value Keywords
>The Value of SeLink is the attribute `href=""` in `<a>`

| KeyWord                                   | Note      |
| ------------------------------------------|:----------|
| <tt>[[VerifyValue( FN, ExpVal )]]</tt>    |           |
| <tt>[[VerifyValueWCM( FN, ExpVal )]]</tt> |           |
| <tt>[[VerifyValueREGX( FN, ExpVal )]]</tt>|           |
| <tt>[[MemorizeValue( FN, ExpVal )]]</tt>  |           |
| <tt>[[LogValue( FN, ExpVal )]] </tt>      |           |
