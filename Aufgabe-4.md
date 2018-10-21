![Klassendiagramm zu Aufgabe 4](https://i.postimg.cc/66H6qHDK/aufgabe4.png)

```java
/* @author Alexander Schreiner (schrein2@hm.edu)
* Software Engineering Übungsblatt: UML Klassen- und Objektdiagramme
* Aufgabe 4
*/

abstract class Kunde {
	private list<konto> konten;  // Ein Kunde braucht mindestens ein Konto.
        Kunde(konto stdKonto){
             konten = new list<konto>();
             konten.add(stdKonto);
        }
        public addKonto(konto k){
             konten.add(k);
        }
	
}

class Privatkunde extends Kunde {
	private String vorname;
	private String nachname;
	private Adresse postAdresse;
        Privatkunde(String nachname, String vorname, Adresse adr, Konto k){
             postAdresse = adr;
             this.nachname = nachname;
             this.vorname = vorname;
             super(k);
        }
}
class Geschäftskunde extends Kunde {
	private String firmenname;
	private Adresse domizilAdresse;
        Geschäftskunde(String name, Adresse domizil, Konto k){
             firmenname = name;
             domizilAdresse = domizil;
             super(k);
        }
}
class Adresse {
	private String strasse;
	private int hausnummer;
	private String plz;
	private String ort;
        private list <Kunde> inhaber;
        Adresse(String str, String plz, String ort){
             strasse = str;
             this.plz = plz;
             this.ort = ort;
        }

        public addKunde(Kunde k){
             if(inhaber == null){
                  inhaber = new List<Kunde>();             
             }
             inhaber.add(k);
        }
}
class Konto{
        Konto(kunde Kontoinhaber){
             kunden = new list<kunde>();
             kunden.add(Kontoinhaber); //Hauptkunde wird über Konstruktor zugewiesen
}
        public void addKunde(kunde k){
             kunden.add(k);
}
	private String bezeichnung;
        private list<Kunde> kunden;  // ein Konto hat mindestens einen Kunden oder mehrere.  
	public geldBetrag saldo(){}
	public void einzahlen(geldBetrag eingBetrag){}
}
class geldBetrag{
	private int wert;
	private String währung;
}
```