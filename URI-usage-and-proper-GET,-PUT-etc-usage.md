#URIde korrektne kasutamine
Arvestasime sellega algusest peale ja ehitasime rakenduse selle ümber. Rakenduses ringi navigeerides on näha, et URId on ühtlase stiiliga ja järgivad tavasid.(Arvestage ka peidetud URIdega, mida kasutaja ei näe, kuid mida tehakse backendi, et andmeid pärida, kõige lihtsam viis ülevaate saamiseks on meie veebilehel kasutatavad routeid: https://github.com/AndreasGP/valimised/blob/master/valimised/application/config/routes.php)

#Rest päringute korrektne kasutamine
Kasutame igal pool andmete saamiseks GET-i.

Kandideerimisel ja hääletamisel kasutame hääle edastamiseks PUT-i.

Hääle kustutamisel kasutame DELETE-i.