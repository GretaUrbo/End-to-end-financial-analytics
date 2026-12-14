# Finansinės analitikos sprendimas su Microsoft Fabric ir Power BI

## Projekto apžvalga

Projektas modeliuoja gamybinės įmonės – spaustuvės – finansinę veiklą ir jos rezultatus. Analizuojami duomenys (duomenys sintetiniai) apima maždaug 2,5 metų laikotarpį.

**Projekto tikslas** – sukurti kompleksinį, automatizuotą finansinės analitikos sprendimą, apimantį visą duomenų kelią nuo pirminių duomenų šaltinių iki verslo analitikos ir sprendimų priėmimo.

Projekte sprendžiami šie pagrindiniai verslo ir duomenų valdymo iššūkiai:

- Duomenų iš skirtingų šaltinių integravimas ir duomenų apdorojimo procesų automatizavimas.
- Duomenų kokybės užtikrinimas, validavimo taisyklių taikymas ir nustatytų klaidų fiksavimas, sudarant sąlygas atlikti korekcinius veiksmus bei išvengti svarbių duomenų praradimo.
- Duomenų modeliavimas atsižvelgiant į įmonės verslo procesus ir finansinės analitikos poreikius.
- Savalaikės finansinės informacijos ir analitinių įžvalgų prieinamumo užtikrinimas vadovams.

**Projekto rezultatas** – naudojant „Microsoft Fabric“ ir „Power BI“ technologijas sukurtas integruotas finansinės analitikos sprendimas, kurį sudaro:

- Automatizuotas ETL procesas, apimantis duomenų įkėlimą, transformavimą ir validavimą.
- Pakartotinai panaudojamas semantinis modelis, pritaikytas įmonės verslo procesams ir sudarantis pagrindą tolesnei analitikos plėtrai.
- Interaktyvi finansinės analitikos ataskaita, leidžianti stebėti įmonės finansinius rezultatus, analizuoti biudžeto nuokrypius, prognozuoti pajamas bei modeliuoti sąnaudų ir kainodaros pokyčių poveikį finansiniams rezultatams.
- 
## Sprendimo rezultatas

Vienas iš pagrindinių sukurto sprendimo rezultatų –
interaktyvi finansinės analitikos ataskaita.
Žemiau pateikiamas pagrindinis ataskaitos puslapis,
skirtas įmonės finansinių rezultatų apžvalgai.

![Finansų apžvalga](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/PBI_Executive_Overview.png?raw=true)

[Plačiau apie ataskaitos funkcionalumą](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/README.md#finansin%C4%97s-analitikos-ataskaita)

- ## Sprendimo architektūra

Sprendimas realizuotas naudojant „Microsoft Fabric“, taikant trijų sluoksnių (Medallion) duomenų architektūrą.
Žemiau pateikta schema atvaizduoja bendrą sprendimo struktūrą –
nuo pirminių duomenų šaltinių iki finansinės analitikos ataskaitos.

![Sprendimo architektūra](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/Diagrama_.jpg?raw=true)

## Naudotos technologijos
- Microsoft Fabric
- Fabric Lakehouse
- Fabric Warehouse
- SQL
- Fabric Data Pipeline
- Fabric Semantic Model
- Power BI
- DAX

## Duomenų šaltiniai

Projekte naudojami sintetiniai duomenys, modeliuojantys
gamybinės įmonės finansines operacijas, biudžetą,
organizacinę struktūrą ir finansinės atskaitomybės logiką.

Pirminius duomenų šaltinius sudaro 8 CSV formato failai,
apimantys tiek finansinių operacijų, tiek klasifikacinius
ir konfigūracinius duomenis.

| Duomenų rinkinys | Paskirtis |
|---|---|
| Didžiosios knygos žurnalai (2024–2026 m.) | Faktinių finansinių operacijų duomenys |
| Biudžeto eilutės (2026 m.) | Planuojami finansiniai rezultatai |
| Padaliniai | Įmonės organizacinė struktūra |
| Sąskaitų planas | Didžiosios knygos sąskaitų klasifikavimas |
| PNA ataskaitos eilutės | Pelno (nuostolių) ataskaitos struktūros apibrėžimas |
| PNA sąskaitų priskyrimas | Didžiosios knygos sąskaitų susiejimas su PNA ataskaitos eilutėmis |


## Duomenų inžinerija ir kokybės užtikrinimas

Duomenų apdorojimo procesas realizuotas taikant Medallion architektūrą, kurią sudaro trys duomenų sluoksniai: Bronze, Silver ir Gold. Kiekvienas sluoksnis atlieka skirtingą funkciją duomenų paruošimo analitikai procese.

### Bronze sluoksnis

Bronze sluoksnis realizuotas naudojant „Fabric Lakehouse“. Pirminiai CSV formato duomenys įkeliami į Lakehouse
ir konvertuojami į Delta formato lenteles. Šio sluoksnio paskirtis – išsaugoti pirminius duomenis, neatliekant jų verslo logika pagrįstų transformacijų, ir užtikrinti jų prieinamumą tolesniems apdorojimo etapams.

### Silver sluoksnis

Silver sluoksnis realizuotas „Fabric Data Warehouse“ aplinkoje, atskiroje Silver schemoje. Naudojant SQL saugomas procedūras, duomenys nuskaitomi iš Bronze sluoksnio, valomi, transformuojami ir validuojami.

Pagrindiniai šiame sluoksnyje atliekami veiksmai:

- Duomenų tipų ir formatų standartizavimas.
- Trūkstamų reikšmių apdorojimas.
- Duomenų atitikties verslo taisyklėms tikrinimas.
- Duomenų referencinio vientisumo tikrinimas.
- Transformuotų duomenų įrašymas į Silver schemos lenteles.

[SQL procedūros](https://github.com/GretaUrbo/End-to-end-financial-analytics/tree/main/SQL%20Procedures/Bronze%20To%20Silver)

![Silver sluoksnio schema](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/Schemas.png)

#### Duomenų kokybės užtikrinimas ir klaidų registravimas

Duomenų apdorojimo procese integruotos validavimo taisyklės, leidžiančios identifikuoti duomenų neatitikimus. Pavyzdžiui, validuojant didžiosios knygos operacijų žurnalą, tikrinama, ar operacijai priskirtas padalinys egzistuoja įmonės padalinių sąraše ir ar nurodyta didžiosios knygos sąskaita egzistuoja sąskaitų plane.
Validavimo metu nustatytos klaidos registruojamos atskiroje Silver schemos klaidų registravimo lentelėje. Toks sprendimas užtikrina nustatytų neatitikimų atsekamumą ir sudaro sąlygas atlikti korekcinius veiksmus.

Žemiau pateiktas užregistruotų klaidų ekrano vaizdas:

![Klaidų lentele](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/KlaiduLentele.png)



### Gold sluoksnis

Gold sluoksnis skirtas duomenų paruošimui verslo analitikai. Naudojant SQL saugomas procedūras, Silver sluoksnio duomenys transformuojami į faktų ir dimensijų lenteles, atsižvelgiant į įmonės verslo procesus ir finansinės analitikos poreikius.
Suformuota duomenų struktūra sudaro pagrindą žvaigždinės schemos (angl. Star Schema) semantiniam modeliui, naudojamam finansinių rodiklių skaičiavimui ir  duomenų analizei.

[SQL Procedūros](https://github.com/GretaUrbo/End-to-end-financial-analytics/tree/main/SQL%20Procedures/Silver%20to%20Gold)

## Procesų orkestravimas ir automatizavimas

Duomenų apdorojimo procesų orkestravimui ir automatizavimui naudojamas „Microsoft Fabric Data Pipeline“.
Pipeline apjungia atskiras SQL saugomas procedūras į vientisą duomenų apdorojimo procesą, užtikrinant jų vykdymą nustatyta seka ir atsižvelgiant į duomenų apdorojimo etapų tarpusavio priklausomybes.

Žemiau pateikiama duomenų apdorojimo orkerstravimo schema
![Pipeline](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/Pipeline.png)


## Semantinis modelis

Semantinis modelis sukurtas Gold (analitinio) sluoksnio duomenų pagrindu, taikant žvaigždinės schemos (angl. Star Schema) duomenų modeliavimo principus.
Modelį sudaro faktų ir dimensijų lentelės, susietos atsižvelgiant į įmonės verslo procesus bei finansinės analitikos poreikius.

Semantiniame modelyje naudojant DAX sukurtos pagrindinių finansinių rodiklių skaičiavimo formulės.

Semantinis modelis sukurtas kaip savarankiškas, pakartotinai panaudojamas analitinis komponentas, neapsiribojantis vienos ataskaitos poreikiais. Centralizuota verslo rodiklių skaičiavimo logika užtikrina nuoseklų jų interpretavimą bei galimybes analitikos plėtrai be darbų dubliavimo.

![Semantinis modelis](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/Semantinis%20modelis.png)


## Finansinės analitikos ataskaita
Naudojant sukurtą semantinį modelį, „Power BI“ aplinkoje realizuota finansinės analitikos ataskaita, skirta įmonės finansinių rezultatų stebėsenai, analizei ir valdymo sprendimų priėmimui.
Ataskaitą sudaro keturi analitiniai puslapiai, orientuoti į skirtingus verslo informacijos poreikius.
Visą PowerBI failą galite rasti [ČIA](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/Spaustuve_finansine_analize.pbix)

### Finansų apžvalga
![Finansų apžvalga](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/PBI_Executive_Overview.png)

Puslapis skirtas greitai įmonės finansinės būklės ir veiklos rezultatų apžvalgai, leidžiančiai vadovams identifikuoti pagrindines finansines tendencijas, rizikas bei problemines sritis.

**Pagrindiniai funkcionalumai:**

- **Pagrindinių finansinių rodiklių (KPI) stebėsena.**
 Pajamų, bendrojo pelno, grynojo pelno ir grynojo pelningumo analizė, vertinant nuokrypius nuo biudžeto bei pokyčius, lyginant su atitinkamu praėjusių metų laikotarpiu.

- **Metinių pajamų prognozavimas.**
Metinių pajamų prognozės skaičiavimas taikant tris skirtingas prognozavimo metodikas ir prognozuojamų rezultatų palyginimas su metiniu biudžeto tikslu.
[Daugiau apie prognozavimo metodikas ir tam naudojamus DAX](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/DAX/Met%C5%B3%20pabaigos%20prognoz%C4%97s.txt)

- **Didžiausių sąnaudų nuokrypių identifikavimas.**
Sąnaudų kategorijų, pasižyminčių didžiausiais nepalankiais nuokrypiais nuo biudžeto, išskyrimas.

- **Pajamų ir sąnaudų dinamikos analizė.**
  Finansinių rezultatų kitimo stebėsena mėnesių pjūviu.

- **Automatinis finansinių įžvalgų generavimas.**
  Naudojant DAX realizuotą verslo taisyklių logiką, dinamiškai generuojamos tekstinės įžvalgos, vertinančios finansinių rodiklių tarpusavio sąsajas, biudžeto vykdymą, sąnaudų viršijimų koncentraciją, pelningumo tendencijas bei prognozuojamų rezultatų rizikas.

[Dinaminių įžvalgų generavimo DAX](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/DAX/Dynamic%20insights_finans%C5%B3%20ap%C5%BEvalga.txt)
  
### Pelno (nuostolių) ataskaitos analizė
![PNA](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/PNA%20analize.png)

Puslapis skirtas išsamiai įmonės finansinių rezultatų
analizei, leidžiančiai vertinti pelno (nuostolių)
ataskaitos rodiklius skirtingais detalumo lygmenimis,
identifikuoti finansinius nuokrypius ir analizuoti
jų dinamiką.

**Pagrindiniai funkcionalumai:**

- **Hierarchinė pelno (nuostolių) ataskaita.**
  Interaktyvi matrica, leidžianti analizuoti finansinius rezultatus skirtingais detalumo lygmenimis – nuo apibendrintų PNA rodiklių iki atskirų didžiosios knygos sąskaitų.

- **Lyginamoji finansinių rezultatų analizė.**
  Faktinių rezultatų palyginimas su biudžetu ir atitinkamo praėjusių metų laikotarpio rezultatais, pateikiant absoliučius ir procentinius nuokrypius.

  Taikomas sąlyginis formatavimas (angl. Conditional Formatting), leidžiantis vizualiai atskirti palankius ir nepalankius finansinių rodiklių pokyčius bei operatyviai identifikuoti problemines sritis.

- **Finansinių rodiklių dinamikos analizė.**
  Pasirinkto PNA rodiklio kitimo analizė mėnesių pjūviu, suteikiant galimybę tarpusavyje palyginti faktinius, biudžetinius ir praėjusių metų rezultatus.

- **Kaupiamųjų finansinių rezultatų (YTD) analizė.**
  Pasirinkto finansinio rodiklio kaupiamųjų reikšmių nuo metų pradžios analizė, leidžianti stebėti
  finansinių rezultatų formavimąsi metų eigoje ir vertinti jų atitiktį planuotiems rezultatams bei ankstesnių metų tendencijoms.

### Sąnaudų analizė
![Sąnaudos](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/Sanaudos.png)

Puslapis skirtas sąnaudų kontrolei ir išsamiai biudžeto nuokrypių analizei, leidžiančiai identifikuoti, kuriose sąnaudų kategorijose, padaliniuose ir laikotarpiuose susidaro nuokrypiai bei kokią įtaką jie daro įmonės finansiniams rezultatams.

**Pagrindiniai funkcionalumai:**

- **Sąnaudų biudžeto vykdymo analizė.**
  Interaktyvi matrica, leidžianti vertinti faktinių sąnaudų atitiktį biudžetui pagal padalinius ir skirtingus sąnaudų hierarchijos detalumo lygmenis. Sąlyginis formatavimas padeda operatyviai identifikuoti biudžeto viršijimus ir sutaupymus.

- **Detali finansinių operacijų analizė.**
  Didžiausių sąnaudų operacijų lentelė, leidžianti analizuoti konkrečias finansines operacijas, jų sumas, priskyrimą padaliniams bei jų dalį atitinkamos DK sąskaitos mėnesiniame biudžete.

  Vizualizacijų tarpusavio sąveika suteikia galimybę vartotojui, pasirinkus dominančią sąnaudų kategoriją ar padalinį matricoje, pereiti prie konkrečių su pasirinkimu susijusių finansinių operacijų analizės.

- **Sąnaudų nuokrypių dinamikos analizė.**
  Absoliučių sąnaudų nuokrypių nuo biudžeto analizė mėnesių pjūviu, leidžianti identifikuoti laikotarpius, kuriais susidaro biudžeto viršijimai ar sutaupymai, bei stebėti jų kitimo tendencijas.

- **Veiklos pelno nuokrypio veiksnių analizė.**
  Naudojant Waterfall Chart, detalizuojamas skirtumas tarp biudžetinio ir faktinio veiklos pelno, išskiriant pajamų, pardavimo savikainos ir veiklos sąnaudų nuokrypių įtaką galutiniam rezultatui.

- **Sąnaudų struktūros analizė.**
  Sąnaudų pasiskirstymo pagal padalinius ir pelno (nuostolių) ataskaitos struktūrą analizė, leidžianti identifikuoti didžiausią sąnaudų dalį sudarančias sritis.

  
### Kainodaros simuliatorius
![Kainodaros simuliatorius](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/ScreenShots/Kainodaros%20simuliatorius.png)

Puslapis skirtas finansinių scenarijų modeliavimui (What-if) ir kainodaros sprendimų priėmimo palaikymui.

Simuliatorius leidžia pereiti nuo istorinių finansinių rezultatų analizės prie galimų verslo aplinkos pokyčių poveikio vertinimo bei modeliuoti kainodaros sprendimus, atsižvelgiant į įmonės finansinius tikslus.

**Pagrindiniai funkcionalumai:**

- **Interaktyvus finansinių scenarijų modeliavimas.**
  Naudojant interaktyvius parametrus, vartotojas gali modeliuoti žaliavų kainų, darbo užmokesčio, elektros kainų bei produkcijos pardavimo kainų pokyčius.

- **Finansinių rodiklių jautrumo analizė.**
  Atsižvelgiant į pasirinktą scenarijų, dinamiškai perskaičiuojamos pajamos, pardavimo savikaina, veiklos sąnaudos, veiklos pelnas ir veiklos pelningumas.

  Sumodeliuoti finansiniai rezultatai palyginami su pasirinkto laikotarpio faktiniais rezultatais, įvertinant scenarijaus poveikį pagrindiniams finansiniams rodikliams.

- **Kainodaros sprendimų modeliavimas.**
  Atsižvelgiant į pasirinktą sąnaudų pokyčių scenarijų, apskaičiuojamas reikalingas produkcijos pardavimo kainų pokytis, siekiant:

  - Išlaikyti faktinį veiklos pelno dydį.
  - Išlaikyti faktinį veiklos pelningumo lygį.
  - Užtikrinti minimalų toleruotiną veiklos pelningumą.

  Minimalų toleruotiną pelningumo lygį vartotojas gali nustatyti interaktyviai.

- **Automatinis rekomendacinio pobūdžio įžvalgų
  generavimas.**
  Naudojant DAX realizuotą verslo taisyklių logiką, dinamiškai generuojamos tekstinės įžvalgos, apibendrinančios pasirinkto scenarijaus poveikį finansiniams rezultatams ir pateikiančios rekomendacijas dėl produkcijos kainų koregavimo, atsižvelgiant į pasirinktus finansinius tikslus.

**Pagrindinės modeliavimo prielaidos:**

- Modeliavimo pagrindas – pasirinkto laikotarpio faktiniai finansiniai rezultatai.
- Pardavimo apimtys ir parduodamos produkcijos struktūra laikomos nekintančiomis (nebent simuliatoriuje pasirenkama kitaip).
- Sąnaudų kategorijos, kurių pokyčiai nemodeliuojami, laikomos nekintančiomis.

Simuliatorius suteikia galimybę įvertinti alternatyvius finansinius scenarijus ir priimti labiau pagrįstus kainodaros sprendimus.

[Įžvalgų generavimo DAX](https://github.com/GretaUrbo/End-to-end-financial-analytics/blob/main/DAX/Dynamic%20insights_scenarij%C5%B3%20simuliatorius.txt)
