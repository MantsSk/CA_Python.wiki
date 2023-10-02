Šiandien įdėti savo Django projektą į Linux serverį. Kol kas leisdavome savo svetaine ant lokalaus serverio, ant savo kompiuterio. Su Linux pagalba galėsime savo svetaine pasidalinti su visu internetu.

Serverius galite naudoti įvairius, taip pat ir tų serverių tiekėjų yra įvairių. Šio dokumento gale rasite keletą angliškų tutorialų. 

**PASTABA - Tekstiniame ir Video tutoriale naudojami skirtingi IP :) Nesusimaišykite. **

## Linode Serverio Sukūrimas:

Šį kartą naudosime Linode servisą serveriui sukurti ir naudoti - https://cloud.linode.com/linodes

Jie turi įvairių servisų ir duoda 100 dolerių pasibandymui, tad kelis mėnesius galime talpinti savo svetainę serveryje nemokamai. 

Įeiname į Linode ir spaudžiame "**Create Linode**":

<img width="943" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/bb360fde-4d32-4720-a289-a88edd088b79">

***

Matysite pagrindinį langą kur galite pasirinkti serverio konfiguracijas. Kadangi mes mokėmės Ubuntu, tai pasirinkite Ubuntu (rinkausi Ubuntu 22.04), regioną rinkausi Europietišką. 

***
<img width="851" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/210df4d0-cdb1-44e5-aeb1-4c6488490b40">
***

Dėl serverio konfiguracijos, tai rinkausi Shared CPU, nes mums nereikia kažkokios brangios konfiguracijos. Svetainę keliam tik testavimui. Ateityje jei reikės daugiau greičio ir geresnio veikimo, galite pagalvoti apie brangesnius planus. 
<img width="1300" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/806a3274-b0a4-494c-8559-57a781d62a85">

Susikurkite slaptažodį. Galite prisidėti ir savo SSH raktą, jis leis prisijungti be slaptažodžio (kaip darėme github'e, jei pamiršote https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) 

***
<img width="1080" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/4bae5074-7f5c-46f9-9b87-85aef07125d3">
***

Attach a VLAN ir Backpup sekcijų nenaudojau. Spaudžiu "**Create Linode**"

***
<img width="1355" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/6142fbd2-2c85-4ac3-8593-b6a60526c704">
***


Viskas! Turime susikūrę Linux serveriuką. Palaukite kelias minutes kol viskas užsikurs ir galėsite jį naudoti tolimesniems tikslams. Po kelių minučių matysite tokį langą:

***
<img width="1358" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/278a751f-3614-4a74-ad4b-4152bd77c20f">
***

Galime prie serverio jungtis.

## Prisijungimas prie serverio ir projekto perkėlimas į serverį

Prisijungti prie serverio galime per terminalą. Galime prisijungti per ssh. Savo serverio adresą matysite linode paskyroje. Mano atveju jis yra _139.162.128.150_. Prisijugiame su **ssh root@139.162.128.150**

***
<img width="558" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/01bf50ff-7861-4d23-a19f-0cb9669de8f3">
<img width="560" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/b9511c29-09e2-45ae-95d2-257ae8e71f06">
***

Dabar galime rašyti komandas kurias išmokome praeitose paskaitose. Pvz mkdir sukurs naują folderį, o ls parodys, kad tas folderis sukurtas. 

***
<img width="271" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/4b264a78-7a38-4dd0-8163-2ab5a70ff322">
***

Dabar galime persikelti Django projektą į Linux serverį kurį bandysime parodyti pasauliui :) Jūs, beabejo, galite naudoti savo projektus. 
Naudosiu: https://github.com/MantsSk/Django-Kontrolinis-CAPT2

Atkreipkite dėmesį, kad esu surašęs reikalingus packages į requirements.txt failą. Tai man padės serveryje, nereikės surašinėti po vieno package'o. https://github.com/MantsSk/CA_Python/blob/master/Django-Deploy/mysite/requirements.txt

Pas mane projektas yra CA_Python kataloge. Kad jį persikelti galime naudoti komandą **scp**. Trumpam atsijunkime nuo serverio ir persikelkime projektą į serverį. Atsijungti iš serverio galime suvedę "**exit**"

***
<img width="326" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/80b5d006-aca1-4b3d-b56e-d07d4df83611">
***

Perkelkime django projektą panaudodami komandą scp:

scp -r /Users/mantasskara/Desktop/CA_Python/Django-Deploy root@139.162.128.150:~/ 

Nurodėme, kad būtų perkeltas projektas į serverį į pagrindinę direktoriją.

<img width="573" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/1b446c22-a979-4a42-81d4-9ff4bad30e73">

Jei prisijungsite į serverį ir peržiurėsite failus matysite savo projektą:
<img width="485" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/3efeabaa-595d-4a8e-a7d9-71ed8c46ee95">

Turime projektą! Paskutinis dalykas ką galime padaryti prieš einant prie serverio konfiguravimo tai įsirašyti PIP, aktyvuoti virtualią aplinką ir įsirašyti reikalingus modulius.  Tai padeda išvengti painiavos su kitais projektų komponentais ir užtikrina, kad jūsų projektas veiktų sklandžiai. Tai taip pat leidžia lengvai dalintis projektu su kitais ir išlaiko jūsų serverį tvarkingą ir saugų.

Pirma komanda atsinaujiname viską:
**sudo apt-get update**

Įrašome pip:
**sudo apt install python3-pip -y**

Įrašome venv:
**apt-get install python3-venv**

Aktyvuojame virtualią aplinką projekto viduje:
**python3 -m venv venv** ir **source venv/bin/activate**

Galime surašyti visus modulius, aš tai padarysiu tiesiog panaudodamas requirements.txt failą :) 
**pip3 install -r requirements.txt**
<img width="561" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/55432432-4a0b-420f-9e2d-5b3bdbb9e895">

Galime paleisti serverį klasikiniu būdu. **python3 manage.py runserver**

Matome viskas pasileido! Bet mums lokalus serveris netinka, einame susikonfiguruosime, kad parodytume savo puslapį plačiam pasauliui :) 
<img width="565" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/95aca8fd-3d05-4e36-bfee-18eb934f7f87">

## Serverio deploymentas

### Gunicorn

Gunicorn yra HTTP serveris skirtas paleisti Django svetainę. Jis naudojamas tam, kad:

Padidintų veikimo greitį: Gunicorn yra puikus sprendimas, kuris padeda tvarkyti daugybę HTTP užklausų iš klientų ir paskirstyti jas į jūsų Django programą efektyviai. Tai gerai prisideda prie svetainės greičio ir atsako įvairiomis sąlygomis.

Užtikrintų stabilią ir saugią veikimą: Gunicorn yra stabilus ir saugus HTTP serveris, kuris yra optimizuotas naudoti su Django. Jis apsaugo nuo potencialių saugumo rizikų ir padeda išvengti problemų, kurios gali kilti naudojant kitus serverius.

### Nginx:

Nginx yra web serveris ir atviro kodo įrankis, kuris dažnai naudojamas kaip priekinis serveris (reverse proxy) šalia Gunicorn. Jis naudojamas tam, kad:

Palaikytų statinį turinį: Nginx puikiai tinka prižiūrėti statinį turinį, pavyzdžiui, paveikslėlius, CSS ir JavaScript failus. Tai padidina svetainės apkrovą ir pagreitina jos veikimą.

Užtikrintų saugų ryšį: Nginx yra geras pasirinkimas užtikrinant saugų ryšį tarp kliento ir serverio naudojant HTTPS protokolą. Jis taip pat gali atlikti SSL sertifikatų tikrinimą.

Instaliuojame nginx:
**sudo apt install nginx**

Taip pat į savo venv įsirašome gunicorn:
**pip3 install gunicorn**

Su nano nueiname į Django projekto settings ir įdedame savo IP į **ALLOWED_HOSTS**. Mūsų atveju adresą - 139.162.128.150
<img width="534" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/9957db4f-93a6-40d4-831f-6768d3dc2629">

Sugursime konfiguraciją gunicorn'ui su kuriuo paleidinėsime Django serverį:
<img width="540" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/dcb81808-8fd8-41f1-bfe6-5100915b95c5">

Pačiame conf faile nurodysime tokius dalykus:

```
command = '/root/venv/bin/gunicorn'
pythonpath = '/root/Django-Deploy/mysite'
bind='139.162.128.150:8000'
workers=3
```

Nurodome kur laikome gunicorn (savo venv faile). Tada savo python projekto pathą, tada IP ir portą, bei workers. Išaugome.

Galiausiai galime paleisti naudodami:
**gunicorn -c conf/gunicorn_config.py mysite.wsgi**

Tiesiog nurodome savo config failą ir projekte esantį wsgi failą. 
<img width="566" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/e89c10d5-8110-4c49-8c8e-0fdc9fd02628">

Galime sustabdyti šį servisą ir tada parašyti komandą "bg". Tai leis komandai parašytai prieš tai eiti backgrounde :) 

<img width="562" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/db4fad32-c21b-4bf3-9c6f-487e85da0fd5">

Dabar einame prie nginx, kuris mums padės su statiniais failais ir t.t. Paleidžiame nginx serverį:
**sudo service nginx start**

Einame į projekto settings.py failą ir nurodome tikslų static failų vietą. Aš, kad palengvinti sau darbą terminale nuejau į static folderį ir suvedžiau **pwd** komandą. Pavyzdys apačioje:

<img width="546" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/8eaba6cb-c4fb-487e-b54a-d54c764ee790">

Gavę šitą path, su nano nueiname į projekto settings.py failą ir atnaujiname static failų vietą:
<img width="546" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/065cf892-25d8-463c-aff3-c5a53699b55f">

Paskutinis dalykas ką reikėtų padaryti, tai nginx duoti žinoti apie mūsų tinklapį. Tai padarysime sukurdami konfiguraciją apie mūsų mysite nginx sites_available direktorijoje.

Rašome sudo nano /etc/nginx/sites-available/mysite. Įdedame konfiguraciją:

```
server {
listen 80;
server_name 139.162.128.150;

location /static/ {
root /root/Django-Deploy/mysite/library/static/;
}

location / {
proxy_pass http://139.162.128.150:8000;
}
}
```

Nurodėme serverio vardą, kur laikomi statiniai failai bei proxy lokaciją.

Paskutinis dalykas ką reikia padaryti tai mums visa šitą tinklapio konfiguraciją įjungti. 

Einame į sites_enabled:
**cd /etc/nginx/sites-enabled**

Sukuriame nuorodą į mūsų projektą:
**ln -s /etc/nginx/sites-available/mysite**

Jei parašysite ls, matysite, kad sukurti du projektai:
<img width="570" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/df5b0732-7101-4f22-bddc-21271b15f9e1">

Restartuojame serverį:
sudo systemctl restart nginx

<img width="773" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/4638162d-fed6-41c1-b2fd-82253462fbf4">


Valio, turime paleistą serverį :) Nepamirškite pakeisti DEBUG į FALSE settings.py faile.


