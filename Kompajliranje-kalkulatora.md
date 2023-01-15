U sljedećim primjerima objašnjeno je kako kompajlirati matrix kalkulator na Linux operacijskom sustavu. Postupak na Windowsima je relativno sličan ali je potrebno prije toga instalirati niz alata, te stoga u to nećemo ulaziti.

Potrebno je prvo instalirati gcc i g++ kompajler, te GNU make. Na Debian based distribucijama to možemo učiniti naredbom:
```
apt install build-essential
```
Zatim kako bi mogli preuzeti git repozitorij sa github-a instalirajte git:
```
apt install git
```
Jednom kada ste instalirali sve potrebne alate možete klonirati repozitorij:
```
git clone https://github.com/brownbird-team/matrix-calculator.git
```
Sada uđite u direktorij repozitorija i započnite kompajliranje:
```
cd matrix-calculator
make
```
Jednom kada je kompajliranje završeno, uđite u direktorij build i pokrenite kalkulator:
```
cd build
./matrix-calc
```