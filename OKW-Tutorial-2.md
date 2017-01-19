## Einen Testfall mit OKW in JUnit erstellen: "Hello Test" - Teil 2
 
### 1. JUnit TestKlasse anlegen.

Eine JUnit Klasse wird folgender maßen angelegt:

```java
EN.SelectWindow("EcLipse");
EN.SelectMenu("File->New->JUnit Test Case");

EN.SelectWindow("New JUnit Test Case");
EN.SetValue("New JUnit 4 test")
EN.SetValue("Source Folder", "OKW_Tutorial/src/test/java")

EN.SetValue("Package", "${IGNORE}");
EN.SetValue("Name", "Hello_OKW");
EN.SetValue("Superclass", "${IGNORE}");

EN.SetValue("setUpBeforeClass", "UNCHEKED");
EN.SetValue("setUp", "UNCHEKED");
EN.SetValue("tearDownAfterClass", "UNCHEKED");
EN.SetValue("tearAfter", "UNCHEKED");
```

### 2. Eine Testcase-Methode einfügen.

```java
    @Test
    public void tcHello_OKW() throws Exception
    {
        EN.BeginTest( "Hello Test" );
        // Add test steps here...	
        EN.EndTest();
    }
```

Die beiden Schlüsselwörter bedeuten:

* `EN.BeginTest( "Hello Test" );` - Initialisiert OKW: Wenn mehrere Testfälle hintereinander ausgeführt werden und einer der Testfälle schlägt fehl (z.B. wegen einer Abweichung oder Exception), dann wird mit BeginTest OKW wieder in den Initialzustand versetzt. 
 
* `EN.EndTest();` - Löst aufräumaktionen aus, sofern 


Alles zusammen sollte etwa so aussehen:

```java
import org.junit.Test;

import okw.core.EN;

public class Hello_OKW{

    @Test
    public void tcHello_OKW() throws Exception
    {
        EN.BeginTest( "Hello Test" );
        // Add test steps here...	
        EN.EndTest();
    }
}
```
Damit ist schon ein minimal JUnit-Rahmen für die Erstellung und Ausführung von Testfällen mit OKW fertig.

### 3. Testfall `tcHello_OKW` ausführen

```java
EN.SelectWindow("EcLipse");
EN.SelectContext("Project Explorer", "/OKW_Tutorial/src/test/java/(default package)/Hello_OKW.java", );
EN.SelectMenu("Run->Run As->JUnit Test");
```

## Result

```
-------------------------------------------------------------------------
Testcase: "Hello Test"
  Memorize value of MemKey 'TCN'...
    Value('TCN') = 'Hello Test'
-------------------------------------------------------------------------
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
3. Testfall funktioniert nicht: Die Objekt-Erkennung fehlt -> Frame erstellen:
   Testclasse im Package okw.frame anlegen.
 
   mit den Klassen
 
   "SeBrowserWindow" das Fenster des Calkulators definieren
   "SeInputButton" die Tasten definieren.
   "SeInputField" die Anzeige (Display) definieren.
 
4. Test Laufen lassen...