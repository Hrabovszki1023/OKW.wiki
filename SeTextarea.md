# SeTextarea

```html
<p>
   <label for="ID_Textarea">Label for Textarea:</label>
   <textarea name="Texarea"
             id="ID_Textarea"
             title="Type your text here...">
</p>
```

# Reference
* [SELFHTML-Wiki input](https://wiki.selfhtml.org/wiki/Referenz:HTML/textarea)
* <tt>public class [SeTextarea](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeTextarea.java) extends [SeAnyWin](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeAnyWin.java)</tt>

## Application Specific Keywords

| KeyWord                     | Note        |
| ----------------------------|:----------- |
| <tt>~~StartApp( AN )~~</tt> |             |
| <tt>~~StopApp( AN )~~</tt>  |             |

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
| <tt>~~SelectWindow( FN )~~</tt>          | [[SeTextarea]] is not a window type |
| <tt>~~Sequence( FN, SQN, SEQ_ID )~~</tt> | [[SeTextarea]] is not a window type |


## Verifying, Memorizing, Logging Values
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

### Exists Keywords

| KeyWord                                  | Note        |
| -----------------------------------------|:----------- |
| <tt>[[VerifyExists( FN, ExpVal)]]</tt>   |             |
| <tt>[[MemorizeExists( FN, MemKey)]]</tt> |             |
| <tt>[[LogExists( FN )]]</tt>             |             |

### HasFocus Keywords

| KeyWord                                  | Note        |
| -----------------------------------------|:----------- |
| <tt>[[VerifyHasFocus( FN, ExpVal )]]</tt>|             |
| <tt>[[MemorizeHasFocus( FN, MemKey)]]</tt>|            |
| <tt>[[LogHasFocus( FN )]]</tt>           |             |

### IsActive Keywords

| KeyWord                                  | Note        |
| -----------------------------------------|:----------- |
| <tt>[[VerifyIsActive( FN, ExpVal )]]</tt>|             |
| <tt>[[MemorizeIsActive( FN, MemKey)]]</tt>|            |
| <tt>[[LogIsActive( FN )]]</tt>           |             |

### Caption Keywords

| KeyWord                                      | Note        |
| ---------------------------------------------|:----------- |
| <tt>~~VerifyCaption( FN, ExpVal )~~</tt>     |             |
| <tt>~~VerifyCaptionWCM( FN, ExpVal )~~</tt>  |             |
| <tt>~~VerifyCaptionREGX( FN, ExpVal )~~</tt> |             |
| <tt>~~MemorizeCaption( FN, ExpVal )~~</tt>   |             |
| <tt>~~LogCaption( FN, ExpVal )~~</tt>        | - What is a the Caption of a SeTextarea? |

### Label Keywords

| KeyWord                                  | Note        |
| -----------------------------------------|:----------- |
| <tt>[[VerifyLabel( FN, ExpVal )]]</tt>   |             |
| <tt>[[VerifyLabelWCM( FN, ExpVal )]]</tt>|             |
| <tt>[[VerifyLabelREGX( FN, ExpVal )]]</tt>|            |
| <tt>[[MemorizeLabel( FN, ExpVal )]]</tt> |             |
| <tt>[[LogLabel( FN, ExpVal )]]</tt>      |             |

### Tooltip Keywords

| KeyWord                                     | Note        |
| --------------------------------------------|:----------- |
| <tt>[[VerifyTooltip( FN, ExpVal )]]</tt>    |             |
| <tt>[[VerifyTooltipWCM( FN, ExpVal )]]</tt> |             |
| <tt>[[VerifyTooltipREGX( FN, ExpVal )]]</tt>|             |
| <tt>[[MemorizeTooltip( FN, ExpVal )]]</tt>  |             |
| <tt>[[LogTooltip( FN, ExpVal )]]</tt>       |             |

### Value Keywords
The Value of a SeTextarea is the visible text.
 
| KeyWord                                   | Note        |
| ------------------------------------------|:----------- |
| <tt>[[VerifyValue( FN, ExpVal )]]</tt>    |             |
| <tt>[[VerifyValueWCM( FN, ExpVal )]]</tt> |             |
| <tt>[[VerifyValueREGX( FN, ExpVal )]]</tt>|             |
| <tt>[[MemorizeValue( FN, ExpVal )]]</tt>  |             |
| <tt>[[LogValue( FN, ExpVal )]]</tt>       |             |
