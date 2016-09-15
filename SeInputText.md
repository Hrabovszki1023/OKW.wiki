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

| KeyWord                     | Note        |
| ----------------------------|:----------- |
| <tt>~~StartApp( AN )~~</tt> | NO |
| <tt>~~StopApp( AN )~~</tt>  | NO |

## User Activities

| KeyWord                           | Note        |
| ----------------------------------|:----------- |
| <tt>[[ClickOn( FN )]]</tt>        |  |
| <tt>[[DoubleClickOn( FN )]]</tt>  |  |
| <tt>[[SetFocus( FN )]]</tt>       |  |
| <tt>[[SetValue( FN, Val )]]</tt>  |  |
| <tt>~~Select( FN, Val )~~</tt>    |  |
| <tt>~~SelectMenu( FN )~~</tt>     |  |
| <tt>~~SelectMenu( FN, Val )~~</tt>|  |
| <tt>[[TypeKey( FN, Val )]]</tt>   |  |

## Window Specific Keywords

| KeyWord                                  | Note        |
| -----------------------------------------|:----------- |
| <tt>~~SelectWindow( FN )~~</tt>          | [[SeInputText]] is not a window type |
| <tt>~~Sequence( FN, SQN, SEQ_ID )~~</tt> | [[SeInputText]] is not a window type |


## Verifying, Memorizing, Logging Values
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

| KeyWord                     | Implemented   | Note        |
| ----------------------------|:-------------:| :---------- |
| <tt>[[VerifyExists( FN, ExpVal)]]</tt>, <br/> <tt>[[MemorizeExists( FN, MemKey)]]</tt>, <br/><tt>[[LogExists( FN )]]</tt>   | **YES** |  |
| <tt>[[VerifyHasFocus( FN, ExpVal )]]</tt>, <br/><tt>[[MemorizeHasFocus( FN, MemKey)]]</tt>, <br/><tt>[[LogHasFocus( FN )]]</tt>   | **YES** |  |
| <tt>[[VerifyIsActive( FN, ExpVal )]]</tt>, <br/><tt>[[MemorizeIsActive( FN, MemKey)]]</tt>, <br/><tt>[[LogIsActive( FN )]]</tt>  | YES |  |
| <tt>~~VerifyCaption( FN, ExpVal )~~</tt>, <br><tt>~~VerifyCaptionWCM( FN, ExpVal )~~</tt>, <br><tt>~~VerifyCaptionREGX( FN, ExpVal )~~</tt>, <br/><tt>~~MemorizeCaption( FN, ExpVal )~~</tt>, <br><tt>~~LogCaption( FN, ExpVal )~~</tt> | NO | - What is a the Caption of a TextField? |
| <tt>[[VerifyLabel( FN, ExpVal )]]</tt>, <br><tt>[[VerifyLabelWCM( FN, ExpVal )]]</tt>, <br><tt>[[VerifyLabelREGX( FN, ExpVal )]]</tt>, <br/><tt>[[MemorizeLabel( FN, ExpVal )]]</tt>, <br><tt>[[LogLabel( FN, ExpVal )]]</tt> | **YES** | Must be binded with label-tag:<br/>`<label for="ID of InputField">Vorname:</label>` |
| <tt>[[VerifyTooltip( FN, ExpVal )]]</tt>, <br><tt>[[VerifyTooltipWCM( FN, ExpVal )]]</tt>, <br><tt>[[VerifyTooltipREGX( FN, ExpVal )]]</tt>, <br/><tt>[[MemorizeTooltip( FN, ExpVal )]]</tt>, <br><tt>[[LogTooltip( FN, ExpVal )]]</tt> | **YES** | |
| <tt>[[VerifyValue( FN, ExpVal )]]</tt>, <br><tt>[[VerifyValueWCM( FN, ExpVal )]]</tt>, <br><tt>[[VerifyValueREGX( FN, ExpVal )]]</tt>, <br/><tt>[[MemorizeValue( FN, ExpVal )]]</tt>, <br><tt>[[LogValue( FN, ExpVal )]]</tt> | **YES** | |
