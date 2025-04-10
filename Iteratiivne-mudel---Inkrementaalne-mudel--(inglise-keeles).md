# Iteratiivne mudel / Inkrementaalne mudel  (inglise keeles)
## Iteratiivne mudel
**Iteratiivne mudel** on tarkvaraarenduse lähenemine, kus arendusprotsess jaguneb tsükliteks (iteratsioonideks). Iga iteratsioon on täiendav samm, mille käigus tarkvara täiustatakse ja arendatakse edasi. Iga uus iteratsioon põhineb eelmistelt iteratsioonidelt saadud tagasisidel ja testimistulemustel, et täiustada olemasolevat süsteemi.
* Peamised omadused:

* Tsüklilisus: Arendusprotsess toimub tsüklitena, kus iga uus iteratsioon on täiendus eelnevatele.

* Tagasiside integratsioon: Iga iteratsiooni lõpus saadakse tagasiside, mille alusel tehakse muudatused ja täiendused.

* Prototüüpimine: Tihti kasutatakse prototüüpe, mis aitavad arendajatelt saada varajast tagasisidet ja täiendada tarkvara.

* Paindlikkus: Mudel võimaldab kergesti muudatusi teha ja reageerida muutuvatele nõudmistele.

* Sümbioos arendamise ja testimise vahel: Iga iteratsioon sisaldab arendust ja testimist, mis muudab kogu protsessi pidevaks kvaliteedi tagamise tsükliks.

![image](https://github.com/user-attachments/assets/847db4ed-474e-4432-8e22-5f83cd04cfe5)


**Iteratsiooni näide:** Kujutage ette tarkvara, mis arendab välja uut veebirakendust, näiteks online-poe. Esimeses iteratsioonis luuakse vaid põhiandmebaas ja kasutajaliides. Pärast kasutajatelt saadud tagasisidet lisatakse järgmistes iteratsioonides uusi funktsioone, nagu maksemeetodite integreerimine, tooteotsing ja kasutajaprofiilide haldamine. Iga iteratsiooniga täiustatakse rakendust vastavalt kasutajate vajadustele ja tagasisidele.

Lisa skeem või joonis: (Siin võiks olla joonis, mis kujutab iteratsioonitsüklit, kus iga tsükkel sisaldab planeerimist, arendust, testimist ja tagasisidet.)

### Eelised:

Paindlikkus: Võimaldab kergesti reageerida muutuvatele nõudmistele ja turuolukordadele.

Kiire arendus: Tänu kiirele iteratsioonide läbimisele saab varakult töötavat tarkvara, mis võib kiiresti turule jõuda.

Paranenud kvaliteet: Pidev testimine ja tagasiside parandavad tarkvara kvaliteeti.

Puudused: Aja ja ressursi raiskamine: Kui nõudmised muutuvad sageli, võib iga uus iteratsioon olla ressursimahukas ja ajakulukas.

Kohandatud lahenduste puudumine: Kui eesmärgiks on luua üks terviklik süsteem, võib iteratiivne lähenemine takistada kogu süsteemi terviklikkuse tagamist.

## Inkrementaalne mudel
Definitsioon oma sõnadega: Inkrementaalne mudel on tarkvaraarenduse lähenemine, kus süsteemi ehitatakse järk-järgult. Iga samm, ehk inkrement, lisab süsteemile uusi funktsioone, kuid iga uus osa on töövalmis ja saab kasutada juba varem loodud komponente.

**Peamised etapid:**

* Nõuded: Projekti alguses määratakse kindlaks, milliseid funktsioone süsteemil peab olema.

* Disain: Iga inkrementi jaoks luuakse täpne disain.

* Arendus: Arendatakse iga inkrementi eraldi, alustades väiksematest funktsioonidest ja liikudes suuremate komponente poole.

* Testimine: Iga inkrementi testitakse põhjalikult, et tagada süsteemi iga osa töökindlus.

* Haldus: Kui süsteem on valmis, toimub selle hooldus ja täiustamine vastavalt tagasisidele.

Inkrementide näide: Üks inkrementaalne arenguprotsess võib olla veebirakenduse arendamine, kus esimeses inkreendis arendatakse välja kasutajaliidese ja autentimise süsteem, teises inkreendis lisatakse tootehaldus ja ostukorv, kolmandas inkreendis arendatakse maksesüsteem. Iga osa töötab iseseisvalt, kuid koos moodustavad nad tervikliku rakenduse.

![image](https://github.com/user-attachments/assets/fae4360b-1208-4712-be74-099b827989d0)

### Inkrementaalse arenduse eelised:

**Selged etapid:** Iga inkrement on täielikult toimiv osa süsteemist, andes selge ülevaate arendusprotsessist.

**Kulu efektiivne:** Kuna iga inkrement on plaanitud ja täpselt määratud, on kulud prognoositavamad.

**Kvaliteedi keskendumine:** Kuna iga inkrement on täielikult arendatud ja testitud enne järgmise inkrementi lisamist, on lõpp-produkt algusest peale kvaliteetsem.

### Kui kasutada inkrementaalset arendust?

**Selged ja fikseeritud nõudmised:** Sobib projektidele, kus nõudmised on selged ja hästi määratletud.

**Väikesed ja keskmise suurusega projektid:** Sobib projektidele, kus lõpp-toode on üles ehitatud selgete, eraldi täidetavate osade kaudu.

**Kiire turule jõudmise vajadus:** Võimaldab kiiresti turule minna, kuna toote osad valmivad eraldi ja neid saab kiiresti täiendada.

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

### Waterfall mudeli eelised:
* Struktureeritud lähenemine: Kõik etapid on eelnevalt määratletud ja järgitakse kindlat plaani.

* Selged tähtaegad ja etapid: Iga etapi eesmärgid on kindlaks määratud ja hõlpsasti jälgitavad.

* Fikseeritud nõudmised: Sobib projektidele, kus nõudmised ei muutu.

### Waterfall mudeli puudused:
* Madala paindlikkusega: Kui vigu tuvastatakse hiljem, võib olla vajalik kogu protsessi uuesti läbi viia.

* Kliendi tagasiside puudumine: Kasutaja tagasiside kaasatakse vaid alguses ja lõpus, mitte kogu protsessi vältel.

* Testimine hilises faasis: Testimine toimub alles pärast koodimist, mis võib põhjustada hilisemaid probleemide lahendusi.

**Kasutatavad tööriistad ja alternatiivid:**
Waterfall projektide juhtimisel kasutatakse sageli Gantt-tabeleid, et jälgida igas etapis kuluvat aega ja tähtaegu. Alternatiivsed mudelid, nagu Agile või Spiraalmudel, pakuvad rohkem paindlikkust ja võimalust muudatusi teha kogu arendusprotsessi vältel.

Waterfall mudelit kasutatakse endiselt reguleeritud tööstusharudes (nt tervishoid, kaitse) ning keerulistes ja hästi määratletud projektides.
