# Naujo vartotojo sukūrimas

Nors mūsų atveju nesate prijungtas kaip _root_ vartotojas **(ir tai yra gerai)**. Prie kai kurių serverių būsite prie root prijungti automatiškai. Pavyzdys kaip prisijungti kaip root vartotojui ir įjungti šitas teises:

```
sudo passwd root
su
```

Nustatome slaptažodį root vartotojui ir prisijungiame. Matysite tokią ar panašią eilutę:

```
root@ubuntu-linux-2404:/home/parallels#
```

Jeigu atkreipėte dėmesį, prieš kursorių yra grotelės, jos rodo, kad esate supervartotojas, ir galite daryti absoliučiai viską, ką panorėję šioje komandinėje eilutėje. Turite leidimą viskam, galite viena trumpa komanda sunaikinti visą failų sistemą. 

Nuolat dirbti tokiame režime nėra praktiška, kadangi galite padaryti brangiai kainuosiančių klaidų. Išmokime susikurti naują vartotoją:

```bash
root@j4sq:~# sudo useradd -m vartotojas
```
Parametras -m reiškia, kad tuo pačiu bus sukurtas vartotojo katalogas home kataloge. Priskirkime vartotojui slaptažodį:

```bash
root@j4sq:~# passwd vartotojas
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
```

prisijunkime kaip vartotojas:

```bash
root@j4sq:~# su vartotojas
$
```

ir vietoje *root@j4sq:~#* matome dolerio ženkliuką, vadinasi vartotojas pakeistas. Pavienis dolerio ženkliukas šiek tiek neinformatyvu, surinkę komandą bash galime tai pakeisti:

```bash
$ bash
vartotojas@j4sq:/root$ 
```

Pereikime į naujai sukurto vartotojo katalogą. 

```
cd ~
pwd
```

# Paieška

Paiešką galima vykdyti su *find*. Naudingi parametrai:

* *-name pattern* nurodome šabloną, pagal kurį ieškosime, pvz. **python**, arba **\*.py**
* *-iname pattern* tas pats, kaip ir name, tik nejautrus didžiosioms-mažosioms raidėms
* *-ls* kiekvieną rezultatą, jeigu tai yra katalogas, išskleidžia ir parodo jo turinį

pavyzdžiai:

```bash
vartotojas@j4sq:~$ find -name '*.txt'
./skaiciai.txt
./naujas.txt
./svarbu/rasinys1.txt
./svarbu/rasinys2.txt
./svarbu/info.txt
./svarbu/darbai/darbas1.txt
./svarbu/darbai/rasinys1.txt
./svarbu/darbai/rasinys2.txt
./svarbu/darbai/darbas2.txt
./rasiniai/rasinys1.txt
./rasiniai/rasinys2.txt
./ataskaita/darbai/darbas1.txt
./ataskaita/darbai/darbas2.txt
```

Paprasta paieška, surado visus .txt failus kataloge kur esame ir subkataloguose. Dabar nurodykime katalogą, kuriame vykdysime paiešką:

```bash
vartotojas@j4sq:~$ find svarbu -name 'darbas*.*'
svarbu/darbai/darbas1.txt
svarbu/darbai/darbas2.txt
uose kataloguose, kurie prasideda žodžiu 'darbas'. Išbandykime *-iname* parametrą:

```bash
vartotojas@j4sq:~$ find svarbu -iname 'DarbaS*.*'
svarbu/darbai/darbas1.txt
svarbu/darbai/darbas2.txt
```

matome, kad didžiąsias raides ignoruoja puikiai. Pamėginkime kataloge *svarbu* surasti ką nors iš raidės d, ir įvykdyti -ls komandą rezultatui:

```bash
vartotojas@j4sq:~$ find svarbu -name 'd*' -ls
   917784      4 drwxrwxr-x   3 vartotojas vartotojas     4096 May 31 12:53 svarbu/darbai
   917789      0 -rw-rw-r--   1 vartotojas vartotojas        0 May 29 13:51 svarbu/darbai/darbas1.txt
   917790      0 -rw-rw-r--   1 vartotojas vartotojas        0 May 29 13:51 svarbu/darbai/darbas2.txt
```

# Teksto redagavimas

Linux konsolėje yra keli populiarūs redaktoriai, tarp jų - vim ir nano. Vim yra labai galingas redaktorius, kurį galima sukonfigūruoti kaip IDE, ir programuoti bet kokiomis programavimo kalbomis, su eilučių numeravimu, klaidų paieška, keletu langų, užbaigimo sufleriu ir t.t. Privalumas - greitis, nes nenaudojama grafinė aplinka. Taip pat galime dirbti praktiškai bet kur, kur yra linux. Resursų pakaks netgi prieštvaniniame raspberry pi. Dalis žmonių pabandę vim atsisako grafinių redaktorių savo Mac'uose, ir dirba konsolėje. Tai nėra šios tema, bet žinoti verta, nes galbūt susidursite su situacija, kai reikės IDE ten, kur nėra grafinės aplinkos.

Mes aptarsime kur kas paprastesnį - nano redaktorių. 

Darbą pradedame paprastai - *nano failo-pavadinimas*. Atsidaro toks redaktorius:

![image](https://github.com/MantsSk/CA_Python/assets/22573801/ab48dcb5-fc29-4551-9584-11341fe8a9c9)

Kursorius valdosi su rodyklių klavišais, pradėti dirbti užtenka šių komandų 

* Ctrl+x - išeina iš redaktoriaus, jeigu yra ką išsaugoti, paklausia ar reikia tą padaryti.
* Ctrl+o - tas pats kaip Ctrl+s grafinėse programose. Išsaugo. Kai kuriose nano versijose veikia ir Ctrl+s, kai kuriose neveikia.
* Ctrl+w - paieška. Nėra labai galinga, tačiau jei prireikia surasti kokį nors nustatymą konfigūraciniam faile, jeigu failas didelis - kartais pravartu.
* Ctrl+_ - go to line. Kai kode atsiranda klaida, ir žinome, kurioje eilutėje ji yra, gana greitai galime ją surasti.

Visas komandas matysite lango apačioje. Taip pat pravartu žinoti - Ctrl+z 'minimizuoja' programą, ir jūs pakliūnate į terminalą. Vėliau, norėdami sugrįžti, surinkite komandą *fg*.

Neverta tikėtis, kad šią programą naudosite programavimo procesui, labiau tik nedideliems pataisymams, konfigūracijos nustatymams pakeisti. Programuosite dažniau lokaliai, paskui per git perkelsite į serverį. Dar vienas variantas, pvz. VSCode turi išplėtinius, leidžiančius prisijungti per SSH prie katalogo serveryje ir programuoti tokiu būdu. Kur netinka nei vienas nei kitas, visada tiks Vim, tačiau jį užtruks laiko pramokti ir susikonfigūruoti.

# Vartotojai, grupės ir leidimai

Jau esame susikūrę vartotoją, su kuriuo prisijungę galime pažaisti jam priskritoje smėliadėžėje /home/vartotojas. Bėda ta, kad vartotojas už to katalogo ribų turi labai ribotas galimybes kažką nuveikti. Taip yra todėl, kad jam nėra suteiktos supervartotojo privilegijos. Paprastai tokiu atveju naudojamas žodelis sudo prieš komandą, kurią norite vykdyti, bet neturite tam leidimo. Kai kuriose OS instaliacijose tokia galimybė yra numatyta pagal nutylėjimą, mūsų atveju (dedikuoti.lt VPS) reikės šiek tiek pakoreguoti failą, kuriame įtrauksime vartotoją į galinčių naudoti sudo komandą gretas.

Trumpa demonstracija ir kokių veiksmų reikia imtis:

```bash
vartotojas@j4sq:/root$ cat /var/log/syslog
cat: /var/log/syslog: Permission denied
vartotojas@j4sq:/root$ sudo cat /var/log/syslog
[sudo] password for vartotojas: 
vartotojas is not in the sudoers file.  This incident will be reported.
vartotojas@j4sq:/root$ su
Password: 
root@j4sq:~# nano /etc/sudoers
```

* Pabandėme perskaityti failą /var/log/syslog
* Mums nepavykom nes *Permision denied*
* Pabandėme su žodeliu *sudo* priekyje komandos
* Mums nepavykom nes nesame įtraukti į *sudoers file*
* prisijungiame kaip supervartotojas
* atidarome failą /etc/sudoers. Jame:

```
···
# User privilege specification
root    ALL=(ALL:ALL) ALL
vartotojas      ALL=(ALL:ALL) ALL
···
```

* susirandame teksto atkarpą *# User privilege specification*
* po ja jau matome, kad įtrauktas vartotojas *root*
* po juo įrašome  *vartotojas      ALL=(ALL:ALL) ALL*
* išeiname iš redaktoriaus, išsaugodami failą. Tada:

```bash
root@j4sq:~# su vartotojas
$ bash
vartotojas@j4sq:/root$ cat /var/log/syslog
cat: /var/log/syslog: Permission denied
vartotojas@j4sq:/root$ sudo cat /var/log/syslog
[sudo] password for vartotojas: 

Jun  5 07:17:01 j4sq CRON[22187]: (root) CMD (   cd / && run-parts --report /etc/cron.hourly)
Jun  5 08:17:01 j4sq CRON[22205]: (root) CMD (   cd / && run-parts --report /etc/cron.hourly)
·············
```
* prisijungiame kaip vartotojas
* pabandom perskaityti tą logą dar kartą
* neleidžia, nes *Permission denied*
* atsidarome su *sudo* ir skaitome.

Dabar, kai mūsų vartotojas jau gali veikti su supervartotojo privilegijomis, galime toliau nagrinėti vartotojų temą. Jau žinote, kaip sukurti vartotoją, pvz:

```bash
vartotojas@j4sq:/root$ sudo useradd -m antanas
vartotojas@j4sq:/root$ sudo passwd antanas
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
```

Beje, sukūrus naują vartotoją, juo galima prisijungti prie jūsų serverio:

```bash
jt@pop-os:~$ ssh antanas@j4sq.l.dedikuoti.lt
antanas@j4sq.l.dedikuoti.lt's password: 
Welcome to Ubuntu 18.04.4 LTS (GNU/Linux 4.15.0-29-generic x86_64)
```

Todėl rekomenduotina slaptažodžius kurti kiek sudėtingesnius, paprasta rekomendacija - ne mažiau kaip 8 simbolių, įtraukiant ne tik mažąsias raides, bet ir didžiąsias, bei skaičius. Geriau perteklinis saugumas, negu ieškiniai ir kiti nemalonumai :)

# Vartotojų failas

Taigi, dabar pažiūrėkime, kokie yra vartotojai sistemoje. Jie yra faile /etc/passwd :

```bash
vartotojas@j4sq:/$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/var/run/ircd:/usr/sbin/nologin
gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
systemd-timesync:x:100:102:systemd Time Synchronization,,,:/run/systemd:/bin/false
systemd-network:x:101:103:systemd Network Management,,,:/run/systemd/netif:/bin/false
systemd-resolve:x:102:104:systemd Resolver,,,:/run/systemd/resolve:/bin/false
syslog:x:104:108::/home/syslog:/bin/false
_apt:x:105:65534::/nonexistent:/bin/false
lxd:x:106:65534::/var/lib/lxd/:/bin/false
dnsmasq:x:107:65534:dnsmasq,,,:/var/lib/misc:/bin/false
messagebus:x:108:111::/var/run/dbus:/bin/false
sshd:x:109:65534::/var/run/sshd:/usr/sbin/nologin
landscape:x:103:105::/var/lib/landscape:/usr/sbin/nologin
pollinate:x:110:1::/var/cache/pollinate:/bin/false
naujas:x:1000:1000::/home/naujas:/bin/sh
vartotojas:x:1001:1001::/home/vartotojas:/bin/sh
antanas:x:1002:1002::/home/antanas:/bin/sh
```

Ir čia jūsų laukia netikėtumas, mes juk sukūrėme tik vieną ar du vartotojus, kodėl tiek daug eilučių? Na, operacinė sistema savo techniniams poreikiams turi susikūrusi nemažai vartotojų (sisteminės paskyros?). Tarkime vartotoją www-data savo poreikiams išnaudos web-serveriai (pvz. apache, nginx). Vartotojas sshd - atlieka įvairias operacijas reikalingas  ssh serverio veikimui ir t.t. Kaip interpretuoti šias eilutes?

```bash
vartotojas:x:1001:1001::/home/vartotojas:/bin/sh
```

* *vartotojas* - vardas.
* *x* - vietos žymeklis (placeholder) slaptažodžiui. Jie (užšifruoti) guli /etc/shadow
* 1001 - uid (user id). Sistema viduje naudoja būtent šį skaičių vartotojo identifikacijai.
* 1001 - group id.
* tuščia vieta tarp :: - ten būna įrašytas trumpas komentaras apie vartotoją, pvz *Mailing List Manager*. Mūsų atveju to komentaro nėra.
* /home/antanas - vartotojo namų katalogas
* /bin/sh - koks terminalas yra įjungiamas, vartotojui prisijungus.

failo redaguoti nerekomenduotina :)

Ištrinkime vartotoją *antanas*:

```
vartotojas@j4sq:~$ sudo userdel -r antanas
[sudo] password for vartotojas: 
userdel: antanas mail spool (/var/mail/antanas) not found
```

Ištrynėme, informaciją apie mail spool ignoruokime. -r argumentą panaudojome tam, kad ištrintumėm ir antano namų katalogą, be šio argumento jis būtų paliktas. 

### Užduotys

## Užduotis 1: Naujo vartotojo sukūrimas

* Prisijunkite kaip root (arba naudokite jau turimą supervartotojo prieigą).
* Sukurkite naują vartotoją pavadinimu jonas ir, kad būtų sukurtas namų katalogas.
* Suteikite vartotojui slaptažodį.

## Užduotis 2: Naujo vartotojo sukūrimas

* Įsitikinkite, kad vartotojas jonas gali naudoti komandą sudo.
* Jei ne, atidarykite pamodifikuokite tam tikrą failą, kad sudo prieiga būtų gauta.

## Užduotis 3: Failų paieška

* Atsijunkite nuo root ir prisijunkite kaip jonas.
* Savo namų kataloge (ar kitame nurodytame kataloge) suraskite visus .sh failus. Jei jų nėra, sukurkite.

## Užduotis 4: Darbas su „nano“

* Vis dar būdami prisijungę kaip jonas, sukurkite naują failą pasveikinimas.txt.
* Įrašykite į failą kelias eilutes (pvz., „Sveiki! Čia jonas.“).
* Išsaugokite pakeitimus ir uždarykite nano.
* Patikrinkite failo turinį su cat.

## Užduotis 5: Vartotojo ištrynimas

* Grįžkite į supervartotojo (arba „root“) aplinką.
* Ištrinkite vartotoją jonas bei jo namų katalogą.

