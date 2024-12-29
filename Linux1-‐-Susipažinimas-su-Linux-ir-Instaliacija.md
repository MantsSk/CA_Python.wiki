Linux yra operacinė sistema, kurioje sukasi beveik visi jūsų kasdieną vartojami interneto produktai, ar tai būtų Facebook, ar Amazon, ar bet koks kitas jūsų naudojamas servisas. Netgi Microsoft savo Azure paslaugas teikia naudodami ne Windows Server, o Linux, nes reikalingas lankstumas, saugumas ir patikimumas. Jūsų telefonuose taip pat yra modifikuotas linux.

Linux turi šimtus distribucijų. [Čia](https://upload.wikimedia.org/wikipedia/commons/1/1b/Linux_Distribution_Timeline.svg) rasite gana įspūdingą iliustraciją. Distribucija paprastai žiūrint, yra aplink OS branduolį išdėliotas standartinės programinės įrangos paketas. Sakykime, vienoje distribucijoje numatyta naršyklė yra Chromium, kitoje Firefox. Vienoje jau turime sudiegtą apache serverį, o kita distribucija galbūt iš viso skirta TV priedėliui, ir nerasite ten nei ofiso nei kitų nereikalingų programų. Gali skirtis katalogų struktūra, paketų diegimo programa.

Taip pat distribucijos gali turėti skirtingas grafines aplinkas, vienos panašesnės į MacOS, kitos į Windows, dar kitos yra unikalios, linuksinės. Mus domina darbas tarnybinėje stotyje, todėl su grafinėmis aplinkomis nesusidursime. Jos išnaudoja papildomus fizinius serverio resursus, pvz operatyviąją atmintį, procesoriaus pajėgumus, o tai verslui kainuoja papildomus pinigus. Todėl į serverius grafinės aplinkos(beveik niekada) nėra diegiamos.

Kol kas išbandysime Ubuntu, kas yra gana artima mūsų jau įprastoms Windows ir MacOS operacinėms sistemoms. 

Vėlesnėse dalyse, kai dirbsime su serveriu, mūsų naudojama distribucija bus Ubuntu Server. Be Ubuntu, serveriuose šiuo metu populiarios CentOS, Debian, OpenSUSE, Fedora. Yra ir komercinių - RHEL(Red Hat Enterprise Linux), SuSe Enterprise versija. Iš jų kūrėjų galima tikėtis palaikymo ištikus nesklandumams.

Absoliuti dauguma mūsų nagrinėjamų komandų bus generinės - tiks bet kokiai kitai linux distribucijai. 

Kol kas naudosim paprastą Ubuntu, kad susipažinti su Linux ir vėlesnis darbas su serveriu ir Django deploymentu neatrodytų kažkokia juodoji magija :) Naudosime **VM'a** Linux pabandymui. Kas turite kompiuterį su Linux, galite praleisti instaliacijos sekciją apačioje :)

## Kas yra VM'as? (Virtuali Mašina) 

Virtuali mašina (VM) yra programinės įrangos emuliatorius, kuris atkuria fizinės kompiuterio aparatinės įrangos funkcionalumą virtualioje aplinkoje. Ji yra naudojama daugelyje skirtingų sričių, ir jos pagrindinis tikslas yra sukurti izoliuotą aplinką, kurioje galima vykdyti operacinę sistemą ir programinę įrangą, tačiau tai veikia virtualioje, o ne fizinėje kompiuterio aplinkoje. 

https://www.youtube.com/watch?v=mQP0wqNT_DI

## Linux Ubuntu instaliacija 

### Hyper-V (Kas naudoja Windows, išskyrus Home)

Hyper-V galite rasti paieškoje. Kai kuriems reikės Hyper-V įjungti, nes tai nėra defaultine programa :) Šitame video galite pamatyti kaip tai padaryti (taip pat ir instaliacijos video) - https://www.youtube.com/watch?v=3I64TeJ4iNI 

### Paralllels (Kas naudoja Mac)

Mac useriams rekomenduoju Parallels - https://www.parallels.com/eu/

Instaliacija su Parallels (Mac) - https://www.youtube.com/watch?v=1vht7h3EQtc

### VirtualBox - (Kas naudoja Windows arba Mac, išskyrus M1/M2)

Alternatyva kas negali dirbti su Hyper-V arba Parallels būtų VirtualBox (ji tik turi ribotą Mac M1/M2 supporta) - https://www.oracle.com/virtualization/technologies/vm/downloads/virtualbox-downloads.html

Instaliacija - https://www.youtube.com/watch?v=ilCB9T3D_2M

Linux iso - https://ubuntu.com/download/desktop