## Der Locator
Des Locator eines GUI-Objektes enthält die Information **_wie_** dieses Objekt eindeutig erkannt und wieder erkannt werden kann.

Der Locator für die OKW Se-Klassen wird als _XPATH_ angegeben.

## Die Klasse OKWLocator
Es existier eine eigenen OKW

## Definition des Locators
Der Locator für ein GUI-Objekt wird jeweils im Frame (für Fortgeschrittene: und im GUI-Container) eines GUI-Objektes definiert.

Der Locator wird im Konstruktor eines GUI-Adapters als Parameter festgelegt.

**Beispiel:**
```java
@OKW (FN="Username")
public SeInputText Username = new SeInputText("%1$s//*[@id='user_login']", this.getLOCATOR() );
```