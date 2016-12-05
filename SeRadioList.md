```java

@OKW(FN="Pay Method")
      public PayMethod mySeRadioList = this.new PayMethod( "//fieldset[@title='fieldset-title']" );
      
      
  public class PayMethod extends SeRadioList
  {

    public PayMethod( String Locator, OKWLocator... fpLocators ) throws Exception
    {
      super( Locator, fpLocators );
      // TODO Auto-generated constructor stub
    }

    @OKW( FN = "Pay Method.Visa" )
    public SeInputRadio myVisa            = new SeInputRadio( "%1$s//input[@id='id_visa']", this.getLOCATOR() );

    @OKW( FN = "Pay Method.Amarican Express" )
    public SeInputRadio myAmaricanExpress = new SeInputRadio( "%1$s//input[@id='id_amarican_express']", this.getLOCATOR() );

    @OKW( FN = "Pay Method.Mastercard" )
    public SeInputRadio myMastercard      = new SeInputRadio( "%1$s//input[@id='id_mastercard']", this.getLOCATOR() );

};
```