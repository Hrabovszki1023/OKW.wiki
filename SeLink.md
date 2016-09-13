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
| KeyWord                     | Implemented   | Note        |
| ----------------------------|:-------------:| :---------- |
| ~~StartApp( AN )~~   | NO | |
| ~~StopApp( AN )~~  | NO | |

## User Activities

| KeyWord                     | Implemented   | Note        |
| ----------------------------|:-------------:| :---------- |
| [[ClickOn( FN )]]        | **YES** | |
| [[DoubleClickOn( FN )]]   | **YES** |  |
| [[SetFocus( FN )]]   | **YES** |  |
| [[SetValue( FN, Val )]]   | **YES** |  |
| ~~Select( FN, Val )~~         | NO |  |
| ~~SelectMenu( FN )~~  | NO | |
| ~~SelectMenu( FN, Val )~~  | NO | |
| [[TypeKey( FN, Val )]]   | **YES** |  |

## Window Specific Keywords
| KeyWord                     | Implemented   | Note        |
| ----------------------------|:-------------:| :---------- |
| ~~SelectWindow( FN )~~   | NO | SeLink not a window type |
| ~~Sequence( FN, SQN, SEQ_ID )~~  | NO | SeLink not a window type |

## Verifying, Memorizing, Logging Values
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

| KeyWord                     | Implemented   | Note        |
| ----------------------------|:-------------:| :---------- |
| [[VerifyExists( FN, ExpVal)]], <br/> [[MemorizeExists( FN, MemKey)]], <br/>[[LogExists( FN )]]   | **YES** |  |
| [[VerifyHasFocus( FN, ExpVal )]], <br/> [[MemorizeHasFocus( FN, MemKey)]], <br/> [[LogHasFocus( FN )]]   | **YES** |  |
| [[VerifyIsActive( FN, ExpVal )]], <br/>[[MemorizeIsActive( FN, MemKey)]], <br/>[[LogIsActive( FN )]]  | **YES** |  |
| [[VerifyCaption( FN, ExpVal )]], <br>[[VerifyCaptionWCM( FN, ExpVal )]], <br>[[VerifyCaptionREGX( FN, ExpVal )]], <br/>[[MemorizeCaption( FN, ExpVal )]], <br>[[LogCaption( FN, ExpVal )]] | **YES** | - The Caption is the Visible Text |
| [[VerifyLabel( FN, ExpVal )]], <br>[[VerifyLabelWCM( FN, ExpVal )]], <br>[[VerifyLabelREGX( FN, ExpVal )]], <br/>[[MemorizeLabel( FN, ExpVal )]], <br>[[LogLabel( FN, ExpVal )]] | **YES** | Must be binded with label-tag: `<label for="ID of InputField">Vorname:</label>` |
| [[VerifyTooltip( FN, ExpVal )]], <br>[[VerifyTooltipWCM( FN, ExpVal )]], <br>[[VerifyTooltipREGX( FN, ExpVal )]], <br/>[[MemorizeTooltip( FN, ExpVal )]], <br>[[LogTooltip( FN, ExpVal )]] | **YES** | |
| [[VerifyValue( FN, ExpVal )]], <br>[[VerifyValueWCM( FN, ExpVal )]], <br>[[VerifyValueREGX( FN, ExpVal )]], <br/>[[MemorizeValue( FN, ExpVal )]], <br>[[LogValue( FN, ExpVal )]] | **YES** | The Vaöue of SeLink is the attribute `href=""` |
