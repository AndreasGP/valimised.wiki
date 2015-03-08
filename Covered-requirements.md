# Sissejuhatus

Järgnevalt on ära toodud nimekiri võtetest, mida me kasutanud oleme ja kus ning kuidas neid täpsemalt kasutasime.

#Võtted

###Andmete salvestamine andmebaasi
Andmeid on võimalik salvestada andmebaasi tingimusel, et olete Facebooki kaudu sisse logitud(vt Autentimine). Hetkel on võimalik ainsana andmeid salvestada kasutades kandideerimislehekülge. //TODO 

###Andmebaasi andmete esitamine (sh. JOIN lause)
Komposiitandmeid kasutatakse näiteks minnes kandidaatide leheküljele nagu näiteks http://morsakabi.planet.ee/valimised/kandidaadid/5. Andmed võetakse andmebaasist üle mitme tabeli kasutades join lauset, mis on realiseeritud failis application/libraries/candidates_factory get funktsioonis:
https://github.com/AndreasGP/valimised/blob/master/valimised/application/libraries/candidate_factory.php

###Agregeeritud andmete esitamine
Pole veel tehtud/dokumenteeritud

###Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele
Enda poolt kirjutatud javascripti kasutame kandideerimisleheküljel sünnikuupäeva valikuks(lehekülje vaatamiseks peate olema Facebookiga sisenenud). Vastavalt aastale ja kuule määratakse, mitmenda kuu päeva kasutaja enda sünnipäevaks määrata saab(kontrollitakse ka liigaasta tingimusi). Vastava javascripti asukoht:
https://github.com/AndreasGP/valimised/blob/master/valimised/js/DateController.js

###Andmete surumine
Pole veel tehtud/dokumenteeritud

###Autentimine (ID-kaart, facebook, Google Account, Live Id, OpenId, ...)
Pole veel tehtud/dokumenteeritud

###AJAX kasutamine
Pole veel tehtud/dokumenteeritud

###Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
Pole veel tehtud/dokumenteeritud

###Päringute arvu ja mahu piiramine
Pole veel tehtud/dokumenteeritud

###AJAX viited (bookmarks)
Pole veel tehtud/dokumenteeritud

###Meldimisejärel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)
Pole veel tehtud/dokumenteeritud

###Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)
Pole veel tehtud/dokumenteeritud