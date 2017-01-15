## Wieso die Verkettung von Lokatoren?

Das heufigste Verkettung ist die Verkettung der Locatoren von Fenster-Objekt und Kind-Objekte.

Hier mit wird sicher gestellt dasein Kindobjekt auch im erwartetetn Elternobjekt befindet. Ein Eingabe Feld wie User kann in Vielen Fensten vorkommen und der Locator des Feldes kann überall gleich sein.

Nun könnte ohne Verkettung jedes Kind-Objekt einfach die Erkennungseigenschaft des Eltern Objektes mit eingebaut haben. Wenn sich jedoch die Erkennungseigenschaft des Eltern Objektes ändert, dann müssen viele Kind-Objekte Angepasst werden. - Das widerspricht dem DRY-Prinzip.

Eine Lösung ist die Verkettung, die hier im Tutorial gezeigt wird.

## Verkettung von Fenster-Locator und Kind-Objekt Locator
Wie nehmen das bekannt ebeispeil aus dem Tutorial 3 [`Locatoren´]() 

Wir lassen den Locator des Fenster Objektes (`wp_login`) unverändert.
Dieser ist im Konstruktor des Klasse definiert:
```
    public wp_login()
    {
    	super("//body/div[@id='login']/..");
    }
```

der Entscheidende Term ist `"//body/div[@id='login']/.."`. 

Wir erweitern die Kindobjekt um den Locator des Fenster objektes. Diesre soll vorangestellt werden. 
von Fenster und 
```java
@OKW(FN="WP-Login")
public class wp_login extends SeBrowserChild
{

    @OKW (FN="Username")
    public SeInputText Username = new SeInputText("%1$s//*[@id='user_login']", this.getLOCATOR() );

    public wp_login()
    {
    	super("//body/div[@id='login']/..");
    }
}
```