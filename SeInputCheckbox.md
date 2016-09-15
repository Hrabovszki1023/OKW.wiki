# SeInputCheckbox

```html
    <p>
      <input type="checkbox" id="ID_Salami" name="zutat" value="salami" title="title: Salami">
      <label for="ID_Salami">Salami</label>
      <br/>
      <input type="checkbox" id="ID_pilze" name="zutat" value="pilze" title="title: Pilze">
      <label for="ID_pilze">Pilze</label>
      <br/>
      <input type="checkbox" id="ID_sardellen" name="zutat" value="sardellen" title="title: Sardellen">
      <label for="ID_sardellen">Sardellen</label>
    </p>
```

>The current version supports only the `<label>`-tag which is bounded with the attribute `for="my_ID"` to the `<input type="checkbox">`.
If your html-code use "surrounded" `<input type="checkbox">`-tags with label-tags, you will get a Selenium exception!


# Reference
* [SELFHTML-Wiki input](https://wiki.selfhtml.org/wiki/Referenz:HTML/input)
* <tt>public class [SeCheckbox](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeInputCheckbox.java)</tt>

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
| <tt>~~Select( FN, Val )~~</tt>    | ??? |
| <tt>~~SelectMenu( FN )~~</tt>     | NI: A Checkbox is not a menu-type. |
| <tt>~~SelectMenu( FN, Val )~~</tt> | NI: A Checkbox is not a menu-type. |
| <tt>[[TypeKey( FN, Val )]]</tt>   |  |

## Window Specific Keywords
| KeyWord                           | Note        |
| ----------------------------------| :---------- |
| <tt>~~SelectWindow( FN )~~</tt>   | [[SeInputCheckbox]] is not a window type |
| <tt>~~Sequence( FN, SQN, SEQ_ID )~~</tt> | [[SeInputCheckbox]] is not a window type |

## Verifying, Memorizing, Logging
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

### Exists Keywords

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>[[VerifyExists( FN, ExpVal)]]</tt>   |  |
| <tt>[[MemorizeExists( FN, MemKey)]]</tt>   |  |
| <tt>[[LogExists( FN )]]</tt>   |  |

### HasFocus Keywords

| KeyWord                                     | Note        |
| --------------------------------------------| :---------- |
| <tt>[[VerifyHasFocus( FN, ExpVal )]]</tt>   |  |
| <tt>[[MemorizeHasFocus( FN, MemKey)]]</tt>  |  |
| <tt>[[LogHasFocus( FN )]]</tt>              |  |

### IsActive Keywords

| KeyWord                                   | Note        |
| ------------------------------------------| :---------- |
| <tt>[[VerifyIsActive( FN, ExpVal )]]</tt> |  |
| <tt>[[MemorizeIsActive( FN, MemKey)]]</tt>|  |
| <tt>[[LogIsActive( FN )]]</tt>            |  |

### Caption Keywords
> A `<input type="checkbox">` has no caption. The visible text just right or left from the Checkbox is the Label of a `<input type="checkbox">`.
To verify the the label, use [[VerifyLabel( FN, ExpVal )]] See subsection _Label Keywords_ on this page!

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>~~VerifyCaption( FN, ExpVal )~~</tt>   |  |
| <tt>~~VerifyCaptionWCM( FN, ExpVal )~~</tt>   |  |
| <tt>~~VerifyCaptionREGX( FN, ExpVal )~~</tt>   |  |
| <tt>~~MemorizeCaption( FN, ExpVal )~~</tt>   |  |
| <tt>~~LogCaption( FN, ExpVal )~~</tt> |  |

### Label Keywords
The Label of a Checkbox is the visible text within a `<label>`-Tag which is bounded with the Checkbox.

>Note: OKW reads the text enclosed in the tag `<label>`. <br/>Otherwise the value of label is `${EMPTY}`!

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>[[VerifyLabel( FN, ExpVal )]]</tt>   |  |
| <tt>[[VerifyLabelWCM( FN, ExpVal )]]</tt>   |  |
| <tt>[[VerifyLabelREGX( FN, ExpVal )]]</tt>   |  |
| <tt>[[MemorizeLabel( FN, ExpVal )]]</tt>   |  |
| <tt>[[LogLabel( FN, ExpVal )]]</tt> |  |

### Tooltip Keywords
> The _tooltip_ is the attribute `title` of the Checkbox.

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>[[VerifyTooltip( FN, ExpVal )]]</tt>   |  |
| <tt>[[VerifyTooltipWCM( FN, ExpVal )]]</tt>   |  |
| <tt>[[VerifyTooltipREGX( FN, ExpVal )]]</tt>   |  |
| <tt>[[MemorizeTooltip( FN, ExpVal )]]</tt>   |  |
| <tt>[[LogTooltip( FN, ExpVal )]]</tt> | |


### _Value_ Keywords

The "value" of a Checkbox is `CHECKED` or `UNCHECKED`.

>Note: The Class [[SeInputCheckbox]] does not use the attribute `value='myValue'` for the verification!
It uses the method `.isSelected()` to get the current state of the `<input type="checkbox">`

| KeyWord                     | Note         |
| ----------------------------| :----------- |
| <tt>[[VerifyValue( FN, ExpVal )]]</tt>     |  |
| <tt>~~VerifyValueWCM( FN, ExpVal )~~</tt>  | The only allowed values are `CHECKED` or `UNCHECKED` |
| <tt>~~VerifyValueREGX( FN, ExpVal )~~</tt> | The only allowed values are `CHECKED` or `UNCHECKED` |
| <tt>[[MemorizeValue( FN, ExpVal )]]</tt>   |  |
| <tt>[[LogValue( FN, ExpVal )]]</tt> | |