## Get Set metodai, properties, class ir static metodai

### Inkapsuliacija
```
class Worker:

    def __init__(self, name):
        self.name = name
        self._private_name = name # not really private
        self.__mangled_name = name # not private as well, but hack

w = Worker("Tomas")

print(w.name) # Tomas
print(w._private_name) # Tomas
print(w.__mangled_name) # 'Worker' object has no attribute '__mangled_name'
```

Python nėra privačių atributų ar metodų, bet apatinis brukšnelis **_** TIESIOG ŽYMI, kad atributas ar metodas yra privatus. __ padaro sunkiau prieiti prie tokio atributo ar metodo, bet tai irgi įmanoma:

```
class Worker:

    def __init__(self, name):
        self.name = name
        self._private_name = name # not really private
        self.__mangled_name = name # not private as well, but hack

w = Worker("Tomas")

print(w.name) # Tomas
print(w._private_name) # Tomas
print(w._Worker__mangled_name) # Tomas
```

### Kada gali prireikti inkapsuliacijos? 

```
class Darbuotojas:
    def __init__(self, vardas, pavarde, atlyginimas):
        self.vardas = vardas
        self.pavarde = pavarde
        self.atlyginimas = atlyginimas

domas = Darbuotojas("Domas", "Rutkauskas", 1200)
domas.atlyginimas = -1500
print(domas.atlyginimas)
```

Akivaizdu, kad darbuotojas neigiamos algos gauti negali. Šiuo atveju gali padėti GET/SET metodai

```
class Darbuotojas:
    def __init__(self, vardas, pavarde, atlyginimas):
        self.vardas = vardas
        self.pavarde = pavarde
        self.__atlyginimas = atlyginimas

    def set_atlyginimas(self, naujas):
        if naujas < 0:
            print("Atlyginimas negali būti neigiamas")
        else:
            self.__atlyginimas = naujas

    def get_atlyginimas(self):
        return self.__atlyginimas

domas = Darbuotojas("Domas", "Rutkauskas", 1200)
domas.set_atlyginimas(-1500) # Atlyginimas negali būti neigiamas
print(domas.get_atlyginimas()) # 1200
```

Tačiau tuo pačiu nebegalėsime kodo kviesti šitaip: 
```
print(domas.atlyginimas) # 'Darbuotojas' object has no attribute 'atlyginimas'. Did you mean: 'get_atlyginimas'?
```

Labiau "Pythoniškesnis" būdas būtų naudoti properties. 

### Properties

```
class Darbuotojas:
    def __init__(self, vardas, pavarde, atlyginimas):
        self.vardas = vardas
        self.pavarde = pavarde
        self.__atlyginimas = atlyginimas

    @property
    def atlyginimas(self):
        return self.__atlyginimas

    @atlyginimas.setter
    def atlyginimas(self, naujas):
        if naujas < 0:
            print("Atlyginimas negali būti neigiamas")
        else:
            self.__atlyginimas = naujas


domas = Darbuotojas("Domas", "Rutkauskas", 1200)
print(domas.atlyginimas)
# 1200

domas.atlyginimas = 1500
print(domas.atlyginimas)
# 1500

domas.atlyginimas = -150
# Atlyginimas negali būti neigiamas

print(domas.atlyginimas)
# 1500
```

Dabar galime naudoti tą patį **domas.atlyginimas**, bet tuo pačiu uždėti tam tikrus apribojimus. 

## Skirtingi metodų tipai

### Įprasti metodai su self (instance)

Objekto metodai naudojami atlikti veiksmus ar operacijas, kurios yra specifinės kiekvienam klasės objektui.

```

class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def calculate_bonus(self):
        return self.salary * 0.1

# Create an employee object
emp1 = Employee("John Doe", 5000)
emp2 = Employee("Mee Lee", 250)

print(f"Employee: {emp1.name}") # John Doe
print(f"Bonus: {emp1.calculate_bonus()}") # 500.0

print(f"Employee: {emp2.name}") # Mee Lee
print(f"Bonus: {emp2.calculate_bonus()}") # 25.0
```

### Klases metodai (class methods) 

* Klasės metodai yra susiję su pačia klase, o ne su jos objektais.
* Jie yra apibrėžti naudojant @classmethod dekoratorių ir pirmąjį parametrą paprastai vadina cls, kuris reprezentuoja klasę.
* Klasės metodai gali pasiekti klasės lygio kintamuosius ir atlikti operacijas, kurios susijusios su visa klase, o ne konkrečiais objektais.

```
class Employee:
    num_employees = 0

    def __init__(self, name, salary):
        self.name = name
        self.salary = salary
        Employee.num_employees += 1

    @classmethod
    def get_total_employees(cls):
        return cls.num_employees

# Create employee objects
emp1 = Employee("John Doe", 5000)
emp2 = Employee("Jane Smith", 6000)

# Get the total number of employees
total_employees = Employee.get_total_employees() # Total Employees: 2

print(f"Total Employees: {total_employees}")
```

### Statiniai metodai 

* Statiniai metodai nėra susiję nei su klase, nei su jos objektais. Jie veikia kaip įprasti funkcijos klasėje.
* Jie yra apibrėžti naudojant @staticmethod dekoratorių ir neturi jokių specialių parametrų, tokio kaip self ar cls.
* Statiniai metodai naudojami, kai veiksmas nepriklauso nuo klasės ar jos objektų ir jis gali būti apibrėžtas kaip pagalbinis metodas klasėje.

```
import datetime

class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def calculate_bonus(self):
        return self.salary * 0.1

    @staticmethod
    def is_workday(day):
        if day.weekday == 6 or day.weekday == 7:
            return False
        else:
            return True

# Create an employee object
emp1 = Employee("John Doe", 5000)
emp2 = Employee("Mee Lee", 250)

print(Employee.is_workday(datetime.date(2023,5,26)))

print(f"Employee: {emp1.name}") # John Doe
print(f"Bonus: {emp1.calculate_bonus()}") # 500.0

print(f"Employee: {emp2.name}") # Mee Lee
print(f"Bonus: {emp2.calculate_bonus()}") # 25.0
```

## Užduotys

### 1 Užduotis
Sukurkite klasę “Player”: ​
* Ji turi turėti atributą name, lives (su property ir setter) (reikšmę priskirti ir inicializuojant objektą)​
* Metodą hit, kurį panaudojus žaidėjo gyvybės mažėja​
* Read-only property is_alive, kuris, nebelikus gyvybių, gražintų False

### 2 Užduotis
* Sukurti antra_uzduotis.py failą ir jame parašyti klasę Person. 
* Klasė Person turi būti parašyta taip, kad klasę importavus ir naudojant kitame faile ji veiktų šitaip:​

```
from antra_uzduotis import Person​

p = Person("Mantas", "Skara")​

p.name = "Tomas" ​
print(p.fullname) # Tomas Skara​
print(p.email()) # tomas.skara@gmail.com
p.fullname = "Juozas" # can't set attribute 'fullname'
```

### 3 Užduotis

* Parašyti klasę "Student", kuri turėtų atributus “name” ir “credits”. Vardas gali būti bet koks, kreditų gali būti nuo 0 iki 30. Parašyti klasei metodą, kuris išspausdina studento vardą ir kreditus. Metodas turėtų atlikti tik informacijos spausdinimą (jokios kitos logikos). ​
* Vardas ir kreditai turi turėt galimybę būt priskiriami ir inicializacijos metu:​

s = Studentas("Mantas", -5)​

* Jei kreditų priskiriama 0 ar mažiau(pvz -66), priskirti 0. ​
* Jei kreditų priskiriama 30 ar daugiau(pvz 66), priskirti 30.​
* Panaudoti @property, @property.setter dekoratorius.

### 4 Užduotis

* Perrašyti kurso datų programą naudojant objektinį programavimą. ​
* Leisti įvesti kurso datą, bet tik nuo 2022 metų. Jei įvesti ankstesni metai, tai išprintinti, kad keičiami metai į 2022 ir į juos perkelti. Diena ir mėnuo lieka tie patys.​
* Kursų gali būti įvairių, su skirtingais pavadinimais, paskaitų skaičiumi ir paskaitos valandomis (pvz. 2h, o ne 4h)​
* Galimybė pridėti atšauktų dienų list per atributą.