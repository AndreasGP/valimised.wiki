
#HTML, CSS kehtivus
Erilisi sisulisi struktuurimuudatusi pole, HTML ja CSS ikka kehtivad.

#Tehtud võtted
###Andmete surumine
Pole veel tehtud/dokumenteeritud

###Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
Kui võrguühendus ära võtta, siis saab juba külastatud lehekülgi uuesti vaadata. Marko sõnul töötab hetkel ainult Google Chrome'iga. FF ja IE ei tööta kuna serveri teenusepakkuja on pannud peale mingid piirangud, mis takistavad cache'imist, kuid Chrome'il on sellest suht suva ning see lihtsalt eirab neid piiranguid.

Punktiga seotud failid:

https://github.com/AndreasGP/valimised/blob/master/valimised/cache.appcache

https://github.com/AndreasGP/valimised/blob/master/valimised/application/views/templates/header.php rida 4

https://github.com/AndreasGP/valimised/blob/master/valimised/.htaccess

###Päringute arvu ja mahu piiramine
Esialgu piirdusime osade lehekülgede andmebaasi päringute salvestamisega. Näiteks minnes kandidaatide mõne piirkonna alamlehele ( http://morsakabi.planet.ee/valimised/kandidaadid/6 ), võib eeldada, et kandidaate reaalsuses eriti ei lisandu ning iga külastussessiooni jaoks pole mõtet uut andmebaasi päringut teha. Kasutasime ära codeigniterisse sisseehitatud funktsionaalsust, mis võimaldab lehekülje dünaamilist sisu serveri poolel ajutiselt salvestada ning liigseid päringuid vältida. Kandidaatide leheküljel on see realiseeritud vastava codeigniter koodijupi abil, mis uuendab sisu iga 10 minuti tagant, mis on leitav näiteks järgnevas controlleris: https://github.com/AndreasGP/valimised/blob/master/valimised/application/controllers/candidates_controller.php

###Meldimise järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)
Minnes suvalisele alamlehele ning seejärel sisse logides, suunatakse kasutaja kõigepealt spetsiaalsele 'loggedin' lehele, mis registreerib sisse logimise ning kui on tegu esmakordse sisenemisega(see osa WIP), palub valida oma valimispiirkonna. Kui valimispiirkond on valitud/ei ole tegu esmase sisenemisega, suunab lehekülg 1 sekundi möödudes kasutaja tagasi sinna lehele, kus ta enne oli.

Punktiga seotud failid:

Controller, kuhu suunatakse esialgu: https://github.com/AndreasGP/valimised/blob/master/valimised/application/controllers/logged_controller.php