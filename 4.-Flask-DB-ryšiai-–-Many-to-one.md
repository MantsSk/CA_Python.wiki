# Many2One ryšio įgyvendinimas su Flask

### Pasidarome Flask aplikacijos struktūra

Remiantis praeitų paskaitų žiniomis, pamėginkite pasidaryti Flask aplikacija su serveriu. Front-end'ui galime naudoti kodą iš čia, tik duomenų bazių funkcionalumo nenagrinėkite, tai padarysime kartu - https://github.com/MantasSka/CA_Python/tree/master/65-Flask-Relationships/many2one-with-delete-and-update/templates

### Sqlalchemy dalis:

Vienas tėvas gali turėti vieną vaiką. Vaikas gali turėti kelis tėvus. Šiam ryšiui tėvo klasėje sukuriamas vaiko id (foreign key).
```
class Tevas(db.Model):
    __tablename__ = "tevas"
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
    vaikas_id = db.Column(db.Integer, db.ForeignKey("vaikas.id"))
    vaikas = db.relationship("Vaikas", back_populates="tevai")


class Vaikas(db.Model):
    __tablename__ = "vaikas"
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
    tevai = db.relationship("Tevas", back_populates="vaikas")
```

Daugiau apie [back_populates](https://stackoverflow.com/questions/39869793/when-do-i-need-to-use-sqlalchemy-back-populates) 


### Formos python failas:

Tam, kad tėvo formoje galėtume turėti pasirenkamą vaiko lauką, turime panaudoti QuerySelectField lauką. Atkreipkite dėmesį, kad jį reikia importuoti iš wtforms_sqlalchemy.fields, o ne wtforms. Štai ką reiškia šio lauko argumentai:

**query_factory** nurodome funkciją su gražinama vaikų užklausa (Vaikas.query, priekyje pridėtas app, nes importuotas visas app failas, kad pasiektume vaiko ir tėvo objektus).
**allow_blank** nustatome reikšmę True. Tai reiškia, kad tėvui leidžiama ir nepasirinkti jokio vaiko.
**get_label** nurodoma, kokį vaiko lauką norime matyti, pasirinkdami vaiką tėvo formoje.

```
from flask_wtf import FlaskForm
from wtforms import StringField, SubmitField
from wtforms.validators import DataRequired
from wtforms_sqlalchemy.fields import QuerySelectField
from app import app, Tevas, Vaikas

def vaikas_query():
    with app.app_context():
        return Vaikas.query.all() 

class TevasForm(FlaskForm):
    vardas = StringField('Vardas', [DataRequired()])
    pavarde = StringField('Pavardė', [DataRequired()])
    vaikas = QuerySelectField(query_factory=vaikas_query, allow_blank=True, get_label="vardas")
    submit = SubmitField('Įvesti')


class VaikasForm(FlaskForm):
    vardas = StringField('Vardas', [DataRequired()])
    pavarde = StringField('Pavardė', [DataRequired()])
    submit = SubmitField('Įvesti')
```

### Formos html failas:

Formos html failas praktiškai nesiskiria nuo įprasto neryšinio objekto įvedimo formos. Vaiko laukas įvedamas, kaip bet kuris kitas laukas. Jo logika pasiimama iš formos python failo ir vietoje įprasto įvedimo lauko, jis tampa pasirinkimų lauku.

```
{% extends "base.html" %}

{% block content %}

<form method="post" action="#">
    {{ form.hidden_tag() }}
    <div class="form-group">
        {{ form.vardas.label(class="form-control-label") }}
        {{ form.vardas(class="form-control") }}
    </div>
    <div class="form-group">
        {{ form.pavarde.label(class="form-control-label") }}
        {{ form.pavarde(class="form-control") }}
    </div>
    <div class="form-group">
        {{ form.vaikas.label(class="form-control-label") }}
        {{ form.vaikas(class="form-control") }}
    </div>
    {{ form.submit }}
</form>
{% endblock %}
```

### Tėvų atvaizdavimo html kodas:

Kadangi tėvas gali turėti vaiką (laukas vaikas), kas tiesiog yra objektas, kiekvieną kartą tikriname, ar šis laukas užpildytas. Jei jis ne tuščias, atvaizduojame tėvui priskirto vaiko vardą (tevas.vaikas.vardas) ir pavardę (tevas.vaikas.pavarde).

Žemiau yra nuorodos į flask metodus, skirtus tėvo įrašo ištrynimui ir redagavimui, taip pat – naujo tėvo įvedimui.
```
{% extends "base.html" %}

{% block content %}

{% if visi_tevai %}
{% for tevas in visi_tevai %}
<hr>
<p>{{tevas.vardas}}</p>
<p>{{tevas.pavarde}}</p>
{% if tevas.vaikas %}
<p>Vaikas:</p>
<p>{{tevas.vaikas.vardas}} {{tevas.vaikas.pavarde}}</p>
{% endif %}
<a href="{{ url_for('delete', id=tevas['id']) }}">Ištrinti</a>
<a href="{{ url_for('update', id=tevas['id']) }}">Redaguoti</a>
{% endfor %}
{% endif %}
<hr>
<p><a href="{{ url_for('new_parent')}}">Naujas tėvas</a></p>

{% endblock %}
```

### Flask funkcijos:

**Tėvų atvaizdavimo:**

```
@app.route("/tevai")
def parents():
    try:
        visi_tevai = Tevas.query.all()
    except:
        visi_tevai = []
    return render_template("tevai.html", visi_tevai=visi_tevai)
```

Tėvų pridėjimo:

1. Dekoratoriuje aprašome, kad funkcija naudos ir GET ir POST metodus (duomenų priėjimui iš formos).
2. Funkcijos pradžioje inicijuojame duomenų bazę (db.create_all()). Tai reikalinga norint sukurti duomenų bazę, kai jos nėra.
3. Inicijuojamas tėvo formos objektas (forma = forms.TevasForm(), pradžioje rašoma forms, nes failo pradžioje yra importuota forms klasė).
4. Patvirtinus formą (if forma.validate_on_submit()), inicijuojamas tėvo objektas su duomenimis iš formos. Atkreipkite dėmesį, kad vaiko objektas priskiriamas ne tiesiogiai, o per vaikas_id lauką).
5. Tėvo objektas pridedamas į sesiją (db.session.add(naujas_tevas)) ir sesija išsaugoma (db.session.commit()).
6. Galiausiai nukreipiama į parents funkciją (return redirect(url_for('parents'))), kuri atidaro tėvų puslapį.
7. Pagrindinis (apatinis) return nukreipia į tėvo pridėjimo puslapį, pasiimdamas formos duomenis (render_template("prideti_teva.html", form=forma)).

```
@app.route("/naujas_tevas", methods=["GET", "POST"])
def new_parent():
    db.create_all()
    forma = forms.TevasForm()
    if forma.validate_on_submit():
        naujas_tevas = Tevas(vardas=forma.vardas.data, pavarde=forma.pavarde.data, vaikas_id=forma.vaikas.data.id)
        db.session.add(naujas_tevas)
        db.session.commit()
        return redirect(url_for('parents'))
    return render_template("prideti_teva.html", form=forma)
```

Apačioje esančiame kode jau matysite ir vaikų dalį. Pamėginkite patys pasidaryti templates ir view funkcijas vaikų pridėjimo funkcionalumui ir po to pamėginsime kartu. 

**PILNAS KODAS**

[KODAS](https://github.com/MantasSka/CA_Python/tree/master/65-Flask-Relationships/many2one-with-delete-and-update)

**Užduotis**

Padaryti svetainę, kurį leistų įvesti asmenis, bankus bei sąskaitas.

1. Asmuo turi vardą, pavardę, asmens kodą, tel. numerį.
2. Bankas turi pavadinimą, adresą, banko kodą, SWIFT kodą
3. Sąskaita turi numerį, balansą, priskirtą asmenį ir banką
4. Asmuo gali turėti daug sąskaitų tame pačiame arba skirtinguose bankuose
5. Įvestus duomenis galima peržiurėti svetainėje. Galite pasižiurėti įgyvendinimą pasileidę atsakymą, rekomenduoju tik kodo nežiurėti ir stengtis padaryti patiems :)

**Atsakymas**

[saskaitos_flask](https://github.com/MantasSkara/CA_Python/tree/master/65-Flask-Relationships/saskaitos_flask_app)