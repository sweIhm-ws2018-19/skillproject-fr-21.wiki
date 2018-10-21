![Klassendiagramm zu Aufgabe 4](https://i.postimg.cc/66H6qHDK/aufgabe4.png)

```java
/* @author Alexander Schreiner (schrein2@hm.edu)
* Software Engineering Übungsblatt: UML Klassen- und Objektdiagramme
* Aufgabe 4
*/

abstract class Kunde {
	private list<konto> konto;  // Ein Kunde braucht mindestens ein oder mehrere Konten.
	
}

class Privatkunde extends Kunde {
	private String vorname;
	private String nachname;
	private Adresse postAdresse;
}
class Geschäftskunde extends Kunde {
	private String firmenname;
	private Adresse domizilAdresse;
}
class Adresse {
	private String strasse;
	private int hausnummer;
	private String plz;
	private String ort;
}
class Konto{
	private String bezeichnung;
        private list<kunde> kunde;  // ein Konto hat mindestens einen Kunden oder mehrere.  
	public geldBetrag saldo(){}
	public void einzahlen(geldBetrag eingBetrag){}
}
class geldBetrag{
	private int value;
	private String currency;
}
```