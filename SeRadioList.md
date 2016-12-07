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