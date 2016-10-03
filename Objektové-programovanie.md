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
Obsahuje definíciu dátových členov a metód ktoré bude mať objekt po vytvorení na základe triedy.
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


