# Django Deployment į Linux Serverį #2 - Perkeliame Django Projektą į Serverį

Video - https://www.youtube.com/watch?v=bc4K4L68ZCo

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

Galime surašyti visus modulius: :) 
**pip3 install django**
**pip3 install djangorestframework**
**pip3 install pillow**

Galime paleisti serverį klasikiniu būdu. **python3 manage.py runserver**

Matome viskas pasileido! Bet mums lokalus serveris netinka, einame susikonfiguruosime, kad parodytume savo puslapį plačiam pasauliui :) 

***

<img width="565" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/95aca8fd-3d05-4e36-bfee-18eb934f7f87">
