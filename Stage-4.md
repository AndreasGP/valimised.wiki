###Neljandaks etapiks saime valmis kõik vajaliku funktsionaalsuse(https://courses.cs.ut.ee/2015/vl/spring/Main/Projekt9). Täpsemalt sai lisatud järgnev:

- Esmakordsel sisselogimisel lastakse kasutajal valida oma valimispiirkond enne ümbersuunamist.

- Kandideerimisel täidetakse kasutaja nime ja piirkonna väljad automaatselt ning neid muuta ei saa.

- Kasutajad saavad hääletada minnes hääletamislehele. Samuti saab oma häält muuta ja tühistada, mõlema jaoks on ka vastavad teated.

- Sisselogimata hääletamisele ligi ei saa.

- Valimistulemused neljas kategoorias: üle riigi erakonna kohta, üle riigi kandidaadi kohta, erakonna siseselt kandidaadi kohta, piirkonnas erakonna kohta, piirkonnas kandidaadi kohta.

- Kandidaate saab otsida kasutades piirkonna alamlehti.

###Kehtivus
Vaatasime kõigi lehtede CSS ja HTML kehtivuse üle, jätkuvalt on vead ainult tingitud bootstrapi, angularJSi ja W3C vahelistest erimeelsustest, enda poolt ühtegi viga pole.




###Punktilisest funktsionaalsusest tegime ümber ühenduseta kasutatavuse:

Minnes kandideerimislehele ja võttes interneti ära, saab kasutaja ikka kandideerida, eeldusel et ta on kandideerimislehte enne külastanud. Ilma netita eelnevalt sisselogitud kasutaja saab minna kandideerimislehele, väljad ära täita ja vajutada 'Esita'. Ta sisestatu salvestatakse cookiena ning ühenduse taastamisel esitatakse kandidatuur ka ära(ilma, et kasutaja ise enam midagi tegema peaks).