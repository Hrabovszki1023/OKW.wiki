# Einen Testfall mit OKW erstellen: "Hello Test" - Teil 2
 
1. JUnit TestKlass anlegen. + Testcase-methode anlegen.
```java
import org.junit.After;
import org.junit.AfterClass;
import org.junit.Before;
import org.junit.BeforeClass;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.TestName;

import okw.core.EN;
import okw.log.Logger_Sngltn;
import okw.log.log2html.Log2HTML;

public class LoginTest{

    static Log2HTML myLog2html;

	@Rule
	public TestName tcname = new TestName();
		
	@BeforeClass
	public static void setUpBeforeClass() throws Exception
	{
        Logger_Sngltn myLogger = Logger_Sngltn.getInstance();
        myLog2html = new Log2HTML();

        // Reset/init the Logger
        Logger_Sngltn.Init();
        myLogger.AddLogger(myLog2html);

        myLogger.setDebugMode(false);
	}

	@AfterClass
	public static void tearDownAfterClass() throws Exception
	{
		myLog2html.Result2HTML("target/LoginTest.html");
	}

	@Before
	public void setUp() throws Exception
	{
	}

	@After
	public void tearDown() throws Exception
	{
	}

	@Test
	public void test() throws Exception
	{
		EN.BeginTest(tcname.getMethodName());
		// Add Teststeps...	
		EN.EndTest();
	}
}
```

2. Testfall am Beispiel Taschenrechner-Addition "1 + 1 = 2" in Schlüsselwort-Notation aufschreiben.
```java
   EN.TestcaseBegin( "Addition" );
   EN.StartApp( "Firefox" );
   EN.TypeKey( "URL", "http://Taschenrechner" );
 
   EN.SelectWindow( "Calculator" );
   EN.ClickOn( "1" );
   EN.ClickOn( "+" );
   EN.ClickOn( "1" );
   EN.ClickOn( "=" );
 
   EN VerifyValue( "Display", "2" )
```
3. Testfall funktioniert nicht da die Objekt-Erkennung fehlt -> Frame erstellen:
   Testclasse im Package okw.frame anlegen.
 
   mit den Klassen
 
   "SeBrowserWindow" das Fenster des Calkulators definieren
   "SeInputButton" die Tasten definieren.
   "SeInputField" die Anzeige (Display) definieren.
 
4. Test Laufen lassen...