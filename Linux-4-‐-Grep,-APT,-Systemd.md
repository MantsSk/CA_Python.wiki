# IV Dalis

## grep

<hr>

Dažnai mums ieškant kokios nors informacijos paieškoje, nuskaitant visą failą ar katalogą, gauname informacijos perteklių, kuriame sunku atsirinkti, ko reikia. Tokiu atveju labai naudinga naudotis komanda *grep*. 

Tarkime, kad didžiuliame .py faile reikia susirasti, kaip jame skaičiuojamas koks nors, tarkime integralas.

```bash
vartotojas@j4sq:~$ grep integral pid.py 
        :param Ki: The value for the integral gain Ki
            in that direction. Setting output limits also avoids integral windup, since the
            integral term will never be allowed to grow outside of the limits.
        # compute integral and derivative terms
        self._integral += self.Ki * error * dt
        self._integral = _clamp(self._integral, self.output_limits)  # avoid integral windup
        output = self._proportional + self._integral + self._derivative
        return self._proportional, self._integral, self._derivative
            self._integral = last_output if last_output is not None else 0
            self._integral = _clamp(self._integral, self.output_limits)
        self._integral = _clamp(self._integral, self.output_limits)
        This sets each term to 0 as well as clearing the integral, the last output and the last
        self._integral = 0
```

gauname krūvą eilučių, iš kurių žymiai paprasčiau atsirinkti. Jeigu ieškome žodžių kombinacijos, žodžius reikia sudėti į kabutes. O panaudojus argumentą -w *grep* ieškotų tik tos frazės pilno atitikimo, pvz atkarpos *self._integral* jau neberodytų.

```bash
vartotojas@j4sq:~$ grep -w "integral windup" pid.py 
            in that direction. Setting output limits also avoids integral windup, since the
        self._integral = _clamp(self._integral, self.output_limits)  # avoid integral windup
```

naudingi argumentai :

* -i - ignoruoja didžiąsias/mažąsias raides
* -n - nurodo eilučių numerius
* -C *eilučių sk.* - kontekstas, nurodo kiek eilučių prieš ir po reikia parodyti rezultatuose. (-B - before, -A after, šios atitinkamai rodo eilutes prieš ir po atskirai.)

pvz.:

```bash
vartotojas@j4sq:~$ grep -win -C 2 "integral windup" pid.py 
52-            elements, for example: (lower, upper). The output will never go below the lower limit
53-            or above the upper limit. Either of the limits can also be set to None to have no limit
54:            in that direction. Setting output limits also avoids integral windup, since the
55-            integral term will never be allowed to grow outside of the limits.
56-        :param auto_mode: Whether the controller should be enabled (auto mode) or not (manual mode)
--
108-        # compute integral and derivative terms
109-        self._integral += self.Ki * error * dt
110:        self._integral = _clamp(self._integral, self.output_limits)  # avoid integral windup
111-
112-        self._derivative = -self.Kd * d_input / dt
```

Uždavėme komandą surasti tikslią frazę "integral windup", nepaisant didžiųjų/mažųjų raidžių, parodyti eilučių numerius, ir apsupti kontekstu, po 2 eilutes iš viršaus ir apačios.

Grep taip pat pravartus kombinacijoje su kitomis komandomis:

```bash
vartotojas@j4sq:/usr/bin$ ls
'['                                   newgrp
 aa-enabled                           newuidmap
 aa-exec                              NF
 add-apt-repository                   ngettext
 addpart                              nice
 addr2line                            nl
 apt                                  nm
············· ir dar daug daug eilučių.
```

sakykime, kad mus domina tik tie katalogai, kurie turi žodį 'python'

```bash
vartotojas@j4sq:/usr/bin$ ls | grep python
dh_python3
python3
python3.6
python3.6m
python3m
```

T.y. su grep mes apdorojame komandos ls išvestį. Tai tik įžanga į grep, tačiau kasdieniam vartojimui tiek turėtų pakakti. Tačiau tai yra labai galingas įrankis, turintis plačias filtravimo galimybes, palaikantis *search patterns* ir *regex*, iškilus poreikiui turėkite omenyje :)

## history

Tai paprastas, bet labai naudingas įrankis. Tiesiog suvedę history terminale, matysite savo suvestų komandų istoriją. Pvz.:

```bash
vartotojas@j4sq:~$ history
    1  pwd
    2  mkdir rasiniai
    3  mkdir skaitiniai
    4  mkdir darbai
    5  ls
    6  touch info.txt
    7  nano info.txt 
    8  ls
    9  cd darbai
   10  touch darbas1.txt
   11  darbas2.txt
   12  touch darbas2.txt
   13  mkdir programos
   14  ls
   ················ ir dar daug.
```

norėdami įvykdyti pasirinktą komandą iš naujo, neskubėkite copy/paste'inti, galime tiesiog terminale nurodyti šauktuką ir komandos numerį:

```bash
vartotojas@j4sq:~$ !14
ls
batu_dydis.txt  dedes  pid.py  tetos  topsecret.txt
```

History galime naudoti kombinacijoje su tuo pačiu grep, pvz:

```bash
vartotojas@j4sq:~$ history | grep python
   17  python3 labas.py 
  429  ls -l | grep python
  430  ls | grep python
  444  history | grep python
```

Taip nesunkiai rasite primirštas komandas, ssh prisijungimus, kelią iki giliai paslėpto failo ir t.t.

# Paketų diegimas

Debian šeimos linukso distribucijose (viena iš jų yra Ubuntu), naudojamas paketų 'diegėjas' apt - (Advanced Package Tool). Veikimo principas panašus į mobiliųjų platformų 'app-store' ir panašių - distribucijos turi savo programinės įrangos ir OS atnaujinimo repozitorijas, į kurias kreipiasi apt ir saugiai diegia programinę įrangą. OS šią informaciją indeksuoja savo viduje, todėl pirmas dalykas, prieš norint kažką įsidiegti yra tos indeksacijos atnaujinimas, kad Ubuntu žinotų, kokios naujausios programinės įrangos versijos yra prieinamos. Tai daroma konsolėje suvedus *sudo apt update*:

```bash
vartotojas@j4sq:~$ sudo apt update
[sudo] password for vartotojas: 
Hit:1 http://ubuntu-archive.mirror.serveriai.lt bionic InRelease
Hit:2 http://ubuntu-archive.mirror.serveriai.lt bionic-updates InRelease
Hit:3 http://ubuntu-archive.mirror.serveriai.lt bionic-security InRelease
Hit:4 http://archive.canonical.com/ubuntu bionic InRelease                             
Reading package lists... Done                      
Building dependency tree       
Reading state information... Done
1 package can be upgraded. Run 'apt list --upgradable' to see it.
```

šiuo metu įdiegtus paketus atnaujinti galime taip:

```bash
vartotojas@j4sq:~$ sudo apt upgrade
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Calculating upgrade... Done
The following NEW packages will be installed:
  libnetplan0
The following packages ········· etc.
```

Atnaujinti paketus verta todėl, kad juose užlopomos saugumo spragos, galbūt atsiranda kažkokios naujos funkcijos ar geresnis palaikymas.

Toliau seka paketo diegimas, pvz:

```bash
vartotojas@j4sq:~$ sudo apt install htop
Reading package lists... Done
Building dependency tree       
Reading state information... Done
···············
Setting up htop (2.1.0-3) ...
Processing triggers for mime-support (3.60ubuntu1) ...
```

Įdiegėme htop. Htop yra šiek tiek įmantresnis komandos top variantas, išbandykite. Norint išdiegti darome taip:

```bash
vartotojas@j4sq:~$ sudo apt remove htop
··············
Removing htop (2.1.0-3) ...
Processing triggers for mime-support (3.60ubuntu1) ...
vartotojas@j4sq:~$ 
```

Turėkite omenyje, kad jeigu diegiate didelę programą, pvz PostrgeSQL ar Apache serverį, greičiausiai taip paprastai neišdiegsite, todėl, kad diegiasi visas paketas programų, pvz klientas, serveris, dar kažkas. Tokiu atveju tektų pasiieškoti kaip konkrečiai išdiegiamas tas paketas.


## Systemd

systemd yra Linux sistemos ir servisų valdymo įrankis. Naudojamas norint sustabdyti, perkrauti, automatizuoti įvairius procesus, tarkime duomenų bazę ar web-serverį. Išbandykime systemd veikimą. Pradžiai instaliuokime Nginx serverį:

```bash
vartotojas@j4sq:~$ sudo apt install nginx
```

```bash
vartotojas@j4sq:~$ systemctl status nginx
nginx.service - A high performance web server and a reverse proxy s
erver
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: 
enabled)
     Active: active (running) since Wed 2023-09-27 08:38:47 EEST; 2mi
n 57s ago
       Docs: man:nginx(8)
    Process: 7767 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_proces
s on; (code=exited, status=0/SUCCESS)
    Process: 7768 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (co
de=exited, status=0/SUCCESS)
   Main PID: 7769 (nginx)
      Tasks: 3 (limit: 2184)
     Memory: 3.8M
        CPU: 25ms
     CGroup: /system.slice/nginx.service
             ├─7769 "nginx: master process /usr/sbin/nginx -g daemon on; master_
process on;"
             ├─7770 "nginx: worker process" "" "" "" "" "" "" "" "" "" "" "" "" 
"" "" "" "" "" "" "" "" "" "" "" "" "" "" ""
             └─7771 "nginx: worker process" "" "" "" "" "" "" "" "" "" "" "" "" 
"" "" "" "" "" "" "" "" "" "" "" "" "" "" ""
```

matome, kad serveris veikia. Vadinasi, turi kažką rodyti:

<img width="940" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/0314c0e1-3f08-4b3a-948a-ca99ad0b5c69">

Tai yra standartinis nginx serverio  puslapis. 

Sustabdykime serverį:

```bash
vartotojas@j4sq:~$ sudo systemctl stop nginx
```

apsilankę puslapyje pamatysite klaidą. Paleiskime serverį vėl:

```bash
vartotojas@j4sq:~$ sudo systemctl start nginx
```

Jums šios procedūros taps aktualios, kai keisite serverio konfigūrciją, tam kad serveris pasigautų naujus nustatymus reikės jį perkrauti. Dabar galime tik susimuliuoti kažką nelabai tikroviško. Тпштч 'transliuoja' savo demo puslapį iš /var/www/html/index.nginx-debian.html
 failo. Pamodifikuokime jį:

```
sudo nano /var/www/html/index.nginx-debian.html
```
pakeiskime bet kokį paprastą html fragmentą. Perkraukime svetainę:

```

Išsaugome.

pabandę perkrauti puslapį, jokių pokyčių nepamatysime, nes serveris iš inercijos naudoja į atmintį nuskaitytus konfigūracijos failus. Ir tik perkrovę serverį:

```bash
vartotojas@j4sq:/etc/apache2$ sudo systemctl restart nginx
```

Ir po to perkrovę puslapį, pamatysime pokyčius:

<img width="867" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/06df9811-1855-44ab-84d8-2110eb48e557">

## Užduotys:

### Užduotis 1: 
Pakeisti numatytojo nginx puslapio spalvą ir patikrinti rezultatus paleidus serverį - 127.0.0.1

### Papildomos užduotys
* Peržiūrėti kas yra /lib direktorijoj
* Išspausdinti visus failus, kurių pavadinime yra ".so"
* Sukurti direktoriją "my_libs" savo namų direktorijoj
* Nukopijuoti visus failus, kurių pavadinime yra ".so" iš /lib į "my_libs" direktoriją
* Pervadinti "my_libs" direktoriją į "ubuntu_libs"
* Išvesti "tar" komandos manualą į ".tar_manual.txt" failą
* Pakeisti ".tar_manual.txt" prieigos teises taip, kad savininkas: skaito, rašo; grupė: paleidžia, skaito; visi kiti: skaito;
* Peržiūrėti failo turinį
* Peržiūrėti kiek užima failas, įsitikinti, kad jo prieigos teisės teisingos
* Kiek kartų, paskutinėse 100-ame "tar" komandos manualo eilučių minimas žodis "archive"?
* Suarchyvuokite "ubuntu_libs" direktoriją į failą "ubuntu_libs.tar.gz"
* Ištrinkite direktoriją "ubuntu_libs"
* Sukurkite direktorją "archive_contents"
* Išskleiskite "ubuntu_libs.tar.gz" į "archive_contents"
* Išveskite trečią savo panaudotą komandą
* Sukurkite naują naudotoją su administratoriaus teisėmis
* Prisijunkite kaip tas naudotojas
* Peržiūrėkite, kiek ir kokių naudotojų yra sistemoje
* Pabandykite ištrinti "archive_contents" direktoriją
* Grįškite į savo naudotoją, senąjį ištrinkite
