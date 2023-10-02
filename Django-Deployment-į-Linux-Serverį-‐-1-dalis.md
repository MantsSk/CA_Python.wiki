Sukuriame Serverį su Linode

## Django Deployment į Linux Serverį #1 - Sukuriame Serverį su Linode

**Video** - https://youtu.be/0Iba7bHQqvc

Kol kas leisdavome savo svetaine ant lokalaus serverio, ant savo kompiuterio. Su Linux pagalba galėsime savo svetaine pasidalinti su visu internetu.

Serverius galite naudoti įvairius, taip pat ir tų serverių tiekėjų yra įvairių. Šio dokumento gale rasite keletą angliškų tutorialų. 

**PASTABA - Paveikslėliuose ir video skiriasi IP adresai. Čia todėl, kad paveikslėlius anksčiau su kitu serveriu dariau :) **

## Linode Serverio Sukūrimas:

Šį kartą naudosime Linode servisą serveriui sukurti ir naudoti - https://cloud.linode.com/linodes

Jie turi įvairių servisų ir duoda 100 dolerių pasibandymui, tad kelis mėnesius galime talpinti savo svetainę serveryje nemokamai. 

Įeiname į Linode ir spaudžiame "**Create Linode**":

<img width="943" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/bb360fde-4d32-4720-a289-a88edd088b79">

***

Matysite pagrindinį langą kur galite pasirinkti serverio konfiguracijas. Kadangi mes mokėmės Ubuntu, tai pasirinkite Ubuntu (rinkausi Ubuntu 22.04), regioną rinkausi Europietišką. 

***
<img width="851" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/210df4d0-cdb1-44e5-aeb1-4c6488490b40">
***

Dėl serverio konfiguracijos, tai rinkausi Shared CPU, nes mums nereikia kažkokios brangios konfiguracijos. Svetainę keliam tik testavimui. Ateityje jei reikės daugiau greičio ir geresnio veikimo, galite pagalvoti apie brangesnius planus. 
<img width="1300" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/806a3274-b0a4-494c-8559-57a781d62a85">

Susikurkite slaptažodį. Galite prisidėti ir savo SSH raktą, jis leis prisijungti be slaptažodžio (kaip darėme github'e, jei pamiršote https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) 

***
<img width="1080" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/4bae5074-7f5c-46f9-9b87-85aef07125d3">
***

Attach a VLAN ir Backpup sekcijų nenaudojau. Spaudžiu "**Create Linode**"

***
<img width="1355" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/6142fbd2-2c85-4ac3-8593-b6a60526c704">
***


Viskas! Turime susikūrę Linux serveriuką. Palaukite kelias minutes kol viskas užsikurs ir galėsite jį naudoti tolimesniems tikslams. Po kelių minučių matysite tokį langą:

***
<img width="1358" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/278a751f-3614-4a74-ad4b-4152bd77c20f">
***
