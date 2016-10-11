## Čo je objektové programovanie
>  Objektovo orientované programovanie sa, nie veľmi prekvapivo, orientuje na objekty. :) Objekty sú v podstate iba štruktúry obsahujúce rôzne premenné a s nimi súvisiace funkcie.

>  Premenné vo vnútri objektov zvyknú byť nazývané members (dátové členy) alebo aj fields (políčka) a funkcie sa volajú methods (metódy). Prečo existujú na ne špeciálne názvy? No aby ste vedeli, že je reč o objektoch.

Matúš Koprda - [Objektovo Orientované Programovanie v normálnej ľudskej reči](http://www.zajtra.sk/programovanie/165/objektovo-orientovane-programovanie-v-normalnej-ludskej-reci)

## Vytvorenie 2 objektov a následné zavolanie 2 metód
```java
// Vytvorenie prvého auta
Auto obj1 = new Auto(); 
// Vytvorenie druhého auta
Auto obj2 = new Auto();
// Zavolanie metody otvor okno na prvom aute
obj1.otvorOkna();
```
## Čo je trieda a jej príklad
Trieda je predpis toho, ako má objekt fungovať, šablóna podľa ktorej sa vytvárajú objekty.
Obsahuje definíciu dátových členov a metód, ktoré bude mať objekt po vytvorení na základe triedy.
```java
// Trieda Auto
public class Auto{
   // Definícia dátových členov
   public boolean mLavePredneOkno;
   public boolean mPravePredneOkno;
   public boolean mLaveZadneOkno;
   public boolean mPraveZadneOkno;
   // Definícia metódy na otvorenie ľavého predného okna
   public void otvorLavePredneOkno(){
      mLavePredneOkno = true;
   }
   .
   .
   .

   // Definícia metódy na otvorenie všetkých okien
   public void otvorOkna(){
      otvorLavePredneOkno();
      .
      .
      .
   }
```
## Dedičnosť
Dedičnosť je jednou zo základných vlastností OOP. Uplatňuje sa pri vytváraní tried na základe iných, už definovaných tried. Umožňuje znovupoužitie už napísanej funkčnosti v rámci iných tried, takzvaných detí (child classes). 
Ako príklad uvediem triedu PolicajneAuto, ktoré bude dediť funkčnosť po triede Auto.
```java
// Trieda PolicajneAuto
// kľúcové slovo extends hovorí že trieda PolicajneAuto preberá funkčnosť po triede Auto
public class PolicajneAuto extends Auto{
   // pridanie dátového člena pre uloženie stavu sirény
   private boolean mSirena;
   
   // funkcia na ovládanie sirény
   public void zmenStavSireny(boolean stav){
       mSirena = stav;
   }
}
```
V uvedenom zdrojovom kóde sme si definovali triedu PolicajneAuto, ktoré okrem funkčnosti triedy Auto obsahuje aj novú funkciu zmenStavSireny, ktorá ovláda sirénu.
```java
// Vytvorenie objektu pomocou triedy PolicajneAuto
PolicajneAuto obj3 = new PolicajneAuto();
// Zavolanie metódy na zapnutie sireny
obj3.zmenStavSireny(true);
// Zavolanie metódy na otvorenie všetkých okien definovanej v triede Auto
obj3.otvorOkna();
```

## Polymorfizmus
Ďalšou zo základných vlastností OOP je polymorfizmus. Predchádzajúca vlastnosť, dedičnosť nám umožňuje znovu použitie funkcionality. Polymorfizmus nám umožňuje upravenie funkcionality rodičovskej triedy. Príkladom je ak chceme vytvoriť triedu dedením inej triedy aby sme mohli využiť už existujúcu funkcionalitu ale zároveň chceme aby naša novovytvorená trieda reagovala v istých situáciách odlišne od rodičovskej triedy. Na ilustráciu uvádzam triedu ViacDveroveAuto ktorá dedí funkcionalitu po vyššie uvedenej triede Auto.
```java
public class ViacDveroveAuto extends Auto{
   // Definícia dátových členov
   public boolean mLavePridavneOkno;
   public boolean mPravePridavneOkno;

   // Definícia metódy na otvorenie všetkých okien pomocou podedených metód
   @Override
   public void otvorOkna(){
      // Zavolanie podedenej metódy
      super.otvorOkna();
      // Zavolanie nových metód
      otvorLavePridavneOkno();
      otvorPravePridavneOkno();
   }

   // Definícia metódy na otvorenie ľavého prídavného okna
   public void otvorLavePridavneOkno(){
      mLavePridavneOkno = true;
   }

   // Definícia metódy na otvorenie pravého prídavného okna
   public void otvorPravePridavneOkno(){
      mPravePridavneOkno = true;
   }
}
```




