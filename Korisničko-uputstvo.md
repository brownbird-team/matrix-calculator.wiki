## Pokretanje kalkulatora
Kao što je već spomenuto matrix kalkulator je konzolna aplikacija, za pokretanje preuzmite binarnu datoteku posljednje verzije, ili ukoliko želite sami kompajlirati kod, pogledajte stranicu kompajliranje.
Ako ste se odlučili za preuzimanje binarne datoteke, nakon što ste preuzeli datoteku za Vaš OS. Ako se radi o MS Windowsima, jednostavno pokrenite datoteku dvostrukim klikom. Postoji mogućnost da će se Vaš antivirus žaliti. Ako je Vaš OS Linux, navigirajte do direktorija u kojem se nalazi datoteka, postavite ju kao izvršnu i pokrenite:

```
cd /path/to/downloads
chmod u+x ./matrix_calculator_amd64_linux
./matrix_calculator_amd64_linux
```
Nakon pokretanja pokazat će se prompt kalkulatora.
```
calculator>
```

## Naredbe kalkulatora
U nastavku možete pročitati opis svake od naredbi koju matrix kalkulator podržava.


### help
Ispisuje listu naredbi koje kalkulator podržava, uz kratak opis svake naredbe.

### set \<ime\>
Pokreće postupak definiranja vrijednosti varijable danog imena. Nakon što ste pozvali naredbu potrebno je odabrati je li dana varijabla broj (number) ili matrica (matrix). Jednom kada ste odabrali tip varijable, upišite vrijednost koju želite da varijabla poprimi.

Slijedi primjer upisa broja u varijablu pod imenom A:
```
calculator> set A
Set type of variable [number/matrix] or c to cancel: number
Enter number to store in the variable: 12.3
Number stored successfully
```
Slijedi primjer upisa matrice u varijablu pod imenom B:
```
calculator> set B
Set type of variable [number/matrix] or c to cancel: matrix
Enter matrix to store in the variable: {{1,2,3},{4,5,6}}
Matrix stored successfully
```
### del \<ime\>
Nepovratno briše varijablu danog imena iz memorije kalkulatora.

### variables
Ispisuje listu svih trenutno deklariranih varijabli i kojeg su tipa

### print \<ime\>
Ispisuje sadržaj varijable danog imena i kojeg je sadržaj tipa

### analyse \<ime\>
Ukoliko je dana varijabla matrica, provjerava je li dana matrica:
- Kvadratna
- Nul matrica
- Jedinična
- Gornje trokutasta
- Donje trokutasta
- Dijagonalna
- Simetrična
- Asimetrična
- Ortogonalna

Ako je dana varijabla broj, nema funkciju.

### calc \<izraz\>
Izračunava dani matematički izraz, izraz može sadržavati prethodno definirane varijable.

Primjer korištenja naredbe calc. U primjeru, sadržaj varijable A je broj 12.3
```
calculator> calc A+3*2
Result [Number]: 18.3
```
Operatori koje naredba calc podržava su:
- **+** Zbrajanje<br>
  Zbrajati je moguće dva broja ili dvije matrice
- **-** Oduzimanje<br>
  Oduzimati je moguće broj brojem ili matricu matricom.
- **\*** Množenje<br>
  Množiti se mogu dvije ulančane matrice, matricu sa brojem, ili broj sa brojem.
- **/** Djeljenje<br>
  Ovaj operator moguće je koristiti isključivo sa brojevima, jer se matricu ne može djeliti niti se matricom može djeliti.
- **^** Eksponent<br>
  ovaj operator ima više značenja ovisi koristi li se sa brojevima ili matricama, kada se koristi sa brojevima potencira prvi operand (bazu) drugim operandom (eksponentom), a kada se koristi sa matricama, vrši određenu funkciju nad matricom. Jedina trenutno dostupna funkcija koju je moguće vršiti nad matricom je  **T** odnosno transponiranje matrice.

Primjer transponiranja matrice:
```
calculator> calc B^T
Rasult [Matrix]:
/                \
|      1      4  |
|      2      5  |
|      3      6  |
\                /
```

### result
Ispisuje rezultat i tip rezultata posljednje matematičke operacije koja je izvršena naredbom calc

### saveres \<ime\>
Pohranjuje rezultat posljednje matematičke operacije u varijablu danog imena.

### save \<ime_izvora\> \<ime_odredišta\>
Pohranjuje vrijednost varijable čije je ime dano kao prvi argument, u varijablu čije je ime dano kao drugi argument. Ako je izvorišna varijabla nedefinirana, odnosno ne postoji, tada će odredišna varijabla također postati nedefinirana, odnosno ponašat će se kao da ne postoji.

Primjer pohrane vrijednosti nepostojeće varijable u postojeću:
```
calculator> variables
Variables defined:

- [Number] -- A
- [Matrix] -- B

calculator> save D A
Saving content of variable D into A

calculator> print A
Variable is undefined
```

### exit
Zaustavlja aplikaciju matrix kalkulator.