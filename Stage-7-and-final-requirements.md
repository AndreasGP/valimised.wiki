#Üldine

Lisasime kandidaatide leheküljele otsingu, et oleks täidetud piirkonna järgi otsingu funktsionaalsuse tingimus.

#Rakenduse funktsionaalsus(5p)

Lähtusime kursuse lehel püstitatud e-valimiste funktsionaalsusnõuetest: 

https://courses.cs.ut.ee/2015/vl/spring/Main/Projekt9

Meie projekt toetab kõike:

    Tuvastada lahendust kasutada sooviva isiku.
    Tuvastatud isikutel peab olema võimalik...
        Lisada end kandidaadina konkreetsesse piirkonda
        Hääletada konkreetse kandidaadi poolt
        Tühistada oma hääl konkreetsele kandidaadile
    Nii tuvastatud kui tuvastamata isikutel peab olema võimalik...
        Kuvada nimekirja kõigist kandidaatidest
        Otsida kandidaati nime ja/või partei ja/või piirkonna järgi
        Jälgida hääletustulemusi reaalajas
        Teha hääletustulemuste hulgast statistikat
            Häälte jagunemine kogu riigis
            Häälte jagunemine piirkondade lõikes
            Häälte jagunemine parteide lõikes
            Häälte jagunemine konkreetsete kandidaatide lõikes

#Veebilehitsetajate tugi(2p)

#Aknasuuruste tugi(2p)

#Edasi-tagasi nuppude tugi(2p)

#POST, GET, PUT jne korrektne kasutamine(1p)

Kasutasime kolme erinevat tüüpi käsku:

GET andmete fetchimiseks

POST andmete saatmiseks

ja DELETE andmete kustutamiseks.

Täpsemalt:

    Kandideerimine - POST https://github.com/AndreasGP/valimised/blob/master/valimised/js/ApplyCtrl.js rida ~70

    Kandidaatide nimekirja vaatamine - GET https://github.com/AndreasGP/valimised/blob/master/valimised/js/CandidatesCtrl.js rida ~4

    Kandidaatide otsimine - GET https://github.com/AndreasGP/valimised/blob/master/valimised/js/CandidateAreaCtrl.js rida ~20

    Tulemuste vaatamine - GET https://github.com/AndreasGP/valimised/blob/master/valimised/js/ResultsCtrl.js

    Hääletamisel kandidaatide nimekirja koostamine - GET https://github.com/AndreasGP/valimised/blob/master/valimised/js/VotingCtrl.js rida ~6

    Hääletamisel hääle edastamine - POST https://github.com/AndreasGP/valimised/blob/master/valimised/js/VotingCtrl.js rida ~21

   Hääletamisel hääle tühistamine - DELETE https://github.com/AndreasGP/valimised/blob/master/valimised/js/VotingCtrl.js rida ~33

#URIde korrektne kasutamine(1p)

Üritasime hoida URIde kasutust võimalikult loogilisena. Järele vaadates võiks mõned natuke ümber nimetada, et nende stiil oleks ühtlasem.

Kõige lihtsam viis ülevaate saamiseks on routes.php fail, mis ühendab URIsid back end controlleritega: https://github.com/AndreasGP/valimised/blob/master/valimised/application/config/routes.php
#Javascriptita funktsionaalsus(1p)

See nõue on tobe ja seda me ei teinud. See ülesanne on tunduvalt mahukam kui 1 punkt väärt on.
