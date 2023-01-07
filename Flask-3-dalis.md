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