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
* <tt>public class [SeCheckBox](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeInputCheckbox.java)</tt>

## Application Specific Keywords

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>~~StartApp( AN )~~</tt> | |
| <tt>~~StopApp( AN )~~</tt>  | |

## User Activities

| KeyWord                     | Note        |
| ----------------------------------| :---------- |
| <tt>[[ClickOn( FN )]]</tt>        |  |
| <tt>[[DoubleClickOn( FN )]]</tt>  |  |
| <tt>[[SetFocus( FN )]]</tt>       |  |
| <tt>[[SetValue( FN, Val )]]</tt>  |  |
| <tt>~~Select( FN, Val )~~</tt>    |  |
| <tt>~~SelectMenu( FN )~~</tt>     |  |
| <tt>~~SelectMenu( FN, Val )~~</tt> |  |
| <tt>[[TypeKey( FN, Val )]]</tt>   |  |

## Window Specific Keywords
| KeyWord                           | Note        |
| ----------------------------------| :---------- |
| <tt>~~SelectWindow( FN )~~</tt>   | [[SeInputCheckbox]] is not a window type |
| <tt>~~Sequence( FN, SQN, SEQ_ID )~~</tt> | [[SeInputCheckbox]] is not a window type |

## Verifying, Memorizing, Logging Values
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>[[VerifyExists( FN, ExpVal)]]</tt>, <br/> <tt>[[MemorizeExists( FN, MemKey)]]</tt>, <br/><tt>[[LogExists( FN )]]</tt>   |  |

| KeyWord                                     | Note        |
| --------------------------------------------| :---------- |
| <tt>[[VerifyHasFocus( FN, ExpVal )]]</tt>   |  |
| <tt>[[MemorizeHasFocus( FN, MemKey)]]</tt>  |  |
| <tt>[[LogHasFocus( FN )]]</tt>              |  |

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>[[VerifyIsActive( FN, ExpVal )]]</tt>, <br/><tt>[[MemorizeIsActive( FN, MemKey)]]</tt>, <br/><tt>[[LogIsActive( FN )]]</tt>  |  |

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>~~VerifyCaption( FN, ExpVal )~~</tt>, <br><tt>~~VerifyCaptionWCM( FN, ExpVal )~~</tt>, <br><tt>~~VerifyCaptionREGX( FN, ExpVal )~~</tt>, <br/><tt>~~MemorizeCaption( FN, ExpVal )~~</tt>, <br><tt>~~LogCaption( FN, ExpVal )~~</tt> | - What is a the Caption of a TextField? |
| <tt>[[VerifyLabel( FN, ExpVal )]]</tt>, <br><tt>[[VerifyLabelWCM( FN, ExpVal )]]</tt>, <br><tt>[[VerifyLabelREGX( FN, ExpVal )]]</tt>, <br/><tt>[[MemorizeLabel( FN, ExpVal )]]</tt>, <br><tt>[[LogLabel( FN, ExpVal )]]</tt> | Must be binded with label-tag:<br/>`<label for="ID of InputField">Vorname:</label>` |
| <tt>[[VerifyTooltip( FN, ExpVal )]]</tt>, <br><tt>[[VerifyTooltipWCM( FN, ExpVal )]]</tt>, <br><tt>[[VerifyTooltipREGX( FN, ExpVal )]]</tt>, <br/><tt>[[MemorizeTooltip( FN, ExpVal )]]</tt>, <br><tt>[[LogTooltip( FN, ExpVal )]]</tt> | |
| <tt>[[VerifyValue( FN, ExpVal )]]</tt>, <br><tt>~~VerifyValueWCM( FN, ExpVal )~~</tt>, <br><tt>~~VerifyValueREGX( FN, ExpVal )~~</tt>, <br/><tt>[[MemorizeValue( FN, ExpVal )]]</tt>, <br><tt>[[LogValue( FN, ExpVal )]]</tt> | |