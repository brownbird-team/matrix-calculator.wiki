Kao što je već spomenuto matrix kalkulator je konzolna aplikacija, za pokretanje preuzmite binarnu datoteku posljednje verzije, ili ukoliko želite sami kompajlirati kod, pogledajte stranicu kompajliranje. Ako ste se odlučili za preuzimanje binarne datoteke, nakon što ste preuzeli datoteku za Vaš OS. Ako se radi o MS Windowsima, jednostavno pokrenite datoteku dvostrukim klikom. Postoji mogućnost da će se Vaš antivirus žaliti. Ako je Vaš OS Linux, navigirajte do direktorija u kojem se nalazi datoteka, postavite ju kao izvršnu i pokrenite:

```
cd /path/to/downloads
chmod u+x ./matrix_calculator_amd64_linux
./matrix_calculator_amd64_linux
```
Nakon pokretanja pokazat će se prompt kalkulatora.
U nastavku možete pročitati opis svake od naredbi koju matrix kalkulator podržava.

    help

    set

    -- definira ime varijable
    -- traži od korisnika tip varijable broj/matrica

    Primjer unosa vrijednosti za jediničnu matricu reda
    set I
    matrix
    {{1,0,0},{0,1,0},{0,0,1}}

    del

    briše definiranu varijablu
    Primjer brisanja matrica I
    del I
    -- delete variable of given name

    variables

    -- ispisuje imena svih varijabli i njihov tip

    print

    --ispisuje vrijednost neke varijable

    analyze

    --provjerava je li matrica Kvadratna nul, jedinična, gornje trokutasta, donje trokutasta, dijagonalna, simetrična, antisimetrična, ortogonalna

    calc

    -- računa upisan izraz

    result -- prikazuje rezultat računa zadnjeg izraza
    save

    -- sprema rezultat zadnjeg izraza u neku varijablu

    save

    -- prenosi vrijednosti iz jedne varijable u drugu

    exit

    -- izlazi iz programa
