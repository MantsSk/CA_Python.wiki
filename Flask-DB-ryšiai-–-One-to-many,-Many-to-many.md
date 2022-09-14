## Many2many ryšio įgyvendinimas su Flask

### Sqlalchemy dalis:

Vienas tėvas gali turėti daug vaikų. Vaikas gali turėti vieną tėvą (atvirkščiai, nei Many2one). Šiam ryšiui tėvo klasėje sukuriamas vaikų vaiko objektas (relationship laukas). Iš vaiko pusės sukuriamas tėvo id (foreign key) ir tėvo objektas (relationship laukas).

```
class Tevas(db.Model):
    __tablename__ = "tevas"
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
    vaikai = db.relationship("Vaikas", back_populates="tevas")


class Vaikas(db.Model):
    __tablename__ = "vaikas"
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
    tevas_id = db.Column(db.Integer, db.ForeignKey("tevas.id"))
    tevas = db.relationship("Tevas", back_populates="vaikai")
```

### Formos python failas:
Tam, kad tėvo formoje galėtume turėti pasirenkamą vaikų lauką, turime panaudoti QuerySelectMultipleField lauką (panašus, kaip Many2one atveju naudojamas QuerySelectField). Atkreipkite dėmesį, kad jį reikia importuoti iš wtforms_sqlalchemy.fields, o ne wtforms. Štai ką reiškia šio lauko argumentai:

**query_factory** nurodome visų vaikų užklausą (app.Vaikas.query.all, priekyje pridėtas app, nes importuotas visas app failas, kad pasiektume vaiko ir tėvo objektus).
**get_label** nurodoma, kokį vaiko lauką norime matyti, pasirinkdami vaiką tėvo formoje.

```
class TevasForm(FlaskForm):
    vardas = StringField('Vardas', [DataRequired()])
    pavarde = StringField('Pavardė', [DataRequired()])
    vaikai = QuerySelectMultipleField(query_factory=vaikas_query, get_label="vardas")
    submit = SubmitField('Įvesti')

class VaikasForm(FlaskForm):
    vardas = StringField('Vardas', [DataRequired()])
    pavarde = StringField('Pavardė', [DataRequired()])
    tevas = QuerySelectField(query_factory=tevas_query, get_label="vardas")
    submit = SubmitField('Įvesti')
```

### Formos html failas:

Formos html failas praktiškai nesiskiria nuo įprasto neryšinio objekto įvedimo formos. Vaikų laukas įvedamas, kaip bet kuris kitas laukas. Jo logika pasiimama iš formos python failo ir vietoje įprasto įvedimo lauko, jis tampa kelių pasirinkimų lauku (kelis variantus formoje galima pasirinkti laikant nuspaustą klaviatūros mygtuką CTRL).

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
        {{ form.vaikai.label(class="form-control-label") }}
        {{ form.vaikai(class="form-control") }}
    </div>
    {{ form.submit }}
</form>
{% endblock %}
```

### Tėvų atvaizdavimo html kodas:

Kadangi tėvas gali turėti daug vaikų (laukas vaikas), kas tiesiog yra objektai, kiekvieną kartą tikriname, ar šis laukas užpildytas. Jei jis ne tuščias, praiteruojame (prasukame for ciklą) per visus tėvo vaikus (per tėvo lauką vaikai tevas.vaikai) ir atvaizduojame kiekvieno vaiko vardą (vaikas.vardas) ir pavardę (vaikas.pavarde).

```
{% extends "base.html" %}

{% block content %}

{% if visi_tevai %}
{% for tevas in visi_tevai %}
<hr>
<p><strong>Vardas:</strong> {{tevas.vardas}}</p>
<p><strong>Pavardė:</strong> {{tevas.pavarde}}</p>
{% if tevas.vaikai %}
<p><strong>Vaikai:</strong></p>
{% for vaikas in tevas.vaikai %}
<p>{{vaikas.vardas}} {{vaikas.pavarde}}</p>
{% endfor %}
{% endif %}

{% endfor %}
{% endif %}
<hr>
<p><a href="{{ url_for('new_parent')}}">Naujas tėvas</a></p>

{% endblock %}
```

## Flask funkcijos:

### Tėvų atvaizdavimo:

```
@app.route("/tevai")
def parents():
    try:
        visi_tevai = Tevas.query.all()
    except:
        visi_tevai = []
    return render_template("tevai.html", visi_tevai=visi_tevai)
```

**Tėvų pridėjimo:**

1. Dekoratoriuje aprašome, kad funkcija naudos ir GET ir POST metodus (duomenų priėjimui iš formos).
2. Funkcijos pradžioje inicijuojame duomenų bazę (db.create_all()). Tai reikalinga norint sukurti duomenų bazę, kai jos nėra.
3. Inicijuojamas tėvo formos objektas (forma = forms.TevasForm(), pradžioje rašoma forms, nes failo pradžioje yra importuota forms klasė).
4. Patvirtinus formą (if forma.validate_on_submit()), inicijuojamas tėvo objektas su duomenimis iš formos. Kol kas vaikai nepriskiriami
5. Iteruojama per tėvo vaikus iš formos (forma.vaikai.data), padaromos kiekvieno vaiko užklausos iš duomenų bazės ir jie pridedami prie tėvo vaikų objektų sąrašo (per metodą append). Taip išvengiama sesijų susidubliavimo klaida.
6. Tėvo objektas pridedamas į sesiją (db.session.add(naujas_tevas)) ir sesija išsaugoma (db.session.commit()).
7. Galiausiai nukreipiama į parents funkciją (return redirect(url_for('parents'))), kuri atidaro tėvų puslapį.
8. Pagrindinis (apatinis) return nukreipia į tėvo pridėjimo puslapį, pasiimdamas formos duomenis (render_template("prideti_teva.html", form=forma)).

```
@app.route("/naujas_tevas", methods=["GET", "POST"])
def new_parent():
    db.create_all()
    forma = forms.TevasForm()
    if forma.validate_on_submit():
        naujas_tevas = Tevas(vardas=forma.vardas.data,
                             pavarde=forma.pavarde.data)
        for vaikas in forma.vaikai.data:
            priskirtas_vaikas = Vaikas.query.get(vaikas.id)
            naujas_tevas.vaikai.append(priskirtas_vaikas)
        db.session.add(naujas_tevas)
        db.session.commit()
        return redirect(url_for('parents'))
    return render_template("prideti_teva.html", form=forma)
```
Pilnas kodas:
[tevas-vaikai-flask](https://github.com/DonatasNoreika/tevas-vaikai-flask)

## Many2many ryšio įgyvendinimas su Flask

### Sqlalchemy dalis:
Vienas tėvas gali turėti daug vaikų. Vaikas gali turėti daug tėvų. Šiam ryšiui tėvo ir vaiko klasėse atitinkamai sukuriami vaiko ir tėvo objektai (relationship laukai). Taip pat būtina tarpinė ryšių lentelė association_table, kurioje sukuriami tėvo ir vaiko id stulpeliai (foreign key).

```
association_table = db.Table('association', db.metadata,
    db.Column('tevas_id', db.Integer, db.ForeignKey('tevas.id')),
    db.Column('vaikas_id', db.Integer, db.ForeignKey('vaikas.id'))
)

class Tevas(db.Model):
    __tablename__ = 'tevas'
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
    vaikai = db.relationship("Vaikas", secondary=association_table,
                          back_populates="tevai")

class Vaikas(db.Model):
    __tablename__ = 'vaikas'
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
    tevai = db.relationship("Tevas", secondary=association_table,
                         back_populates="vaikai")
```

### Formos python failas:

Viskas praktiškai taip pat, kaip ir One2many atveju. Tam, kad tėvo formoje galėtume turėti pasirenkamą vaikų lauką, turime panaudoti **QuerySelectMultipleField** lauką. Atkreipkite dėmesį, kad jį reikia importuoti iš **wtforms_sqlalchemy.fields**, o ne wtforms. Štai ką reiškia šio lauko argumentai:

**query_factory** nurodome visų vaikų užklausą (app.Vaikas.query.all, priekyje pridėtas app, nes importuotas visas app failas, kad pasiektume vaiko ir tėvo objektus).
**get_label** nurodoma, kokį vaiko lauką norime matyti, pasirinkdami vaiką tėvo formoje.

```
association_table = db.Table('association', db.metadata,
    db.Column('tevas_id', db.Integer, db.ForeignKey('tevas.id')),
    db.Column('vaikas_id', db.Integer, db.ForeignKey('vaikas.id'))
)

class Tevas(db.Model):
    __tablename__ = 'tevas'
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
    vaikai = db.relationship("Vaikas", secondary=association_table,
                          back_populates="tevai")

class Vaikas(db.Model):
    __tablename__ = 'vaikas'
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
    tevai = db.relationship("Tevas", secondary=association_table,
                         back_populates="vaikai")
```

### Formos html failas:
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
        {{ form.vaikai.label(class="form-control-label") }}
        {{ form.vaikai(class="form-control") }}
    </div>
    {{ form.submit }}
</form>
{% endblock %}
```

### Tėvų atvaizdavimo html kodas:
Viskas praktiškai taip pat, kaip ir One2many atveju. Kadangi tėvas gali daug vaikų (laukas vaikas), kas tiesiog yra objektai, kiekvieną kartą tikriname, ar šis laukas užpildytas. Jei jis ne tuščias, praiteruojame (prasukame for ciklą) per visus tėvo vaikus (per tėvo lauką vaikai tevas.vaikai) ir atvaizduojame kiekvieno vaiko vardą (vaikas.vardas) ir pavardę (vaikas.pavarde).

```
{% extends "base.html" %} {% block content %} {% if visi_tevai %} {% for tevas
in visi_tevai %}
<hr />
<p>{{tevas.vardas}}</p>
<p>{{tevas.pavarde}}</p>
{% if tevas.vaikai %}
<p>Vaikai:</p>
{% for vaikas in tevas.vaikai %}
<p>{{vaikas.vardas}} {{vaikas.pavarde}}</p>
{% endfor %} {% endif %} {% endfor %} {% endif %}
<hr />
<p><a href="{{ url_for('new_parent')}}">Naujas tėvas</a></p>

{% endblock %}
```

### Tėvų atvaizdavimo Flask funkcija:

```
@app.route("/tevai")
def parents():
    try:
        visi_tevai = Tevas.query.all()
    except:
        visi_tevai = []
    return render_template("tevai.html", visi_tevai=visi_tevai)
```

### Tėvų pridėjimo Flask funkcija:
1. Dekoratoriuje aprašome, kad funkcija naudos ir GET ir POST metodus (duomenų priėjimui iš formos).
2. Funkcijos pradžioje inicijuojame duomenų bazę (db.create_all()). Tai reikalinga norint sukurti duomenų bazę, kai jos nėra.
3. Inicijuojamas tėvo formos objektas (forma = forms.TevasForm(), pradžioje rašoma forms, nes failo pradžioje yra importuota forms klasė).
4. Patvirtinus formą (if forma.validate_on_submit()), inicijuojamas tėvo objektas su duomenimis iš formos. Kol kas vaikai nepriskiriami
5. Iteruojama per tėvo vaikus iš formos (forma.vaikai.data), padaromos kiekvieno vaiko užklausos iš duomenų bazės ir jie pridedami prie tėvo vaikų objektų sąrašo (per metodą append). Taip išvengiama sesijų susidubliavimo klaida.
6. Tėvo objektas pridedamas į sesiją (db.session.add(naujas_tevas)) ir sesija išsaugoma (db.session.commit()).
7. Galiausiai nukreipiama į parents funkciją (return redirect(url_for('parents'))), kuri atidaro tėvų puslapį.
8. Pagrindinis (apatinis) return nukreipia į tėvo pridėjimo puslapį, pasiimdamas formos duomenis (render_template("prideti_teva.html", form=forma)).

```
@app.route("/naujas_tevas", methods=["GET", "POST"])
def new_parent():
    db.create_all()
    forma = forms.TevasForm()
    if forma.validate_on_submit():
        naujas_tevas = Tevas(vardas=forma.vardas.data, pavarde=forma.pavarde.data)
        for vaikas in forma.vaikai.data:
            priskirtas_vaikas = Vaikas.query.get(vaikas.id)
            naujas_tevas.vaikai.append(priskirtas_vaikas)
        db.session.add(naujas_tevas)
        db.session.commit()
        return redirect(url_for('parents'))
    return render_template("prideti_teva.html", form=forma)
```

Pilnas kodas:
[tevai-vaikai-flask](https://github.com/DonatasNoreika/tevai-vaikai-flask)

**Užduotis**
* Sukurti Flask programą, kuri leistų išsaugoti studentus, dėstytojus ir paskaitas
* Kiekvienam dėstytojui leistų priskirti jo paskaitas (one2many ryšys)
* Kiekvienam studentui leistų priskirti daug paskaitų (many2many ryšys)

![](https://github.com/DonatasNoreika/Python-pamokos/raw/master/paskaitu_programos_schema.jpg)
