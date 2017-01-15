## Der Locator
Des Locator eines GUI-Objektes enthält die Information **_wie_** ein Objekt erkannt wird.
Der Locator für die OKW Se-Klassen wird als _XPATH_ angegeben.

## Ziele des Locators

1. Ein GUI-Objekt muss eindeutig erkannt und wiedererkannt werden können.
2. Der Locator eines GUI-Objektes wird genau an einer Stelle in einem Frame definiert und gepflegt. - **DRY-Prinzip**
3. Der Locator muss für jedes GUI-Object exact angepast werden können. 

## Die Klasse 'OKWLocator'
In OKW existiert eine eigenen Klasse, die Klasse `okw.gui.OKWLocator` für die Definition von Locatoren.
Die Locatoren können hierarchisch über GUI-Adapter hinweg miteinander verkettet werden. Dabei definieren die GUI-Adapter jeweils nur ihren Teil eines Loacators.

>Eine eigene Klasse für den Locator ist notwendig, weil die Erkennungseigenschaften von GUI-Objekten
meist nicht mit einfachen zu definierenden `id`s abgetan werden kann. In Projekten ist wird die Problematik der Objekterkennung für den Test nicht hinreichen gewürdigt und es werden sehr komplexe Locatoren notwendig.  

**Wie da funktioniert ist Gegenstand dieses und der der folgenden Tutorials.** 

> Die 'okw.gui.OKWLocator' Klasse ist für die Verkettung von 'String'-Werten entworfen worden.
D.h. sie nicht ausschliesslich für _XPATH_ für Entworfen worden.   


## Definition eines _einfachen_ Locators
Der Locator für ein GUI-Objekt wird jeweils im Frame (für Fortgeschrittene: und im GUI-Container) eines GUI-Objektes definiert.

Der Locator wird im Konstruktor eines GUI-Adapters als Parameter festgelegt.

**Beispiel:**
```java
@OKW (FN="Username") // FN des GUI-Objektes
public SeInputText Username = new SeInputText( "//*[@id='user_login']" );
```

Entscheidend ist in diesem Beispiel der Ausdruck '"//*[@id='user_login']"'.

Das ist der einfachste falle eines Locators. Das Feld 'User' wird anhand des Attributes 'id' eindeutig erkannt.

Hinweis: Die _XPATH_ Angaben erläutern wir hier nicht, weil das für die OKWLocator-Klasse nicht relevant ist. Wichtig ist lediglich, dass das Feld _User_ mit der _XPATH_-Angaben eindeutig erkannt wird.

Das ganze Frame für _WP-Login_ (Wordpress-Login) sieht wie folg aus:

```java
@OKW (FN="Username") // FN des GUI-Objektes
public SeInputText Username = new SeInputText( "//*[@id='user_login']" );
```


 
