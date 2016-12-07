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

# Frame At A Glance
 
```java
@OKW(FN="Pay Method") // FN of the SeRadioList
public PayMethod mySeRadioList = this.new PayMethod( "//fieldset[@title='fieldset-title']" );
      
public class PayMethod extends SeRadioList
{
    public PayMethod( String Locator, OKWLocator... fpLocators ) throws Exception
    {
        super( Locator, fpLocators );
    }

    @OKW( FN = "Pay Method.Visa" )
    public SeInputRadio myVisa            = new SeInputRadio( "%1$s//input[@id='id_visa']", this.getLOCATOR() );

    @OKW( FN = "Pay Method.Amarican Express" )
    public SeInputRadio myAmaricanExpress = new SeInputRadio( "%1$s//input[@id='id_amarican_express']", this.getLOCATOR() );

    @OKW( FN = "Pay Method.Mastercard" )
    public SeInputRadio myMastercard      = new SeInputRadio( "%1$s//input[@id='id_mastercard']", this.getLOCATOR() );
};
```
Mehrerer RadioButtons bilden eine RadioListe. 
Eine RadioList wird wie folgt angelegt:
1. Eine SeRadiolist wird als Container angelegt werden. 
2. Diese Radiolist erhält einen Fachlichen Name (FN). 
3. Jeder RadioButton (wählbare Option der Liste) wird ein SeInputField als Kindobjekt der Radiolist angelegt werden
4. Alle RadioButtons (SeInputField) erhalten einen eigenen funktionalen Namen. Dabei ist es wichtig, dass die funktionalen Namen der RadioButtons ("Pay Method.Mastercard") mit dem funktionalen Namen der RadioList ("Pay Method") beginnen. Diese müssen durch einen Punkt getrennt werden.