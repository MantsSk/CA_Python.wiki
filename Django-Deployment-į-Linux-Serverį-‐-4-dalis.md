## Django Deployment į Linux Serverį #4 - Sutvarkome statinius ir media failus

Video - https://www.youtube.com/watch?v=alaUZVSI2fg

Šitame video iš esmės tiesiog perkeliame projektą į var/www folderio iš root folderio, kad turėtume permissionus gražint static ir media failus :) 

### Serverio bash history failas (jei prireiktų kažkokios komandos)
```
    1  ls
    2  pwd
    3  ls
    4  exit
    5  ls
    6  sudo apt-get update
    7  python3
    8  sudo apt install python3-pip -y
    9  apt-get install python3-venv
   10  ls
   11  python3 -m venv venv 
   12  source venv/bin/activate
   13  ls
   14  cd ..
   15  ls
   16  ls var
   17  ls usr
   18  exit
   19  ls
   20  cd ..
   21  ls
   22  cd var
   23  cd www
   24  cd usr
   25  cd ..
   26  cd usr
   27  ls
   28  cd ..
   29  cd root
   30  ls
   31  rm -rf venv
   32  rm -rf Django_Deployment_Project
   33  exit
   34  ls
   35  sudo apt-get update
   36  sudo apt install python3-pip -y 
   37  apt-get install python3-venv
   38  ls
   39  cd Django_Deployment_Project
   40  source venv/bin/activate
   41  python3 -m venv venv 
   42  source venv/bin/activate
   43  ls
   44  cd gamereview
   45  ls
   46  python3 manage.py runserver
   47  pip3 install django
   48  pip3 install pillow
   49  python3 manage.py runserver
   50  pip3 install djangorestframework
   51  python3 manage.py runserver
   52  nano settings.py
   53  ls
   54  nano gamereview/settings.py
   55  cd ..
   56  python3 manage.py runserver
   57  ls
   58  cd gamereview
   59  python3 manage.py runserver
   60  sudo apt install nginx
   61  pip3 install gunicorn
   62  nano /etc/systemd/system/gunicorn.socket
   63  nano /etc/systemd/system/gunicorn.service
   64  cd ..
   65  sudo systemctl start gunicorn.socket
   66  sudo systemctl enable gunicorn.socket
   67  systemctl status gunicorn 
   68  nano /etc/systemd/system/gunicorn.socket
   69  nano /etc/systemd/system/gunicorn.service
   70  sudo systemctl disable gunicorn.socket
   71  sudo systemctl enable gunicorn.socket
   72  sudo systemctl start gunicorn.socket
   73  systemctl status gunicorn 
   74  journalctl -u gunicorn.service
   75  nano /etc/systemd/system/gunicorn.service
   76  systemctl status gunicorn 
   77  nano /etc/systemd/system/gunicorn.service
   78  systemctl status gunicorn 
   79  sudo systemctl enable gunicorn.socket
   80  sudo systemctl start gunicorn.socket
   81  nano /etc/systemd/system/gunicorn.service
   82  sudo systemctl enable gunicorn.socket
   83  systemctl status gunicorn 
   84  nano /etc/systemd/system/gunicorn.service
   85  systemctl restart gunicorn 
   86  sudo systemctl restart gunicorn.socket
   87  sudo systemctl status gunicorn.socket
   88  nano /etc/systemd/system/gunicorn.service
   89  ls -l
   90  sudo systemctl restart gunicorn.socket
   91  sudo systemctl status gunicorn.socket
   92  nano /etc/nginx/sites-available/nginx_guni
   93  mv /etc/nginx/sites-available/nginx_gun /etc/nginx/sites-available/gamereview
   94  mv /etc/nginx/sites-available/nginx_guni /etc/nginx/sites-available/gamereview
   95  ls /etc/nginx/sites-available
   96  sudo ln -s /etc/nginx/sites-available/gamereview /etc/nginx/sites-enabled/
   97  sudo systemctl restart nginx
   98  cat /var/log/nginx/access.log
   99  sudo systemctl restart nginx
  100  systemctl status nginx.service
  101  nano /etc/nginx/sites-available/gamereview
  102  sudo systemctl restart nginx
  103  systemctl status nginx.service
  104  ls
  105  cd ..
  106  ls
  107  cd ..
  108  ls
  109  cd var
  110  ls
  111  cd ww
  112  cd www
  113  ls
  114  cd ..
  115  cd root
  116  ls
  117  mv Django_Deployment_Project /var/www/
  118  ls
  119  cd ..
  120  cd /var/www
  121  ls
  122  nano /etc/nginx/sites-available/gamereview
  123  nano /etc/systemd/system/gunicorn.service
  124  sudo systemctl restart nginx
  125  sudo systemctl restart gunicorn.socket
  126  cat /var/log/nginx/access.log
  127  cat /var/log/nginx/error.log
  128  sudo sytemctl status gunicorn
  129  sudo systemctl status gunicorn
  130  nano /etc/systemd/system/gunicorn.service
  131  sudo systemctl restart gunicorn
  132  systemctl daemon-reload
  133  sudo systemctl restart gunicorn
  134  sudo systemctl restart nginx
  135  sudo systemctl status gunicorn
  136  cd /var/www/Django_Deployment_Project/venv
  137  cd bin
  138  cd gunicorn
  139  pip3 install gunicorn
  140  cd ..
  141  source bin/activate/venv
  142  cd ..
  143  ls
  144  source venv/bin/activate
  145  pip3 install gunicorn
  146  sudo systemctl restart nginx
  147  sudo systemctl restart gunicorn
  148  sudo systemctl status gunicorn
  149  ls venv/bin
  150  sudo systemctl restart gunicorn
  151  sudo systemctl restart nginx
  152  sudo systemctl status gunicorn
  153  sudo systemctl restart gunicorn
  154  sudo systemctl status gunicorn
  155  sudo systemctl stop gunicorn
  156  sudo systemctl enable gunicorn
  157  sudo systemctl status gunicorn
  158  /var/www/Django_Deployment_Project/venv/bin/gunicorn
  159  ls /var/www/Django_Deployment_Project/venv/bin
  160  sudo journalctl -u gunicorn -f
  161  ls /var/www/Django_Deployment_Project/venv/bin
  162  ls /var/www/Django_Deployment_Project/venv/bin/
  163  nano /etc/systemd/system/gunicorn.service
  164  sudo systemctl enable gunicorn
  165  sudo systemctl restart gunicorn.socket
  166  sudo systemctl restart gunicorn
  167  sudo journalctl -u gunicorn -f
  168  pwd
  169  cd venv
  170  cd bin
  171  pwd
  172  mv /var/www/Django_Deployment_Project /root
  173  nano /etc/systemd/system/gunicorn.service
  174  sudo systemctl restart gunicorn
  175  systemctl daemon-reload
  176  sudo systemctl restart gunicorn
  177  ls -l
  178  cd .. 
  179  cd ..
  180  ls -l
  181  cd ..
  182  ls -l
  183  cd ..
  184  ls -l
  185  cd Django-Deployment-Project
  186  cd Django-Deployment-Projectcd 
  187  cd /root
  188  cd Django-Deployment-Projectc
  189  ls
  190  cd Django_Deployment_Project
  191  ls
  192  cd gamereview
  193  cd ..
  194  ls
  195  mv Django_Deployment_Project var/www
  196  mv Django_Deployment_Project /var/www
  197  nano /etc/systemd/system/gunicorn.service
  198  sudo systemctl restart gunicorn
  199  systemctl daemon-reload
  200  sudo systemctl restart gunicorn
  201  nano /etc/systemd/system/gunicorn.service
  202  sudo systemctl status gunicorn
  203  nano /etc/systemd/system/gunicorn.service
  204  sudo systemctl status gunicorn
  205  sudo systemctl restart gunicorn
  206  systemctl daemon-reload
  207  sudo systemctl restart gunicorn
  208  sudo systemctl status gunicorn
  209  cd Desktop
  210  ls
  211  cd Django_Deployment_Project
  212  pwd
  213  ls
  214  cd venv
  215  cd bin
  216  ls
  217  cd ..
  218  source venv/bin/activate
  219  ls
  220  cd gamereview
  221  ls
  222  cd reviews
  223  ls
  224  mv /var/www/Django_Deployment_Project /root
  225  nano /etc/systemd/system/gunicorn.service
  226  sudo systemctl restart gunicorn
  227  systemctl daemon-reload
  228  nano /etc/systemd/system/gunicorn.service
  229  mv Django_Deployment_Project /var/www
  230  ls /var/www
  231  nano /etc/systemd/system/gunicorn.service
  232  systemctl daemon-reload
  233  sudo systemctl restart gunicorn
  234  sudo systemctl status gunicorn
  235  ls /var/www/Django_Deployment_Project/venv/bin
  236  chmod +r /var/www/Django_Deployment_Project/venv/bin/gunicorn
  237  sudo systemctl restart gunicorn
  238  chmod 777 /var/www/Django_Deployment_Project/venv/bin/gunicorn
  239  chmod 777 /var/www/Django_Deployment_Project
  240  sudo systemctl restart gunicorn
  241  sudo systemctl status gunicorn
  242  source /var/www/Django_Deployment_Project/venv/bin/activate
  243  chmod 777 /var/www/Django_Deployment_Project
  244  sudo systemctl status gunicorn
  245  nano /etc/systemd/system/gunicorn.socket
  246  nano /etc/systemd/system/gunicorn.service
  247  mv Django_Deployment_Project /var/www
  248  mv /var/www/Django_Deployment_Project root
  249  ls
  250  cd root
  251  ls
  252  cd gamereview
  253  ls
  254  /var/www
  255  /var/www/
  256  cd /var/www/
  257  ls
  258  cd /var/www
  259  cd /root
  260  ls
  261  pwd
  262  cd root
  263  ls
  264  cd ..
  265  mv root Django-Deployment-Project
  266  ls
  267  nano /etc/systemd/system/gunicorn.service
  268  mv root Django_Deployment_Project
  269  cd root
  270  ls
  271  cd ..
  272  cd
  273  ls
  274  cd ..
  275  ls
  276  cd root
  277  ls
  278  pwd
  279  ls
  280  pwd
  281  mv Django-Deployment-Project Django_Deployment_Project
  282  ls
  283  pwd
  284  cd Django_Deployment_Project
  285  nano /etc/systemd/system/gunicorn.service
  286  sudo systemctl restart gunicorn
  287  systemctl daemon-reload
  288  sudo systemctl restart gunicorn
  289  nano /etc/systemd/system/gunicorn.socket
  290  nano /etc/systemd/system/gunicorn.service
  291  history
  292  history 
  293  history | grep sites_available
  294  nano /etc/nginx/sites-available/ngnix_guni
  295  nano /etc/nginx/sites-available/gamereview
  296  cd ..
  297  cd Django_Deployment_Project
  298  ls
  299  mv gamreview /var/www
  300  ls
  301  mv gamereview /var/www
  302  nano /etc/nginx/sites-available/gamereview
  303  sudo systemctl restart nginx
  304  sudo systemctl status nginx
  305  nano /etc/systemd/system/gunicorn.service
  306  sudo systemctl restart nginx
  307  sudo systemctl restart gunicorn
  308  systemctl daemon-reload
  309  sudo systemctl restart gunicorn
  310  nano /etc/systemd/system/gunicorn.service
  311  nano /etc/nginx/sites-available/gamereview
  312  systemctl daemon-reload
  313  sudo systemctl restart nginx
  314  history | grep 'error.log'
  315  cat var/log/nginx/error.log
  316  cat var/log/error.log
  317  cat /var/log/nginx/error.log
  318  nano /etc/nginx/sites-available/gamereview
  319  sudo systemctl restart nginx
  320  nano /etc/nginx/sites-available/gamereview
  321  sudo systemctl restart nginx
  322  nano /etc/nginx/sites-available/gamereview
  323  sudo systemctl restart nginx
  324  nano /etc/systemd/system/gunicorn.service
  325  sudo systemctl restart gunicorn
  326  systemctl daemon-reload
  327  mv /var/www/gamereview gamerevieww
  328  ls
  329  mv gamerevieww gamereview
  330  systemctl daemon-reload
  331  sudo systemctl restart gunicorn
  332  sudo systemctl restart nginx
  333  sudo systemctl status gunicorn
  334  sudo systemctl status nginx
  335  cat /var/log/nginx/error.log
  336  ls
  337  ls -l
  338  cd Django_Deployment_Project
  339  mv gamereview /var/www
  340  nano /etc/systemd/system/gunicorn.service
  341  ls var/www
  342  ls /var/www
  343  sudo systemctl status gunicorn
  344  sudo systemctl restart gunicorn
  345  systemctl daemon-reload
  346  sudo systemctl restart gunicorn
  347  nano /etc/nginx/sites-available/gamereview
  348  sudo systemctl restart nginx
```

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