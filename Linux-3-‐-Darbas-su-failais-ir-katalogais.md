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

![](nano.png)

Kursorius valdosi su rodyklių klavišais, pradėti dirbti užtenka šių komandų 

* Ctrl+x - išeina iš redaktoriaus, jeigu yra ką išsaugoti, paklausia ar reikia tą padaryti.
* Ctrl+o - tas pats kaip Ctrl+s grafinėse programose. Išsaugo. Kai kuriose nano versijose veikia ir Ctrl+s, kai kuriose neveikia.
* Ctrl+w - paieška. Nėra labai galinga, tačiau jei prireikia surasti kokį nors nustatymą konfigūraciniam faile, jeigu failas didelis - kartais pravartu.
* Ctrl+_ - go to line. Kai kode atsiranda klaida, ir žinome, kurioje eilutėje ji yra, gana greitai galime ją surasti.

Visas komandas matysite lango apačioje. Taip pat pravartu žinoti - Ctrl+z 'minimizuoja' programą, ir jūs pakliūnate į terminalą. Vėliau, norėdami sugrįžti, surinkite komandą *fg*.

Neverta tikėtis, kad šią programą naudosite programavimo procesui, labiau tik nedideliems pataisymams, konfigūracijos nustatymams pakeisti. Programuosite dažniau lokaliai, paskui per git perkelsite į serverį. Dar vienas variantas, pvz. VSCode turi išplėtinius, leidžiančius prisijungti per SSH prie katalogo serveryje ir programuoti tokiu būdu. Kur netinka nei vienas nei kitas, visada tiks Vim, tačiau jį užtruks laiko pramokti ir susikonfigūruoti.
