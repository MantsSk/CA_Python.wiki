# Loginiai ryšiai
## One to many
sukurkime sistemą, kur vienoje lentelėje bus programuotojai, o kitoje komandos. Vienai komandai gali priklausyti keletas programuotojų (one-to-many):

```sql
CREATE TABLE teams (
  id integer PRIMARY KEY,
  name string
);
```
```sql
CREATE TABLE coders (
  id integer PRIMARY KEY,
  f_name string NOT NULL,
  l_name string NOT NULL,
  email string UNIQUE,
  age integer,
  team_id integer,
  FOREIGN KEY (team_id) REFERENCES teams (id)
);
```
Ryšys sukuriamas išorinio rakto - FOREIGN KEY pagalba. Paskutinėje eilutėje nurodoma, kad team_id stulpelis bus išorinis raktas ir referuos į teams lentelės id, kuris turėtų būti pirminis raktas (unikalus indentifikatorius).

Pridėkime lentelę tasks, kurioje vienas programuotojas galės turėti daug užduočių:

```sql
CREATE TABLE tasks (
	id integer PRIMARY KEY,
	name string,
	coder_id integer,
	FOREIGN KEY (coder_id) REFERENCES coders (id)
);
```

užpildykime pseudo duomenimis:

```sql
INSERT INTO "teams" ("name") VALUES ('Back End');
INSERT INTO "teams" ("name") VALUES ('DevOps');
INSERT INTO "teams" ("name") VALUES ('Front End');

INSERT INTO "coders" ("f_name", "l_name", "email", "age", "team_id") VALUES ('Jonas', 'Jonaitis', 'jj@gmail.com', '20', '1');
INSERT INTO "coders" ("f_name", "l_name", "email", "age", "team_id") VALUES ('Antanas', 'Antanaitis', 'aa@gmail.com', '25', '1');
INSERT INTO "coders" ("f_name", "l_name", "email", "age", "team_id") VALUES ('Juozas', 'Juozaitis', 'jj@hotmail.com', '30', '2');
INSERT INTO "coders" ("f_name", "l_name", "email", "age", "team_id") VALUES ('Petras', 'Petraitis', 'pp@mail.lt', '29', '2');
INSERT INTO "coders" ("f_name", "l_name", "email", "age", "team_id") VALUES ('Virgis', 'Virgutis', 'vv@gmail.com', '21', '3');
INSERT INTO "coders" ("f_name", "l_name", "email", "age", "team_id") VALUES ('Tomas', 'Aidietis', 'ta@imone.lt', '35', '3');

INSERT INTO "tasks" ("name", "coder_id") VALUES ('Sutvarkyti DB', '5');
INSERT INTO "tasks" ("name", "coder_id") VALUES ('Perdaryti dizainą', '1');
INSERT INTO "tasks" ("name", "coder_id") VALUES ('Perdaryti formas', '2');
INSERT INTO "tasks" ("name", "coder_id") VALUES ('Atnaujinti tvarkykles', '6');
INSERT INTO "tasks" ("name", "coder_id") VALUES ('Perkrauti serverius', '5');
INSERT INTO "tasks" ("name", "coder_id") VALUES ('Atnaujinti bibliotekas', '6');
INSERT INTO "tasks" ("name", "coder_id") VALUES ('Pakeisti logotipus', '2');
INSERT INTO "tasks" ("name", "coder_id") VALUES ('Atnaujinti dokumentaciją', '3');
INSERT INTO "tasks" ("name", "coder_id") VALUES ('Ištestuoti programą', '4');
INSERT INTO "tasks" ("name", "coder_id") VALUES ('Perdaryti API', '4');
```


## One to one

Retai naudojamas ryšys, nes galima paprasčiausiai sudėti duomenis į tą pačią lentelę. Tarkime, kad norime paslėpti dalį informacijos, kad nesimatytų pagrindinėje lentelėje:

```sql
CREATE TABLE passwords (
	id integer PRIMARY KEY,
	coder_id integer UNIQUE,
	pwd string,
	FOREIGN KEY (coder_id) REFERENCES coders (id)
);
```

Ryšys kuriamas taip pat, kaip ir one to many, tik išoriniam raktui pritaikomas UNIQUE apribojimas. Užpildykime:

```sql
INSERT INTO "passwords" ("coder_id", "pwd") VALUES ('1', '12345');
INSERT INTO "passwords" ("coder_id", "pwd") VALUES ('2', 'verisykret');
INSERT INTO "passwords" ("coder_id", "pwd") VALUES ('3', 'qwerty');
INSERT INTO "passwords" ("coder_id", "pwd") VALUES ('4', 'uauauai');
INSERT INTO "passwords" ("coder_id", "pwd") VALUES ('5', 'slaptazodis');
INSERT INTO "passwords" ("coder_id", "pwd") VALUES ('6', 'barzda');
```

## Many to many

Sakykime, kad reikia darbuotojus kažkaip susieti su turimomis kompetencijomis. Pirmiausia sukurkime lentelę skills:

```sql
CREATE TABLE skills (
  id integer PRIMARY KEY,
  name integer
);
```

užpildykime duomenimis:

```sql
INSERT INTO "skills" ("name") VALUES ('Python');
INSERT INTO "skills" ("name") VALUES ('JS');
INSERT INTO "skills" ("name") VALUES ('CSS');
INSERT INTO "skills" ("name") VALUES ('Go');
INSERT INTO "skills" ("name") VALUES ('AWS');
INSERT INTO "skills" ("name") VALUES ('Linux');
```

Turime situaciją, kai daug žmonių gali turėti daug kompetencijų ir atvirkščiai. Gaunasi many-to-many ryšys. Tam, kad susikurtų toks ryšys, turime turėti tarpinę lentelę:

```sql
CREATE TABLE coders_skills (
	coder_id integer,
	skill_id integer,
	FOREIGN KEY (coder_id) REFERENCES coders (id),
	FOREIGN KEY (skill_id) REFERENCES skills (id)
  );
```

Lentelėje yra tik du išoriniai raktai, ji yra techninė, saugo tik ryšius. Užpildykime:

```sql
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('1', '2');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('1', '3');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('2', '2');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('2', '3');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('3', '1');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('3', '4');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('4', '1');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('4', '6');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('5', '4');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('5', '5');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('6', '5');
INSERT INTO "coders_skills" ("coder_id", "skill_id") VALUES ('6', '6');
```

Galutinis mūsų duomenų bazės variantas atrodo taip:
![Pvz](https://user-images.githubusercontent.com/22573801/179459822-7bd68536-66e0-45b9-988e-4d8348b8abce.PNG)

Sugeneruota su DBSchema:
https://dbschema.com/


Naudingos iliustracijos ir pavyzdžiai:
https://www.tutorialsteacher.com/sqlserver/tables-relations

https://medium.com/@emekadc/how-to-implement-one-to-one-one-to-many-and-many-to-many-relationships-when-designing-a-database-9da2de684710

## ON DELETE and ON UPDATE Actions (PAPILDOMAI)

Papildomai galite pasiskaityti čia - https://www.sqlite.org/foreignkeys.html (4.3 sekcija). Galime nustatyti veiksmus, kurie bus pritaikomi duomenims jei duomenys į kuriuos referuoja Foreign Key keisis. 

## Užduotis

```
* Sukurti 5 lenteles: darbuotojų, darbuotojų duomenų, departamentų, darbuotojų-departamentų bei darbuotojų kas dien darbo laiko pradžios.
* Darbuotojų lentelė turi turėti vardą, pavardę bei gimimo datą
* Darbuotojų duomenų lentelė turi turėti darbuotojo id, el.paštą bei telefoną
* Departamentų lentelė turi turėti departamento pavadinimą
* Darbuotojų-departamentų lentelė turi turėti tik darbuotojo ir departamento kuriame dirba darbuotojas id
* Darbuotojų darbo pradžios lentelė turi turėti darbuotojų id bei darbuotojo darbo pradžios data/laiką
* Sudaryti ryšius:
  * Vienas darbuotojas gali turėti tik vieną duomenų įrašą
  * Vienas darbuotojas gali turėti daug darbo pradžios laikų 
  * Vienas darbuotojas gali dirbti keliuose departamentuose
  * Viename departamente gali dirbti keli darbuotojai
* Pridėti ištrynimo veiksmus:
  * Jei ištrinamas darbuotojas:
    * Darbuotojų duomenų lentelėje eilutė su tuo ištrinto darbuotojo ID turi išsitrinti
    * Darbuotojų darbo pradžios lentelėje eilutės su tuo ištrinto darbuotojo ID turi gauti NULL reikšmę vietoje darbuotojo ID
    * Darbuotojų-departamentų lentelėje eilutės su tuo ištrinto darbuotojo ID turi išsitrinti
  * Jei bandoma trinti departamentą:
    * Jei Darbuotojų-departamentų lentelėje egzistuoja bent viena eilutė su bandomo trinti departamento ID - eilutę ištrinti turi būti draudžiama
```

<details>
  <summary>Atsakymas</summary>
  
  ```
  
CREATE TABLE employees (
    id INTEGER PRIMARY KEY,
    first_name TEXT,
    last_name TEXT,
    birthdate DATE
);

CREATE TABLE contact_details (
    id INTEGER PRIMARY KEY,
    employee_id INTEGER UNIQUE,
    email TEXT,
    phone TEXT,
    FOREIGN KEY (employee_id) REFERENCES employees (id) ON DELETE CASCADE
);

CREATE TABLE departments (
    id INTEGER PRIMARY KEY,
    title TEXT
);

CREATE TABLE clock_in_times (
    id INTEGER PRIMARY KEY,
	employee_id INTEGER,
	timestamp DATE,
	FOREIGN KEY (employee_id) REFERENCES employees (id) ON DELETE SET NULL
);

CREATE TABLE employees_departments (
    id INTEGER PRIMARY KEY,
    employee_id INTEGER,
    department_id INTEGER,
    FOREIGN KEY (employee_id) REFERENCES employees (id) ON DELETE CASCADE,
    FOREIGN KEY (department_id) REFERENCES departments (id) ON DELETE RESTRICT
);

INSERT INTO departments VALUES (1, 'Department 1');
INSERT INTO departments VALUES (2, 'Department 2');
INSERT INTO departments VALUES (3, 'Department 3');
INSERT INTO departments VALUES (4, 'Department 4');

INSERT INTO employees VALUES (1, 'Jonas', 'Jonaitis', '2000-11-11');
INSERT INTO employees VALUES (2, 'Petras', 'Petraitis', '1999-06-04');
INSERT INTO employees VALUES (3, 'Rokas', 'Rokaitis', '1978-02-22');
INSERT INTO employees VALUES (4, 'Antanas', 'Antanaitis', '1988-01-15');
INSERT INTO employees VALUES (5, 'Jurgis', 'Jurgaitis', '1967-10-01');

INSERT INTO contact_details VALUES (1, 1, 'jonas@mail.com', '862332323');
INSERT INTO contact_details VALUES (2, 2, 'petras@mail.com', '867442312');
INSERT INTO contact_details VALUES (3, 3, 'rokas@mail.com', '869995324');
INSERT INTO contact_details VALUES (4, 4, 'antanas@mail.com', '867775342');
INSERT INTO contact_details VALUES (5, 5, 'jurgis@mail.com', '861111111');

INSERT INTO clock_in_times VALUES (1, 1, '2022-11-11 11:11');
INSERT INTO clock_in_times VALUES (2, 1, '2022-11-12 11:11');
INSERT INTO clock_in_times VALUES (3, 1, '2022-11-13 11:11');

INSERT INTO clock_in_times VALUES (4, 2, '2022-11-11 11:11');
INSERT INTO clock_in_times VALUES (5, 2, '2022-11-12 11:11');
INSERT INTO clock_in_times VALUES (6, 2, '2022-11-13 11:11');

INSERT INTO clock_in_times VALUES (7, 3, '2022-11-11 11:11');
INSERT INTO clock_in_times VALUES (8, 3, '2022-11-12 11:11');
INSERT INTO clock_in_times VALUES (9, 3, '2022-11-13 11:11');

INSERT INTO clock_in_times VALUES (10, 4, '2022-11-11 11:11');
INSERT INTO clock_in_times VALUES (11, 4, '2022-11-12 11:11');
INSERT INTO clock_in_times VALUES (12, 4, '2022-11-13 11:11');

INSERT INTO clock_in_times VALUES (13, 5, '2022-11-11 11:11');
INSERT INTO clock_in_times VALUES (14, 5, '2022-11-12 11:11');
INSERT INTO clock_in_times VALUES (15, 5, '2022-11-13 11:11');


INSERT INTO employees_departments VALUES (1, 1, 1);
INSERT INTO employees_departments VALUES (2, 2, 1);
INSERT INTO employees_departments VALUES (3, 1, 2);
INSERT INTO employees_departments VALUES (4, 2, 2);

INSERT INTO employees_departments VALUES (5, 4, 3);
INSERT INTO employees_departments VALUES (6, 3, 3);
INSERT INTO employees_departments VALUES (7, 4, 4);
INSERT INTO employees_departments VALUES (8, 3, 4)
  ```  
</details>