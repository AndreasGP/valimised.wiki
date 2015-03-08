# Sissejuhatus

Järgnevalt on ära toodud nimekiri võtetest, mida me kasutanud oleme ja kus ning kuidas neid täpsemalt kasutasime.

#Võtted

###Andmete salvestamine andmebaasi
Andmeid on võimalik salvestada andmebaasi tingimusel, et olete Facebooki kaudu sisse logitud(vt Autentimine). Hetkel on võimalik ainsana andmeid salvestada kasutades kandideerimislehekülge. Andmed jõuavad ilusti ka andmebaasi, kahjuks pole hetkel ainult võimalust neid veebilehelt pühapäevase(8.03) seisuga veel näha. 

###Andmebaasi andmete esitamine (sh. JOIN lause)
Komposiitandmeid kasutatakse näiteks minnes kandidaatide leheküljele nagu näiteks http://morsakabi.planet.ee/valimised/kandidaadid/5. Andmed võetakse andmebaasist üle mitme tabeli kasutades join lauset, mis on realiseeritud failis application/libraries/candidates_factory get funktsioonis:
https://github.com/AndreasGP/valimised/blob/master/valimised/application/libraries/candidate_factory.php

###Agregeeritud andmete esitamine
Agregeeritud andmeid esitatakse hetkel valimistulemuste lehel, kus häälte arv arvutatakse üle mitme tabeli: 
http://morsakabi.planet.ee/valimised/tulemused
Andmed on genereeritud faili application/libraries/candidates_factory meetodis getCandidateVotesJSON: https://github.com/AndreasGP/valimised/blob/master/valimised/application/libraries/vote_factory.php

###Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele
Enda poolt kirjutatud javascripti kasutame kandideerimisleheküljel sünnikuupäeva valikuks(lehekülje vaatamiseks peate olema Facebookiga sisenenud). Vastavalt aastale ja kuule määratakse, mitmenda kuu päeva kasutaja enda sünnipäevaks määrata saab(kontrollitakse ka liigaasta tingimusi). Vastava javascripti asukoht:
https://github.com/AndreasGP/valimised/blob/master/valimised/js/DateController.js

###_Andmete surumine_
Pole veel tehtud/dokumenteeritud

###Autentimine (ID-kaart, facebook, Google Account, Live Id, OpenId, ...)
Hetkel oleme implementeerinud Facebooki kaudu sisselogimise. Selle kasutamiseks tuleb valida nurgast 'Sisene portaali' ja seejärel anda Facebookile luba antud rakendust kasutada. Pärast edukat sisselogimist peaks 'Sisene portaali' asenduma kasutaja nimega. Meil on hetkel mingi probleem, millest me pole veel lahti saanud - vahepeal leht ei reageeri sisselogimisele ja kasutaja jääb väljalogituks. Selle lahendame täpsemalt järgmiseks korraks, üldiselt on võimalik sisse logida ning väljalogimine töötab korrektselt. **Kui sisselogimine ei tööta ning navbaril on jätkuvalt 'Sisene portaali', proovige minna mõnele teisele lehele ja sealt sisse logida. Maksimaalselt kolmanda katsega töötab. :P** Üritame selle vea kiirelt parandada.

###AJAX kasutamine
Hetkel kasutame AJAXit kahes kohas. Neist üks on kandidaatide lehel tabeli populeerimine, mis käib taustal kasutades angulari controllerit https://github.com/AndreasGP/valimised/blob/master/valimised/js/CandidatesCtrl.js, mis teeb seal defineeritud URLile päringu, mis tagastab andmebaasist võetud andmed JSON formaadis. Vastav funktsioon on realiseeritud failis https://github.com/AndreasGP/valimised/blob/master/valimised/application/controllers/candidates_controller.php funktsioonis 'get'.

###_Võrguühenduseta kasutatav vähemalt osa funktsionaalsust_
Pole veel tehtud/dokumenteeritud

###_Päringute arvu ja mahu piiramine_
Pole veel tehtud/dokumenteeritud

###_AJAX viited (bookmarks)_
Pole veel tehtud/dokumenteeritud

###_Meldimisejärel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)_
Pole veel tehtud/dokumenteeritud

###Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)
Kandideerimise lehekülg on nähtav ainult sisselogitud kasutajatele. Minnes sinna sisselogimata, antakse vastav veateade, sisselogitult on aga kandideerimine võimalik: http://morsakabi.planet.ee/valimised/kandideerimine