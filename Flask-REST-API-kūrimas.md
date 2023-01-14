## REST API kūrimo kodas

```
from flask import Flask, jsonify, request
from calendar import isleap

app = Flask(__name__)


@app.route("/", methods=['GET', 'POST'])
def index():
    if (request.method == 'POST'):
        some_json = request.get_json()
        return jsonify({'you sent': some_json})
    else:
        return jsonify({'about': 'Hello World'})


@app.route("/leap/<int:year>", methods=['GET'])
def keliamieji(year):
    if isleap(year):
        return jsonify({'result': "Leap"})
    else:
        return jsonify({'result': "Not leap"})


if __name__ == '__main__':
    app.run(port=8000, debug=True)
```

## REST API kūrimo kodas (antras būdas panaudojant flask_restful)

```
pip3 install flask_restful
```

```
from flask import Flask, request
from flask_restful import Resource, Api
from calendar import isleap

app = Flask(__name__)
api = Api(app)


class HelloWorld(Resource):
    # Parametras 'self' yra būtinas
    # metodo pavadinimas turi būti norimo requesto pavadinimas: get, post, delete, etc.
    def get(self):
        return {'about': 'Hello world!'}

    # Parametras 'self' yra būtinas
    # metodo pavadinimas turi būti norimo requesto pavadinimas: get, post, delete, etc.
    def post(self):
        body = request.get_json()
        return {'you sent': body}, 200  # Galima nurodyti status kodą


class Leap(Resource):
    # Parametras 'self' yra būtinas
    # metodo pavadinimas turi būti norimo requesto pavadinimas: get, post, delete, etc.
    def get(self, year):
        if isleap(year):
            return {'result': "Leap"}
        else:
            return {'result': "Not leap"}


# užregistruojame endpointą, nurodome route'ą. kaip tą endpointą pasiekti
api.add_resource(HelloWorld, '/')
# užregistruojame endpointą, nurodome route'ą. kaip tą endpointą pasiekti
api.add_resource(Leap, '/leap/<int:year>')

if __name__ == '__main__':
    app.run(port=8000, debug=True)
```

## Sukurto REST API panaudojimo kodas

```
pip3 install requests
```

```
import requests
import json

r = requests.get('http://127.0.0.1:8000/leap/2028')
dictionary = json.loads(r.text)
print(dictionary['result'])


```

```
import requests
import json

payload = {'name': 'Jonas', 'surname': 'Petras', 'age': 2000}
r = requests.post('http://127.0.0.1:8000/', json=payload)
dictionary = json.loads(r.text)
print(dictionary)

# {'you sent': {'name': 'Jonas', 'surname': 'Petras', 'age': 2000}}

```

# REST API su duomenų baze kūrimas

```
pip3 install flask_marshmallow
pip3 install marshmallow-sqlalchemy
```

```
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from flask_marshmallow import Marshmallow
import os

basedir = os.path.abspath(os.path.dirname(__file__))

app = Flask(__name__)

app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///' + \
    os.path.join(basedir, 'sqlite.db')

db = SQLAlchemy(app)
ma = Marshmallow(app)


class Task(db.Model):
    __tablename__ = 'tasks'
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column('title', db.String)
    done = db.Column('done', db.Boolean)


# Užduoties schema
class TaskSchema(ma.Schema):
    class Meta:
        fields = ('id', 'title', 'done')


task_schema = TaskSchema()
tasks_schema = TaskSchema(many=True)


# Crud
@app.route('/tasks/new', methods=['POST'])
def add_task():
    db.create_all()
    title = request.json['title']
    done = request.json['done']
    new_task = Task(title=title, done=done)
    db.session.add(new_task)
    db.session.commit()
    return task_schema.jsonify(new_task)


# cRud
@app.route('/tasks', methods=['GET'])
def all_tasks():
    all_tasks = Task.query.all()
    return tasks_schema.jsonify(all_tasks)


# cRud
@app.route('/tasks/<id>', methods=['GET'])
def get_task(id):
    task = Task.query.get(id)
    return task_schema.jsonify(task)


# crUd
@app.route('/tasks/<id>', methods=['PUT'])
def edit_task(id):
    task = Task.query.get(id)
    task.title = request.json['title']
    task.done = request.json['done']
    db.session.commit()
    return task_schema.jsonify(task)


# cruD
@app.route('/tasks/<id>', methods=['DELETE'])
def delete_task(id):
    task = Task.query.get(id)
    db.session.delete(task)
    db.session.commit()
    return task_schema.jsonify(task)


if __name__ == '__main__':
    app.run(host='127.0.0.1', port=8000, debug=True)

```

## Traukiame duomenis iš API su DB

Įrašome užduotį:

```
nauja_uzduotis = {
    "title": "Išplauti indus",
    "done": False
}

r = requests.post('http://127.0.0.1:8000/tasks/new', json=new_task)
print(json.loads(r.text))
```

Nuskaitome visas užduotis:

```
r = requests.get('http://127.0.0.1:8000/tasks')
print(json.loads(r.text))
```

Nuskaitome vieną užduotį:

```
r = requests.get('http://127.0.0.1:8000/tasks/1')
print(json.loads(r.text))
```

Pakeičiame vieną užduotį:

```
nauja_uzduotis = {
    "title": "Išplauti grindis",
    "done": False
}

r = requests.put('http://127.0.0.1:8000/tasks/8', json=new_task)
print(json.loads(r.text))
```

Ištriname užduotį:

```
r = requests.delete('http://127.0.0.1:8000/tasks/7')
print(json.loads(r.text))
```

# Užduotis

Sukurti Flask API programą, kuri:

* Per API (padavus JSON duomenis) leistų įvesti prekę į duomenų bazę (jos formavimui panaudoti sqlalchemy ORM).
* Prekė turi turėti id, pavadinimą, kainą ir kiekį
* Per API leistų peržiūrėti visas įvestas prekes
* Per API leistų peržiūrėti vieną konkrečią prekę
* Per API leistų pakoreguoti prekę
* Per API leistų ištrinti prekę
* Paleisti sukurta Flask API programą
* Sukurti kitą Python programą (API klientą), kuris jungtųsi prie anksčiau sukurti prekių API ir leistų per naršyklę pridėti prekes, jas peržiūrėti, paredaguoti, ištrinti ir t.t. Pati kliento programa neturi saugoti jokių duomenų (DB nereikalinga).


# Atsakymas

app.py

```
from flask import Flask, render_template, redirect, url_for, request
import requests
import json
from forms import ItemForm

app = Flask(__name__)
app.config['SECRET_KEY'] = 'dfgsfdgsdfgsdfgsdf'


@app.route('/', methods=['GET'])
def index():
    r = requests.get('http://127.0.0.1:8000/items')
    items = json.loads(r.text)
    print(items)
    return render_template("items.html", items=items)


@app.route('/items/<id>', methods=['GET'])
def item(id):
    r = requests.get(f'http://127.0.0.1:8000/items/{id}')
    item = json.loads(r.text)
    print(item)
    return render_template("item.html", item=item)


@app.route('/items/<id>/update', methods=['GET', 'POST'])
def update_item(id):
    r = requests.get(f'http://127.0.0.1:8000/items/{id}')
    item = json.loads(r.text)
    form = ItemForm()
    if form.validate_on_submit():
        item['title'] = form.title.data
        item['price'] = form.price.data
        item['quantity'] = form.quantity.data
        requests.put(
            f'http://127.0.0.1:8000/items/{id}', json=item)
        return redirect(url_for('item', id=item['id']))
    elif request.method == 'GET':
        form.title.data = item['title']
        form.price.data = item['price']
        form.quantity.data = item['quantity']
    return render_template("update_item.html", form=form)


@app.route('/delete/<id>', methods=['GET', 'DELETE'])
def delete_item(id):
    r = requests.delete(f'http://127.0.0.1:8000/items/{id}')
    items = json.loads(r.text)
    print(items)
    return redirect(url_for('index'))


@app.route("/items/new", methods=["GET", "POST"])
def new_item():
    form = ItemForm()
    if form.validate_on_submit():
        item = {
            "title": form.title.data,
            "price": form.price.data,
            "quantity": form.quantity.data
        }
        r = requests.post('http://127.0.0.1:8000/items/new', json=item)
        return redirect(url_for('index'))
    return render_template("new_item.html", form=form)


if __name__ == '__main__':
    app.run(host='127.0.0.1', port=5000, debug=True)

```

forms.py:

```
from flask_wtf import FlaskForm
from wtforms import StringField, SubmitField, BooleanField, FloatField, IntegerField
from wtforms.validators import DataRequired


class ItemForm(FlaskForm):
    title = StringField('Title', [DataRequired()])
    price = FloatField('Price', [DataRequired()])
    quantity = IntegerField('Quantity', [DataRequired()])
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
                        <li class="nav-item"><a class="nav-link" aria-current="page" href="/items">Home</a></li>
                        <li class="nav-item"><a class="nav-link" href="/items">About</a></li>
                        <li class="nav-item"><a class="nav-link" href="/items">Contact us</a></li>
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

item.html:

```
{% extends "base.html" %}

{% block content %}
    <a href='{{ url_for("delete_item", id=item.id ) }}'>Delete</a>
    <p><a href='{{ url_for("update_item", id=item.id) }}'>ID:item.id</a></p>
    <p>Title: {{item.title}}</p>
    <p>Price: {{item.price}}</p>
    <p>Quantity: {{item.quantity}}</p>
{% endblock %}
```

items.html:

```
{% extends "base.html" %}

{% block content %}

{% if items %}
    {% for item in items %}
        <a href='{{ url_for("delete_item", id=item.id ) }}'>Delete</a>
        <p><a href='{{ url_for("item", id=item.id) }}'>ID: {{item.id}}</a></p>
        <p>Title: {{item.title}}</p>
        <p>Price: {{item.price}}</p>
        <p>Quantity: {{item.quantity}}</p>
        <hr>
    {% endfor %}
{% endif %}
<p><a href="{{ url_for('new_item')}}">New item</a></p>

{% endblock %}
```

new_item.html:

```
{% extends "base.html" %}

{% block content %}

<form method="post">
    {{ form.hidden_tag() }}
    <div class="form-group">
        {{ form.title.label(class="form-control-label") }}
        {{ form.title(class="form-control") }}
    </div>
    <div class="form-group">
        {{ form.price.label(class="form-control-label") }}
        {{ form.price(class="form-control") }}
    </div>
    <div class="form-group">
        {{ form.quantity.label(class="form-control-label") }}
        {{ form.quantity(class="form-control") }}
    </div>
    {{ form.submit }}
</form>
{% endblock %}
```

update_item.html:

```
{% extends "base.html" %}

{% block content %}

<form method="POST" action=''>
    {{ form.csrf_token() }}
    <div class="form-group">
        {{ form.title.label(class="form-control-label") }}
        {{ form.title(class="form-control") }}
    </div>
    <div class="form-group">
        {{ form.price.label(class="form-control-label") }}
        {{ form.price(class="form-control") }}
    </div>
    <div class="form-group">
        {{ form.quantity.label(class="form-control-label") }}
        {{ form.quantity(class="form-control") }}
    </div>
    {{ form.submit }}
</form>
{% endblock %}
```


server.py:

```
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from flask_marshmallow import Marshmallow
import os

basedir = os.path.abspath(os.path.dirname(__file__))
app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///' + \
    os.path.join(basedir, 'sqlite.db')

db = SQLAlchemy(app)
ma = Marshmallow(app)


# DB objektas
class Item(db.Model):
    __tablename__ = 'items'
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column('title', db.String)
    price = db.Column('price', db.Float)
    quantity = db.Column('quantity', db.Integer)


# Užduoties schema
class ItemSchema(ma.Schema):
    class Meta:
        fields = ('id', 'title', 'price', 'quantity')


item_schema = ItemSchema()
items_schema = ItemSchema(many=True)


# Crud
@app.route('/items/new', methods=['POST'])
def add_item():
    db.create_all()
    title = request.json['title']
    price = request.json['price']
    quantity = request.json['quantity']
    new_item = Item(title=title, price=price, quantity=quantity)
    db.session.add(new_item)
    db.session.commit()
    return item_schema.jsonify(new_item)


# cRud
@app.route('/items', methods=['GET'])
def all_items():
    db.create_all()
    all_items = Item.query.all()
    return items_schema.jsonify(all_items)


# cRud
@app.route('/items/<id>', methods=['GET'])
def get_item(id):
    db.create_all()
    item = Item.query.get(id)
    return item_schema.jsonify(item)


# crUd
@app.route('/items/<id>', methods=['PUT'])
def update_item(id):
    item = Item.query.get(id)
    item.title = request.json['title']
    item.price = request.json['price']
    item.quantity = request.json['quantity']
    db.session.commit()
    return item_schema.jsonify(item)


# cruD
@app.route('/items/<id>', methods=['DELETE'])
def delete_item(id):
    item = Item.query.get(id)
    db.session.delete(item)
    db.session.commit()
    return item_schema.jsonify(item)


if __name__ == '__main__':
    app.run(host='127.0.0.1', port=8000, debug=True)
    db.create_all()

```