# Dobrodošli na matrix-kalkulator dokumentaciju!


## 1. Opis problema
Napraviti program koji će izračunavati računske operacije nad matricama.

Projekt matrix kalkulator je softverski alat koji omogućuje korisnicima izračunavanje
različitih matematičkih operacija nad matricama. Operacije koje korisnik može izvršavati 
su operacije zbrajanja, oduzimanja, množenja matrica sa skalarom i bez, te i druga 
matematička svojstva matrica. Ovaj projekt koristan je za sve učenike, studente i 
ostale ljude koji se bave matematikom, fizikom ili programiranjem jer im omogućuje brzo i 
lako izračunavanje matematičkih operacija nad matricama.

## 2. Matematički model
Korisnik matrix kalkulatora ima mogućnost upisivanje matrica koliko mu ih je potrebno.
Kalkulator sadrži funkcije koje korisniku omogućuju matematičko izračunavanje nad upisanim matricama.
Funkcije koje kalkulator može izvršavati nad matricama:

1.  **Zbrajanje**
2.  **Oduzimanje**
3.  **Množenje**

Tijekom računskih operacija nad matricama, korisnik također može **transponirati** matricu koju želi.

**Analiza matrica** je provjera koje je matrica vrste.

Analiziramo je li matrica:
* Kvadratna
* Nul
* Jedinična
* Gornje trokutasta
* Donje trokutasta
* Dijagonalna
* Simetrična
* Antisimetrična
* Ortogonalna

## 3. Programski kod
Matrix kalkulator napisan je u C++. Popularan je zbog svoje brzine i fleksibilnosti,
što ga čini vrlo pogodnim za različite projekte, kao što je projekt matrix kalkulator.
Program je lako je prenosiv s jednog računala na drugi zbog svoje sposobnosti da se koristi na različitim platformama.
## 4.1. Upute za korisnika
Lista podržanih komandi:
- help                    
> -- ispit ove poruke <br>
- set <ime varijable>     
> -- definira ime varijable <br>
> -- traži od korisnika tip varijable broj/matrica <br><br>
>    **Primjer unosa vrijednosti za jediničnu matricu reda** <br>
> set I <br>
> matrix <br>
> {{1,0,0},{0,1,0},{0,0,1}} <br>
- del <ime varijable> 
> briše definiranu varijablu <br>
**Primjer brisanja matrica I** <br>
> del I    
>-- delete variable of given name
- variables           
> -- ispisuje imena svih varijabli i njihov tip
- print <variable>    
> --ispisuje vrijednost neke varijable
- analyze <variable>
> --provjerava je li matrica Kvadratna nul, jedinična, gornje trokutasta, donje trokutasta, dijagonalna, simetrična, antisimetrična, ortogonalna
- calc <expression>   
>-- računa upisan izraz
- result
-- prikazuje rezultat računa zadnjeg izraza
- save <ime varijable> 
>-- sprema rezultat zadnjeg izraza u neku varijablu
- save <iz> <u>    
>-- prenosi vrijednosti iz jedne varijable u drugu
- exit                
>-- izlazi iz programa

