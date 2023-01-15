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
          <small><font color="red">{{ error }}</font></small>
        {% endfor %}
      {% endif %}
      </div>
      <div class="form-group">
      {{ form.email.label(class="form-control-label") }}
      {{ form.email(class="form-control") }}
      {% if form.email.errors %}
        {% for error in form.email.errors %}
          <small><font color="red">{{ error }}</font></small>
        {% endfor %}
      {% endif %}
      </div>
      <div class="form-group">
      {{ form.content.label(class="form-control-label") }}
      {{ form.content(class="form-control", rows="5") }}
      {% if form.content.errors %}
        {% for error in form.content.errors %}
          <small><font color="red">{{ error }}</font></small>
        {% endfor %}
      {% endif %}
      </div>
      {{ form.submit }}
  </form>

{% endblock %}
```

Atrodo painiai :) Tai tik po kiekvienu lauku nurodyta sąlyga, kad jeigu tam laukui yra kažkokios klaidos, praiteruojame jas, ir parašome, kas tai per klaida.


Na ir pagaliau pabandykime teisingai suvesti forma!

# Užduotis


https://github.com/robotautas/kursas/wiki/Flask-2-U%C5%BEduotis
sukurkite flask registracijos puslapį, kuriame būtų panaudotas Bootstrap, veikianti žemiau nurodyta forma su csrf apsauga, ir sėkmės puslapis, kuriame bus išgaudytos visos laukų reikšmės. Apdėliokite formą validacijos filtrais, ir padarykite taip, kad nesėkmės atveju vartotojas matytų klaidas. Kadangi šablonai bus 2 (forma ir success puslapis), sukurkite base.httml, iš kurios jie paveldėtų titulinę dalį ir JS nuorodas.

```
<form>
  <div class="form-row">
    <div class="form-group col-md-6">
      <label for="inputEmail4">Email</label>
      <input type="email" class="form-control" id="inputEmail4">
    </div>
    <div class="form-group col-md-6">
      <label for="inputPassword4">Password</label>
      <input type="password" class="form-control" id="inputPassword4">
    </div>
  </div>
  <div class="form-group">
    <label for="inputAddress">Address</label>
    <input type="text" class="form-control" id="inputAddress" placeholder="1234 Main St">
  </div>
  <div class="form-group">
    <label for="inputAddress2">Address 2</label>
    <input type="text" class="form-control" id="inputAddress2" placeholder="Apartment, studio, or floor">
  </div>
  <div class="form-row">
    <div class="form-group col-md-6">
      <label for="inputCity">City</label>
      <input type="text" class="form-control" id="inputCity">
    </div>
    <div class="form-group col-md-4">
      <label for="inputState">State</label>
      <select id="inputState" class="form-control">
        <option selected>Choose...</option>
        <option>...</option>
      </select>
    </div>
    <div class="form-group col-md-2">
      <label for="inputZip">Zip</label>
      <input type="text" class="form-control" id="inputZip">
    </div>
  </div>
  <div class="form-group">
    <div class="form-check">
      <input class="form-check-input" type="checkbox" id="gridCheck">
      <label class="form-check-label" for="gridCheck">
        Check me out
      </label>
    </div>
  </div>
  <button type="submit" class="btn btn-primary">Sign in</button>
</form>
```

# Atsakymas

app.py:

```
from flask import Flask, render_template
from forms import ContactForm
import os


app = Flask(__name__)
app.config['SECRET_KEY'] = os.urandom(32)


@app.route('/', methods=['GET', 'POST'])
def form():
    form = ContactForm()
    if form.validate_on_submit():
        return render_template('success.html', form=form)
    return render_template('form.html', form=form)


if __name__ == '__main__':
    app.run(host='127.0.0.1', port=8000, debug=True)
```

forms.py:

```
from flask_wtf import FlaskForm
from wtforms import StringField, PasswordField, SelectField, SubmitField, BooleanField
from wtforms.validators import DataRequired, Length, Email


class ContactForm(FlaskForm):

    email = StringField('Email', [Email(message=(
        'Incorrect email.')), DataRequired(message='Email is required')])
    password = PasswordField('Password', validators=[Length(min=8, message=(
        'Password should be at least 8 characters')), DataRequired(message='Password is required')])
    address1 = StringField('Address (line 1)', validators=[DataRequired(
        message=('Address is required')), Length(min=4, message=('Address should be at least 4 characters'))])
    address2 = StringField('Address (line 2))', validators=[
                           Length(min=4, message=('Address should be at least 4 characters'))])
    city = StringField('City', validators=[DataRequired(
        message='City is required'), Length(min=4, message=('City should be at least 4 characters'))])
    state = SelectField('State', choices=[('vln', 'Vilniaus'), ('kns', 'Kauno'), (
        'klp', 'Klaipėdos')], validators=[DataRequired(message='State is required')])
    zip_code = StringField('Zip code', validators=[DataRequired(
        message='Zip code is required'), Length(min=4, message=('Zip code should be at least 4 characters'))])
    agree = BooleanField('I agree to get spam')
    submit = SubmitField('Submit')
```

base.html:

```
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
        <meta name="description" content="" />
        <meta name="author" content="" />
        <title>
            {% if page_title %}
                {{ page_title }} | Flask
            {% else %}
                Flask
            {% endif%}
        </title>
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
                        <li class="nav-item"><a class="nav-link" href="#">Contact us</a></li>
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

form.html:

```
{% extends "base.html" %}
{% block content %}

<form method="post">
    {{ form.csrf_token }}
    <div class="form-row">
      <div class="form-group col-md-6">
        {{ form.email.label(class="form-control-label") }}
        {{ form.email(class="form-control") }}
        {% if form.email.errors %}
          {% for error in form.email.errors %}
            <small><font color="red">{{ error }}</font></small>
          {% endfor %}
        {% endif %}
      </div>
      <div class="form-group col-md-6">
        {{ form.password.label(class="form-control-label") }}
        {{ form.password(class="form-control") }}
        {% if form.password.errors %}
          {% for error in form.password.errors %}
            <small><font color="red">{{ error }}</font></small>
          {% endfor %}
        {% endif %}
      </div>
    </div>
    <div class="form-group">
        {{ form.address1.label(class="form-control-label") }}
        {{ form.address1(class="form-control") }}
        {% if form.address1.errors %}
          {% for error in form.address1.errors %}
            <small><font color="red">{{ error }}</font></small>
          {% endfor %}
        {% endif %}
    </div>
    <div class="form-group">
        {{ form.address2.label(class="form-control-label") }}
        {{ form.address2(class="form-control") }}
        {% if form.address2.errors %}
          {% for error in form.address2.errors %}
            <small><font color="red">{{ error }}</font></small>
          {% endfor %}
        {% endif %}
    </div>
    <div class="form-row">
      <div class="form-group col-md-6">
            {{ form.city.label(class="form-control-label") }}
            {{ form.city(class="form-control") }}
            {% if form.city.errors %}
              {% for error in form.city.errors %}
                  <small><font color="red">{{ error }}</font></small>
              {% endfor %}
            {% endif %}
      </div>
      <div class="form-group col-md-4">
            {{ form.state.label(class="form-control-label") }}
            {{ form.state(class="form-control") }}
            {% if form.state.errors %}
              {% for error in form.state.errors %}
                  <small><font color="red">{{ error }}</font></small>
              {% endfor %}
            {% endif %}
      </div>
      <div class="form-group col-md-2">
            {{ form.zip_code.label(class="form-control-label") }}
            {{ form.zip_code(class="form-control") }}
            {% if form.zip_code.errors %}
              {% for error in form.zip_code.errors %}
                  <small><font color="red">{{ error }}</font></small>
              {% endfor %}
            {% endif %}
      </div>
    </div>
    <div class="form-check">
            {{ form.agree(class="form-check-input") }}    
            {{ form.agree.label(class="form-check-label") }}
            {% if form.agree.errors %}
              {% for error in form.agree.errors %}
                  <small><font color="red">{{ error }}</font></small>
              {% endfor %}
            {% endif %}
    </div>
    <br>
    {{ form.submit }}
  </form>

{% endblock %}
```

success.html:

```
{% extends "base.html" %}

{% block content %}

<h1>Form submitted!</h1>
<p>Email: {{form.email.data}}</p>
<p>Password: {{form.password.data}}</p>
<p>Address:</p>
<p>{{form.address1.data}}</p>
<p>{{form.address2.data}}</p>
<p>{{form.zip_code.data}} {{form.city.data}}</p>
<p>{{form.state.data}} state</p>
<p>{{form.agree.data}}</p>

{% endblock %}
```