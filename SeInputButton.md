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

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>~~StartApp( AN )~~</tt> | NO | |
| <tt>~~StopApp( AN )~~</tt>  | NO | |

## User Activities

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| [[ClickOn( FN )]]        | **YES** | |
| [[DoubleClickOn( FN )]]   | **YES** |  |
| [[SetFocus( FN )]]   | **YES** |  |
| [[SetValue( FN, Val )]]   | **YES** |  |
| ~~Select( FN, Val )~~         | NO |  |
| ~~SelectMenu( FN )~~  | NO | |
| ~~SelectMenu( FN, Val )~~  | NO | |
| [[TypeKey( FN, Val )]]   | **YES** |  |

## Window Specific Keywords

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| ~~SelectWindow( FN )~~   | NO | SeInputText not a window type |
| ~~Sequence( FN, SQN, SEQ_ID )~~  | NO | SeInputText not a window type |

## Verifying, Memorizing, Logging Values
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

| KeyWord                         | Note        |
| --------------------------------| :---------- |
| [[VerifyExists( FN, ExpVal)]]   |  |
| [[MemorizeExists( FN, MemKey)]] |  |
| [[LogExists( FN )]]             |  |

| KeyWord                           | Note        |
| ----------------------------------| :---------- |
| [[VerifyHasFocus( FN, ExpVal )]]  |  |
| [[MemorizeHasFocus( FN, MemKey)]] |  |
| [[LogHasFocus( FN )]]             |  |

| KeyWord                           | Note        |
| ----------------------------------| :---------- |
| [[VerifyIsActive( FN, ExpVal )]]  |  |
| [[MemorizeIsActive( FN, MemKey)]] |  |
| [[LogIsActive( FN )]]             |  |

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| ~~VerifyCaption( FN, ExpVal )~~ |  |
| ~~VerifyCaptionWCM( FN, ExpVal )~~ |  |
| ~~VerifyCaptionREGX( FN, ExpVal )~~ |  |
| ~~MemorizeCaption( FN, ExpVal )~~ |  |
| ~~LogCaption( FN, ExpVal )~~ | What is a the Caption of a TextField? |

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| [[VerifyLabel( FN, ExpVal )]] |  |
| [[VerifyLabelWCM( FN, ExpVal )]] |  |
| [[VerifyLabelREGX( FN, ExpVal )]] |  |
| [[MemorizeLabel( FN, ExpVal )]] |  |
| [[LogLabel( FN, ExpVal )]] | Must be binded with label-tag: `<label for="ID of InputField">Vorname:</label>` |

| KeyWord                           | Note        |
| ----------------------------------| :---------- |
| [[VerifyTooltip( FN, ExpVal )]]   |  |
| [[VerifyTooltipWCM( FN, ExpVal )]] |  |
| [[VerifyTooltipREGX( FN, ExpVal )]] |  |
| [[MemorizeTooltip( FN, ExpVal )]] |  |
| [[LogTooltip( FN, ExpVal )]] |  |


| KeyWord                          | Note        |
| ---------------------------------| :---------- |
| [[VerifyValue( FN, ExpVal )]]    | |
| [[VerifyValueWCM( FN, ExpVal )]] | |
| [[VerifyValueREGX( FN, ExpVal )]]| |
| [[MemorizeValue( FN, ExpVal )]]  | |
| [[LogValue( FN, ExpVal )]]       | |


