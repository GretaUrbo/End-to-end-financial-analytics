# Finansinės analitikos sprendimas su Microsoft Fabric ir Power BI

## Projekto apžvalga

Projektas modeliuoja gamybinės įmonės – spaustuvės – finansinę veiklą ir jos rezultatus. Analizuojami duomenys apima maždaug 2,5 metų laikotarpį.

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

[Plačiau apie ataskaitos funkcionalumą]()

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
| Biudžeto eilutės (2026 m.) | Planuojami finansiniai rezultatai ir biudžeto nuokrypių analizė |
| Padaliniai | Įmonės organizacinė struktūra |
| Sąskaitų planas | Didžiosios knygos sąskaitų klasifikavimas |
| PNA ataskaitos eilutės | Pelno (nuostolių) ataskaitos struktūros apibrėžimas |
| PNA sąskaitų priskyrimas | Didžiosios knygos sąskaitų susiejimas su PNA ataskaitos eilutėmis |

