# Django Deployment į Linux Serverį #2 - Perkeliame Django Projektą į Serverį

**Video** - https://www.youtube.com/watch?v=bc4K4L68ZCo

Galime prie serverio jungtis.

## Prisijungimas prie serverio ir projekto perkėlimas į serverį

Prisijungti prie serverio galime per terminalą. Galime prisijungti per ssh. Savo serverio adresą matysite linode paskyroje. Mano atveju jis yra _172.105.247.169_. Prisijugiame su **ssh root@172.105.247.169**

Dabar galime rašyti komandas kurias išmokome praeitose paskaitose. Pvz mkdir sukurs naują folderį, o ls parodys, kad tas folderis sukurtas. 

Dabar galime persikelti Django projektą į Linux serverį kurį bandysime parodyti pasauliui :) Jūs, beabejo, galite naudoti savo projektus. 
Naudosiu: https://github.com/MantsSk/Django_Deployment_Project

Kad projektą persikelti galime naudoti komandą **scp**. Trumpam atsijunkime nuo serverio ir persikelkime projektą į serverį. Atsijungti iš serverio galime suvedę "**exit**"

Perkelkime django projektą panaudodami komandą scp:

scp -r /Users/mantasskara/Desktop/Django_Deployment_Project root@172.105.247.169:~/ 

Nurodėme, kad būtų perkeltas projektas į serverį į pagrindinę direktoriją.

Jei prisijungsite į serverį ir peržiurėsite failus su ls matysite savo projektą:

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
