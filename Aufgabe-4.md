![Klassendiagramm zu Aufgabe 4](https://i.postimg.cc/66H6qHDK/aufgabe4.png)

```java

import java.util.ArrayList;
import java.util.List;

/* @author Alexander Schreiner (schrein2@hm.edu)
* Software Engineering Übungsblatt: UML Klassen- und Objektdiagramme
* Aufgabe 4
 */
abstract class Kunde {

    private List<Konto> konten;  // Ein Kunde braucht mindestens ein Konto.

    Kunde(Konto stdKonto) {
        konten = new ArrayList<>();
        konten.add(stdKonto);
    }

    public void addKonto(Konto k) {
        konten.add(k);
    }

}

class Privatkunde extends Kunde {

    private final String vorname;
    private final String nachname;
    private Adresse postAdresse;

    Privatkunde(String nachname, String vorname, Adresse adr, Konto k) {
        super(k);
        postAdresse = adr;
        this.nachname = nachname;
        this.vorname = vorname;

    }
}

class Geschäftskunde extends Kunde {

    private final String firmenname;
    private final Adresse domizilAdresse;

    Geschäftskunde(String name, Adresse domizil, Konto k) {
        super(k);
        firmenname = name;
        domizilAdresse = domizil;
    }
}

class Adresse {

    private final String strasse;
    private int hausnummer;
    private final String plz;
    private final String ort;
    private List<Kunde> inhaber;

    Adresse(String str, String plz, String ort) {
        strasse = str;
        this.plz = plz;
        this.ort = ort;
    }

    public void addKunde(Kunde k) {
        if (inhaber == null) {
            inhaber = new ArrayList<>();
        }
        inhaber.add(k);
    }
}

class Konto {
    private String bezeichnung;
    private final List<Kunde> kunden;  // ein Konto hat mindestens einen Kunden oder mehrere. 
    private geldBetrag kontostand;
    Konto(Kunde Kontoinhaber, String bezeichnung) {
        kunden = new ArrayList<>();
        kunden.add(Kontoinhaber); //Hauptkunde wird über Konstruktor zugewiesen
        kontostand = new geldBetrag(0);
        this.bezeichnung = bezeichnung;
    }

    public void addKunde(Kunde k) {
        kunden.add(k);
    }
    

    public geldBetrag saldo() {
        return kontostand;
    }

    public void einzahlen(geldBetrag eingBetrag) {
        kontostand = new geldBetrag(kontostand.getWert() + eingBetrag.getWert());
    }
}

class geldBetrag {

    private double wert;
    
    geldBetrag(double wert){
        this.wert = wert;
    }
    public double getWert(){
        return wert;
    }
}

```