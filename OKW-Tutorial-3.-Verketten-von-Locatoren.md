## Wieso die Verkettung von Lokatoren?

Das häufigste Verkettung ist die Verkettung der Locatoren von Fenster- und Kind-Objekten.

Mit dieser wird sichergestellt, das ein Kind-Objekt sich im erwarteten Elternobjekt befindet. Ein Eingabefeld wie `User` aus dem Beispiel in Tutorial 3, kann in vielen Fenster vorkommen und der Locator des `User` Eingabefeldes kann überall gleich sein.

Nun könnte ohne Verkettung jedes Kind-Objekt einfach die Erkennungseigenschaft des Eltern Objektes mit eingebaut bekommen.
Das ist jedoch immer dann von Nachteil, wenn sich die Objekt-Erkennungseigenschaft des Eltern Objektes ändert. Dann müssen alle Kind-Objekte angepasst werden, die eine Objekt-Erkennungseigenschaft des Elternobjektes besitzen. - Eine Solche Anpassung kann aufwendig sein, weil Fehler in der Objekt-Erkennungseigenschaft sich erst während der Ausführung der Test offenbaren werden.

Dem DRY-Prinzip gemäß, liegt die Lösung in der Verkettung von Locatoren. Das wird in diesem Tutorial gezeigt.

## Verkettung von Fenster-Locator und Kind-Objekt Locator
Wie nehmen das Beispiel aus dem Tutorial 3 [`Locatoren´]() 

Wir lassen den Locator des Fenster Objektes (`wp_login`) unverändert.
Dieser wird im Konstruktor des Klasse definiert:

```java
public wp_login()
{
    super("//body/div[@id='login']/..");
}
```

der Entscheidende Term ist `super("//body/div[@id='login']/..");`. Hiermit wird in der _XPATH_ Wert
`"//body/div[@id='login']/.."` in der Locator Klasse des Fensters abgelegt.

Die Methode `getLOCATOR()` holt die Referenz auf den Locator werden.

>**Hinweis:** Jede GUI-Adapter Klasse im paket "se" besitzt intern ein Field vom type OKWLocator!

### Die Methoden `getLOCATOR()` und `getLocator()`
Wie schon erwähnt, die Methode `getLOCATOR()` holt die _Referenz_ auf dieses Field.

Daneben existiert die Methode 'getLocator()' (man beachte die GROSS und klein Schreibung!), die den vollständig rekursiv aufgelösten aktuellen Locator Wert zurückgibt.

get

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