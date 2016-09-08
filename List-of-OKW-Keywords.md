<img src="https://www.openkeyword.de/images/OKW_Logos/150x78/okw_color_msoffice_nobackground.png" width="150px" height="78px" />

#GUI-Keywords

## Testcase Keywords

* `BeginTest( TN )` - [[More...|BeginTest( TN )]]
* `EndTest()` - [[More...|EndTest( TN )]]

## Application Handling 

* `StarApp( AN )` - [[More...|StartApp( AN )]]
* `StopApp( AN )` - [[More...|StopApp( AN )]]

## User Activities

* `ClickOn( FN )` - [[More...|ClickOn( FN )]]
* `DoubleClickOn( FN )` - [[More...|DoubleClickOn( FN )]]
* `SetFocus( FN )` - [[More...|SetFocus( FN )]]
* `SetValue( FN, Val )` - [[More...|SetValue( FN, Val )]]
* `Select( FN, Val )` - [[More...|Select( FN, Val )]]
* `SelectMenu( FN )` - [[More...|SelectMenu( FN )]]
* `SelectMenu( FN, Val )` - [[More...|SelectMenu( FN, Val )]]
* `TypeKey( FN, Val )` - [[More...|TypeKey( FN, Val )]]

## Sequence

* `Sequence( FN, SQN, SEQ_ID )` - [[More...|Sequence( FN, SQN, SEQ_ID )]]

## Window Specific Keywords

* `SelectWindow( FN )` - [[More...|SelectWindow( FN )]]


## Verifying

* `VerifyExists( FN, ExpVal)` - [[More...|VerifyExists( FN, ExpVal)]]
* `VerifyHasFocus( FN, ExpVal )` - [[More...|VerifyHasFocus( FN, ExpVal )]]
* `VerifyIsActive( FN, ExpVal )` - [[More...|VerifyIsActive( FN, ExpVal )]]

### VerifyCaption

* `VerifyCaption( FN, ExpVal )` use for exact match. [[More...|VerifyCaption( FN, ExpVal )]]
* `VerifyCaptionWCM( FN, ExpVal )` -> Wildcard match (`?` `*` `#`). [[More...|VerifyCaptionWCM( FN, ExpVal )]]
* `VerifyCaptionREGX( FN, ExpVal )` -> Regular-expression match. [[More...|VerifyCaptionREGX( FN, ExpVal )]]

### VerifyLabel

* `VerifyLabel( FN, ExpVal )` use for exact match. [[More...|VerifyLabel( FN, ExpVal )]]
* `VerifyLabelWCM( FN, ExpVal )` -> Wildcard match (`?` `*` `#`). [[More...|VerifyLabelWCM( FN, ExpVal )]]
* `VerifyLabelREGX( FN, ExpVal )` -> Regular-expression match. [[More...|VerifyLabelREGX( FN, ExpVal )]]


### VerifyTooltip

* `VerifyTooltip( FN, ExpVal )` use for exact match. [[More...|VerifyTooltip( FN, ExpVal )]]
* `VerifyTooltipWCM( FN, ExpVal )` -> Wildcard match (`?` `*` `#`). [[More...|VerifyTooltipWCM( FN, ExpVal )]]
* `VerifyTooltipREGX( FN, ExpVal )` -> Regular-expression match. [[More...|VerifyTooltipREGX( FN, ExpVal )]]


### VerifyValue

* `VerifyValue( FN, ExpVal )` use for exact match. [[More...|VerifyValue( FN, ExpVal )]]
* `VerifyValueWCM( FN, ExpVal )` -> Wildcard match (`?` `*` `#`). [[More...|VerifyValueWCM( FN, ExpVal )]]
* `VerifyValueREGX( FN, ExpVal )` -> Regular-expression match. [[More...|VerifyValueREGX( FN, ExpVal )]]

## Memorize Values

* `MemorizeValue( FN, MemKey )` use for exact match. [[More...|MemorizeValue( FN, MemKey )]]
