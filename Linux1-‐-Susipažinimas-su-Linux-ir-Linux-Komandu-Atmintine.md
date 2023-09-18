Linux yra operacinė sistema, kurioje sukasi beveik visi jūsų kasdieną vartojami interneto produktai, ar tai būtų Facebook, ar Amazon, ar bet koks kitas jūsų naudojamas servisas. Netgi Microsoft savo Azure paslaugas teikia naudodami ne Windows Server, o Linux, nes reikalingas lankstumas, saugumas ir patikimumas. Jūsų telefonuose taip pat yra modifikuotas linux.

Linux turi šimtus distribucijų. [Čia](https://upload.wikimedia.org/wikipedia/commons/1/1b/Linux_Distribution_Timeline.svg) rasite gana įspūdingą iliustraciją. Distribucija paprastai žiūrint, yra aplink OS branduolį išdėliotas standartinės programinės įrangos paketas. Sakykime, vienoje distribucijoje numatyta naršyklė yra Chromium, kitoje Firefox. Vienoje jau turime sudiegtą apache serverį, o kita distribucija galbūt iš viso skirta TV priedėliui, ir nerasite ten nei ofiso nei kitų nereikalingų programų. Gali skirtis katalogų struktūra, paketų diegimo programa.

Taip pat distribucijos gali turėti skirtingas grafines aplinkas, vienos panašesnės į MacOS, kitos į Windows, dar kitos yra unikalios, linuksinės. Mus domina darbas tarnybinėje stotyje, todėl su grafinėmis aplinkomis nesusidursime. Jos išnaudoja papildomus fizinius serverio resursus, pvz operatyviąją atmintį, procesoriaus pajėgumus, o tai verslui kainuoja papildomus pinigus. Todėl į serverius grafinės aplinkos(beveik niekada) nėra diegiamos.

Kol kas išbandysime Ubuntu, kas yra gana artima mūsų jau įprastoms Windows ir MacOS operacinėms sistemoms. 

Vėlesnėse dalyse, kai dirbsime su serveriu, mūsų naudojama distribucija bus Ubuntu Server. Be Ubuntu, serveriuose šiuo metu populiarios CentOS, Debian, OpenSUSE, Fedora. Yra ir komercinių - RHEL(Red Hat Enterprise Linux), SuSe Enterprise versija. Iš jų kūrėjų galima tikėtis palaikymo ištikus nesklandumams.

Absoliuti dauguma mūsų nagrinėjamų komandų bus generinės - tiks bet kokiai kitai linux distribucijai. 

Kol kas naudosim paprastą Ubuntu, kad susipažinti su Linux ir vėlesnis darbas su serveriu ir Django deploymentu neatrodytų kažkokia juodoji magija :) 

## Linux Ubuntu instaliacija

Pasibandymui galime naudoti Parallels free trial, kuris leis mums įsirašyti Linux Ubuntu VM'a. Galite naudoti ir kitą variantą ar lokalų kompiuterį su Linux. Svarbu tiesiog turėti priėimą prie Linux. Galite naudoti ir kitą distribucija, mes renkamės Ubuntu dėl jo paprastumo. 

Instaliacijos istrukcijos (ant Mac):
1. Parsisiųskite [Parallels](https://www.parallels.com/eu/) ir instaliuokite
2. Paleiskite Parallels ir pamatysite tokį langą:

<img width="857" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/7071a507-9aef-4dd4-948b-0c20262c285b">

3. Paspauskite Other Options
4. Pamatysite tokį langą:

<img width="865" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/7a3fc46b-8cad-4936-ac81-23164a94c2ab">

5. Pasirinkite "Download Ubuntu Linux" ir spauskite "Continue"
6. Kitame lange spauskite "Download"
7. Įrašius matysite "parallels" userį, paspauskite ant jo ir susikurkite naują slaptažodį:

<img width="528" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/f9880304-6fb2-46cb-bef7-8aaeab20e76b">
<img width="612" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/61e84b3e-163b-406a-bd30-92eb558fe233">

8. Dar suinstaliuokite Parallel Tools suvedę slaptažodį ir paspaude "ok"

<img width="413" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/a9622b7d-afb3-440f-9434-74f7695f9417">

9. Restartuokite VM'a, surašykite updeitus jei yra tokių rekomendacijų :)

<img width="413" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/3372c7cf-3124-4ab8-9335-68988b2e0615">

10. Galite naudotis Linux VM'u!

## Failų ir katalogų hierarchija, navigacija.

Atsidarykime terminal, su kuriuo rašysime komandas. 
Komanda, norint pasitikrinti, kurioje failų sistemos vietoje esame yra jau anksčiau minėta *pwd*:

```bash
root@j4sq:~# pwd
/root
```

failų ir katalogų struktūra linukse yra tokio pobūdžio:

*/katalogas/subkatalogas/failas.txt*

reikštų, kad failas *failas.txt* yra subkataloge, kuris yra kataloge. Pvz. /usr/bin/python3 yra paleidžiamasis pythono failas, esantis bin kataloge, kuris yra usr kataloge, kuris jau yra hierarchijos viršuje, ir aukščiau katalogų nėra ir negali būti, t.y. */usr/bin/python3* yra pilnas kelias (path). 

su komada cd galime naviguoti per katalogus, t.y. po cd nurodome kelią iki katalogo, kuriame norime atsidurti, šiuo atveju /home/vartotojas/. 

natūralu, kad norisi pažiūrėti, kas tame kataloge yra. Šiai paskaitai buvo paruošti keletas katalogų ir failų. Katalogo turinys peržiūrimas su komanda ls:

```bash
vartotojas@j4sq:~$ ls
darbai  info.txt  rasiniai  skaitiniai
```

matome, kad turime kažkiek turinio. Norėdami išsamesnio vazdo, naudosime ls -l:

```bash
vartotojas@j4sq:~$ ls -l
total 16
drwxrwxr-x 3 vartotojas vartotojas 4096 May 29 13:51 darbai
-rw-rw-r-- 1 vartotojas vartotojas  100 May 29 13:51 info.txt
drwxrwxr-x 3 vartotojas vartotojas 4096 May 29 13:53 rasiniai
drwxrwxr-x 5 vartotojas vartotojas 4096 May 29 13:55 skaitiniai
```

dar išsamesnį rezultatą duos ls -la:

```bash
total 40
drwxr-xr-x 6 vartotojas vartotojas 4096 May 29 13:54 .
drwxr-xr-x 3 root       root       4096 May 29 10:32 ..
-rw-r--r-- 1 vartotojas vartotojas  220 Sep  1  2015 .bash_logout
-rw-r--r-- 1 vartotojas vartotojas 3771 Sep  1  2015 .bashrc
drwxrwxr-x 3 vartotojas vartotojas 4096 May 29 13:51 darbai
-rw-rw-r-- 1 vartotojas vartotojas  100 May 29 13:51 info.txt
drwxrwxr-x 3 vartotojas vartotojas 4096 May 29 13:50 .local
-rw-r--r-- 1 vartotojas vartotojas  807 Apr  4  2018 .profile
drwxrwxr-x 3 vartotojas vartotojas 4096 May 29 13:53 rasiniai
drwxrwxr-x 5 vartotojas vartotojas 4096 May 29 13:55 skaitiniai
-rw-rw-r-- 1 vartotojas vartotojas    0 May 29 13:54 .supersecret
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

grįžkime prie navigacijos. Nuėjome į katalogą *vartotojas*, pažiūrėjome kas jame. Kelias gali būti nurodomas pilnas arba sąntykinis. Tarkime, pakliūti į katalogo skaitiniai trečią subkatalogą, galime dviem būdais:

```bash
vartotojas@j4sq:~$ cd skaitiniai/trečias/
vartotojas@j4sq:~/skaitiniai/trečias$
```

Tai buvo būdas, nurodant sąntykinį kelią. Būdas nurodant pilną kelią atrodytų taip:

```bash
vartotojas@j4sq:~$ cd /home/vartotojas/skaitiniai/trečias/
vartotojas@j4sq:~/skaitiniai/trečias$ 
```

Tai yra saugesnis būdas programuojant, todėl, kad kur beperkeltumėte programą, komanda suveiks. Tarp kitko, spausdinant ilgesnes komandas pravartu naudotis automatinio užbaigimo funkcija - tiesiog suvedę ilgo kelio fragmentą, spauskite TAB klavišą.

Norint papulti į aukščiau esantį (motininį) katalogą, tiesiog naudojame komandą *cd ..*. Galima peršokti nors ir per visus egzistuojančius lygius aukštyn, naudojant tokią logiką:

```bash
vartotojas@j4sq:~/skaitiniai/trečias$ cd ../..
vartotojas@j4sq:~$ pwd
/home/vartotojas
```

Šį kartą peršokome du lygius. Taip pat galėjome panaudoti tokią logiką:

```bash
vartotojas@j4sq:~/skaitiniai/trečias$ cd ../antras/
vartotojas@j4sq:~/skaitiniai/antras$ 
```

Dabar peršokome katalogu aukščiau, tada nuėjome į katalogą antras. Kur pakliūtumėm iš pagrindinio katalogo vartotojas, suvedę tokią komandą? :)

```bash
vartotojas@j4sq:~$ cd skaitiniai/antras/../trečias/../..
```

Na ir patys išsiaiškinkite, kur pakliūsite, panaudoję cd be jokių argumentų. 

Žinoma, kelio nurodymas naudojamas ne tik su cd komanda, bet ir su visom komandom, kur galima nurodyti failą ar katalogą kaip komandos objektą, pvz:

```bash
vartotojas@j4sq:~$ ls -l skaitiniai/pirmas/
total 0
-rw-rw-r-- 1 vartotojas vartotojas 0 May 29 13:55 geras_skaitalas.txt
```



