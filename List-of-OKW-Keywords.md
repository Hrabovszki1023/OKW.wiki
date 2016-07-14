<img src="https://www.openkeyword.de/images/OKW_Logos/150x78/okw_color_msoffice_nobackground.png" width="150px" height="78px" /> 

#GUI-Keywords
## User Activities
* `TypeKey( "Functional Name", "Value" )`
* `SetValue( "Functional Name", "Value" )` 
* `Select( "Functional Name", "Value" )` 

## Verifying
### VerifyValue

* `VerifyValue( "Functional Name", "Expected Value" )` use for exact match. [[(Read more...)|https://github.com/Hrabovszki1023/OKW/wiki/VarifyValue%28-%22FN%22,-%22ExpVal%22-%29]]
* `VerifyValue( "Time", "WCM", "##:## AM" )`  # match one number (0...9) 
* `VerifyValue( "Email", "REGX", "([\w.-]+)@([\w-]+)((.(\w){2,3})+)" )` -> Email Patter: match with zh@openkeyword.de
* `VerifyValue( "Name", "LEVD", "1", "Zoltan" )` - Match with  "Zoltan" ,  "Soltan" ,  "Zolttan" <br/> The Levenshtein algorithm (also called edit distance) calculates the minimum number of edit operations that are necessary to the extent alter a specific string to obtain another particular string.
`


## Memorize Values

## Logging Values