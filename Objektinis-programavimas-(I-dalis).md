# Objektinis programavimas

Objektinis programavimas – programavimo būdas, naudojant objektus ir jų sąveikas

Objektas – į vieną vienetą (klasę) sutalpintos susijusios savybės ir funkcionalumas (kintamieji, funkcijos ir t.t.)

Kaip sukuriama objekto klasė:

```
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos
```

Objekto klasė duomenų nesaugo. Ji yra lyg instrukcija, pagal kurią sukuriamas objektas (kuris saugo objekto duomenis).

init metodas (konstruktorius) yra automatiškai įvykdomas kuriant objektą. Jame gali būti inicijuojamos savybės (objekto kintamieji), paleidžiami metodai (funkcijos) ir t.t.

Objekto kintamieji vadinami savybėmis (Property), o funkcijos – metodais (Methods)

Kaip sukuriami objektai:

Objekto klasė:

```
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos
```

Sukurti (inicijuoti) objektai:

```
kate1 = Kate("pilka", 4)
kate2 = Kate("juoda", 3)
```

Iškviesti objektai:

```
print(kate1.spalva)
print(kate2.kojos)

# juoda
# 3
```

```
kate2.kojos = 4
print(kate1.kojos)
print(kate2.kojos)

# 4
# 4
```

Kaip sukuriamas metodas (objekto funkcija):

```
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos


    def miaukseti(self):
        print("Miau")
```

```
kate1 = Kate("pilka", 4)
kate1.miaukseti()

# Miau
```


# 4 objektinio programavimo principai:

**Inkapsuliacija** (Encapsulation) – vidiniai objekto (klasės) duomenys yra slepiami ir pasiekiami tik metodais (savybėmis, funkcijomis). Tai leidžia neprisirišti prie vidinės objekto struktūros, jį nesunkiai pakeisti kitu arba pakeisti jo struktūrą, nekeičiant pirminio kodo

**Abstrakcija** (Abstraction) – galimybė naudotis objektais, nesigilinant į tai, kaip jie veikia. Supaprastina objektų naudojimą, sumažina pakeitimų poveikį likusiams kodui

Geras pavyzdys - https://www.pythontutorial.net/python-oop/python-private-attributes

**Kiti du - **paveldimumas** ir **polimorfizmas**, kitoje paskaitoje**

```
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos

    def _judinti_kojas(self):
        pass

    def _ziureti_kur_begi(self):
        pass

    def begti(self):
        self._judinti_kojas()
        self._ziureti_kur_begi()
        print("Bėgu")
```

```
muza = Kate("pilka", 4)
muza.begti()
# Bėgu
```

# Kaip sukurti objektą su skirtingu kiekiu savybių:

```
class Kate:
    def __init__(self, spalva = "juoda", kojos = 4):
        self.spalva = spalva
        self.kojos = kojos
```

```
kate3 = Kate("pilka", 4)
print(kate3.spalva, kate3.kojos)

# pilka 4
```

```
kate4 = Kate()
print(kate4.spalva, kate4.kojos)

# Juoda 4
```

# Kaip sukurti metodą su skirtingu kiekiu argumentų:

```
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos

    def miaukseti(self, zinute = "Miau", kiekis = 1):
        print(zinute * kiekis)
```
```
kate5 = Kate("Juoda", 4)

kate5.miaukseti()
# Miau

kate5.miaukseti("Murrrr", 5)
# MurrrrMurrrrMurrrrMurrrrMurrrr
```

# **1 Užduotis:**

Įgyvendinkite Stačiakampio klasę su šiomis savybėmis:

Ji turi turėti atributus plotis ir aukštis.
Ji turi turėti metodus, skirtus apskaičiuoti stačiakampio plotą ir perimetrą.

Pvz:

```
stačiakampis = Stačiakampis(5, 10)
print("Plotas:", stačiakampis.apskaičiuoti_plotą()) # 50 
print("Perimetras:", stačiakampis.apskaičiuoti_perimetrą()) # 30
```


# Kaip pakeisti objekto spausdinimą (str metodas):

```
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos
```

```
kate5 = Kate("Juoda", 4)
print(kate5)

# <__main__.Kate object at 0x000001CADACB6940>
```

```
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos

    def __str__(self):
        return f"Spalva: {self.spalva}, kojos: {self.kojos}"
```

```
kate5 = Kate("Juoda", 4)
print(kate5)

# Spalva: Juoda, kojos: 4

```

# Simbolių eilutė (String) irgi yra objektas

```
pasisveikinimas = "Sveikas, pasauli"

# Objekto tipas, pavadinimas
print(type(pasisveikinimas))

# <class 'str'>


# Vieta darbinėje atmintyje
print(id(pasisveikinimas))

# 2053418975424


# Reikšmė
print(pasisveikinimas)

# Sveikas, pasauli


print(pasisveikinimas.split())

# ['Sveikas,', 'pasauli']


print(pasisveikinimas.upper())

# SVEIKAS, PASAULI
```

# Kaip objektus sudėti į masyvą ir iš jo išimti:

```
class Kate:
    def __init__(self, spalva, kojos):
        self.spalva = spalva
        self.kojos = kojos


kates = []

kate1 = Kate("Juoda", 4)
kate2 = Kate("Balta", 4)
kate3 = Kate("Pilka", 4)

kates.append(kate1)
kates.append(kate2)
kates.append(kate3)

for kate in kates:
    print(kate.spalva, kate.kojos)

# Juoda 4
# Balta 4
# Pilka 4
```

# Pilna programa:
```
class Kate:
    def __init__(self, vardas, amzius, spalva="juoda"):
        # Savybės:
        self.vardas = vardas
        self.amzius = amzius
        self.spalva = spalva

    # Metodas:
    def miaukseti(self, miauksejimas="Miau", kartai=1):
        print(miauksejimas * kartai)

    def __str__(self):
        return f"Katė vardu {self.vardas}"

    def __repr__(self):
        return f"Katė vardu {self.vardas}"


kates = []

while True:
    pasirinkimas = int(input("Pasirinkite:\n1 - įvesti katę\n2 - peržiūrėti visas kates\n3 - išeiti iš programos\n"))
    if pasirinkimas == 1:
        vardas = input("Įveskite katės vardą")
        amzius = int(input("Įveskite katės amžių"))
        spalva = input("Įveskite katės spalvą")
        kate = Kate(vardas, amzius, spalva)
        kates.append(kate)
    if pasirinkimas == 2:
        for kate in kates:
            print(kate)
    if pasirinkimas == 3:
        print("Viso gero")
        break
```

# 2 užduotis:

Parašyti klasę Sakinys, kuri turi savybę tekstas ir metodus, kurie:

* Gražina tekstą atbulai 
* Gražina tekstą mažosiomis raidėmis 
* Gražina tekstą didžiosiomis raidėmis 
* Gražina žodį pagal nurodytą eilės numerį 
* Gražina, kiek tekste yra nurodytų simbolių arba žodžių 
* Gražina tekstą su pakeistu nurodytu žodžiu arba simboliu 
* Atspausdina, kiek sakinyje yra žodžių, skaičių, didžiųjų ir mažųjų raidžių 
* Susikurti kelis klasės objektus ir išbandyti visus metodus 

Pvz:
mano_sakinys = Sakinys("Mano tekstas yra toks")
print(mano_sakinys.atbulai()) # skot ary satsket onaM

# 3 užduotis:

Sukurti klasę Sukaktis, kuri turėtų savybę data (galima atskirai įvesti metus, mėnesius ir kt.) ir metodus, kurie:

* Atspausdina, kiek nuo įvestos sukakties praėjo metų, savaičių, dienų, valandų, minučių, sekundžių
* Gražina, ar nurodytos sukakties metai buvo keliamieji
* Atima iš nurodytos datos nurodytą kiekį dienų ir gražina naują datą
* Prideda prie nurodytos datos nurodytą kiekį dienų ir gražina naują datą

Pvz:
data1 = Sukaktis(2000, 1, 1, 12, 12)
data1.arKeliamieji() # Keliamieji metai

# 4 užduotis:

Įgyvendinkite Studento klasę ir Kurso klasę su šiomis savybėmis:

Studento klasė turi turėti atributus vardas, amžius ir lytis.
Kurso klasė turi turėti atributus pavadinimas, studentai (sąrašas Studento objektų) ir metodą, skirtą pridėti studentą į kursą.

# 5 užduotis:

Padaryti minibiudžeto programą remiantis OOP principais, kuri:

* Leistų vartotojui įvesti pajamas
* Leistų vartotojui įvesti išlaidas
* Leistų vartotojui parodyti pajamų/išlaidų balansą
* Leistų vartotojui parodyti biudžeto ataskaitą (visus pajamų ir išlaidų įrašus su sumomis)
* Leistų vartotojui išeiti iš programos


