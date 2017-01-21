## Wieso die Verkettung von Lokatoren?
Mit der Verkettung von Locatoren kann sichergestellt werden, das ein Kind-Objekt nur erkannt wenn es sich richtigen Eltern-Objekt befindet. 
Ein Eingabefeld, wie `User` aus dem Beispiel in [[OKW Tutorial 3: Der Locator|OKW-Tutorial-3:--Der-Locator]], kann in mehreren Fenstern vorkommen und erst in Verbindung mit dem Locator des Eltern-Objektes wird eindeutig klar, welcher `User` genau gemeint ist.

## DRY

Nun könnte ohne Verkettung jedes Kind-Objekt einfach die Erkennungseigenschaft des Eltern Objektes mit eingebaut bekommen.
Das zieht jedoch immer einen Wartungsaufwand nach sich, wenn sich die Objekt-Erkennungseigenschaft des Eltern-Objektes ändert: Dann müssen alle Kind-Objekte angepasst werden, die eine Objekterkennungseigenschaft des Eltern-Objektes besitzen. - Eine Solche Anpassung kann aufwendig sein, und der Umstand, dass solche Fehler in der Objekt-Erkennungseigenschaft sich erst während der Ausführung der Testfälle offenbaren,  erschwert die Wartung.

Dem DRY-Prinzip gemäß, liegt eine/die Lösung in der Verkettung von Locatoren. Das wird in diesem Tutorial gezeigt.

## Verkettung von Eltern-Objekt Locator und Kind-Objekt Locator
Wir nehmen das Beispiel aus dem [[OKW Tutorial 3: Der Locator|OKW-Tutorial-3:--Der-Locator]] und verketten die Locatoren von _Eltern-Objekt_ und _Kind-Objekt_.

### Ziel

Das ziel ist hier, dass der Locator des Eltern-Objektes `wp_login` dem der Locator des Kind-Objektes `User` vorangestellt wird:

* Eltern-Object Locator: `"//body/div[@id='login']/.."`
* Kind-Object Locator: `"//*[@id='user_login']"`

* Username.getLocator() soll "//body/div[@id='login']/..//*[@id='user_login']"

### Eltern-Objekt Locator
Wir lassen den Locator des Eltern-Objektes (`wp_login`) unverändert.
Dieser wird im Konstruktor des Klasse definiert:

```java
public wp_login()
{
    super("//body/div[@id='login']/..");
}
```

Entscheidend ist hier `super("//body/div[@id='login']/..");`. Hiermit wird in der _XPATH_ Wert
`"//body/div[@id='login']/.."` in der Locator Klasse des Fensters abgelegt.

### Die Methoden `getLOCATOR()` und `getLocator()`

Die Methode `getLOCATOR()` holt die Referenz auf den Locator werden.

>**Hinweis:** Jede GUI-Adapter Klasse im paket "se" besitzt intern ein Field vom type OKWLocator!

Daneben existiert die Methode 'getLocator()' (man beachte die GROSS und klein Schreibung!), die (ggf. den vollständig rekursiv aufgelösten) aktuellen Wert des Locators (hier als XPath) zurückgibt.


Wir erweitern die Kind-Objekt um den Locator des Eltern-Objektes. Der XPath des Eltern-Objektes soll dem des Kind-Objektes vorangestellt werden. 

`public SeInputText Username = new SeInputText("%1$s//*[@id='user_login']", this.getLOCATOR() );`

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