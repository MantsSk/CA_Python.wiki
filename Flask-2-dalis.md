# Flask 2 dalis
## Dinaminiai maršrutai

Tęskime su praeitos paskaitos medžiaga. Įsivaizduokime, kad mums reikės straipsnių sąrašo, su dalimi teksto, ir po kiekvienu sąrašo elementu nuorodos 'skaityti toliau...'. Tokiose situacijose labai praverčia dinaminiai maršrutai. Susikurkime naują maršrutą app.py:

```
@app.route('/<string:title>') # parametruose nurodomas kintamasis (title) ir jo tipas (string)
def article(title): # kintam1jį būtinai nurodykite ir funkcijos parametruose
    return render_template('article.html', title=title, data=data) # taip pat ir čia reikia jį perduoti
```

dabar pakoreguokime mūsų index.html:

```
{% extends "base.html" %}

{% block content %}
    <h1>Posts</h1>
    {% for post in posts %}
        {% if post.status == 'published' %}
            <h2>{{ post.title }}</h2>
            <p>{{ post.date }}, {{ post.author }}</p>
            <hr>
            <p>{{ post.content | truncate(15) }} <a href="{{ url_for('article', title=post.title) }}">skaityti toliau</a></p>
        {% endif %}
    {% endfor %}
{% endblock content %}
```

panagrinėkime <p> bloką.

`{{ post.content | truncate(15) }}` - Jinja suteikia įvarių filtrų. Panaudojus `truncate` filtrą galima nusistatyti kiek norime rodyti simbolių,  tad vietoje pilno teksto paliekame tiek pilnų žodžių, kiek telpa į 15 simbolių.

`{{ url_for('article', title=post.title) }}` - `url_for()` yra pagalbinė Jinja funkcija. Į parametrus priima maršruto funkcijos pavadinimą bei parametrą, kurį nurodėme maršrute. Paprastesniu atveju, `url_for('about')` nukreiptų į mūsų 'Apie' puslapį.  Šiuo atveju mes nurodėme, kad norime į 'article' ir kad jo parametruose esantis title būtų prilygintas straipsnio pavadinimui.

Susikurkime tuščią article.html ir pažiūrėkime, kas vyksta:

article.html tuščias, todėl nėra jokio turinio. Tačiau URL eilutėje matome, kad puslaio endpoint'as yra straipsnio pavadinimas. Padarykime taip, kad matytumėm straipsnio turinį

article.html (galima kopijuoti iš index.html):

```
{% extends "base.html" %}

{% block content %}
    {% for post in posts %}
        {% if post.title == title %}
            <h1>{{ post.title }}</h1>
            <p>{{ post.date }}, {{ post.author }}</p>
            <hr>
            <p>{{ post.content}}</p>
        {% endif %}
    {% endfor %}
{% endblock content %}
```
išbandykime: 

## Formos
Formas flaske galima kurti dviem būdais. Aptarsime abu. Pirmas iš jų būtų paprastos formos iš HTML duomenų surinkimas. Tinka įvairiems testavimams, ne kritiniams duomenims apdoroti. Žinoma, tas formas galima privesti iki profesionalaus lygmens, tačiau reikės nemažai papildomo darbo.

Sukurkime naują maršrutą app.py faile:

```
@app.route('/add_article')
def add_article():
    return render_template('add_article.html')
```

papildykime index.html nuoroda po straipsniais "Rašyti straipsnį"

```
{% extends "base.html" %}

{% block content %}
    <h1>Posts</h1>
    <h2><a href="{{ url_for('add_article') }}">Rašyti straipsnį</a></h2>
    {% for post in posts %}
        {% if post.status == 'published' %}
            <h2>{{ post.title }}</h2>
            <p>{{ post.date }}, {{ post.author }}</p>
            <hr>
            <p>{{ post.content | truncate(15) }} <a href="{{ url_for('article', title=post.title) }}">skaityti toliau</a></p>
        {% endif %}
    {% endfor %}
{% endblock content %}
```

sukurkime naują šabloną add_article.html:

```
{% extends "base.html" %}

{% block content %}

<form action="/", method="post">
  <div class="form-group mt-4">
    <label for="author">Author</label>
    <input type="text" class="form-control" id="author" name="author">
  </div>
  <div class="form-group mt-4">
    <label for="title">Title</label>
    <input type="text" class="form-control" id="title" name="title">
  </div>
  <div class="form-group mt-4">
    <label for="date">Date</label>
    <input type="text" class="form-control" id="date" name="date">
  </div>
  <div class="form-group mt-4">
    <label for="Content">Content</label>
    <textarea class="form-control" id="content" name="content" rows="3"></textarea>
  </div>
  <button type="submit" class="btn btn-primary mt-4">Create</button>
</form>

{% endblock %}
```
užeikime į "Rašyti straipsnį" nuorodą:

Turime neveikiančią formą.

Prie importų iš flask pridėkime request. 

```
from flask import Flask, render_template, request
```

Pakoreguokime index() funkciją:

```
@app.route('/', methods=['POST', 'GET'])
def index():
    if request.method == 'POST':
        author = request.form['author']
        date = request.form['date']
        title = request.form['title']
        content = request.form['content']
        data.append({
            'date': date,
            'author': author,
            'title': title,
            'content': content,
            'status': 'published'
        })
    return render_template('index.html', posts=data, page_title="Home")
```

funkcijoje pasitikriname, ar yra 'post' užklausa, jeigu yra, tai papildome mūsų "duomenų bazę" naujais duomenimis:



## flask-wtf
Antras būdas tvarkytis su formomis yra trečios šalies bibliotekos flask_wtf naudojimas. Ji pasirūpina saugumo klausimais "out of the box" ir yra industrijos standartas dirbant su flask. Pamėginsime kontaktuose sukurti paprastą formą. Reikia šiek tiek pasiruošti:

* sukurkime naują tuščią maršrutą contact_us
* sukurkime naują tuščią šabloną tam maršrutui
* navigacijoje aktyvuokime nuorodą į contact_us
* sukurkime naują failą forms.py
* įsidiekime flask-wtf biblioteką (pip arba conda install flask-wtf)

forms.py:

```
from flask_wtf import FlaskForm
from wtforms import StringField, TextAreaField, SubmitField
from wtforms.validators import DataRequired, Length, Email


class ContactsForm(FlaskForm):
    name = StringField('Name', [DataRequired()])
    email = StringField(
        'Email', [Email(message=('Incorrect email')), DataRequired()])
    content = TextAreaField(
        'Content', [DataRequired(), Length(min=10, message=('Text is too short'))])
    submit = SubmitField('Submit')

```

Šį kartą mūsų forma aprašoma, kaip klasė. Visus laukų tipus ir validatorius reikia importuotis atskirai. Pvz.: eilutę priskirtą kintamąjam body galima dekonstruoti taip:

`TextAreaField` - nurodome, kokio tipo formos lauką generuoti.
`Jūsų pranešimas` - formos lauko pavadinimas (label).
`[DataRequired(), Length(min=10, message=('Per trumpas tekstas.'))])` - sąraše yra validators - Nurodome kad laukas būtinas užpildyti, kad minimum 10 simbolių, ir kokia klaidos žinutė.
Kokie yra galimi laukai, galima pažiūrėti [čia](https://wtforms.readthedocs.io/en/stable/fields.html). Kokie yra galimi validators, galima pažiūrėti [čia](https://wtforms.readthedocs.io/en/stable/validators.html).

Pakoreguokime maršrutą app.py faile:

```
@app.route('/contact_us', methods=['GET', 'POST'])
def contact_us():
    form = ContactForm()
    if form.validate_on_submit():
        return render_template('contact_success.html', form=form)
    return render_template('contact_us.html', form=form)
```

pakoregavome contact_us maršrutą taip, kad jeigu forma sėkmingai praėjo validaciją, nukreiptų mus į sėkmės puslapį.

Pasidarykime šablonus - contact_us.html:

```
{% extends "base.html" %}

{% block content %}

  <form method="post" action="#">
      {{ form.hidden_tag() }}
      <div class="form-group">
      {{ form.name.label(class="form-control-label") }}
      {{ form.name(class="form-control") }}
      </div>
      <div class="form-group">
      {{ form.email.label(class="form-control-label") }}
      {{ form.email(class="form-control") }}
      </div>
      <div class="form-group">
      {{ form.content.label(class="form-control-label") }}
      {{ form.content(class="form-control", rows="5") }}
      </div>
      {{ form.submit }}
  </form>

{% endblock %}
```

reikėtų atkreipti dėmesį, kad Bootstrap klasės rašomos į kintamųjų parametrus

Bandant nueiti į kontaktų formą gauname `RuntimeError: A secret key is required to use CSRF.` klaidą. Kad ją išspręsti, reikia prisidėti `Secret key`

`Secret key` galime prisidėti į `app.py`:

```
import os
SECRET_KEY = os.urandom(32)
app.config['SECRET_KEY'] = SECRET_KEY
```

ir sėkmės puslapiui - contact_success.html

```
{% extends "base.html" %}

{% block content %}

  <h1>Submitted successfully!</h1>
  <p>Name: {{form.name.data}}</p>
  <p>Email: {{form.email.data}}</p>
  <p>Content:</p>
  <p>{{form.body.data}}</p>

{% endblock %}
```

Kolkas formos reikšmes išgaudysime į pliką html'ą.


Paspaudus 'Submit' mygtuką, mes niekur nenukreipiami, nes forma nepraėjo validacijos filtrų. Būtų gerai, jeigu mus informuotų, kas atsitiko. Reikia koreguoti formos šabloną:

```
{% extends "base.html" %}

{% block content %}

  <form method="post" action="#">
      {{ form.hidden_tag() }}
      <div class="form-group">
      {{ form.name.label(class="form-control-label") }}
      {{ form.name(class="form-control") }}
      {% if form.name.errors %}
        {% for error in form.name.errors %}
          <small>{{ error }}</small>
        {% endfor %}
      {% endif %}
      </div>
      <div class="form-group">
      {{ form.email.label(class="form-control-label") }}
      {{ form.email(class="form-control") }}
      {% if form.email.errors %}
        {% for error in form.email.errors %}
          <small>{{ error }}</small>
        {% endfor %}
      {% endif %}
      </div>
      <div class="form-group">
      {{ form.content.label(class="form-control-label") }}
      {{ form.content(class="form-control", rows="5") }}
      {% if form.content.errors %}
        {% for error in form.content.errors %}
          <small>{{ error }}</small>
        {% endfor %}
      {% endif %}
      </div>
      {{ form.submit }}
  </form>

{% endblock %}
```

Atrodo painiai :) Tai tik po kiekvienu lauku nurodyta sąlyga, kad jeigu tam laukui yra kažkokios klaidos, praiteruojame jas, ir parašome, kas tai per klaida.



Na ir pagaliau pabandykime teisingai suvesti forma!