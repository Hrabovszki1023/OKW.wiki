# GUI-adapter SeInputButton

##Supported HTML-Tag

```html
<label for="ID_select">Artist:</label>
<select id="ID_select" name="top5" size="5">
  <option>Heino</option>
  <option>Michael Jackson</option>
  <option>Tom Waits</option>
  <option>Nina Hagen</option>
  <option>Marianne Rosenberg</option>
</select>
```

# Reference
https://wiki.selfhtml.org/wiki/HTML/Formulare/Auswahllisten

# Implemented Keywords

## Application Specific Keywords

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>~~StartApp( AN )~~</tt> | NO |
| <tt>~~StopApp( AN )~~</tt>  | NO |


## User Activities

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>[[ClickOn( FN )]]</tt>           |             |
| <tt>[[DoubleClickOn( FN )]]</tt>     |             |
| <tt>[[SetFocus( FN )]]</tt>          |             |
| <tt>[[SetValue( FN, Val )]]</tt>     |             |
| <tt>[[Select( FN, Val )]]</tt>       |             |
| <tt>~~SelectMenu( FN )~~</tt>        |             |
| <tt>~~SelectMenu( FN, Val )~~</tt>   |             |
| <tt>[[TypeKey( FN, Val )]]</tt>      |             |

## Window Specific Keywords

| KeyWord                                  | Note        |
| -----------------------------------------| :---------- |
| <tt>~~SelectWindow( FN )~~</tt>          | ${AdapterName} is not a window type |
| <tt>~~Sequence( FN, SQN, SEQ_ID )~~</tt> | ${AdapterName} is not a window type |

## Verifying, Memorizing, Logging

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
>Select-Lists don´t have captions.

| KeyWord                     | Note        |
| ----------------------------| :---------- |
| <tt>~~VerifyCaption( FN, ExpVal )~~</tt> |  |
| <tt>~~VerifyCaptionWCM( FN, ExpVal )~~</tt> |  |
| <tt>~~VerifyCaptionREGX( FN, ExpVal )~~</tt> |  |
| <tt>~~MemorizeCaption( FN, ExpVal )~~</tt> |  |
| <tt>~~LogCaption( FN, ExpVal )~~</tt> |  |

### Label Keywords
>Must be binded with label-tag:
```html
<label for="ID_select">Artist:</label>
<select id="ID_select" name="top5" size="5">...
```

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
