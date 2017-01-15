## Der Locator
Des Locator eines GUI-Objektes enthält die Information **_wie_** ein Objekt erkannt wird.
Der Locator für die OKW Se-Klassen wird als _XPATH_ angegeben.

## Ziele des Locators

1. Ein GUI-Objekt muss eindeutig erkannt und wiedererkannt werden können.
2. Der LOcator eines Objectes wird ganau an einer stelle definiert und gepflegt.

## Die Klasse 'OKWLocator'
Es existier eine eigenen OKW

## Definition des Locators
Der Locator für ein GUI-Objekt wird jeweils im Frame (für Fortgeschrittene: und im GUI-Container) eines GUI-Objektes definiert.

Der Locator wird im Konstruktor eines GUI-Adapters als Parameter festgelegt.

**Beispiel:**
```java
@OKW (FN="Username") // FN des GUI-Objektes
public SeInputText Username = new SeInputText("//*[@id='user_login']" );
```




