<img src="https://www.openkeyword.de/images/OKW_Logos/150x78/okw_color_msoffice_nobackground.png" width="150px" height="78px" />

# GUI-Keywords
## User Activities
* `TypeKey( "Functional Name", "Value" )`
* `SetValue( "Functional Name", "Value" )` 
* `Select( "Functional Name", "Value" )` 

## Verify Values

* `VarifyValue( "Functional Name", "Expected Value" )`
* `VerifyValue( "Time", "WCM", "##:## AM" )`  # match one number (0...9) 
* `VerifyValue( "Email", "REGX", "([\w.-]+)@([\w-]+)((.(\w){2,3})+)" )' -> Email Patter: match with zh@openkeyword.de
* `VarifyValue( "Functional Name", "LVD" "Match defined as Regular Expression" )`


## Memorize Values

## Logging Values