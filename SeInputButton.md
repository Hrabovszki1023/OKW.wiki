# GUI-adapter SeInputButton

```html
    <label for="ID_Botton_1">Label für Button1: </label>
    <input type="button"
           id="ID_Botton_1"
           name="Button 1"
           title="Button 1 Tooltip/title"
           value="Button 1"
           onclick="this.form.textfeld.value='Button 1 und rückwärts seltsam geschrieben ich bin.'">
```

# Reference
* [SELFHTML-Wiki input](https://wiki.selfhtml.org/wiki/Referenz:HTML/input)
* public class [SeInputButton](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeInputButton.java) extends [SeAnyWin](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeAnyWin.java)

| KeyWord                     | Implemented   | Note        |
| ----------------------------|:-------------:| :---------- |
| <tt>~~StartApp( AN )~~</tt> | NO | |
| <tt>~~StopApp( AN )~~</tt>  | NO | |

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
| ~~SelectWindow( FN )~~   | NO | SeInputText not a window type |
| ~~Sequence( FN, SQN, SEQ_ID )~~  | NO | SeInputText not a window type |

## Verifying, Memorizing, Logging Values
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

| KeyWord                     | Implemented   | Note        |
| ----------------------------|:-------------:| :---------- |
| [[VerifyExists( FN, ExpVal)]], <br/> [[MemorizeExists( FN, MemKey)]], <br/>[[LogExists( FN )]]   | **YES** |  |
| [[VerifyHasFocus( FN, ExpVal )]], <br/> [[MemorizeHasFocus( FN, MemKey)]], <br/> [[LogHasFocus( FN )]]   | **YES** |  |
| [[VerifyIsActive( FN, ExpVal )]], <br/>[[MemorizeIsActive( FN, MemKey)]], <br/>[[LogIsActive( FN )]]  | **YES** |  |
| ~~VerifyCaption( FN, ExpVal )~~, <br>~~VerifyCaptionWCM( FN, ExpVal )~~, <br>~~VerifyCaptionREGX( FN, ExpVal )~~, <br/>~~MemorizeCaption( FN, ExpVal )~~, <br>~~LogCaption( FN, ExpVal )~~ | NO | - What is a the Caption of a TextField? |
| [[VerifyLabel( FN, ExpVal )]], <br>[[VerifyLabelWCM( FN, ExpVal )]], <br>[[VerifyLabelREGX( FN, ExpVal )]], <br/>[[MemorizeLabel( FN, ExpVal )]], <br>[[LogLabel( FN, ExpVal )]] | **YES** | Must be binded with label-tag: `<label for="ID of InputField">Vorname:</label>` |
| [[VerifyTooltip( FN, ExpVal )]], <br>[[VerifyTooltipWCM( FN, ExpVal )]], <br>[[VerifyTooltipREGX( FN, ExpVal )]], <br/>[[MemorizeTooltip( FN, ExpVal )]], <br>[[LogTooltip( FN, ExpVal )]] | **YES** | |
| [[VerifyValue( FN, ExpVal )]], <br>[[VerifyValueWCM( FN, ExpVal )]], <br>[[VerifyValueREGX( FN, ExpVal )]], <br/>[[MemorizeValue( FN, ExpVal )]], <br>[[LogValue( FN, ExpVal )]] | **YES** | |


