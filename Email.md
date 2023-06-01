# Email

Prieš atliekant įvairius bandymus su laiškų siuntimu python'e, rekomenduotina susikurti tam skirtą pašto dėžutę (gmail veikia visai neblogai). Susikūrus dėžutę, reikia susikurti programų slaptažodį. Tam reikia padaryti kelis dalykus:

1. Įjungti dviejų veiksmų autentikacija ir spustelti šį mygtuką (dešinėje trikampėlį): 
<img width="859" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/bdb838c6-cc34-42b6-bbea-28869856f57f">

2. Nuvažiuoti apačioje ir pasirinkti "Programų slaptažodžiai", spustelti ant mygtuko:
<img width="749" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/717676c3-57fd-48dd-b359-c4e7fe67c958">

3. Spustelkite generuoti slaptažodį:
<img width="863" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/45b7bde3-6169-42d8-922f-ea4775235f44">

Jums turėtų būt išmestas slaptažodis kurį galėsite naudoti Python programoje. Nesidalinkite juo su kažkienuo kitu ir nesaugokite į viešai prieinamas vietas (pvz public github repozitorija)

### Pavyzdys:

```
import smtplib # biblioteka susikalbėjimui su pašto serveriu
from email.message import EmailMessage
from slaptazodis import password # importuoju slaptažodį, 
                                 # (galima nurodyti ir tiesiai į parametrus)

# elementarios email žinutės sukūrimas:
email = EmailMessage()
email['from'] = 'Vardas Pavardė'
email['to'] = 'adresatas@gmail.com'
email['subject'] = 'email from python'

email.set_content('Sveiki adresate,\n\nČia yra laiško turinys\n\npagarbiai, siuntėjas')

with smtplib.SMTP(host='smtp.gmail.com', port=587) as smtp:
    smtp.ehlo() # žiūrėkite, kaip į pasisveikinimą su serveriu
    smtp.starttls() # inicijuojame šifruotą kanalą
    smtp.login('testavimui2020@gmail.com', password) # nurodome prisijungimo duomenis
    smtp.send_message(email) # išsiunčiame žinutę
```

![image](https://github.com/MantsSk/CA_Python/assets/22573801/6339e8da-5c43-4f38-a69c-58497a46678d)

Čia yra paprasta programėlė, kurioje matosi visas laiškų siuntimo mechanizmas. Komentaruose matome šiek tiek detalių.

### 1 užduotis

Susikurkite bandomąją pašto dėžutę. Išsiųskite iš jos sau paprastą laišką.



## HTML laiškų siuntimas

Susikurkime HTML laišką:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <style>
        body {background-color: black;}
        h1   {color: blue;}
        p    {color: goldenrod;}
        </style>
    <title>Laiškas</title>
</head>
<body>
    <h1>Sveiki,</h1>
    <p>Bacon ipsum dolor amet beef jerky corned beef, 
        buffalo pork loin tail flank. Burgdoggen t-bone 
        pastrami capicola frankfurter hamburger. Buffalo leberkas 
        jowl ground round, hamburger meatball porchetta short loin 
        bresaola drumstick t-bone chislic boudin corned beef swine. 
        Hamburger jerky biltong prosciutto.</p>
</body>
</html>
```

Dabar python'o dalis:

```
import smtplib
from email.message import EmailMessage
from slaptazodis import password

with open('index.html', 'r') as f:
    html = f.read()

email = EmailMessage()
email['from'] = 'Antanas Šampanas'
email['to'] = 'adresatas@gmail.com'
email['subject'] = 'email from python'

email.set_content(html, 'html')

with smtplib.SMTP(host='smtp.gmail.com', port=587) as smtp:
    smtp.ehlo()
    smtp.starttls()
    smtp.login('testavimui2020@gmail.com', password)
    smtp.send_message(email)
```

Sukurdami žinutės objektą, .set_content parametruose nurodome, kintamąjį su turiniu, ir kad norėsime 'html' formato. Visa kita vyksta analogiškai, kaip ir siunčiant paprastą žinutę

![image](https://github.com/MantsSk/CA_Python/assets/22573801/c5573f18-c841-4ade-86f6-83f2bc9e52d2)

Deja, CSS palaikymas yra sunkiai prognozuojamas, todėl fono spalva nepasikeitė. Taip yra todėl, kad bandome sumaišyti savo CSS su gmail'o CSS.

## Laiškų personalizavimas

Sakykime, mums prireikė išsiųsti daug laiškų, kurių kiekviename kažkiek skiriasi turinys pagal situaciją. Reikės naudoti Template klasę iš string paketo.

Pataisykime savo .html faile <h 1> bloką:

```
<h1>Sveiki, $vardas</h1>
```

Python failą perdarykime taip:

```
import smtplib
from email.message import EmailMessage
from slaptazodis import password
from string import Template

with open('index.html', 'r') as f:
    html = f.read()

sablonas = Template(html)

email = EmailMessage()
email['from'] = 'Antanas Šampanas'
email['to'] = 'adresatas@gmail.com'
email['subject'] = 'email from python'

email.set_content(sablonas.substitute({'vardas': 'Donatas'}), 'html')

with smtplib.SMTP(host='smtp.gmail.com', port=587) as smtp:
    smtp.ehlo()
    smtp.starttls()
    smtp.login('testavimui2020@gmail.com', password)
    smtp.send_message(email)
```

Template modulis leidžia mums pakeisti žodžius su '$' ženklu priekyje kintamųjų reikšmėmis. Tokiu būdu, iteruodami kokį nors žodyną, kiekvienam adresatui galime parinkti kreipnį. Panaudojimo galimybės, žinoma, tuo neapsiriboja :)

Template galima naudoti ne tik su html, bet ir su bet kokiais tekstais, pvz kad ir su paprasta str eilute. Ir ne tik su email operacijomis.

![image](https://github.com/MantsSk/CA_Python/assets/22573801/8ab4008b-b798-445d-9723-88ff08df4b02)

## Prisegtukų prisegimas

pakoreguokime kodą:

```
import smtplib
from email.message import EmailMessage
from slaptazodis import password
from string import Template

with open('index.html', 'r') as f:
    html = f.read()

sablonas = Template(html)

email = EmailMessage()
email['from'] = 'Antanas Šampanas'
email['to'] = 'adresatas@gmail.com'
email['subject'] = 'email from python'

email.set_content(sablonas.substitute({'vardas': 'Donatas'}), 'html')

with open('elephant.png', 'rb') as file:
    content = file.read()
    email.add_attachment(
        content, 
        maintype='image/png', 
        subtype='png', 
        filename='elephant.png')

with smtplib.SMTP(host='smtp.gmail.com', port=587) as smtp:
    smtp.ehlo()
    smtp.starttls()
    smtp.login('testavimui2020@gmail.com', password)
    smtp.send_message(email)
```

1. Atidarėme elephant.png, nuskaitėme 'rb' būdu į kintamąjį content
2. nurodėme content turinį, maintype, subtype ir failo pavadinimą į add_attachment metodo parametrus.

Kad būtų lengviau susiorientuoti, ką nurodyti parametruose - [nuoroda](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Complete_list_of_MIME_types). Kas yra MIMEType, labai gražiai išverčia google translate:

Laikmenos tipas (dar žinomas kaip daugiafunkcinis interneto pašto plėtinys arba MIME tipas) yra standartas, nurodantis dokumento, failo ar baitų išrūšiavimo pobūdį ir formatą.

![image](https://github.com/MantsSk/CA_Python/assets/22573801/ed63f8c8-9aa5-4558-9dcf-70651ec5d197)

jeigu norime prisegti keletą prisegtukų, importuojame mimetypes ir dalį,atsakingą už prisegtukus pertvarkome taip:

```
files = ['elephant.png', 'hippo.jpg']

for file in files:
    mimetype = mimetypes.guess_type(file)[0]
    subtype = mimetype.split('/')[1]
    with open(file, 'rb') as img:
        content = img.read()
        email.add_attachment(
            content, 
            maintype=mimetype,
            subtype=subtype, 
            filename=file)
```

kadangi add_attachment reikalauja maintype ir subtype, o failų tipai skirtingi, pasitelkėme biblioteką, atsakingą už failo mimetype atspėjimą. Veikia maždaug tokiu principu:

```
mimetype = mimetypes.guess_type('elephant.png')[0]
print(mimetype)
subtype = mimetype.split('/')[1]
print(subtype)

# image/png
# png
```

rezultatas:

![image](https://github.com/MantsSk/CA_Python/assets/22573801/0f9522ec-b3bd-4c81-9092-1f9e1321556c)

### 2 užduotis

Parašykite funkciją, kuri į parametrus priimtų kreipinį, el. pašto adresą ir float reikšmę ir sugeneruotų laišką, kuriame informuotų adresatą apie susidariusį įsiskolinimą. Laiške kur nors įterpkite logotipą.


### Papildomai:

### 3 užduotis
Parašykite programą, kuri kas (pvz) 5 sekundes tikrintų ar veikia serveris ir negavusi atsako siųstų pranešimą į jūsų dėžutę, su klaidos aprašymu. paprastą http serverį galite paleisti konsolėje per komandą python -m http.server

### 4 užduotis
Perdarykite praeitą užduotį taip, kad kol serveris veikia, į tekstinį failą rašytų eilutę su nurodytu laiku ir atsako kodu o serveriui sustojus įrašytų klaidos pranešimą, ir prikabintų jūsų failą kaip prisegtuką.