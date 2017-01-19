# Einen Testfall mit OKW in JUnit erstellen: "Hello Test" - Teil 2
 
1. JUnit TestKlasse anlegen.

```java
EN.SelectWindow("EcLipse");
EN.SelectMenu("File->New->JUnit Test Case");

EN.SelectWindow("New JUnit Test Case");
EN.SetValue("New JUnit 4 test")
EN.SetValue("Source Folder", "OKW_Tutorial/src/test/java")

EN.SetValue("Package", "${IGNORE}")
EN.SetValue("Name", "Hello_OKW")
```

2. Eine Testcase-Methode einfügen.

```java
import org.junit.Test;

import okw.core.EN;

public class Hello_OKW{

    @Test
    public void Hello_OKW() throws Exception
    {
        EN.BeginTest( "Hello Test" );
        // Add test steps here...	
        EN.EndTest();
    }
}
```

Damit ist schon ein minimal JUnit-Rahmen für die Erstellung und Ausführung von Testfällen mit OKW fertig.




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