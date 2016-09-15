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
| <tt>[[ClickOn( FN )]]</tt>           |             |
| <tt>[[DoubleClickOn( FN )]]</tt>     |             |
| <tt>[[SetFocus( FN )]]</tt>          |             |
| <tt>[[SetValue( FN, Val )]]</tt>     |             |
| <tt>~~Select( FN, Val )~~</tt>       |             |
| <tt>~~SelectMenu( FN )~~</tt>        |             |
| <tt>~~SelectMenu( FN, Val )~~</tt>   |             |
| <tt>[[TypeKey( FN, Val )]]</tt>      |             |

## Window Specific Keywords

| KeyWord                                  | Note        |
| -----------------------------------------| :---------- |
| <tt>~~SelectWindow( FN )~~</tt>          | SeInputButton is not a window type |
| <tt>~~Sequence( FN, SQN, SEQ_ID )~~</tt> | SeInputButton is not a window type |

## Verifying, Memorizing, Logging
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

### Exists Keywords

| KeyWord                         | Note        |
| --------------------------------| :---------- |
| <tt>[[VerifyExists( FN, ExpVal)]]</tt>   |  |
| <tt>[[MemorizeExists( FN, MemKey)]]</tt> |  |
| <tt>[[LogExists( FN )]]</tt>             |  |

### HasFocus Keywords

| KeyWord                           | Note        |
| ----------------------------------| :---------- |
| <tt>[[VerifyHasFocus( FN, ExpVal )]]</tt>  |  |
| <tt>[[MemorizeHasFocus( FN, MemKey)]]</tt> |  |
| <tt>[[LogHasFocus( FN )]]</tt>             |  |

### IsActive Keywords

| KeyWord                           | Note        |
| ----------------------------------| :---------- |
| <tt>[[VerifyIsActive( FN, ExpVal )]]</tt>  |  |
| <tt>[[MemorizeIsActive( FN, MemKey)]]</tt> |  |
| <tt>[[LogIsActive( FN )]]</tt>             |  |

### Caption Keywords

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>~~VerifyCaption( FN, ExpVal )~~</tt> |  |
| <tt>~~VerifyCaptionWCM( FN, ExpVal )~~</tt> |  |
| <tt>~~VerifyCaptionREGX( FN, ExpVal )~~</tt> |  |
| <tt>~~MemorizeCaption( FN, ExpVal )~~</tt> |  |
| <tt>~~LogCaption( FN, ExpVal )~~</tt> | What is a the Caption of a TextField? |

### Label Keywords

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>[[VerifyLabel( FN, ExpVal )]]</tt>     |  |
| <tt>[[VerifyLabelWCM( FN, ExpVal )]]</tt>  |  |
| <tt>[[VerifyLabelREGX( FN, ExpVal )]]</tt> |  |
| <tt>[[MemorizeLabel( FN, ExpVal )]]</tt>   |  |
| <tt>[[LogLabel( FN, ExpVal )]]</tt> | Must be binded with label-tag: `<label for="ID of InputField">Vorname:</label>` |

### Tooltip Keywords

| KeyWord                           | Note        |
| ----------------------------------| :---------- |
| <tt>[[VerifyTooltip( FN, ExpVal )]]</tt>     |  |
| <tt>[[VerifyTooltipWCM( FN, ExpVal )]]</tt>  |  |
| <tt>[[VerifyTooltipREGX( FN, ExpVal )]]</tt> |  |
| <tt>[[MemorizeTooltip( FN, ExpVal )]]</tt>   |  |
| <tt>[[LogTooltip( FN, ExpVal )]]</tt>        |  |

### Value Keywords

| KeyWord                          | Note        |
| ---------------------------------| :---------- |
| <tt>[[VerifyValue( FN, ExpVal )]]</tt>    | |
| <tt>[[VerifyValueWCM( FN, ExpVal )]]</tt> | |
| <tt>[[VerifyValueREGX( FN, ExpVal )]]</tt>| |
| <tt>[[MemorizeValue( FN, ExpVal )]]</tt>  | |
| <tt>[[LogValue( FN, ExpVal )]]</tt>       | |
