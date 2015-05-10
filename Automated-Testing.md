#Automaattestid

Tegime 4 automaattesti kasutades Selenium IDEd, mis testivad meie süsteemi põhilist funktsionaalsust. Raport genereeritakse Seleniumi aknas: http://puu.sh/hItsD/ef608f48a2.png

Testide käivitamisfailid: http://puu.sh/hItHB/28fc900d5b.zip

Esimene alustab kandideerimise leheküljelt väljalogitult. Kõige pealt kontrollitakse, et sisu ei oleks nähtav sisselogimata kasutajatele. Seejärel kontrollitakse sisselogimise funktsionaalsust ning peale seda tagasi kandideerimise lehele ümbersuunamist.


Teine alustab kandideerimise leheküljelt ning täidab kõik väljad testandmetega. Seejärel navigeeritakse vastavale kandidaatide piirkonna lehele, sealt vastavale kandidaadile ja kontrollitakse, kas andmed on õiged(lihtsustatud kujul).


Kolmas läheb kõigepealt tulemuste lehele, salvestab üksikkandidaatide häälte hetkeseisu, läheb hääletamise lehele ning hääletab enda poolt(teise testi käigus valitakse erakonnaks üksikkandidaat). Seejärel minnakse tagasi tulemuste lehele ja kontrollitakse, kas üksikkandidaatide hääled muutusid.


Neljas läheb Kõigepealt tulemuste lehele, salvestab üksikkandidaatide häälte seisu, läheb hääletamise lehele ning tühistab viimati antud hääle. Seejärel minnakse tagasi tulemuste lehele ja kontrollitakse, kas hääl tühistati.

