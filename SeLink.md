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

| KeyWord                                 | Note        |
| ----------------------------------------| :---------- |
| <tt>[[VerifyExists( FN, ExpVal)]]</tt>  |             |
| <tt>[[MemorizeExists( FN, MemKey)]]</tt>|             |
| <tt>[[LogExists( FN )]]</tt>            |             |

| KeyWord                                 | Note        |
| ----------------------------------------| :---------- |
| <tt>[[VerifyHasFocus( FN, ExpVal )]]</tt>|             |
| <tt>[[MemorizeHasFocus( FN, MemKey)]]</tt>|             |
| <tt>[[LogHasFocus( FN )]]</tt>|             |

| KeyWord                                 | Note        |
| ----------------------------------------| :---------- |
| <tt>[[VerifyIsActive( FN, ExpVal )]]</tt>|             |
| <tt>[[MemorizeIsActive( FN, MemKey)]]</tt>|             |
| <tt>[[LogIsActive( FN )]]</tt>          |             |

| KeyWord                                 | Note        |
| ----------------------------------------| :---------- |
| <tt>| [[VerifyCaption( FN, ExpVal )]], <br>[[VerifyCaptionWCM( FN, ExpVal )]], <br>[[VerifyCaptionREGX( FN, ExpVal )]], <br/>[[MemorizeCaption( FN, ExpVal )]], <br>[[LogCaption( FN, ExpVal )]] | **YES** | - The Caption is the Visible Text |

| KeyWord                                 | Note        |
| ----------------------------------------| :---------- |
| <tt>| [[VerifyLabel( FN, ExpVal )]], <br>[[VerifyLabelWCM( FN, ExpVal )]], <br>[[VerifyLabelREGX( FN, ExpVal )]], <br/>[[MemorizeLabel( FN, ExpVal )]], <br>[[LogLabel( FN, ExpVal )]] | **YES** | Must be binded with label-tag: `<label for="ID of InputField">Vorname:</label>` |

| KeyWord                                 | Note        |
| ----------------------------------------| :---------- |
| <tt>| [[VerifyTooltip( FN, ExpVal )]], <br>[[VerifyTooltipWCM( FN, ExpVal )]], <br>[[VerifyTooltipREGX( FN, ExpVal )]], <br/>[[MemorizeTooltip( FN, ExpVal )]], <br>[[LogTooltip( FN, ExpVal )]] | **YES** | |

| KeyWord                                 | Note        |
| ----------------------------------------| :---------- |
| <tt>| [[VerifyValue( FN, ExpVal )]], <br>[[VerifyValueWCM( FN, ExpVal )]], <br>[[VerifyValueREGX( FN, ExpVal )]], <br/>[[MemorizeValue( FN, ExpVal )]], <br>[[LogValue( FN, ExpVal )]] | **YES** | The Vaöue of SeLink is the attribute `href=""` |
