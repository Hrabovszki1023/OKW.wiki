# SeInputText

```html
<p>
   <label for="ID_Vorname">Vorname:</label>
   <input type="text" name="Vorname"
                      id="ID_Vorname"
                      title="Den Vornamen eingeben."
                      size="30"
                      maxlength="30">
</p>
```

# Reference
* [SELFHTML-Wiki input](https://wiki.selfhtml.org/wiki/Referenz:HTML/input)
* <tt>public class [SeInputText](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeInputText.java) extends [SeAnyWin](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeAnyWin.java)</tt>

## Application Specific Keywords
| KeyWord | Implement | Descripton or Reasen |
| -----------------|:-------------:| :---------- |
| ~~StartApp( AN )~~   | NO | |
| ~~StopApp( AN )~~  | NO | |

## User Activities

| KeyWord | Implement | Descripton or Reasen |
| -----------------------|:-------------:| :---------- |
| <tt>[[ClickOn( FN )]]</tt>     | **YES** | |
| <tt>[[DoubleClickOn( FN )]]</tt>   | **YES** |  |
| <tt>[[SetFocus( FN )]]</tt>   | **YES** |  |
| <tt>[[SetValue( FN, Val )]]</tt>   | **YES** |  |
| <tt>~~Select( FN, Val )~~</tt>         | NO |  |
| <tt>~~SelectMenu( FN )~~</tt>  | NO | |
| <tt>~~SelectMenu( FN, Val )~~</tt>  | NO | |
| <tt>[[TypeKey( FN, Val )]]</tt>   | **YES** |  |

## Window Specific Keywords
| OpenKeyWord | Implement | Descripton or Reasen |
| ----------|:-------------:| :---------- |
| ~~SelectWindow( FN )~~   | NO | [[SeInputText]] not a window type |
| ~~Sequence( FN, SQN, SEQ_ID )~~  | NO | [[SeInputText]] not a window type |

## Verifying, Memorizing, Logging Values
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

| OpenKeyWord(s) | Implement | Descripton or Reasen |
| ----------|:-------------:| :---------- |
| [[VerifyExists( FN, ExpVal)]], <br/> [[MemorizeExists( FN, MemKey)]], <br/>[[LogExists( FN )]]   | **YES** |  |
| [[VerifyHasFocus( FN, ExpVal )]], <br/> [[MemorizeHasFocus( FN, MemKey)]], <br/> [[LogHasFocus( FN )]]   | **YES** |  |
| [[VerifyIsActive( FN, ExpVal )]], <br/>[[MemorizeIsActive( FN, MemKey)]], <br/>[[LogIsActive( FN )]]  | YES |  |
| ~~VerifyCaption( FN, ExpVal )~~, <br>~~VerifyCaptionWCM( FN, ExpVal )~~, <br>~~VerifyCaptionREGX( FN, ExpVal )~~, <br/>~~MemorizeCaption( FN, ExpVal )~~, <br>~~LogCaption( FN, ExpVal )~~ | NO | - What is a the Caption of a TextField? |
| [[VerifyLabel( FN, ExpVal )]], <br>[[VerifyLabelWCM( FN, ExpVal )]], <br>[[VerifyLabelREGX( FN, ExpVal )]], <br/>[[MemorizeLabel( FN, ExpVal )]], <br>[[LogLabel( FN, ExpVal )]] | **YES** | Must be binded with label-tag: `<label for="ID of InputField">Vorname:</label>` |
| [[VerifyTooltip( FN, ExpVal )]], <br>[[VerifyTooltipWCM( FN, ExpVal )]], <br>[[VerifyTooltipREGX( FN, ExpVal )]], <br/>[[MemorizeTooltip( FN, ExpVal )]], <br>[[LogTooltip( FN, ExpVal )]] | **YES** | |
| [[VerifyValue( FN, ExpVal )]], <br>[[VerifyValueWCM( FN, ExpVal )]], <br>[[VerifyValueREGX( FN, ExpVal )]], <br/>[[MemorizeValue( FN, ExpVal )]], <br>[[LogValue( FN, ExpVal )]] | **YES** | |
