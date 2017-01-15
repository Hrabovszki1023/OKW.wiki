## Wieso die Verkettung von Lokatoren?

Das häufigste Verkettung ist die Verkettung der Locatoren von Fenster- und Kind-Objekten.

Mit dieser wird sichergestellt, das ein Kind-Objekt sich im erwarteten Elternobjekt befindet. Ein Eingabefeld wie `User` aus dem Beispiel in Tutorial 3, kann in vielen Fenster vorkommen und der Locator des `User` Eingabefeldes kann überall gleich sein.

Nun könnte ohne Verkettung jedes Kind-Objekt einfach die Erkennungseigenschaft des Eltern Objektes mit eingebaut bekommen. Das is von Nachteil, wenn sich die Erkennungseigenschaft des Eltern Objektes ändert. Dann müssen alle Kind-Objekte angepasst werden, die eine Ereknnungseigenschaft des Elternobjektes besitzen. - Eine Solche Anpassung kann aufwendig sein, weil Fehler in der Objekt-Erkennungseigenschaft sich erst während der Ausführung der Test ereknnbar werden. - Und diese vorgehen widerspricht dem DRY-Prinzip.

Eine Lösung ist die Verkettung, wie hierin diesem Tutorial gezeigt wird.

## Verkettung von Fenster-Locator und Kind-Objekt Locator
Wie nehmen das bekannt Beispiel aus dem Tutorial 3 [`Locatoren´]() 

Wir lassen den Locator des Fenster Objektes (`wp_login`) unverändert.
Dieser ist im Konstruktor des Klasse definiert:

```java
public wp_login()
{
    super("//body/div[@id='login']/..");
}
```

der Entscheidende Term ist `super("//body/div[@id='login']/..");`. Hiermit wird in der _XPATH_ Wert
`"//body/div[@id='login']/.."` im LOCATOR-Feld des Fenster abegelgt.

Mit `this.getLOCATOR` kann die Referenz auf denLocator geholt werden.

>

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