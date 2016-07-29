<img src="https://www.openkeyword.de/images/OKW_Logos/150x78/okw_color_msoffice_nobackground.png" width="150px" height="78px" />

Here is an example of how OpenKeyWord can be used with Cucumber. OpenKeyWord and Cucumber complement each other perfectly: While Cucumber is a high level description, OKW describes the elementary test steps.

Let us look at the example of "Calculator":

#Cucumber Feature-File

This example describes a simple addition. (Note: Most of the examples in the Web describe the addition as RPN (Reverse Polish Notation) - This example is a _normal_ addition)

Here is the versioned example feature-file: [[myFeature.feature|https://github.com/Hrabovszki1023/OKW/blob/master/se/src/test/resources/myFeature.feature]]

```gherkin
Feature: This is my dummyfeature file

  Scenario: Calculating with the four basic arithmetic operations
    Given I use the calculater
    When I enter "1" into the calculator
    And I add "200"
    And I subtract "200"
    And I divide by "555"
    And I multiply by "555"
    Then the calculated result is "1"
```

#Describe Cucumber Steps with OKW
This is exactly where the OpenKeyWords come into play: The keywords describe the basic user activity on the GUI. The advantages are:

* The Cucumber steps are easy to understand because they are described with standardized keywords.
* Uniform description of all Cucumber steps.
* Low maintenance because the DRY principle is used consistently.
* The maintenance is independent of individuals.
* Clarity of the results file: This automatically includes all executed elementary test steps.
* Fast, because the KeyWord are ready for use and there is less implementation necessary.

The Step file of Cucumber implements the steps of the feature file. It is the technical mapping basically.

Here is the versioned example step-file: [[Steps.java|https://github.com/Hrabovszki1023/OKW/blob/master/se/src/test/java/okw/cucumber/Steps.java]]

```java
package okw.cucumber;

import okw.core.EN;
import cucumber.api.java.en.Given;
import cucumber.api.java.en.Then;
import cucumber.api.java.en.When;

public class Steps
{
  
  @Then("^I Close Calculator$")
  public void close_Calculator() throws Throwable {
      EN.StopApp( "Firefox" );
  }

  public void typecalculator(String arg1) throws Throwable{
        for( int i=0; i< arg1.length(); i++)
    {  
      EN.ClickOn( Character.toString(arg1.charAt(i)) );
    }
  }
  
  @Given("^I use the calculater$")
  public void i_use_the_calculater() throws Throwable{
    EN.StartApp( "Firefox" );
    EN.TypeKey( "URL", "http://www.schulferien.org/taschenrechner/taschenrechner.html");
    EN.SelectWindow( "Calculator" );

  }

  @When("^I enter \"([^\"]*)\" into the calculator$")
  public void i_enter_into_the_calculator(String arg1) throws Throwable {
    this.typecalculator( arg1 );
   }
  
  @When("^I add \"([^\"]*)\"$")
  public void i_add(String arg1) throws Throwable{
    EN.SelectWindow( "Calculator" );

    EN.ClickOn( "+" );
    this.typecalculator( arg1 );
    EN.ClickOn( "=" );
  }

  @When("^I subtract \"([^\"]*)\"$")
  public void i_subtract(String arg1) throws Throwable{
    EN.SelectWindow( "Calculator" );

    EN.ClickOn( "-" );
    this.typecalculator( arg1 );
    EN.ClickOn( "=" );
  }

  @When("^I divide by \"([^\"]*)\"$")
  public void i_divide_by(String arg1) throws Throwable {
    EN.SelectWindow( "Calculator" );

    EN.ClickOn( "/" );
    this.typecalculator( arg1 );
    EN.ClickOn( "=" );
  }

  @When("^I multiply by \"([^\"]*)\"$")
  public void i_multiply_by(String arg1) throws Throwable {
      EN.SelectWindow( "Calculator" );

      EN.ClickOn( "*" );
      this.typecalculator( arg1 );
      EN.ClickOn( "=" );
  }

  @Then("^the calculated result is \"([^\"]*)\"$")
  public void the_calculated_result_is(String arg1) throws Throwable {
    EN.SelectWindow( "Calculator" );
    EN.VerifyValue( "Display", arg1 );
  }
}
```

# Result

```
Feature: This is my dummyfeature file

Start app: "Firefox"

Typekey: "URL" = "http://www.schulferien.org/taschenrechner/taschenrechner.html"
Select window: "Calculator"
Click on: "1"
Select window: "Calculator"
Click on: "+"
Click on: "2"
Click on: "0"
Click on: "0"
Click on: "="
Select window: "Calculator"
Click on: "-"
Click on: "2"
Click on: "0"
Click on: "0"
Click on: "="
Select window: "Calculator"
Click on: "/"
Click on: "5"
Click on: "5"
Click on: "5"
Click on: "="
Select window: "Calculator"
Click on: "*"
Click on: "5"
Click on: "5"
Click on: "5"
Click on: "="
Select window: "Calculator"
Verify value: "Display" = "1"
  --------------------------------------------------------------------------------
  Pass: Size is OK!
  --------------------------------------------------------------------------------
  --------------------------------------------------------------------------------
  Pass: 1 = 1
  --------------------------------------------------------------------------------

  Scenario: Calculating with the four basic arithmetic operations # /Users/zoltan/git/OKW/se/src/test/resources/myFeature.feature:3
    Given I use the calculater                                    # Steps.i_use_the_calculater()
    When I enter "1" into the calculator                          # Steps.i_enter_into_the_calculator(String)
    And I add "200"                                               # Steps.i_add(String)
    And I subtract "200"                                          # Steps.i_subtract(String)
    And I divide by "555"                                         # Steps.i_divide_by(String)
    And I multiply by "555"                                       # Steps.i_multiply_by(String)
    Then the calculated result is "1"                             # Steps.the_calculated_result_is(String)

1 Scenarios (1 passed)
7 Steps (7 passed)
0m9,432s
```

# Calculator Frame-File

In the following frame File defines the functional names (FN) of Calculator GUI-Objects.

The `@OKW( **FN** )`- Annotation sets funtionalen names, while the GUI adapter classes including the related technical implementation.
```java
@OKW(FN = "Calculator")
public class frmCalculator extends SeBrowserChild {
  
  @OKW( FN = "Display" )
  public SeTextField  display = new SeTextField( "//INPUT[@name='Display']" );
 ...
```

Here is the used example Calulator-Frame-File: [[Steps.java|https://github.com/Hrabovszki1023/OKW/blob/master/se/src/test/java/okw/gui/frames/frmCalculator/frmCalculator.java]]

## How does this work?
Let's look at the testing of the display as an example: 

```java
    EN.SelectWindow( "Calculator" );
    EN.VerifyValue( "Display", arg1 );
```

| Keyword...                          | invokes the Method...                                  |
|------------------------------------:|:----------------------------------------------|
| `EN.SelectWindow( "Calculator" )`   | `frmCalculator.SelectWindow()` and the context is setted on frmCalculator<br/> `frmCalculator` has the annotation `@OKW(FN = "Calculator")` |
| `EN.VerifyValue( "Display", arg1 )` | `frmCalculator.display.VerifyValue()`<br/>frmCalculator.display has the annotation `@OKW( FN = "Display" )` |
