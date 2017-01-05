# OpenKeyWord Testprojekt mit Maven anlegen: "Hello Test" - Teil 1
 
## Vorraussetzung:

1. Java 1.8 ist auf der Maschine installiert.
2. Maven (M2) ist auf dem Rechner installiert.
3. Eclipse ist installiert.
 
> In der Beschreibung Referenz auf andere Youtube Videos verweisen, die zeigen,
wie Maven und/oder/für Eclipse installiert wird.
 
## Reines OKW Testprojekt anlegen

1. Ein neues Maven Projekt anlegen.
```java
 StartApp("Eclipse");
 SelectWindow("Eclipse")
 SelectMenu("File->New->Project...");

 SelectWindow("New Project");
 Select( "Project Type", "Maven/Maven Project");
 ClickOn( "Next");

 Select("Create a Simple Project", "CHECKED");
 Select("Use default" Workspace set, "CHECKED");
 ClickOn( "Next");

 SetValue("Group Id", "org.example");
 SetValue("Artifact Id", "Demo1");
 SetValue("Version", "${IGNORE}")

 // optional
 SetValue("Name", "Add here Artifact Name");
 SetValue("Description", "Add here your Artifact Description");

 ClickOn( "Next"); 
```

2. Die entstandene pom.xml-Datei anpassen:
2.1 Java Version im Maven compiler plugin Prüfen und ggf. einstellen.
```xml
	<build>
		<plugins>  
  			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.2</version>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>
		</plugins>
	</build>
```
2.2 OKW dependency eingeben
> Anmerkung: nur "selenium" einbinden rest wird automatisch eingebunden.
2.3 JUnit dependency eingeben.
3. Update Projekt
4. Maven Dependency zeigen: Benötigte Bibliotheken sind automatisch von Maven geladen worden.
 
> Projekt ist für die Erstellung von OKW-Testfälle vorbereitet.