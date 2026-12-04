# 15. Forrásjegyzék és auditkorlátok

**Ellenőrzési állapot, 2026. december 4.** A szerző a tanulmány tartalmát lezárta. A belső hivatkozások és a fő számítások záró ellenőrzése megtörtént. A hét PNG-ábra képi és metaadat-ellenőrzése megtörtént. A teljes külső forrásaudit és a GitHub tényleges böngészős megjelenítésének ellenőrzése nem teljes.

## 15.1. Elsődleges adatforrások

| Forrás | Felhasználás | Kapcsolódó fejezet |
| --- | --- | --- |
| [KSH – akác](https://www.ksh.hu/stadat_files/kor/hu/kor0004.html), [repce](https://www.ksh.hu/stadat_files/mez/hu/mez0079.html), [napraforgó](https://www.ksh.hu/stadat_files/mez/hu/mez0078.html) | Országos és megyei területek; a 2020-as megyei módszertani törés figyelembevétele | 3–5., 8., 11. |
| [KSH – méztermelés](https://www.ksh.hu/stadat_files/mez/hu/mez0034.html) | Éves országos termelés; a 2026. október 14-i frissítés 2025-re 25 000 tonnát közöl | 3–4. |
| [OMME Monitoring 2022](https://www.regi.omme.hu/wp-content/uploads/2022/12/largeMonitoring_2022_web_2.pdf), [2023](https://www.regi.omme.hu/wp-content/uploads/2023/12/Monitoring_2023_PRINT-nezo.pdf), [2024](https://www.regi.omme.hu/wp-content/uploads/2024/12/Monitoring_2024_PRINT-nezo.pdf), [2025](https://www.omme.hu/vision/oop/uploaded_images/doc/monitoring2025printnezo1lxdiygntmy.pdf) | Összeírt állomány, méhészetek száma; éves és megyei adatok | 3–5., 8., 11. |
| [HungaroMet napi archívum](https://odp.met.hu/climate/observations_hungary/daily/historical/), [csapadékarchívum](https://odp.met.hu/climate/observations_hungary/daily_rain/historical/) | Állomási időjárás; közvetlen fájl-URL-ek a kutatás háttéranyagában | 3., 8. |
| [GBIF](https://www.gbif.org/), [API](https://techdocs.gbif.org/en/openapi/) | Előfordulási rekordok, nem területi felmérés | 6. |
| [KSH – felvásárlási ár](https://www.ksh.hu/stadat_files/ara/hu/ara0022.html), [CPI](https://www.ksh.hu/stadat_files/ara/hu/ara0001.html), [fogyasztói ár](https://www.ksh.hu/stadat_files/ara/hu/ara0004.html), [agrárindex](https://www.ksh.hu/stadat_files/ara/hu/ara0011.html) | Mézár, vásárlóerő és ráfordítási ármutatók | 10. |
| [Korábbi mézpiaci tanulmány](https://github.com/richardvoros/magyar-mezpiac-2016-2026) | Kapcsolódó ár- és ráfordítási vizsgálat | 1., 10., 12. |

## 15.2. Kiemelt szakirodalom

| Közlemény | Felhasználás |
| --- | --- |
| [Chabert és mtsai. (2020)](https://doi.org/10.1051/ocl/2020040) | Napraforgóhibridek, nektárcukor és környezeti tényezők |
| [Vincze és mtsai. (online 2024, kötet 2025)](https://doi.org/10.1007/s00484-024-02824-0) | Időjárás, nektártermelés és méhgyűjtés |
| [Requier és mtsai. (2015)](https://doi.org/10.1890/14-1011.1) | Szezonális táplálékhiány |
| [Lowe és mtsai. (2023)](https://doi.org/10.1111/mec.16719) | Kedvelt táplálékforrások időbeli változása |
| [Meinhardt és mtsai. (2024)](https://real.mtak.hu/230334/1/Meinhardtetal.2024_v2.pdf) | A Kolon-tó térségének ágazati interjúkutatása |
| [Magyar gazdaságossági modell (2023)](https://www.mdpi.com/2077-0472/13/6/1262) | Feltételezett modellgazdaság, nem helyi önköltség |

A további fajismertetők, jogszabályok, fényképek és szakmai hivatkozások az érintett fejezetben, közvetlenül a kapcsolódó állításnál szerepelnek. A képek szerzőit és licenceit a [6. fejezet](06-invaziv-novenyek.md) tartalmazza.

## 15.3. Ellenőrzött számítások és fennmaradó korlátok

- A kutatásban eredetileg feldolgozott KSH-idősor 156 rekordot tartalmazott; a mentett 2025-ös országos méztermelési érték üres volt. A záró forrásellenőrzés során elérhető KSH-tábla (frissítés: 2026. október 14.) 2025-re 25 000 tonnát közöl. Az egységes 2016–2024-es családonkénti mutatósor változatlan. A megyei repceterület 2020–2025 közötti csökkenése 69,5%; 2019–2025 között a közölt értékek különbsége 71,9%, korlátozott összehasonlíthatósággal.
- Az országos méztermelés/család és a megyei terület/család hányadosok, a 17,7%-os vásárlóerő-csökkenés újraszámítása megtörtént. A ráfordítási árindex 2025-ös revíziója dokumentált; a korábbi nyilvános tanulmány változatlan.
- A HungaroMet mentett összesítéseinek belső egyezését ellenőriztük; a nyers ZIP-ek újbóli letöltése és ellenőrzése nyitott. Az OMME és más PDF-források képi ellenőrzése nem teljes.
- A helyi akácállomány, invazív borítottság, táplálékellátás és eltartóképesség számszerűsítéséhez nincs teljes körű adat. A 2027–2030-as forgatókönyvek nem előrejelzések.
- Több szakirodalmi tételnél csak kivonat vagy részlet állt rendelkezésre. A teljes állításonkénti forrásaudit és a külső linkek teljes körű friss ellenőrzése nyitott.
- A 15 fejezetet és 16 helyi ábrát tartalmazó változat 19 Markdown-fájljában a belső fájlhivatkozások ellenőrzése nem talált hibát. A hat külső növényfotó Wikimedia Commons-fájloldalain szereplő fajmegnevezéseket, szerzői és licencadatokat 2026. december 4-én ellenőriztük; a kanadai aranyvessző fotójának szerzői megjelölését aktualizáltuk. Mind a hét PNG-diagram metaadatainak ellenőrzése megtörtént; személyes vagy üzemi adatot nem találtunk bennük. A képek és diagramok tényleges GitHub-böngészős megjelenítésének ellenőrzése még nem teljes.
- Az OMME Monitoring 2025 szöveges táblázata megerősítette a 2016–2024-es országos méhcsaládszámokat és a 2024-es megyei adatokat. A 2025. évi Békés és Győr-Moson-Sopron megyei napraforgó-beszámolók szöveges ellenőrzése megtörtént; a PDF-linkek oldalszámait a tényleges PDF-oldalakhoz igazítottuk. A záró vizsgálat során a PDF-oldalak képi megnyitása részben sikertelen volt.
- A 7.3. és 7.4. alfejezet öt új tudományos hivatkozásának bibliográfiai azonosságát és témáját ellenőriztük. Ez nem jelent minden szakirodalmi állításra kiterjedő teljes szövegű forrásauditot.


---

[Vissza a tartalomjegyzékhez](../README.md) · [Előző fejezet](14-zarokovetkeztetes.md)
