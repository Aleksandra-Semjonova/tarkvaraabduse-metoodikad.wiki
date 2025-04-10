# Waterfall

Waterfall on tuntud BungeeCord serveri teleportatsioonipaketi haru.

![image](https://github.com/user-attachments/assets/7c4b4dfc-05e8-40d2-9adc-af3403ea2309)

## Waterfall keskendub kolmele peamisele valdkonnale:

*     Stabiilsus: Waterfall püüab olla stabiilne. Me saavutame selle, muutes koodibaasi testitavaks ja heidutades tavasid, mis viivad proxy lag'ile.
*     Omadused: Waterfall püüab lisada rohkem funktsioone kui kanooniline BungeeCord.
*     Skaleeritavus: Waterfall peaks olema võimeline töötama suure hulga samaaegsete mängijatega, arvestades mõistlikult kaasaegset protsessorit, mälu ja head võrguühendust.
Veeveejooksu arendusmudeli põhimõtted

## Veeveejooksu arendusmetoodika põhineb kaheksal peamisel põhimõttel:

1.    Oluline on, et kõik tööetapid oleksid dokumenteeritud.
2.    Järgmist etappi ei alustata enne, kui eelmine etapp on lõpetatud.
3.    Etappide vahelejätmine on välistatud.
4.    Kui tootenõuded muutuvad arendusprotsessi käigus, tuleb muuta TORi.
5.    Midagi muutmiseks ei saa pöörduda tagasi eelmisse etappi.
6.    Arendus toimub ühe ühise tootearendusprotsessi raames, iteratsioone ei ole.
7.    Vigade avastamine ja parandamine toimub alles pärast arenduse lõpetamist testimise etapis.
8.    Klient ei saa osaleda toote loomisel, välja arvatud TORi arendusetapis.

