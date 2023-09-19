# Failų ir katalogų hierarchija, navigacija

Komanda, norint pasitikrinti, kurioje failų sistemos vietoje esame yra jau anksčiau minėta *pwd*:

```parallels@ubuntu-linux-22-04-02-desktop:~$ pwd
/home/parallels
```

failų ir katalogų struktūra linukse yra tokio pobūdžio:

*/katalogas/subkatalogas/failas.txt*

reikštų, kad failas *failas.txt* yra subkataloge, kuris yra kataloge. Pvz. /usr/bin/python3 yra paleidžiamasis pythono failas, esantis bin kataloge, kuris yra usr kataloge, kuris jau yra hierarchijos viršuje, ir aukščiau katalogų nėra ir negali būti, t.y. */usr/bin/python3* yra pilnas kelias (path). 


Katalogo turinys peržiūrimas su komanda ls:

```parallels@ubuntu-linux-22-04-02-desktop:~$ ls
Desktop    Downloads  Music     Public     Videos
Documents  HELLO      Pictures  Templates
```

su komada cd galime naviguoti per katalogus, t.y. po cd nurodome kelią iki katalogo, kuriame norime atsirasti pvz Desktop. 

```
parallels@ubuntu-linux-22-04-02-desktop:~$ cd Desktop
parallels@ubuntu-linux-22-04-02-desktop:~/Desktop$ ls
'Parallels Shared Folders'
```

Atgal į katalogą galime eiti su cd ..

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
matome, kad turime kažkiek turinio. Norėdami išsamesnio vazdo, naudosime ls -l:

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

dar išsamesnį rezultatą duos ls -la:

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

* Šiek tiek panagrinėkime ką matome. Pirmame stulpelyje yra leidimų eilutės (permission strings). Jas nagrinėsime paskiausiai. 

* Pati pirma eilutė - total 40, rodo, kiek atminties blokų užima katalogas. Tai yra žemo lygmens (low-level) informacija, aktuali nebent sistemų programuotojui. 

* Toliau turime nuorodų skaičių, iš esmės tai reiškia, kad kataloge darbai rasime iš viso 3 katalogus/subkatalogus ir/ar failus, o tarkime *skaitinai* - 5.

* Sekantys 2 stulpeliai rodo katalogo savininką ir grupę, kuriai jis priklauso. Kai kūrėme vartotoją vartotojas - automatiškai sukūrėme ir grupę jam, tokiu pačiu vardu.

* Toliau turime dydį nurodytą baitais. 

* Data, kada sukurtas ar paskutinį kartą modifikuotas failas.

* Failo ar katalogo pavadinimas. Pirmi du katalogai yra loginės nuorodos. Vienas taškas - katalogo nuoroda į patį save, du taškai - į aukščiau esantį katalogą. Jeigu darytumėm *cd ..*, atsidurtumėm kataloge home. Jeigu *cd .* - atsidurtumėm ten pat, kur ir esame. T.y. neįvyktų nieko, bet tuo pačiu ir neišmestų klaidos. Tai pat yra pavadinimų prasidedančių tašku, pvz *.supersecret* - tai paslėpti failai/katalogai (hidden). Kuomet leidome komandą ls -la, raidė a parametruose reiškė, kad norime matyti ir juos (all). 

Grįžkime prie leidimų eilučių - raidės jose reiškia: 

* d - directory
* r - read
* w - write
* x - execute

Norint suprasti prasmę, eilutes reikia skaidyti į 4 dalis, kaip pavyzdį imkime drwxrwxr-x:

* d - nurodo, kad tai yra katalogas. Jeigu vietoje d būtų brūkšnelis, suprastumėm, kad turime reikalų su failu. 

* rwx - pirma porcija rodo, kokius leidimus turi savininkas, šiuo atveju *vartotojas* gali skaityti, rašyti ir vykdyti.

* rwx - antra porcija - rodo, kokius leidimus turi kiti tos pačios grupės, kuriai priklauso *vartotojas*, vartotojai.

* r-x - trečia - nurodo kokius leidimus turi visi kiti varototojai. Šiuo atveju, rašyti kiti vartotojai negali. Tik skaityti ir vykdyti.

![](777.jpg) paveikslėlyje iliustruota, kam priklauso kokia grupė simbolių. Į skaičius kol kas nekreipkite dėmesio, juos nagrinėsime vėliau.

Komanda ls turi dar daugybę įvairiausių parametrų, kuriuos galima naudoti, norėdami sužinoti daugiau surinkite *ls --help*. Tai, beje, galioja ir kitoms komandoms. 

Norėdami vizualiau pamatyti, kokia struktūra katalogo, kuriame esate, kaip supervartotojas įdiekite programą konsolėje suvedę *apt install tree* (išsamiau apie paketų diegimą šiek tiek vėliau). Ir paleiskite konsolėje tiesiog komandą *tree*.

![](tree.png)

grįžkime prie navigacijos. Nuėjome į katalogą *Desktop*, pažiūrėjome kas jame. Kelias gali būti nurodomas pilnas arba sąntykinis. Tarkime, pakliūti į katalogo **HELLO** **trecias** subkatalogą, galime dviem būdais:

```parallels@ubuntu-linux-22-04-02-desktop:~$ cd HELLO/trecias
parallels@ubuntu-linux-22-04-02-desktop:~/HELLO/trecias$ 
```

Tai buvo būdas, nurodant sąntykinį kelią. Būdas nurodant pilną kelią atrodytų taip:

```parallels@ubuntu-linux-22-04-02-desktop:~$ cd /home/parallels/HELLO/trecias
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

```bash
vartotojas@j4sq:~$ cat skaitiniai/pirmas/geras_skaitalas.txt 
Kartu su grupe kinų mokslininkų jie turėjo parengti bendrą ataskaitą apie viruso prigimtį ir apie jo plitimą 
labiausiai apgyvendintoje pasaulio šalyje. Pirmąją kelionės dieną grupės nariai-ne kinai susilinux shellninėse ir mokslinių 
tyrimų institucijose. Tai buvo vasario 16-oji, praėjus daugiau nei savaitei po to, kai Uhano gydytojas, kuris sul
aukė griežto papeikimo ir kaltinimų iš vietos pareigūnų, kai pamėgino įspėti kolegas dėl pavojingo naujojo patogeno
, pats mirė nuo viruso. Li Wenliango mirtis buvo sensacinga žinia Kinijoje, pakursčiusi audringą pasipiktinimą 
socialinėje žiniasklaidoje ir sulaukusi didelio tarptautinio atgarsio. 
```

matote visą failo geras_skaitalas.txt turinį tiesiog konsolėje. Beje, su katėmis nieko bendro komanda neturi, tai tiesiog žodžio con**cat**enate dalis :) 

Komanda tail leidžia perskaityti failo pabaigą. Tarkime, kokio nors log'o paskutines eilutes. Be argumentų komanda tail rodo paskutines 10 failo eilučių:

```bash
vartotojas@j4sq:~$ tail skaiciai.txt 
8
9
10
11
12
13
14
15
16

```

tai pat galime nurodyti, kiek eilučių norime matyti su argumentu -n :

```bash
vartotojas@j4sq:~$ tail -n 3 skaiciai.txt 
15
16

```

Komanda *head* veikia analogiškai, kaip ir tail, tik rodo ne failo pabaigą, o pradžią.

<hr>

# Katalogų kūrimas ir trynimas

Paprastai katalogas sukuriamas naudojant **mkdir** komandą:

sukūrėme katalogą *ataskaitos*. Sukurkime dar keletą:

```bash
vartotojas@j4sq:~$ mkdir vienas du trys keturi penki
vartotojas@j4sq:~$ ls
ataskaitos  darbai  du  info.txt  keturi  penki  rasiniai  skaiciai.txt  skaitiniai  trys  vienas
```
Gerai įgudus, linux konsolėje daugelį procesų galima atlikti greičiau, negu grafinėje aplinkoje, tai tik vienas iš pavyzdžių. Sukurkime katalogą puslapis, katalogo darbai subkataloge programos:

```bash
vartotojas@j4sq:~$ mkdir -p darbai/programos/puslapis
vartotojas@j4sq:~$ ls darbai/programos/
labas.py  puslapis
```
Buvo panaudotas argumentas -p (parent). 
Ištrinkime neseniai sukurtus katalogus:

```bash
vartotojas@j4sq:~$ rmdir  vienas du trys keturi penki
vartotojas@j4sq:~$ ls
ataskaitos  darbai  info.txt  rasiniai  skaiciai.txt  skaitiniai
```

pamėginkime ištrinti katalogą skaitiniai:

```bash
vartotojas@j4sq:~$ rmdir skaitiniai
rmdir: failed to remove 'skaitiniai': Directory not empty
```

Netuščių katalogų trynimas vyksta šiek tiek kitaip:

```bash
vartotojas@j4sq:~$ rm -rf skaitiniai/
vartotojas@j4sq:~$ ls
ataskaitos  darbai  info.txt  rasiniai  skaiciai.txt
```

# Failo sukūrimas, kopijavimas, perkėlimas, pervadinimas, trynimas

### Failo sukūrimas

Tuščias failas linux'e sukuriamas paprastai:

```bash
vartotojas@j4sq:~$ touch naujas.txt
vartotojas@j4sq:~$ ls
ataskaitos  darbai  info.txt  naujas.txt  rasiniai  skaiciai.txt
```

Galime sukurti nurodant pilną kelią arba subkataloguose, pvz:

```bash
vartotojas@j4sq:~$ touch darbai/programos/helloworld.py
```

Jei norite sukurti ne tuščią failą, paprastai tai daroma prieš failo pavadinimą nurodant redagavimo programos pavadinimą ir tada kelią iki naujo failo, pvz. *nano /kažkur/tekstas.txt*. Bet apie teksto redagavimą kiek vėliau.

### kopijavimas

Paprastas failo kopijavimas vykdomas su komanda cp, nurodant kopijuojamą failą ir vietą, kur ketinate kopijuoti:

```bash
vartotojas@j4sq:~$ cp darbai/programos/helloworld.py .
vartotojas@j4sq:~$ ls
ataskaitos  darbai  helloworld.py  info.txt  naujas.txt  rasiniai  skaiciai.txt
```
šiuo atveju nukopijavome mūsų ką tik sukurtą failą helloworld.py į katalogą, kuriame esame. Tą pačią operaciją galima padaryti būnant bet kuriame failų sistemos kataloge, tarkime:

```bash
vartotojas@j4sq:/$ pwd
/
vartotojas@j4sq:/$ cp /home/vartotojas/darbai/programos/helloworld.py /home/vartotojas/
```
kaip matote, norint atlikti veiksmus su failais mums nereikia kažkur iki jų keliauti. 

Jeigu norite kopijuoti katalogą su visu turiniu, naudosime cp -r:

```bash
vartotojas@j4sq:~$ cp -r darbai ataskaitos
vartotojas@j4sq:~$ ls ataskaitos
darbai
```

Galima kopijuoti ir į neegzistuojančius katalogus, tokiu atveju sistema tokį tiesiog sukuria:

```bash
vartotojas@j4sq:~$ cp -r rasiniai svarbu
vartotojas@j4sq:~$ ls
ataskaitos  darbai  helloworld.py  info.txt  naujas.txt  rasiniai  skaiciai.txt  svarbu
```

Taip pat galima dirbti su keletu objektų, pvz *cp naujas.txt skaiciai.txt svarbu*

### perkėlimas ir pervadinimas

Perkėlimas ir pervadinimas linux'e yra vienas ir tas pats veiksmas (kopijavimas į naują vietą, senąją kopiją ištrinant), todėl ir komanda nesiskiria - mv.

Jeigu norime failą perkelti, darome taip:

```bash
vartotojas@j4sq:~$ ls
ataskaitos  darbai  helloworld.py  info.txt  naujas.txt  rasiniai  skaiciai.txt  svarbu
vartotojas@j4sq:~$ mv info.txt svarbu
vartotojas@j4sq:~$ ls
ataskaitos  darbai  helloworld.py  naujas.txt  rasiniai  skaiciai.txt  svarbu
```

Jeigu norime pervadinti failą:

```bash
vartotojas@j4sq:~$ mv helloworld.py pirmas.py
vartotojas@j4sq:~$ ls
ataskaitos  darbai  naujas.txt  pirmas.py  rasiniai  skaiciai.txt  svarbu
```

Katalogai perkeliami ir pervadinami analogiškai:

```bash
vartotojas@j4sq:~$ mv darbai svarbu
vartotojas@j4sq:~$ ls svarbu
darbai  info.txt  ne_mano  rasinys1.txt  rasinys2.txt
```
pervadinimas:
```bash
vartotojas@j4sq:~$ mv ataskaitos ataskaita
vartotojas@j4sq:~$ ls
ataskaita  naujas.txt  pirmas.py  rasiniai  skaiciai.txt  svarbu
```

### Trynimas

Failų (o praktiškai ir katalogų) trynimui naudojama komanda rm.
* *rm failo_vardas* - ištrinamas failas
* *rm -rf katalogo_pavadinimas* - ištrinamas katalogas su turiniu (jau darėme)
* *rm -f failo_pavadinimas* - trynimas per jėgą (force). Naudojamas, kai sistema nenori leisti trinti ir norint išvengti įvairių dialogų.

Išsibandykite. Trinti taip pat galima ir po kelis failus, nurodant jų pavadinimus:

```bash
vartotojas@j4sq:~$ ls
1.py  2.py  3.py  4.py  ataskaita  naujas.txt  pirmas.py  rasiniai  skaiciai.txt  svarbu
vartotojas@j4sq:~$ rm 1.py 2.py 
vartotojas@j4sq:~$ ls
3.py  4.py  ataskaita  naujas.txt  pirmas.py  rasiniai  skaiciai.txt  svarbu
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
