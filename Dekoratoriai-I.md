Dekoratoriai priima funkcijas, prie tų funkcijų prideda papildomą funkcionalumą, ir grąžina rezultatą. Dekoratorius yra šiek tiek sudėtinga perprasti, ir galbūt praktikoje patiems niekada neprireiks rašyti savo dekoratoriaus. Tačiau jų veikimo principą suprasti reikia todėl, kad su jais nuolat susidursime įvairiuose Python framework'uose. 

Funkcijos: 

```python
def prideti(skaicius):
    return skaicius + 1

prideti(2)
```

Funkcijos perduodamos kaip parametrai:

```python
def labas(vardas):
    return f"Labas {vardas}"

def sokti(vardas):
    return f"{vardas}, pasokim"

def sutikti(func):
    return func("Jonas")

print(sutikti(labas))
print(sutikti(sokti))
```

Funkcijų kūrimas funkcijose

```python
def tevas():
    print("Tevo funkcija")

    def vaikas_1():
        print("Vaikas 1 funkcija")

    def vaikas_2():
        print("Vaikas 2 funkcija")

    vaikas_2()
    vaikas_1()
```

Grąžinti funkciją kaip funkcijos rezultatą:

```python
def tevas(skaicius):
    def vaikas_1():
        return "Pirmas vaikas"

    def vaikas_2():
        return "Antras vaikas"

    if skaicius == 1:
        return vaikas_1
    else:
        return vaikas_2

print(tevas(1)())
print(tevas(2)())
```

Paprastas dekoratorius:

```python
def mano_dekoratorius(func):
    def apvalkalas():
        print("Pradzia")
        func()
        print("Pabaiga")
    return apvalkalas

def pasisveikinti():
    print("labas")

pasisveikinti = mano_dekoratorius(pasisveikinti)

pasisveikinti()
```

Kaip tai atrodytų naudojant @ sintaksę:

```python
def mano_dekoratorius(func):
    def apvalkalas():
        print("Pradzia")
        func()
        print("Pabaiga")
    return apvalkalas

@mano_dekoratorius
def pasisveikinti():
    print("labas")

pasisveikinti()
```

Dekoratorius tai iš esmės yra paprasta funkcija, tad ją galima sukurti kitame faile, importuoti kur norim. Funkcionalumas taip pat, toks, kokio norite patys.

Sukurti failą `dekoratoriai.py` ir įdėti šitą kodą:

```python
def trys_kartai(func):
    def apvalkalas_trys_kartai():
        func()
        func()
        func()
    return apvalkalas_trys_kartai
```
Tada pagrindiniame faile importuoti ir panaudoti:

```python
from dekoratoriai import trys_kartai

@trys_kartai
def pasisveikinti():
    print("Labas!")

pasisveikinti()
```

Jei sukurtume pasisiveikinimo funkciją, kuri turi parametrą - mums mes errorą, kadangi parametras yra, bet dekoratoriaus apvalkalo funkcija parametrų neturi:

```python
from dekoratoriai import trys_kartai


@trys_kartai
def pasisveikinti():
    print("Labas!")

@trys_kartai
def pasisveikinti_2(vardas):
    print(f"Labas, {vardas}")

pasisveikinti()

pasisveikinti_2("Petras")
```

Galima pridėti parametrą dekoratoriaus apvalkalo funkcijai, tačiau tada neveiks dekoratorius su funkcijomis, kurios neturi parametrų arba turi daugiau nei 1

Tam ištaisyti, galima tiesiog naudoti args ir kwargs, kad nurodytumėm, kad funkcija gali turėti viena ar kelis ar iš viso neturėti parametrų. Dekoratorius veiks visais atvejais:

```python
def trys_kartai(func):
    def apvalkalas_trys_kartai(*args, **kwargs):
        func(*args, **kwargs)
        func(*args, **kwargs)
        func(*args, **kwargs)
    return apvalkalas_trys_kartai
```

Jei funkcija kažką turi grąžinti, mums šiuo metu nebegrąžins nieko:

```python
@trys_kartai
def pasisveikinti_3(vardas):
    print(f"Labas, {vardas}!")
    return vardas


print(pasisveikinti_3("Jonas"))
```

Mums grąžinimą reikia nurodyti dekoratoriuje:

```python
def trys_kartai(func):
    def apvalkalas_trys_kartai(*args, **kwargs):
        func(*args, **kwargs)
        func(*args, **kwargs)
        return func(*args, **kwargs)
    return apvalkalas_trys_kartai
```

Praktikoje savo dekoratorių rašymas menkai tikėtinas, tačiau jie labai paplitę pvz. backend'o framework'uose, tokiuose, kaip Django arba Flask.

## Užduotis

Sukurti dekoratorių, kuris atspausdintų į funkciją paduotus parametrus ir grąžinamą reikšmę

Pavyzdžiui:
* Susikuriate funkciją `daugyba(a, b)`, kuri grąžina 2 skaičių sandauga, tai jeigu prie tokios funkcijos pridėtumėte savo sukurtą dekoratorių - turėtų būti išspausdinami skaičiai a ir b, bei tų skaičių sandauga.
