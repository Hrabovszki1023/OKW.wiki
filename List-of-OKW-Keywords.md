<img src="https://www.openkeyword.de/images/OKW_Logos/150x78/okw_color_msoffice_nobackground.png" width="150px" height="78px" /> 

#GUI-Keywords
## User Activities
* `TypeKey( "Functional Name", "Value" )`
* `SetValue( "Functional Name", "Value" )` 
* `Select( "Functional Name", "Value" )` 

## Verifying
### VerifyValue

* `VerifyValue( FN, ExpVal )` use for exact match. [[(Read more...)|https://github.com/Hrabovszki1023/OKW/wiki/VerifyValue%28-%22FN%22,-%22ExpVal%22-%29]]
* `VerifyValueWCM( "Time", "##:## AM" )`  # match one number (0...9) 
* `VerifyValueREGX( "Email", "([\w.-]+)@([\w-]+)((.(\w){2,3})+)" )` -> Email-pattern: zh@openkeyword.de is a vaid value


## Memorize Values

## Logging Values