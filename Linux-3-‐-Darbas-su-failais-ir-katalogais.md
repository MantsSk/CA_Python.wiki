# Naujo vartotojo sukūrimas

Jeigu atkreipėte dėmesį, prieš kursorių yra grotelės, jos rodo, kad esate supervartotojas, ir galite daryti absoliučiai viską, ką panorėję šioje komandinėje eilutėje. Turite leidimą viskam, galite viena trumpa komanda sunaikinti visą failų sistemą. 

Nuolat dirbti tokiame režime nėra praktiška, kadangi galite padaryti brangiai kainuosiančių klaidų. Susikurkime naują vartotoją:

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