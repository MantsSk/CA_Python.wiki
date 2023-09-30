Šiandien įdėti savo Django projektą į Linux serverį. Kol kas leisdavome savo svetaine ant lokalaus serverio, ant savo kompiuterio. Su Linux pagalba galėsime savo svetaine pasidalinti su visu internetu.

Serverius galite naudoti įvairius, taip pat ir tų serverių tiekėjų yra įvairių. Šio dokumento gale rasite keletą angliškų tutorialų. 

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

Attach a VLAN ir Backpup sekcijų nenaudojau. Spaudžiu "**Create Linode**"
<img width="1355" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/6142fbd2-2c85-4ac3-8593-b6a60526c704">

***

Viskas! Turime susikūrę Linux serveriuką. Palaukite kelias minutes kol viskas užsikurs ir galėsite jį naudoti tolimesniems tikslams. Po kelių minučių matysite tokį langą:

<img width="1358" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/278a751f-3614-4a74-ad4b-4152bd77c20f">

Galime prie serverio jungtis.

## Prisijungimas prie serverio ir projekto perkėlimas į serverį

Prisijungti prie serverio galime per terminalą. Galime prisijungti per ssh. Savo serverio adresą matysite linode paskyroje. Mano atveju jis yra _139.162.128.150_. Prisijugiame su **ssh root@139.162.128.150**

<img width="558" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/01bf50ff-7861-4d23-a19f-0cb9669de8f3">
<img width="560" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/b9511c29-09e2-45ae-95d2-257ae8e71f06">

***
Dabar galime rašyti komandas kurias išmokome praeitose paskaitose. Pvz mkdir sukurs naują folderį, o ls parodys, kad tas folderis sukurtas. 
<img width="271" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/4b264a78-7a38-4dd0-8163-2ab5a70ff322">

Dabar galime persikelti Django projektą į Linux serverį kurį bandysime parodyti pasauliui :) Jūs, beabejo, galite naudoti savo projektus. 
Naudosiu: https://github.com/MantsSk/CA_Python/tree/master/Django-Deploy/mysite

Atkreipkite dėmesį, kad esu surašęs reikalingus packages į requirements.txt failą. Tai man padės serveryje, nereikės surašinėti po vieno package'o. https://github.com/MantsSk/CA_Python/blob/master/Django-Deploy/mysite/requirements.txt

Pas mane projektas yra CA_Python kataloge. Kad jį persikelti galime naudoti komandą **scp**. Trumpam atsijunkime nuo serverio ir persikelkime projektą į serverį. Atsijungti iš serverio galime suvedę "**exit**"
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


