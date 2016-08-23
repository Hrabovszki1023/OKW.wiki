<img src="https://www.openkeyword.de/images/OKW_Logos/150x78/okw_color_msoffice_nobackground.png" width="150px" height="78px" />

#GUI-Keywords

## Testcase Keywords

* `BeginTest( TN )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/BeginTest%28-TN-%29]]
* `EndTest()` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/EndTest%28-TN-%29]]

## Applikation handling 

* `StarApp( AN )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/StartApp%28-AN-%29]]
* `StopApp( AN )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/StopApp%28-AN-%29]]

## User Activities

* `ClickOn( FN )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/ClickOn%28-FN-%29]]
* `DoubleClickOn( FN )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/DoubleClickOn%28-FN-%29]]
* `SetFocus( FN )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/SetFocus%28-FN-%29]]
* `SetValue( FN, Val )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/SetValue%28-FN-%29]]
* `Select( FN, Val )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/Select%28-FN,-Val-%29]]
* `SelectMenu( FN )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/SelectMenu%28-FN-%29]]
* `SelectMenu( FN, Val )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/SelectMenu%28-FN,-Val-%29]]
* `TypeKey( FN, Val )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/TypeKey%28-FN,-Val-%29]]

## Sequence

* `Sequence( FN, SQN, SEQ_ID )`

## Window Specific Keywords

* `SelectWindow( FN )` - [[More...|https://github.com/Hrabovszki1023/OKW/wiki/SelectWindow%28-FN-%29]]


## Verifying

* `VerifyExists( FN, ExpVal)`
* `VerifyHasFocus( FN, ExpVal )`
* `VerifyIsActive( FN, ExpVal )`

### VerifyCaption

* `VerifyCaption( FN, ExpVal )` use for exact match. [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyCaption%28-FN,-ExpVal-%29]]
* `VerifyCaptionWCM( FN, ExpVal )` -> Wildcard match (`?` `*` `#`). [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyCaptionWCM%28-FN,-ExpVal-%29]]
* `VerifyCaptionREGX( FN, ExpVal )` -> Regular-expression match. [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyCaptionREGX%28-FN,-ExpVal-%29]]

### VerifyLabel

* `VerifyLabel( FN, ExpVal )` use for exact match. [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyLabel%28-FN,-ExpVal-%29]]
* `VerifyLabelWCM( FN, ExpVal )` -> Wildcard match (`?` `*` `#`). [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyLabelWCM%28-FN,-ExpVal-%29]]
* `VerifyLabelREGX( FN, ExpVal )` -> Regular-expression match. [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyLabelREGX%28-FN,-ExpVal-%29]]


### VerifyTooltip

* `VerifyTooltip( FN, ExpVal )` use for exact match. [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyTooltip%28-FN,-ExpVal-%29]]
* `VerifyTooltipWCM( FN, ExpVal )` -> Wildcard match (`?` `*` `#`). [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyTooltipWCM%28-FN,-ExpVal-%29]]
* `VerifyTooltipREGX( FN, ExpVal )` -> Regular-expression match. [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyTooltipREGX%28-FN,-ExpVal-%29]]


### VerifyValue

* `VerifyValue( FN, ExpVal )` use for exact match. [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyValue%28-FN,-ExpVal-%29]]
* `VerifyValueWCM( FN, ExpVal )` -> Wildcard match (`?` `*` `#`). [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyValueWCM%28-FN,-ExpVal-%29]]
* `VerifyValueREGX( FN, ExpVal )` -> Regular-expression match. [[More...|https://github.com/Hrabovszki1023/OKW/wiki/VerifyValueREGX%28-FN,-ExpVal-%29]]

## Memorize Values

* `MemorizeValue( FN, MemKey )` use for exact match. [[More...|https://github.com/Hrabovszki1023/OKW/wiki/MemorizeValue%28-FN,-MemKey-%29]]
