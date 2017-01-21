## Wieso die Verkettung von Lokatoren?

Die häufigste Verkettung ist die von Fenster- und Kind-Objekt Locatoren.

Mit eine solchen Verkettung wird sichergestellt, das ein Kind-Objekt sich im erwarteten Eltern-Objekt befindet. 
Ein Eingabefeld wie `User` aus dem Beispiel in Tutorial 3, kann in vielen Fenster vorkommen und der Locator des `User` Eingabefeldes kann überall gleich sein.

Nun könnte ohne Verkettung jedes Kind-Objekt einfach die Erkennungseigenschaft des Eltern Objektes mit eingebaut bekommen.
Das zieht jedoch immer einen Wartungsaufwand nachsich, wenn sich die Objekt-Erkennungseigenschaft des Eltern-Objektes ändert. Dann müssen alle Kind-Objekte angepasst werden, die eine Objekterkennungseigenschaft des Eltern-Objektes besitzen. - Eine Solche Anpassung kann aufwendig sein, und der Umstand, dass solche Fehler in der Objekt-Erkennungseigenschaft sich erst während der Ausführung der Testfälle offenbaren,  erschärt die Wartung.

Dem DRY-Prinzip gemäß, liegt eine/die Lösung in der Verkettung von Locatoren. Das wird in diesem Tutorial gezeigt.

## Verkettung von Eltern-Objekt Locator und Kind-Objekt Locator
Wir nehmen das Beispiel aus dem [`Tutorial 3 Locatoren´]() und verketten die Locatoren Eltern-Objekt und mit den Kind-Objekten.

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