# Flask 3 dalis

## Duomenų bazės sukūrimas

Flask leidžia mums dirbti su duomenų bazėmis, praktiškai nesitepant rankų į SQL užklausas. Viskuo pasirūpina modulis Flask-SQLAlchemy. Iš principo tai yra SQLAlchemy, optimizuota flaskui. Diegiasi pip install Flask-SQLAlchemy.

Susikurkime pirmą duomenų bazę:

```
import os
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

basedir = os.path.abspath(os.path.dirname(__file__))
# pilnas kelias iki šio failo.

app = Flask(__name__)

app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///' + \
    os.path.join(basedir, 'data.sqlite')
# nustatėme, kad mūsų duomenų bazė bus šalia šio failo esants data.sqlite failas

db = SQLAlchemy(app)
# sukuriame duomenų bazės objektą
# sukurkime modelį užklausos formai, kuris sukurs duomenų bazėje lentelę


class Message(db.Model):
    # DB lentelei priskiria pavadinimą, jei nenurodysite, priskirs automatiškai pagal klasės pavadinimą.
    __tablename__ = 'messages'
    # stulpelis, kurio reikšmės integer. Taip pat jis bus primary_key.
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(80), nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
    message = db.Column(db.Text, nullable=False)

    def __init__(self, name, email, message):  # Inbuilt funkcija - Konstruktorius
        self.name = name
        self.email = email
        self.message = message

    def __repr__(self):  # Inbuilt funkcija - šios funkcijos grąžinama reikšmė naudojama spausdinant objektą (pavyzdžiui, spausdinant šios lentelės įrašą į konsolę)
        return f'{self.name} - {self.email}'

```
class Message yra aprašyta mūsų duomenų bazės lentelė. Paleidus šį failą, duomenų bazė nesusikurs, reikia inicijuoti šį veiksmą iš išorės (konsolės arba kito .py skripto). Susikurkime dar vieną python failą `setupdb.py`:

```
from app import db, Message, app

with app.app_context():  # Reikia app konteksto, nes šis failas kitaip apie jį nežino ir neveikia
    db.create_all()  # sukurs mūsų lentelę DB

    # db.session.query(Message).delete() # Jeigu reikia pravalyti lentelę

    # Iš karto inicijuosime testams keletą įrašų:
    message1 = Message('John', 'john@email.com',
                       'Content 1')
    message2 = Message('Sean', 'Sean@email.com',
                       'Content 2')
    message3 = Message('Richy', 'richy@email.com',
                       'Content 3')
    message4 = Message('Rachel', 'rachel@email.com',
                       'Content 4')

    # Pridėsime šias žinutes į mūsų DB
    db.session.add_all([message1, message2, message3, message4])

    # .commit išsaugo pakeitimus
    db.session.commit()

    print(message1.id)
    print(message2.id)
    print(message3.id)
    print(message4.id)

```

`.create_all()` įrašė lentelę į DB, inicijuoti testiniai duomenys taip pat sėkmingai nukeliavo į lentelę, atsispausdinome jų ID, kurie buvo sugeneruoti automatiškai.

# Paprastos CRUD operacijos

Susikurkime dar vieną failą, crud operacijų demonstracijai. Atsispausdinkime visus lentelėje esančius objektus:

```
from app import app, db, Message

with app.app_context():
    all_messages = Message.query.all()
    print(all_messages)

    #  [John - john@email.com, Sean - Sean@email.com, Richy - richy@email.com, Rachel - rachel@email.com]
```

Atsispausdinkime vieną iš objektų:
```
message1 = Message.query.get(1)
print(message11)

# John - john@email.com
```
Išfiltruokime objektą pagal nurodytą požymį:

```
message_sean = Message.query.filter_by(name='Sean')
print(message_sean.all())

# [Sean - Sean@email.com]
```

filter_by išrinks mums visus įrašus, kuriuose name='Sean'

Pakeiskime Sean el. paštą:

```
sean = Message.query.get(2)
sean.email = 'sean_updated@email.com'
db.session.add(sean)
db.session.commit()
print(Message.query.all())

# [John - john@email.com, Sean - sean_updated@email.com, Richy - richy@email.com, Rachel - rachel@email.com]
```

Ištrinkime Joną:

```
john = Message.query.get(1)
db.session.delete(john)
db.session.commit()
print(Message.query.all())

# [Sean - sean_updated@email.com, Richy - richy@email.com, Rachel - rachel@email.com]
```

# Migracija

Jeigu mums prireiktų papildyti savo lentelę papildomu stulpeliu, tiesiog papildžius klasę `Message` nauja eilute mums nepavyktų, kadangi duomenų bazė jau inicijuota tokia, kokią nurodėme pirmą kartą. Tą reikia turėti omenyje kas kartą kuriant duomenų bazę stengtis pasidaryti ją kuo išbaigtesnę. Tuomet ateityje, norint ją papildyti naujais stulpeliais, ar pakeisti esamų nustatymus, reikės mažiau migracijos procesų. Susitvarkykime savo projektą taip, kad galėtumėm vykdyti migracijas:

nustatykime FLASK-APP aplinkos kintamąjį (environment variable). Tą reikės padaryti Windows komandinėje eilutėje, arba Linux/MacOS terminale:

windows - set FLASK_APP=failas_kuriame_musu_db_modelis.py

linux/macOS - export FLASK_APP=failas_kuriame_musu_db_modelis.py

įsitikinkite, kad komandą leidžiate iš to paties katalogo, kuriame failas su jūsų DB modeliu.

įdiekime Flask-Migrate paketą (pip install Flask-Migrate)

pertvarkykime savo app.py failą:

```
import os
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate  # importuojame migracijas

basedir = os.path.abspath(os.path.dirname(__file__))
app = Flask(__name__)

app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///'+os.path.join(basedir, 'data.sqlite')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)

Migrate(app, db)  # Susiejame app ir db.


class Message(db.Model):
    __tablename__ = 'messages'
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(80), nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
    phone = db.Column(db.String(40), unique=True)  # Papildome duomenų bazės modelį nauju stulpeliu.
    message = db.Column(db.Text, nullable=False)
    
# prie konstruktoriaus irgi nepamirštame pridėti:
    def __init__(self, name, email, message, phone):
        self.name = name
        self.email = email
        self.message = message
        self.phone = phone

    def __repr__(self):
        return f'{self.name} - {self.email}'
```

Importus papildėme migracijos 'tarnyba':) Jai nurodėme, kokią aplikaciją susieti su kokia duomenų baze. Papildėme duomenų bazės modelį nauju stulpeliu (phone).

Inicijuokime migracijas mūsų projektui su komanda flask db init:

```
(flask-kursui) robotautas@robotautas-MS-7A34:~/Dropbox/Flask 3 dalis/Code$ flask db init
  Creating directory /home/robotautas/Dropbox/Flask 3 dalis/Code/migrations ...  done
  Creating directory /home/robotautas/Dropbox/Flask 3 dalis/Code/migrations/versions ...  done
  Generating /home/robotautas/Dropbox/Flask 3 dalis/Code/migrations/alembic.ini ...  done
  Generating /home/robotautas/Dropbox/Flask 3 dalis/Code/migrations/README ...  done
  Generating /home/robotautas/Dropbox/Flask 3 dalis/Code/migrations/env.py ...  done
  Generating /home/robotautas/Dropbox/Flask 3 dalis/Code/migrations/script.py.mako ...  done
  Please edit configuration/connection/logging settings in '/home/robotautas/Dropbox/Flask 3 dalis/Code/migrations/alembic.ini' before proceeding.
```

matome, kad sukurtas migracijų katalogas. Dabar paruoškime savo pirmą migraciją, flask db migrate -m "žinutė atminčiai":
(jei tai darome pakartotinai ir matome klaidą "ERROR [flask_migrate] Error: Target database is not up to date.", reikės prieš tai paleisti "flask db stamp head")

```
(flask-kursui) robotautas@robotautas-MS-7A34:~/Dropbox/Flask 3 dalis/Code$ flask db migrate -m "pridėtas stulpelis phone"
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
INFO  [alembic.autogenerate.compare] Detected added column 'messages.phone'
INFO  [alembic.autogenerate.compare] Detected added unique constraint 'None' on '['phone']'
  Generating /home/robotautas/Dropbox/Flask 3 dalis/Code/migrations/versions/d31d8cda085d_pridėtas_stulpelis_phone.py ...  done
matome, kad aptikti pakeitimai. Dabar įvykdykime pačią migraciją, flask db upgrade:
(flask-kursui) robotautas@robotautas-MS-7A34:~/Dropbox/Flask 3 dalis/Code$ flask db upgrade
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
INFO  [alembic.runtime.migration] Running upgrade  -> d31d8cda085d, pridėtas stulpelis phone
ERROR [root] Error: No support for ALTER of constraints in SQLite dialect

# klaidelę galime ignoruoti, ne visiškas dialekto palaikymas..
```

patikrinkime, ar suveikė:

```
messages = Message.query.all()

for i in messages:
    random_phone = randint(999999, 10000000)
    i.phone = str(random_phone)
    db.session.add(i)

db.session.commit()

for x in messages:
    print(f'{x.id}, {x.name}, {x.email}, {x.phone}, {x.message}')

# 2, Sean, Sean@email.com, 3169717, Content 2
# 3, Richy, richy@email.com, 4201893, Content 3
# 4, Rachel, rachel@email.com, 8894234, Content 4
```

Jeigu atkreipėte dėmesį, migracijų procesas labai panašus į GIT procesus.

# Užduotis

Parašykite vienos peticijos puslapį:

Puslapio navigacijoje turi būti nuorodos į pagrindinį puslapį ir /about.
Pagrindiniame puslapyje turi būti forma, kurioje reikia įvesti vardą, pavardę ir komentarą. Po ja - pasirašiusiųjų sąrašas: eil.nr, vardas pavardė, data ir komentaras
Jeigu forma užpildyta sėkmingai, sąrašas papildomas paskutiniu įrašu, o vietoje formos atsiranda padėkos žinutė.
Naudokite sqlite duomenų bazę įrašams saugoti.
Jums reikės atrasti būdą, kaip prieš sugeneruojant šabloną į duomenų bazę perkelti formos duomenis
Pavienės wtf-formos reikšmės traukiamos taip, pvz: form.name.data
Formos validacijas palikite pabaigai, jeigu liks laiko.

# Atsakymas

app.py:

```
import os
from datetime import datetime
from flask import Flask, render_template
from flask_migrate import Migrate
from flask_sqlalchemy import SQLAlchemy
from form import MessageForm


basedir = os.path.abspath(os.path.dirname(__file__))
app = Flask(__name__)
app.config['SECRET_KEY'] = 'bet kokia simbolių eilutė'
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///' + \
    os.path.join(basedir, 'data.sqlite')

app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)
Migrate(app, db)


class Message(db.Model):
    __tablename__ = 'messages'
    id = db.Column(db.Integer, primary_key=True)
    first_name = db.Column(db.String(80), nullable=False)
    last_name = db.Column(db.String(80), nullable=False)
    date = db.Column(db.String(80))
    comment = db.Column(db.Text, nullable=False)

    def __init__(self, first_name, last_name, comment, date):
        self.first_name = first_name
        self.last_name = last_name
        self.comment = comment
        self.date = date

    def __repr__(self):
        return f'{self.first_name} - {self.last_name}'


@app.route('/', methods=['GET', 'POST'])
def index():
    data = Message.query.all()
    form = MessageForm()
    if form.validate_on_submit():
        first_name = form.first_name.data
        last_name = form.last_name.data
        comment = form.comment.data
        now = datetime.now()
        date = now.strftime("%d/%m/%Y %H:%M:%S")
        entry = Message(first_name=first_name,
                        last_name=last_name, comment=comment, date=date)
        db.session.add(entry)
        db.session.commit()
        data = Message.query.all()
        stats = 10000 - len(data)
        return render_template('index.html', form=False, data=data, stats=stats)
    return render_template('index.html', form=form, data=data)


@app.route('/about')
def about():
    return render_template('about.html')


if __name__ == '__main__':
    app.run(host='127.0.0.1', port=8000, debug=True)
```

form.py:

```
from flask_wtf import FlaskForm
from wtforms import StringField, TextAreaField, SubmitField
from wtforms.validators import DataRequired


class MessageForm(FlaskForm):
    first_name = StringField('First name', [DataRequired()])
    last_name = StringField('Last name', [DataRequired()])
    comment = TextAreaField('Comment')
    submit = SubmitField('Submit')
````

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
                        <li class="nav-item"><a class="nav-link" aria-current="page" href="/">Home</a></li>
                        <li class="nav-item"><a class="nav-link" href="/about">About</a></li>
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

index.html:

```
{% extends "base.html" %}

{% block content %}
  {% if form %}
    <h4>Peticijos pasirašymas</h4>
    <form method="post" action="#">
      {{ form.hidden_tag() }}
      <div class="form-group">
        {{ form.first_name.label(class="form-control-label") }}
        {{ form.first_name(class="form-control") }}
      </div>
      <div class="form-group">
        {{ form.last_name.label(class="form-control-label") }}
        {{ form.last_name(class="form-control") }}
      </div>
      <div class="form-group">
        {{ form.comment.label(class="form-control-label") }}
        {{ form.comment(class="form-control", rows="5") }}
      </div>
      {{ form.submit }}
    </form>
  {% else %}

    <h3>Ačiū, kad pasirašėte. Mums liko surinkti {{stats}} parašų!</h3>

  {% endif %}
  {% for i in data %}
    <p>{{i.id}}. {{i.first_name}} {{i.last_name}}, {{i.date}}</p>
    <p>{{i.comment}}</p>
  {% endfor %}
{% endblock %}
```

about.html:

```
{% extends "base.html" %}

{% block content %}
<p>
    Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum 
    Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum 
    Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum 
    Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum Lorem ipsum 
</p>
{% endblock %}
```