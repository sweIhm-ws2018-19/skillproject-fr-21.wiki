```java
/* @author Alexander Schreiner (schrein2@hm.edu)
* Software Engineering Übungsblatt: UML Klassen- und Objektdiagramme
* Aufgabe 4
*/

abstract class Kunde {
	
	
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
	public geldBetrag saldo(){
		
	}
	public void einzahlen(geldBetrag eingBetrag){}
}
class geldBetrag{
	private int value;
	private String currency;
}
```