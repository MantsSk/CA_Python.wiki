## Django Deployment į Linux Serverį #3 - Paledžiame Django Projektą ant Linux Serverio

**Video - https://www.youtube.com/watch?v=4nbNbuBeqDE**

Apačioje rasite toolsų aprašymą, naudojamų komandų sąrašą ir galutinius config failus, kuriuos setupinome šiame video :) 

### Naudojami tools'ai

**Gunicorn**:

Gunicorn yra stabilus ir saugus HTTP serveris, kuris yra optimizuotas naudoti su Django. Jis apsaugo nuo potencialių saugumo rizikų ir padeda išvengti problemų, kurios gali kilti naudojant kitus serverius.

**Nginx**:

Nginx yra web serveris ir atviro kodo įrankis, kuris dažnai naudojamas kaip priekinis serveris (reverse proxy) šalia Gunicorn. Jis naudojamas tam, kad:

Palaikytų statinį turinį: Nginx puikiai tinka prižiūrėti statinį turinį, pavyzdžiui, paveikslėlius, CSS ir JavaScript failus. Tai padidina svetainės apkrovą ir pagreitina jos veikimą.

Užtikrintų saugų ryšį: Nginx yra geras pasirinkimas užtikrinant saugų ryšį tarp kliento ir serverio naudojant HTTPS protokolą. Jis taip pat gali atlikti SSL sertifikatų tikrinimą.

Naudojant Gunicorn ir Nginx kartu, jūs gaunate naudos iš abiejų įrankių stiprybių: Gunicorn efektyviai valdo Python Django programą, o Nginx padeda ją apsaugoti, pagreitinti ir plėsti. Tai yra dažnai naudojama ir patikima konfigūracija, kuria pasinaudojus jūsų svetainė turės gerą veikimo greitį ir saugumą.

### Pagrindinės komandos
* **nano /etc/systemd/system/gunicorn.socket** - sukuriame socket failą su kuriuo galėsime vėliau paleidinėti gunicorn servisą
* **nano /etc/systemd/system/gunicorn.service** - sukuriame gunicorn service failą, kuriame aprašomos detalės, kaip leidžiamas projektas ir t.t.
* **sudo systemctl enable gunicorn.socket** - padarome, kad gunicorn.socket failas startuotų įjungus serverį
* **sudo systemctl start gunicorn.socket** - startuojame gunicorn.socket failą
* **sudo systemctl status gunicorn** - Pažiūrime gunicorn statusą
* **systemctl restart gunicorn** - Restartavome gunicorn
* **nano /etc/nginx/sites-available/gamereview** - Sukuriame failą, kuriame laikysime nginx konfiguraciją
* **sudo ln -s /etc/nginx/sites-available/gamereview /etc/nginx/sites-enabled/** - Sukuriame symlinką, kuris įjungs mūsų paruoštą nginx konfiguraciją
* **sudo systemctl restart nginx** - restartuojame nginx
* **systemctl daemon-reload** - atnaujina visus konfiguracijos failus

### Galutiniai config failai

**/etc/systemd/system/gunicorn.socket**

```
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
```
**/etc/systemd/system/gunicorn.service**

```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=root
Group=root
WorkingDirectory=/var/www/gamereview
ExecStart=/root/Django_Deployment_Project/venv/bin/gunicorn --workers 3 --bind unix:/run/gunicorn.sock gamereview.wsgi:application

[Install]
WantedBy=multi-user.target
```

**/etc/nginx/sites-available/gamereview**

```
server {
listen 80;
server_name 172.105.247.169;

location /static/ {
alias /var/www/gamereview/reviews/static/;
}

location /media/ {
alias /var/www/gamereview/reviews/media/;
}

location / {
include proxy_params;
proxy_pass http://unix:/run/gunicorn.sock;
}
}
```