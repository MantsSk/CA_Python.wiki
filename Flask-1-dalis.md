# Flask 1 dalis

Susikurkime paprastą pradinę flask aplikaciją:

app.py:

```
from flask import Flask 
# iš flask bibliotekos importuojame klasę Flask

app = Flask(__name__) 
# inicijuojame klasės Flask objektą, priskiriame kintamąjam app.


@app.route('/') 
# įvelkame funkciją į flask dekoratorių. Be jo funkcija būtų bereikšmė. Dekoratoriaus parametruose nurodome, kad norėsime rezultato 127.0.0.1:8000/ url adrese.


def index():
    return 'Hello world'

if __name__ == '__main__':
  app.run(host='127.0.0.1', port=8000, debug=True)
# patikrinę, ar programa leidžiama ne iš kito failo, leidžiame mūsų app, su parametrais. debug = True klaidos atveju mums rodys informatyvias žinutes naršyklėje.  
```

Kad būtų lengviau kurti ir palaikyti puslapius, visą struktūrą sudedame į .html failus. Norint prie maršrutų nurodyti, kokį .html failą rodyti puslapyje, reikia importuoti `render_template` funkciją iš `flask`

```
from flask import Flask, render_template
```

Tada, vietoje to, kad grąžintumėm tiesiog norimą turinį, grąžiname `render_template` funkciją su .html failo pavadinimu kaip parametru.

```
return render_template('about.html')
```

Dabar mums reikės susikurti html šabloną. Flask šablonų ieško `templates` aplanke.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Demo</title>
</head>
<body>
    <h1>Test</h1>
</body>
</html>
```
Patikrinkime, ar veikia:

<img width="314" alt="image" src="https://user-images.githubusercontent.com/47259306/211151352-be35fd21-b117-46f9-92eb-2510babeb9f1.png">


## Logikos naudojimas šablonuose:

Dažnai įvairūs saitai nėra statiniai, tad reikia duomenis kažkaip pateikti į šablonus. Už logiką šablonuose atsako Jinja2 šablonų generatorius (templating engine), jis per savo sintaksę leidžia mums įterpti kintamuosius ir logiką į html failus.

Paruoškime paprastą žodynų sąrašą, kuris galės būti mūsų duomenų bazės imitacija:

posts.py:

```
data = [{
    'date': '2011-11-11',
    'author': 'Author1',
    'title': 'Title1',
    'content': 'lorem ipsum lorem ipsum lorem ipsum lorem ipsum lorem ipsum lorem ipsum lorem ipsum lorem ipsum'
},
    {
    'date': '2012-10-11',
    'author': 'Author2',
    'title': 'Title2',
    'content': 'test test test test test test test test test test test test test test'
},
    {
    'date': '2022-05-25',
    'author': 'Author3',
    'title': 'Title3',
    'content': 'content content content content content content content content content content'
}]
````

Pagrindiniame faile importuokime šį kintamąjį ir perduokime į šabloną:

app.py:

```
from flask import Flask, render_template
from posts import data # IMPORTUOJAME
app = Flask(__name__)


@app.route('/')

def index():
    return render_template('index.html', data=data) # PERDUODAME Į ŠABLONĄ

if __name__ == '__main__':
  app.run(host='127.0.0.1', port=8000, debug=True)
````

Dabar dirbsime su šablonu. Pradžiai tiesiog perduokime kintamąjį į body:

```
<body>
    <h1>Posts</h1>
    {{ data }}  
</body>
```

Čia yra grubus žodynų sąrašo perdavimas, jį ir matome. Kad sarašą atvaizduoti įskaitomai, reikia iteruoti pro kiekvieno jo objektą ir atvaizduoti jo reikšmes. Iteruoti galime naudojant `for` ciklą. Norint naudoti `for` ciklą, jo kodą reikia įrašyti tarp `{% %}`.

```
<body>
    <h1>Posts</h1>
    {% for post in posts %}
    <h2>{{ post.title }}</h2>
    <p>{{ post.date }}, {{ post.author }}</p>
    <hr>
    <p>{{ post.content }}</p>
    <hr>    
    {% endfor %}
</body>
```

Norint užbaigti `for` ciklą, reikia paskutinėje ciklo eilutėje įrašyti `end` ir ciklo pavadinimą, tai yra `for`. Tai rezultatas gaunasi toks: `{% endfor %}`.

Matome, kaip galime iteruoti per duomenis html'e. Pamėginkime įtraukti `if` logiką. Pradžiai papildykime 'duomenų bazę'. Kiekviename žodyne įtraukime 'status'. Dalies statusas bus 'published', dalies 'unpublished':

```
data = [{
    'date': '2011-11-11',
    'author': 'Author1',
    'title': 'Title1',
    'content': 'lorem ipsum lorem ipsum lorem ipsum lorem ipsum lorem ipsum lorem ipsum lorem ipsum lorem ipsum',
    'status': 'published'
},
    {
    'date': '2012-10-11',
    'author': 'Author2',
    'title': 'Title2',
    'content': 'test test test test test test test test test test test test test test',
    'status': 'unpublished'
},
    {
    'date': '2022-05-25',
    'author': 'Author3',
    'title': 'Title3',
    'content': 'content content content content content content content content content content',
    'status': 'published'
}]
```
įtraukime if logiką į šabloną:

```
<body>
    <h1>Posts</h1>
    {% for post in posts %}
        {% if post.status == 'published' %}
            <h2>{{ post.title }}</h2>
            <p>{{ post.date }}, {{ post.author }}</p>
            <hr>
            <p>{{ post.content }}</p>
        {% endif %}
    {% endfor %}
</body>
```

Matome, kad straipsnis su statusu != 'published' nebuvo publikuotas. Kaip ir python'e, galima naudoti `{% elif %}` ir `{% else %}`. Pvz.:

```
<body>
    <h1>Posts</h1>
    {% for post in posts %}
        {% if post.status == 'published' %}
            <h2>{{ post.title }}</h2>
            <p>{{ post.date }}, {{ post.author }}</p>
            <hr>
            <p>{{ post.content }}</p>
        {% else %}
            <h2>{{ post.title }} - not published</h2>
        {% endif %}
    {% endfor %}
</body>
```

Tokiu atveju, jeigu statusas yra `unpublished`, bus atvaizduojama tik straipsnio pavadinimas ir `- not published` tekstas.

## Paveldėjimas šablonuose

Dažniausiai interneto svetainės turi struktūrą, kai kiekviename puslapyje atsikartoja tam tikri komponentai. Tai gali būti titulinė puslapio dalis, <head> komponentai, navigacijos panelė, footer'is, nuorodos į CSS, JavaScript ir pan. Jinja2 turi mechanizmą, leidžiantį mums kiekvieną kartą nerašyti į šabloną šių komponentų, t.y. išsaugoti juos atskirai ir naudoti tik nuorodas į juos. Pabandykime pritaikyti praktikoje.

Pasiskolinkime standartinį išdėstymą iš [čia](https://github.com/StartBootstrap/startbootstrap-bare/blob/master/dist/index.html).
Nusikopijuokime nuorodos HTML'ą į `index.html` failą.

Pakeiskime `css` link'ą į Bootstrap5 pateiktą linką:

```
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">
```

Taip pat, pakeičiame ir bootstrap ir JS pluginus: 

```
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM" crossorigin="anonymous"></script>
```

Visa pradinė bootstrap informacija yra pateikta jų (dokumentacijoje)(https://getbootstrap.com/docs/5.0/getting-started/introduction/).

Ištriname nereikalingą turinį `div` taguose su `container` klase, bei nereikalingus navigacijos mygtukus. Paliekame tik pirmus du. Antra pervadiname į `About`.

Perkelkime savo straipsnių turinį, esantį tarp `<body>` tagų.
Rezultatas atrodys maždaug taip:

index.html: 

```
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
        <meta name="description" content="" />
        <meta name="author" content="" />
        <title>Flask</title>
        <link rel="icon" type="image/x-icon" href="assets/favicon.ico" />
        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">
    </head>
    <body>
        <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
            <div class="container">
                <a class="navbar-brand" href="#">Start Bootstrap</a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation"><span class="navbar-toggler-icon"></span></button>
                <div class="collapse navbar-collapse" id="navbarSupportedContent">
                    <ul class="navbar-nav ms-auto mb-2 mb-lg-0">
                        <li class="nav-item"><a class="nav-link" aria-current="page" href="#">Home</a></li>
                        <li class="nav-item"><a class="nav-link" href="#">About</a></li>
                    </ul>
                </div>
            </div>
        </nav>
        <div class="container">
            <h1>Posts</h1>
            {% for post in posts %}
                {% if post.status == 'published' %}
                    <h2>{{ post.title }}</h2>
                    <p>{{ post.date }}, {{ post.author }}</p>
                    <hr>
                    <p>{{ post.content }}</p>
                {% else %}
                    <h2>{{ post.title }} - not published</h2>
                {% endif %}
            {% endfor %}
        </div>
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM" crossorigin="anonymous"></script>
    </body>
</html>
```

Įsivaizduokime, kad mums reikės dar puslapio 'apie', galbūt dar keleto puslapių ateityje. Visi jie turės tą patį bootstrap'ą, ir tą pačią navigacijos panelę.

Templates kataloge susikurkime failą base.html
visą turinį iš index.html nukopijuokime į naują base.html.
tuomet viską kas yra <div class="container"> viduje, triname ir pakeičiame į {% block content %}{% endblock %}:
                
base.html:

```
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
        <meta name="description" content="" />
        <meta name="author" content="" />
        <title>Flask</title>
        <link rel="icon" type="image/x-icon" href="assets/favicon.ico" />
        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">
    </head>
    <body>
        <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
            <div class="container">
                <a class="navbar-brand" href="#">Start Bootstrap</a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation"><span class="navbar-toggler-icon"></span></button>
                <div class="collapse navbar-collapse" id="navbarSupportedContent">
                    <ul class="navbar-nav ms-auto mb-2 mb-lg-0">
                        <li class="nav-item"><a class="nav-link" aria-current="page" href="#">Home</a></li>
                        <li class="nav-item"><a class="nav-link" href="#">About</a></li>
                    </ul>
                </div>
            </div>
        </nav>
        <div class="container">
            {% block content %}{% endblock %}
        </div>
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM" crossorigin="anonymous"></script>
    </body>
</html>
```

Išsaugokime base.html.
index.html pertvarkykime taip:

```
{% extends "base.html" %} # Nurodome, iš kokio failo paveldima

{% block content %} # Nurodome, į kokį blocką iš paveldėtos klasės norime pildyti turinį
    <h1>Posts</h1>
    {% for post in posts %}
        {% if post.status == 'published' %}
            <h2>{{ post.title }}</h2>
            <p>{{ post.date }}, {{ post.author }}</p>
            <hr>
            <p>{{ post.content }}</p>
        {% else %}
            <h2>{{ post.title }} - not published</h2>
        {% endif %}
    {% endfor %}
{% endblock content %} # Užtenka endblock, bet kam patogiau, gali prirašyti dar ir blocko pavadinimą. Šiek tiek lengviau atskirti koks blokas čia užsibaigia
```

papildykime savo app.py nauju maršrutu:

```
@app.route('/about')
def about():
    return render_template('about.html')
```

base.html susiraskime navigacijoje nuorodas `Home` ir 'About', ir nukreipkime į sukurtus maršrutus:

```
<li class="nav-item"><a class="nav-link" aria-current="page" href="/home">Home</a></li>
<li class="nav-item"><a class="nav-link" href="/about">About</a></li>
```

susikurkime dar vieną šabloną, about.html:

```
{% extends "base.html" %}

{% block content %}
    <h1>About page</h1>
    <p>This is about page</p>
{% endblock content %}
````

Svetainėje, paspaudę nuorodą atsidursime puslapyje "Apie":

Naudodami šablonų paveldėjimą, išvengiame daugybės pasikartojančio kodo. Jeigu, pvz reikėtų padaryti pakeitimus navigacijoje, juos darytumėm tik viename faile. O turinio failai gaunasi labai sutrumpinti.

Jeigu turite kažkokią vietą, kuri iš esmės kartojasi, bet skiriasi kažkokios detalės, pavyzdžiui, tekstas, galite naudoti `if`/`for`/ir t.t. bei kinamuosius, kuriuos galima prasiųsti į šablonus.

Pavyzdžiui, norite turėti skirtingus puslapių pavadinimus. Tai galima pasiekti pridėjus `if` į `base.html` failą:

````
<title>
    {% if page_title %}
      {{ page_title }} | Flask
    {% else %}
      Flask
    {% endif%}
</title>
```

Bei į norimo maršruto `render_template` prasiųsti `page_title` kintamąjį su norimu pavadinimu:

```
def index():
    return render_template('base.html', posts=data, page_title="Home")
```