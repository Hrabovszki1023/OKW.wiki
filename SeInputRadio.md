```html
<fieldset title="fieldset-title">
  <legend>Pay with:</legend>
  <input type="radio" id='id_mastercard' name="PayMethode" value="Mastercard" title="title-Mastercard">
  <label for="id_mastercard">Mastercard</label><br/>
        
  <input type="radio" id='id_visa' name="PayMethode" value="Visa" title="title-Visa">
  <label for="id_visa">Visa</label><br/>
        
  <input type="radio" id='id_amarican_express' name="PayMethode" value="AmericanExpress" title="titel-American Express">
  <label for="id_amarican_express">American Express</label>
</fieldset>
```

# Reference
* [SELFHTML-Wiki input/Radio-Buttons und Checkboxen](https://wiki.selfhtml.org/wiki/HTML/Formulare/input/Radio-Buttons_und_Checkboxen)
* <tt>public class [SeRadioList](https://github.com/Hrabovszki1023/OKW/blob/master/se/src/main/java/okw/gui/adapter/selenium/SeInputRadio.java)</tt>

# See also
**Important:** The <tt>[[SeRadioList]]</tt> works together with the <tt>SeInputRadio</tt> as child object.

# Frame
Here we discribe how a SeInputRadio is used as an independent GUI-Object. (Without an `SeRadioList` as parent object)

```java
@OKW( FN = "Visa" ) // Set Functionalname of the RadioButton
public SeInputRadio myVisa = new SeInputRadio( "//input[@id='id_visa']" );
```


## Application Specific Keywords

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>~~StartApp( AN )~~</tt> | <tt>SeInputRadio</tt> is not a app-type. |
| <tt>~~StopApp( AN )~~</tt>  | <tt>SeInputRadio</tt> is not a app-type. |

## User Activities

| KeyWord                            | Note        |
| -----------------------------------| :---------- |
| <tt>[[ClickOn( FN )]]</tt>         |             |
| <tt>[[DoubleClickOn( FN )]]</tt>   | A <tt>SeInputRadio</tt> is not DoubleClickable. |
| <tt>[[SetFocus( FN )]]</tt>        | ??                                     |
| <tt>[[SetValue( FN, Val )]]</tt>   | See SetVaue on [[SeRadioList]]   |
| <tt>[[Select( FN, Val )]]</tt>     | See Select on [[SeRadioList]]   |
| <tt>~~SelectMenu( FN )~~</tt>      | <tt>SeInputRadio</tt> is not a menu-type.     |
| <tt>~~SelectMenu( FN, Val )~~</tt> | <tt>SeInputRadio</tt> is not a menu-type.     |
| <tt>[[TypeKey( FN, Val )]]</tt>    | <tt>SeInputRadio</tt> toggles the selection with a blank |

## Window Specific Keywords
| KeyWord                                  | Note        |
| -----------------------------------------| :---------- |
| <tt>~~SelectWindow( FN )~~</tt>          | <tt>SeInputRadio</tt> is not a window type |
| <tt>~~Sequence( FN, SQN, SEQ_ID )~~</tt> | <tt>SeInputRadio</tt> is not a window type |

## Verifying, Memorizing, Logging
Group of keywords using the same GUI-Adapter Methods get*() <br/>
(e.g.: `VerifyExists( FN, ExpVal)`, `MemorizeExists( FN, MemKey)`,`LogExists( FN )` -> `getExists()` )

### Exists Keywords
>In this case, we are talking about the existence of a single `SeInputRadio`.
To verify the existence of complete RadioList please see [[SeRadioList]].


| KeyWord                                  | Note        |
| -----------------------------------------| :---------- |
| <tt>[[VerifyExists( FN, ExpVal)]]</tt>   |  |
| <tt>[[MemorizeExists( FN, MemKey)]]</tt> |  |
| <tt>[[LogExists( FN )]]</tt>             |  |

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
> The Caption of a SeRadioList-Class is the TextContent of the `<legend>`-tag within the `<fieldset>`-tag.<br/>
The visible text just right or left from the RadioButton is the Label of a `<input type="radio">`.
To verify the the label, use [[VerifyLabel( FN, ExpVal )]] See subsection _Label Keywords_ on this page!

| KeyWord                                      | Note        |
| ---------------------------------------------| :---------- |
| <tt>VerifyCaption( FN, ExpVal )</tt>     | `EN.VerifyCaption("Pay method", "Pay with:")` |
| <tt>VerifyCaptionWCM( FN, ExpVal )</tt>  | `EN.VerifyCaptionWCM("Pay method", "Pay with?")` |
| <tt>VerifyCaptionREGX( FN, ExpVal )</tt> | `EN.VerifyCaptionREGX("Pay method", "Pay with.")` |
| <tt>MemorizeCaption( FN, ExpVal )</tt>   |  |
| <tt>LogCaption( FN, ExpVal )</tt>        |  |

### Label Keywords
The the _Label_ of a Radiobutton is the visible text within a `<label>`-Tags (`Mastercard` in the example below) which is bounded (see: `for="id_mastercard"` below) to the Radiobutton.

```html
<input type="radio" id='id_mastercard' name="PayMethode" value="Mastercard" title="title-Mastercard">
<label for="id_mastercard">Mastercard</label><br/>
```

Note: OKW reads the text enclosed in the tag `<label>`. <br/>Otherwise the value of label is `${EMPTY}`!

>A radio list consists of at least two buttons. The labels of the individual buttons are expected as a list:
'''
[Mastercard]Label Mastercard
[Visa]Label Visa
[AmericanExpress]Label American Express
'''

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


### Value Keywords

The "value" of a Checkbox is `CHECKED` or `UNCHECKED`.

>Note: The Class [[SeInputCheckbox]] does not use the attribute `value='myValue'` for the verification!
It uses the method `.isSelected()` to get the current state of the `<input type="checkbox">`

| KeyWord                                    | Note         |
| -------------------------------------------| :----------- |
| <tt>[[VerifyValue( FN, ExpVal )]]</tt>     |  |
| <tt>[[VerifyValueWCM( FN, ExpVal )]]</tt>  | The only allowed values are `CHECKED` or `UNCHECKED` |
| <tt>[[VerifyValueREGX( FN, ExpVal )]]</tt> | The only allowed values are `CHECKED` or `UNCHECKED` |
| <tt>[[MemorizeValue( FN, ExpVal )]]</tt>   |  |
| <tt>[[LogValue( FN, ExpVal )]]</tt>        |               |