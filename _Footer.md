**# Waterfall**

Waterfall on tuntud BungeeCord serveri teleportatsioonipaketi haru.

## Waterfall keskendub kolmele peamisele valdkonnale:

*     Stabiilsus: Waterfall püüab olla stabiilne. Me saavutame selle, muutes koodibaasi testitavaks ja heidutades tavasid, mis viivad proxy lag'ile.
*     Omadused: Waterfall püüab lisada rohkem funktsioone kui kanooniline BungeeCord.
*     Skaleeritavus: Waterfall peaks olema võimeline töötama suure hulga samaaegsete mängijatega, arvestades mõistlikult kaasaegset protsessorit, mälu ja head võrguühendust.
Veeveejooksu arendusmudeli põhimõtted

## Veeveejooksu arendusmetoodika põhineb kaheksal peamisel põhimõttel:

    Oluline on, et kõik tööetapid oleksid dokumenteeritud.
    Järgmist etappi ei alustata enne, kui eelmine etapp on lõpetatud.
   Etappide vahelejätmine on välistatud.
    Kui tootenõuded muutuvad arendusprotsessi käigus, tuleb muuta TORi.
  Midagi muutmiseks ei saa pöörduda tagasi eelmisse etappi.
   Arendus toimub ühe ühise tootearendusprotsessi raames, iteratsioone ei ole.
   Vigade avastamine ja parandamine toimub alles pärast arenduse lõpetamist testimise etapis.
  Klient ei saa osaleda toote loomisel, välja arvatud TORi arendusetapis.

