# Failų ir katalogų hierarchija, navigacija

Komanda, norint pasitikrinti, kurioje failų sistemos vietoje esame yra jau anksčiau minėta **pwd**:

```parallels@ubuntu-linux-22-04-02-desktop:~$ pwd
/home/parallels
```

failų ir katalogų struktūra linukse yra tokio pobūdžio:

**/katalogas/subkatalogas/failas.txt**

reikštų, kad failas *failas.txt* yra subkataloge, kuris yra kataloge. Pvz. /usr/bin/python3 yra paleidžiamasis pythono failas, esantis bin kataloge, kuris yra usr kataloge, kuris jau yra hierarchijos viršuje, ir aukščiau katalogų nėra ir negali būti, t.y. */usr/bin/python3* yra pilnas kelias (path). 


Katalogo turinys peržiūrimas su komanda **ls**:

```parallels@ubuntu-linux-22-04-02-desktop:~$ ls
Desktop    Downloads  Music     Public     Videos
Documents  HELLO      Pictures  Templates
```

su komada **cd** galime naviguoti per katalogus, t.y. po cd nurodome kelią iki katalogo, kuriame norime atsirasti pvz Desktop. 

```
parallels@ubuntu-linux-22-04-02-desktop:~$ cd Desktop
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
'Parallels Shared Folders'
```

Atgal į katalogą galime eiti su **cd ..**

```
parallels@ubuntu-linux-22-04-02-desktop:~$ cd Desktop
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
'Parallels Shared Folders'
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ^C
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ cd ..
parallels@ubuntu-linux-22-04-02-desktop:~$ ls
Desktop    Downloads  Music     Public     Videos
Documents  HELLO      Pictures  Templates
```
matome, kad turime kažkiek turinio. Norėdami išsamesnio vazdo, naudosime **ls -l**:

```parallels@ubuntu-linux-22-04-02-desktop:~$ ls -l
total 36
drwxr-xr-x 2 parallels parallels 4096 Sep 18 12:42 Desktop
drwxr-xr-x 2 parallels parallels 4096 Sep 18 12:34 Documents
drwxr-xr-x 2 parallels parallels 4096 Sep 18 12:34 Downloads
drwxrwxr-x 2 parallels parallels 4096 Sep 18 18:31 HELLO
drwxr-xr-x 2 parallels parallels 4096 Sep 18 12:34 Music
drwxr-xr-x 2 parallels parallels 4096 Sep 18 12:34 Pictures
drwxr-xr-x 2 parallels parallels 4096 Sep 18 12:34 Public
drwxr-xr-x 2 parallels parallels 4096 Sep 18 12:34 Templates
drwxr-xr-x 2 parallels parallels 4096 Sep 18 12:34 Videos
```

dar išsamesnį rezultatą duos **ls -la**:

```parallels@ubuntu-linux-22-04-02-desktop:~$ ls -la
total 84
drwxr-x--- 17 parallels parallels 4096 Sep 18 18:31 .
drwxr-xr-x  3 root      root      4096 Jun 29 12:53 ..
-rw-------  1 parallels parallels   27 Sep 18 13:23 .bash_history
-rw-r--r--  1 parallels parallels  220 Jan  6  2022 .bash_logout
-rw-r--r--  1 parallels parallels 3771 Jan  6  2022 .bashrc
drwx------ 11 parallels parallels 4096 Sep 18 13:28 .cache
drwx------ 11 parallels parallels 4096 Sep 18 13:28 .config
drwx------  2 parallels parallels 4096 Sep 18 13:18 .gnupg
drwx------  3 parallels parallels 4096 Jun 29 17:33 .local
drwxr-xr-x  2 parallels parallels 4096 Sep 18 13:18 .parallels
-rw-r--r--  1 parallels parallels  807 Jan  6  2022 .profile
drwx------  2 parallels parallels 4096 Sep 18 21:05 .ssh
-rw-r--r--  1 parallels parallels    0 Jun 29 17:10 .sudo_as_admin_successful
drwxr-xr-x  2 parallels parallels 4096 Sep 18 12:42 Desktop
drwxr-xr-x  2 parallels parallels 4096 Sep 18 12:34 Documents
drwxr-xr-x  2 parallels parallels 4096 Sep 18 12:34 Downloads
drwxrwxr-x  2 parallels parallels 4096 Sep 18 18:31 HELLO
drwxr-xr-x  2 parallels parallels 4096 Sep 18 12:34 Music
drwxr-xr-x  2 parallels parallels 4096 Sep 18 12:34 Pictures
drwxr-xr-x  2 parallels parallels 4096 Sep 18 12:34 Public
drwxr-xr-x  2 parallels parallels 4096 Sep 18 12:34 Templates
drwxr-xr-x  2 parallels parallels 4096 Sep 18 12:34 Videos
```

Komanda ls turi dar daugybę įvairiausių parametrų, kuriuos galima naudoti, norėdami sužinoti daugiau surinkite *ls --help*. Tai, beje, galioja ir kitoms komandoms. 

Norėdami vizualiau pamatyti, kokia struktūra katalogo, kuriame esate, kaip supervartotojas įdiekite programą konsolėje suvedę *apt install tree* (išsamiau apie paketų diegimą šiek tiek vėliau). Ir paleiskite konsolėje tiesiog komandą **tree**.

```
parallels@ubuntu-linux-22-04-02-desktop:~$ tree
.
├── Desktop
│   └── Parallels Shared Folders -> /media/psf
├── Documents
├── Downloads
├── HELLO
│   └── trecias
├── Music
├── Pictures
├── Public
├── Templates
├── Videos
└── skaitiniai
```

grįžkime prie navigacijos. Nuėjome į katalogą *Desktop*, pažiūrėjome kas jame. Kelias gali būti nurodomas pilnas arba sąntykinis. Tarkime, pakliūti į katalogo **HELLO** **trecias** subkatalogą, galime dviem būdais:

```
parallels@ubuntu-linux-22-04-02-desktop:~$ cd HELLO/trecias
parallels@ubuntu-linux-22-04-02-desktop:~/HELLO/trecias$ 
```

Tai buvo būdas, nurodant sąntykinį kelią. Būdas nurodant pilną kelią atrodytų taip:

```
parallels@ubuntu-linux-22-04-02-desktop:~$ cd /home/parallels/HELLO/trecias
parallels@ubuntu-linux-22-04-02-desktop:~/HELLO/trecias$
```

Norint papulti į aukščiau esantį (motininį) katalogą, tiesiog naudojame komandą *cd ..*. 

```
parallels@ubuntu-linux-22-04-02-desktop:~$ cd Desktop
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
'Parallels Shared Folders'
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ^C
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ cd ..
parallels@ubuntu-linux-22-04-02-desktop:~$ ls
Desktop    Downloads  Music     Public     Videos
Documents  HELLO      Pictures  Templates
```

Žinoma, kelio nurodymas naudojamas ne tik su cd komanda, bet ir su visom komandom, kur galima nurodyti failą ar katalogą kaip komandos objektą, pvz:

```parallels@ubuntu-linux-22-04-02-desktop:/home$ ls parallels
Desktop    Downloads  Music     Public     Videos
Documents  HELLO      Pictures  Templates  skaitiniai
```

# Failų skaitymas

Komanda cat leidžia perskaityti failą tiesiog konsolėje. Tai nėra redaktorius, o tiesiog skaitytuvas. Iš pažiūros, atrodytų nepilnavertis įrankis, tačiau ji labai naudinga. Sakykime norite tiesiog užmesti akį, kas parašyta faile, be jokios rizikos jį sugadinti, darbe su serveriais toks poreikis yra kasdieniškas. Naudojimas elementarus:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ cat skaitalas.txt
Kartu su grupe kinų mokslininkų jie turėjo parengti bendrą ataskaitą apie viruso prigimtį ir apie jo plitimą 
labiausiai apgyvendintoje pasaulio šalyje. Pirmąją kelionės dieną grupės nariai-ne kinai susilinux shellninėse ir mokslinių 
tyrimų institucijose. Tai buvo vasario 16-oji, praėjus daugiau nei savaitei po to, kai Uhano gydytojas, kuris sul
aukė griežto papeikimo ir kaltinimų iš vietos pareigūnų, kai pamėgino įspėti kolegas dėl pavojingo naujojo patogeno
, pats mirė nuo viruso. Li Wenliango mirtis buvo sensacinga žinia Kinijoje, pakursčiusi audringą pasipiktinimą 
socialinėje žiniasklaidoje ir sulaukusi didelio tarptautinio atgarsio. 
```

matote visą failo skaitalas.txt turinį tiesiog konsolėje. Beje, su katėmis nieko bendro komanda neturi, tai tiesiog žodžio con**cat**enate dalis :) 

Komanda tail leidžia perskaityti failo pabaigą. Tarkime, kokio nors log'o paskutines eilutes. Be argumentų komanda tail rodo paskutines 10 failo eilučių:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ tail skaitalas.txt
Kartu su grupe kinų mokslininkų jie turėjo parengti bendrą ataskaitą apie viruso prigimtį ir apie jo plitimą 
labiausiai apgyvendintoje pasaulio šalyje. Pirmąją kelionės dieną grupės nariai-ne kinai susilinux shellninėse ir mokslinių 
tyrimų institucijose. Tai buvo vasario 16-oji, praėjus daugiau nei savaitei po to, kai Uhano gydytojas, kuris sul
aukė griežto papeikimo ir kaltinimų iš vietos pareigūnų, kai pamėgino įspėti kolegas dėl pavojingo naujojo patogeno
, pats mirė nuo viruso. Li Wenliango mirtis buvo sensacinga žinia Kinijoje, pakursčiusi audringą pasipiktinimą 
socialinėje žiniasklaidoje ir sulaukusi didelio tarptautinio atgarsio. 
```

tai pat galime nurodyti, kiek eilučių norime matyti su argumentu -n :

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ tail -n -3 skaitalas.txt
aukė griežto papeikimo ir kaltinimų iš vietos pareigūnų, kai pamėgino įspėti kolegas dėl pavojingo naujojo patogeno
, pats mirė nuo viruso. Li Wenliango mirtis buvo sensacinga žinia Kinijoje, pakursčiusi audringą pasipiktinimą 
socialinėje žiniasklaidoje ir sulaukusi didelio tarptautinio atgarsio. 
```

Komanda **head** veikia analogiškai, kaip ir tail, tik rodo ne failo pabaigą, o pradžią.

<hr>

# Katalogų kūrimas ir trynimas

Paprastai katalogas sukuriamas naudojant **mkdir** komandą:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ mkdir DARVIENAS
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS  'Parallels Shared Folders'  'Untitled Document 1'   skaitalas.txt
```

Gerai įgudus, linux konsolėje daugelį procesų galima atlikti greičiau, negu grafinėje aplinkoje, tai tik vienas iš pavyzdžių. Sukurkime katalogą puslapis, katalogo darbai subkataloge programos:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ mkdir -p darbai/programos/puslapis
```

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ tree
.
├── DARVIENAS
├── Parallels Shared Folders -> /media/psf
├── Untitled Document 1
├── darbai
│   └── programos
│       └── puslapis
└── skaitalas.txt
```

Buvo panaudotas argumentas -p (parent). 
Ištrinkime katalogus galima su **rmdir** 

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ rmdir darbai/programos/puslapis
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ tree
.
├── DARVIENAS
├── Parallels Shared Folders -> /media/psf
├── Untitled Document 1
├── darbai
│   └── programos
└── skaitalas.txt
```

Netuščių katalogų trynimas vyksta šiek tiek kitaip:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ rm -rf darbai
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ tree
.
├── DARVIENAS
├── Parallels Shared Folders -> /media/psf
├── Untitled Document 1
└── skaitalas.txt
```

# Failo sukūrimas, kopijavimas, perkėlimas, pervadinimas, trynimas

### Failo sukūrimas

Tuščias failas linux'e sukuriamas paprastai **touch**:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ touch naujas.txt
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   skaitalas.txt
'Parallels Shared Folders'   naujas.txt
```

### kopijavimas

Paprastas failo kopijavimas vykdomas su komanda **cp**, nurodant kopijuojamą failą ir vietą, kur ketinate kopijuoti:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ cp naujas.txt kitas.txt
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   naujas.txt
'Parallels Shared Folders'   kitas.txt              skaitalas.txt
```

šiuo atveju nukopijavome mūsų ką tik sukurtą failą **naujas.txt** į naują failą **kitas.txt**


Jeigu norite kopijuoti katalogą kuris jau turi savyje failų/tūrino, naudokite **cp -r**:

Galima kopijuoti ir į neegzistuojančius katalogus, tokiu atveju sistema tokį tiesiog juos sukuria:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ cp naujas kitas
cp: -r not specified; omitting directory 'naujas'
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   naujas       skaitalas.txt
'Parallels Shared Folders'   kitas.txt              naujas.txt
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ cp DARVIENAS VISISKAINAUJAS
cp: -r not specified; omitting directory 'DARVIENAS'
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ cp -r DARVIENAS VISISKAINAUJAS
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   kitas.txt   naujas.txt
'Parallels Shared Folders'   VISISKAINAUJAS         naujas      skaitalas.txt
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ 
```

### perkėlimas ir pervadinimas

Perkėlimas ir pervadinimas linux'e yra vienas ir tas pats veiksmas (kopijavimas į naują vietą, senąją kopiją ištrinant), todėl ir komanda nesiskiria - mv.

Jeigu norime failą perkelti, darome taip:


```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   kitas.txt   naujas.txt
'Parallels Shared Folders'   VISISKAINAUJAS         naujas      skaitalas.txt
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ mv naujas.txt naujas
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   kitas.txt   skaitalas.txt
'Parallels Shared Folders'   VISISKAINAUJAS         naujas
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ tree
.
├── DARVIENAS
├── Parallels Shared Folders -> /media/psf
├── Untitled Document 1
├── VISISKAINAUJAS
├── kitas.txt
├── naujas
│   ├── hey
│   └── naujas.txt
└── skaitalas.txt

```

Jeigu norime pervadinti failą:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   kitas.txt   skaitalas.txt
'Parallels Shared Folders'   VISISKAINAUJAS         naujas
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ mv kitas.txt kitas2.txt
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   kitas2.txt   skaitalas.txt
'Parallels Shared Folders'   VISISKAINAUJAS         naujas
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ 
```

### Trynimas

Failų (o praktiškai ir katalogų) trynimui naudojama komanda rm.
* *rm failo_vardas* - ištrinamas failas
* *rm -rf katalogo_pavadinimas* - ištrinamas katalogas su turiniu (jau darėme)
* *rm -f failo_pavadinimas* - trynimas per jėgą (force). Naudojamas, kai sistema nenori leisti trinti ir norint išvengti įvairių dialogų.

Išsibandykite. Trinti taip pat galima ir po kelis failus, nurodant jų pavadinimus:

```
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   kitas2.txt   skaitalas.txt
'Parallels Shared Folders'   VISISKAINAUJAS         naujas
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ rm kitas2.txt
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
 DARVIENAS                  'Untitled Document 1'   naujas
'Parallels Shared Folders'   VISISKAINAUJAS         skaitalas.txt
```

arba naudojant filtravimus, pvz ištrinti visus .py failus galima taip:

```bash
vartotojas@j4sq:~$ rm *.py
vartotojas@j4sq:~$ ls
ataskaita  naujas.txt  rasiniai  skaiciai.txt  svarbu
```

jeigu norite vykdyti didelę operaciją ir bijote suklysti su filtrais, iš pradžių galite prafiltruoti su ls:

```bash
vartotojas@j4sq:~$ ls *.txt
naujas.txt  skaiciai.txt
```

taip pamatysite, kas bus ištrinta vietoje ls panaudojus komandą rm.

Trinkite atsargiai, linux'as neturi ctrl+z, recycle bin šiukšliadėžės ar panašių sugrįžimo atgal galimybių!

## Užduotys:

### Užduotis 1: Sukurti katalogų hierarchiją

* Sukurkite katalogą pavadinimu praktika.
* Sukurkite katalogą duomenys kaip praktika subkatalogą.
* Sukurkite katalogą testai kaip praktika/duomenys subkatalogą.

### Užduotis 2: Sukurti failus

* Sukurkite tuščią failą informacija.txt kataloge praktika.
* Sukurkite tuščią failą testas.txt kataloge praktika/duomenys/testai.

### Užduotis 3: Navigacija

* Eikite į katalogą praktika/duomenys/testai.
* Patikrinkite, kurioje failų sistemos vietoje esate.

### Užduotis 4: Katalogo turinio peržiūra

* Grįžkite į praktika katalogą.
* Peržiūrėkite visą praktika katalogo turinį (įskaitant paslėptus failus).

### Užduotis 5: Failo skaitymas

* Į failą praktika/informacija.txt įrašykite tekstą „Sveiki atvykę į praktikos užduotis“.
* Perskaitykite failo informacija.txt turinį konsolėje.

### Užduotis 6: Failų kopijavimas ir perkėlimas

* Nukopijuokite failą informacija.txt į katalogą praktika/duomenys.
* Perkelkite failą testas.txt į katalogą praktika.

### Užduotis 7: Failų pervadinimas

* Pervadinkite failą informacija.txt į info.txt kataloge praktika.
* Papildomos Užduotys: Sunkesnės Užduotys

### Užduotis 8: Failų paieška kataloguose

* Suraskite visus .txt failus kataloge praktika ir jo subkataloguose.
* Patikrinkite, ar yra failas su žodžiu „testas“ pavadinime.

### Užduotis 9: Failų turinio analizė

* Patikrinkite, kiek eilučių yra faile praktika/informacija.txt.
* Pakeiskite faile informacija.txt visus žodžius „praktikos“ į „mokymosi“.

### Užduotis 10: Katalogo dydžio analizė

* Suskaičiuokite visų failų dydžius kataloge praktika ir parodykite bendrą dydį baitais.
* Patikrinkite, kuris failas kataloge praktika yra didžiausias.

