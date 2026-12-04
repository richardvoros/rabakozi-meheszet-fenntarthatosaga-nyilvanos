# 3. Adatok és módszer

**Az adatközlés terjedelme:** A tanulmány közzétételre szánt változata csökkentett adattartalmú. A szerző méhészetének versenyelőnyt biztosító vagy üzleti érdekeit érintő adatai, információi, részletes üzemi számításai és stratégiai következtetései nem kerülnek nyilvánosságra. A közölt eredmények értelmezéséhez szükséges forrásokat, módszertani információkat és korlátokat a tanulmány feltünteti.

**Mesterséges intelligencia alkalmazása:** A tanulmány AI-alapú nyelvi modellek és AI-ágensek támogatásával készült. A mesterséges intelligencia az adatgyűjtést, az adatfeldolgozást, az elemzést, a vizualizációt és a szövegezést támogatta. A kutatási célok meghatározása, a szakmai irányítás, az eredmények értelmezése és a végleges tartalom jóváhagyása a szerző feladata.

## 3.1. A vizsgálat földrajzi területe és időszaka

A kutatás középpontjában a Rábaköz áll. Mivel nem minden vizsgált kérdéshez érhető el ilyen részletes területi bontású adat, három szinten vizsgáljuk a változásokat: országosan, Győr-Moson-Sopron megyében és a Rábaközben. Az országos adatok az általános folyamatokat mutatják be, a megyei adatok a térség tágabb környezetéről adnak képet, a helyi adatok pedig közvetlenül a Rábaközre vonatkoznak. A három területi szint eredményei nem helyettesítik egymást.

A növénytermesztés hosszabb távú változásait a 2000–2025 közötti éves idősorok alapján követjük. A méhállomány vizsgálatának időszaka országosan 2016–2024, megyei szinten 2021–2024. Az időjárás részletes összehasonlítása elsősorban 2023–2025 júniusára és júliusára terjed ki. A 2026-os megfigyeléseket külön kezeljük.

## 3.2. A felhasznált adatok és források

| Forrás | Milyen információt használunk? |
| --- | --- |
| [KSH – repce](https://www.ksh.hu/stadat_files/mez/hu/mez0079.html), [napraforgó](https://www.ksh.hu/stadat_files/mez/hu/mez0078.html), [erdőterület](https://www.ksh.hu/stadat_files/kor/hu/kor0004.html), [méztermelés](https://www.ksh.hu/stadat_files/mez/hu/mez0034.html) | Éves mezőgazdasági és erdészeti adatok. A projektbe mentett idősorok letöltése 2026. december 1-jén történt. |
| [OMME monitoringjelentések](https://www.omme.hu/vision/oop/uploaded_images/doc/monitoring2025printnezo1lxdiygntmy.pdf) | A méhészetek és a méhcsaládok összeírt száma; a megyei éves források a forrásjegyzékben és a kutatás nem nyilvános háttérállományaiban találhatók. |
| [HungaroMet](https://odp.met.hu/climate/observations_hungary/) | Mérőállomások napi csapadék- és hőmérsékleti adatai. |
| [GBIF](https://www.gbif.org/) | A vizsgált növényfajok bejelentett előfordulási helyei. |
| [KSH felvásárlási árak](https://www.ksh.hu/stadat_files/ara/hu/ara0022.html) és [fogyasztóiár-indexek](https://www.ksh.hu/stadat_files/ara/hu/ara0001.html) | A méz árának és vásárlóerejének időbeli változása. |
| Szakirodalom, helyi méhészeti megfigyelések | A statisztikai összefüggések értelmezése, a lehetséges magyarázatok és a helyi tapasztalatok elkülönített bemutatása. |

A statisztikákat a projektben megőrzött adatállományokból dolgozzuk fel. A szakirodalmi eredményeket nem tekintjük automatikusan rábaközi mérési eredménynek: egy másik térségben igazolt összefüggés a helyi vizsgálathoz támpontot adhat, de önmagában nem bizonyítja ugyanazt a jelenséget a Rábaközben.

**Területi módszertani korlát:** A KSH 2020-tól a mezőgazdasági terület tényleges megyei elhelyezkedése szerint közli az adatokat, korábban a gazdaság székhelye szerint. A 2020 előtti és utáni megyei értékek összehasonlíthatósága ezért korlátozott. A 2019–2025 közötti 71,9%-os különbség a közölt értékekből számított változás; a 2020–2025 közötti, azonos területi módszertanú csökkenés 69,5%. Forrás: [KSH repce](https://www.ksh.hu/stadat_files/mez/hu/mez0079.html), [KSH napraforgó](https://www.ksh.hu/stadat_files/mez/hu/mez0078.html), a) lábjegyzet.

**Országos méztermelés:** A kutatásban mentett adatsorban a 2025-ös érték még hiányzott. A kiadás előtti ellenőrzés során a KSH [2026. október 14-én frissített méztermelési táblája](https://www.ksh.hu/stadat_files/mez/hu/mez0034.html) 2024-re és 2025-re egyaránt 25 000 tonnát közölt. A 2025-ös egy méhcsaládra jutó értéket továbbra sem számítjuk ki, mert a vizsgálathoz használt, azonos módszerű OMME-idősor 2024-ig tart. A 2016–2024-es összehasonlítás időszakát és ábráját változatlanul hagytuk.

## 3.3. A méhlegelők terheltségének számítása

Nem elegendő azt vizsgálni, hogy mennyi repcét vagy napraforgót termesztenek. Az is számít, hogy ugyanazon a területen hány méhcsalád számára kell táplálékot biztosítani. Ezért a betakarított terület nagyságát elosztjuk az összeírt méhcsaládok számával, majd az eredményt megszorozzuk ezerrel. Így megkapjuk az ezer méhcsaládra jutó hektárok számát.

**Szemléltető példa:** ha 10 000 hektár napraforgó mellett 40 000 méhcsaládot tartanak nyilván, akkor 1000 családra 250 hektár jut (10 000 ÷ 40 000 × 1000). Ha a családok száma változatlan, de a terület megfeleződik, akkor már csak 125 hektár jut ezer családra.

Ez a mutató nem adja meg a méhlegelő tényleges eltartóképességét. A betakarított terület eltérhet a virágzó területtől, a mézelés függ az időjárástól és a növényállománytól, valamint a vándorló méhészetek jelenléte sem ismert teljes körűen.

A napraforgó vizsgálatakor az éves összeírásban szereplő őszi méhcsaládszámot használjuk közelítésként. Ennek indoka, hogy az év során létrehozott családok egy része a napraforgó virágzására már gyűjthetett. Nem tudjuk azonban pontosan, hogy ezek közül hány család volt jelen és milyen erősségű volt a virágzás idején.

## 3.4. Az egy méhcsaládra jutó méztermelés

Az országos méztermelés mennyiségét tonnáról kilogrammra váltjuk, majd elosztjuk az adott évben összeírt méhcsaládok számával. Például 20 000 tonna méz és egymillió méhcsalád esetén a számított átlag 20 kilogramm családonként. Ez szemléltető példa, nem tényleges éves adat.

A mutató országos átlagot fejez ki, nem egy konkrét méhészet vagy méhlegelő teljesítményét. A százalékos változást úgy számítjuk, hogy a későbbi értéket elosztjuk a korábbi értékkel, kivonunk egyet, majd százzal szorzunk. Például 20-ról 15 kilogrammra történő visszaesés 25%-os csökkenést jelent.

## 3.5. Az időjárási adatok feldolgozása

A havi csapadékösszeg mellett a csapadék időbeli eloszlását is vizsgáljuk. Júliusban külön összesítjük az első tíz nap, a második tíz nap és a hónap hátralévő részének csapadékát. A napi minimum- és maximum-hőmérsékletekből időszaki átlagokat és a meleg napok számát képezzük. A rábaközi állomások adatait a déli országrész kiválasztott állomásaival is összehasonlítjuk.

Az azonos havi csapadékmennyiség eltérő körülményeket jelenthet, ha a csapadék máskor érkezik. A mérőállomások adatai azonban nem mutatják meg közvetlenül a napraforgó nektártermelését. Ehhez a virágzás időpontjának, a növényállomány állapotának és a kaptártömeg változásának helyi megfigyelése is szükséges lenne.

A hőmérsékleti összevetés két rábaközi (Rábatamási, Osli) és három déli mérőállomás (Kecskemét K-puszta, Szeged külterület, Békéscsaba repülőtér) azonos súlyú állomási átlagain alapul. A 23613 azonosítójú állomás mindhárom júliusában hiányzik a minimum- és maximumhőmérséklet, ezért kimarad a számításból. Csorna csapadékmérőjének azonosítója 2024 és 2025 között megváltozott (24111 → 24122); a két mérőhely azonosságát és a sor homogenitását nem tekintjük igazoltnak. A kiválasztott állomások adatai nem területi átlagok.

Az automata csapadékadat mérési időszaka az adott nap 06 UTC-től a következő nap 06 UTC-ig tart, a napi hőmérsékleti szélsőértékeké az előző nap 18 UTC-től az adott nap 18 UTC-ig. Ezek nem azonos, éjféltől éjfélig tartó időszakok. A hiányzó −999 érték nem nulla. Forrás: [HungaroMet automata napi adatok mezőleírása](https://odp.met.hu/climate/observations_hungary/daily/historical/Leiras_automata_napi-HABP_1D_hist-hu.pdf).

## 3.6. A gazdasági számítások módszere

A gazdasági értelmezésben elkülönítjük az értékesíthető méz mennyiségét, az egységárat és a ráfordításokat. A nyilvános elemzés nem tartalmaz üzemi paramétereket vagy részletes fedezeti számításokat.

A mézár vásárlóerejének vizsgálatakor különbséget teszünk az adott évben ténylegesen kifizetett forintösszeg és az inflációval korrigált pénzérték között. A korábbi árakat a következő évek KSH fogyasztóiár-indexeinek szorzatával 2025-ös árszintre számítjuk át. Ez az általános vásárlóerő változását mutatja, nem a méhészetek saját költségeinek emelkedését.

## 3.7. Az adatok hiányosságai és korlátai

Ha egy évhez vagy területhez nem áll rendelkezésre megfelelő adat, azt hiányzóként kezeljük, nem nullaként. Nem számítunk átlagot olyan évre, amelyhez hiányzik a szükséges méhcsaládszám. A GBIF előfordulási bejegyzései nem mutatják a növényekkel borított teljes területet; a helyi kaptármérlegadatok hiánya pedig korlátozza a hordás pontos vizsgálatát. A megyei eredményekből önmagukban nem vezethető le a Rábaköz helyi állapota.

Az egyidejű változások nem bizonyítanak ok-okozati kapcsolatot. A következtetésekben ezért külön jelöljük az adatokkal igazolt megállapításokat, a részben alátámasztott magyarázatokat és a további vizsgálatot igénylő feltevéseket.

## 3.8. A kutatás folyamatának szemléltetése

![Folyamatábra](../diagramok/tanulmany/folyamat-15.svg)

A kutatás feldolgozási folyamata. Forrás: saját szerkesztés a projekt kutatási terve és adatforrásai alapján.

Az ábra azt mutatja, hogy az adatok összegyűjtése után először azok összehasonlíthatóságát kell ellenőrizni. Csak ezt követően készülhetnek a számítások és a diagramok, amelyek alapján megfogalmazhatók a kutatási kérdésekre adott válaszok. Ha egy fontos adat hiányzik, ezt a következtetésben is jelezni kell.

---

[Vissza a tartalomjegyzékhez](../README.md) · [Előző fejezet](02-kutatasi-kerdesek.md) · [Következő fejezet](04-orszagos-mehlegelok.md)
