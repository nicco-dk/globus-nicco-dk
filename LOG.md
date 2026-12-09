# Log over opdateringer af datasættet

Én post pr. kørsel, nyeste øverst. Formatet står i `OPDATERING.md`.

## 9. december 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nyere end DON 632 fra 4. december, som er brugt), DGHS' mæslinger (ingen meddelelse nyere end 5. december, som er brugt), WHO SEARO nummer 24 og WHO WPRO nummer 1073 (allerede brugt), ECDC's Public health events (intet efter 8. december, som er brugt), UKHSA (kun rutineudgivelser), NaTHNaC (intet nyere end 8. december, som er brugt), CIDRAP (ingen ny hændelse) og Hongkong (intet nyt efter fnat på et plejehjem 8. december). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden insp.cd's medieliste https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=4&_fields=date,source_url (situationsrapport 206 er ny, se Ændret), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 4. december, intet nyt), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt), DGHS' denguetal gengivet af The Business Standard, The Daily Star og bdnews24 (se Usikkert) og https://globus.nicco.dk/konflikter.json (genereret 9. december kl. 04.23 dansk tid).

**Ændret**
- `ebola-drc`: INSP's situationsrapport 206 https://insp.cd/wp-content/uploads/2026/12/SitRep_N206_06-12-2026_VF-1.pdf opgør 12.840 bekræftede tilfælde og 6.384 bekræftede dødsfald pr. 6. december, efter 82 nye tilfælde og 52 dødsfald det seneste døgn (49 i Nordkivu, 32 i Ituri og 1 i Haut-Uélé, 36 af dødsfaldene i lokalsamfundet). 970 patienter i isolation og 3.612 raske. Tal pr. provins i `extra`, nyt punkt i forløbet og i grafen. Rapport 206 har erstattet 205 i `src`, fordi punktet 5. december selv bærer adressen til 205. Tallene er læst i PDF'ens tekstlag, provinserne summerer til totalen, og totalen er rapport 205 plus døgnets tal.

**Nye**
- Ingen.

**Urørt**
- 64 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-ke` (10), `kolera`, `kolera-ye` og `mpox` (15), `polio-sy`, `difteri-afro` og `mpox-mo` (16), `chik-ch` og `malaria-pa` (22 og 21), `cre-eu` (21), `gul-feber-ve` (20), `ebola-gb` (19), `dengue-fl` og `hanta-ar` (18), `h5n1-us` og `salmonella-eu` (14), `chik-am` og `gul-feber-ss` (13): ingen af de samlede kilder nævner dem med nyt.
- `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (33) står åbne efter undtagelsen i reglen om `live`, fordi WHO's seneste rapport, DON 624, kalder smitten i WHO's afrikanske region fortsat. Punktet om `gul-feber-gh` venter på ejeren i GENNEMGANG.md.
- `difteri-ng` (76) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet.

**Mediesporet**
- Afvist `AU-ZA`: artiklerne handler om angrebet på mineprojektet Reko Diq i Pakistan, hvor en australsk og to sydafrikanske ansatte var blandt de dræbte (Arab News efter Reuters https://www.arabnews.com/world/it-was-like-doomsday-survivors-recount-deadly-attack-on-barricks-pakistan-mine-3015672 , The Jakarta Post efter AFP http://www.thejakartapost.com/world/2026/12/06/eight-civilians-killed-in-pakistan-mine-attack-including-three-foreigners ).
- Afvist `AU-CA`: samme angreb. Australien er nævnt som et offers hjemland og Canada som mineselskabet Barricks hjemland (NPR efter AP https://www.npr.org/2026/12/06/g-s1-157719/canadas-barrick-suspends-pakistan-mining-operations-after-militants-kill-8 , The Jakarta Post efter AFP).
- Afvist `JO-SO`: artiklerne handler om kampe i Baidoa mellem Somalias regeringsstyrker og styrker loyale over for den afsatte leder af delstaten South West. Jordan nævnes ikke (Los Angeles Times efter AP https://www.latimes.com/world-nation/story/2026-12-08/fighting-in-somalia-city-enters-third-day-as-wounded-reach-hospital-in-wheelbarrows , Arab News https://www.arabnews.com/world/somali-anti-government-forces-seize-much-of-key-city-after-days-of-clashes-3015697 ).
- Afvist `IR-QA` på ny (forrige afvisning 30. oktober var udløbet): artiklerne handler om et iransk angreb 7. december på et qatarsk LNG-tankskib i Golfen, som Qatar lægger Iran til last. Et angreb på et civilt handelsskib er ikke kampe mellem landenes styrker efter ejerens afgørelse 13. oktober (Euronews https://www.euronews.com/2026/12/08/iran-strikes-qatari-tanker-as-gulf-states-project-new-regional-security-reality , The Wall Street Journal https://www.wsj.com/world/middle-east/qatar-blames-iran-for-lng-tanker-attack-as-gulf-shipping-risks-mount-1369036b ). Se Usikkert.
- `FR>UA` (militær støtte) står fortsat som afventer, se Usikkert.
- `SY-YE` står fortsat som afventer og venter på ejerens afgørelse i GENNEMGANG.md.

**Usikkert**
- `FR>UA`: Anadolu https://aa.com.tr/en/europe/french-troops-training-ukrainian-forces-inside-ukraine-report/4126940 og Fox News https://www.foxnews.com/world/french-troops-secretly-deployed-ukraine-ex-nato-chief-praises-macrons-guts skriver 16. og 17. november, at en lille fransk styrke uden kamprolle træner ukrainsk personel og vedligeholder udstyr i Ukraine. Begge gengiver samme anonyme kilde i lokale medier, så de tæller som én kilde. De to andre artikler i stregens `art` (Kyiv Post om Marine Le Pen, Euronews om Teddy Riner) handler ikke om leverancer. Ingen nye franske leverancer inden for 30 dage er fundet ved søgning. Ikke godkendt og ikke afvist.
- `IR-QA`: Euronews skriver "Iranian forces attacked a Qatari LNG tanker". Afvisningen bygger på, at målet var et civilt skib, ikke på tvivl om ophavet.
- `dengue-bd`: DGHS' tal gengives forskelligt. The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-reaches-540-2-more-die-1627206 og The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/two-more-die-dengue-792-hospitalised-24-hours-4355761 har begge 540 dødsfald pr. 8. december, men 184.402 og 188.062 tilfælde. bdnews24 https://bdnews24.com/health/gy4l3acb3p har 186.432 tilfælde og 537 dødsfald pr. 6. december, hvilket passer med The Daily Star. Hændelsen er ikke ændret, se Til gennemgang.
- Sri Lankas forside https://www.dengue.health.gov.lk gav ingen tekst ved direkte opslag. Hentningsværktøjet er ikke prøvet.
- Robert Koch Instituts Epidemiologisches Bulletin, RIVM og WHO EMRO er ikke læst i denne kørsel.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen, og nicco-dk/globus-nicco-dk er ikke givet til kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `dengue-bd` (The Business Standards samlede tilfældetal ligger under The Daily Stars og bdnews24's).

## 8. december 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nyere end DON 632 fra 4. december, som er brugt), DGHS' mæslinger (ingen meddelelse nyere end 5. december, som er brugt), WHO SEARO nummer 24 og WHO WPRO nummer 1073 (allerede brugt), ECDC's Public health events (intet efter 7. december, som er brugt), UKHSA (kun rutineudgivelser), NaTHNaC (syv nye poster 7. december, se Ændret og Usikkert), CIDRAP (ingen ny hændelse) og Hongkong (et enkelt tilfælde af STEC og legionærsyge, ikke udbrud). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden insp.cd's medieliste https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=4&_fields=date,source_url (situationsrapport 205 er ny), søgning efter Nigerias erklæring om ebola, NSW Healths pressemeddelelse https://www.health.nsw.gov.au/news/Pages/20261208_00.aspx og https://globus.nicco.dk/konflikter.json (genereret 8. december kl. 04.23 dansk tid).

**Ændret**
- `ebola-drc`: INSP's situationsrapport 205 https://insp.cd/wp-content/uploads/2026/12/SitRep_N205_05-12-2026_corrige_VF.pdf opgør 12.758 bekræftede tilfælde og 6.332 bekræftede dødsfald pr. 5. december, efter 90 nye tilfælde og 43 dødsfald det seneste døgn. Tal pr. provins i `extra`, nyt punkt i forløbet og i grafen. Rapport 205 har erstattet 204 i `src`, fordi punktet 4. december selv bærer adressen til 204. Tallene er læst i PDF'ens tekstlag, og provinserne summerer til totalen.
- `ebola-ng`: sundhedsminister Muhammad Ali Pate erklærede 7. december Nigeria fri for ebola efter 42 dage uden nye bekræftede tilfælde, regnet fra evakueringen af patienten 26. oktober. `live` er sat til `false` med et punkt i forløbet. Ministeriets egen udmelding er ikke fundet på health.gov.ng eller ncdc.gov.ng, så kilden er ministeriets erklæring gengivet af TVC News https://www.tvcnews.tv/nigeria-declared-ebola-free-after-42-days-without-new-case/ , mærket `, medie`. AP (WCVB https://www.wcvb.com/article/nigerian-government-ebola-free-nov-2026/74628186 ), AFP (Arab News https://www.arabnews.com/world/nigeria-declared-ebola-free-after-no-new-cases-3015590 ) og NaTHNaC https://travelhealthpro.org.uk/rss-outbreaks.php skriver det samme.

**Nye**
- Ingen.

**Urørt**
- 62 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-gb` (18), `kolera`, `kolera-ye` og `mpox` (14), `polio-sy`, `difteri-afro` og `mpox-mo` (15), `chik-ch` og `maesling-am` (21), `cre-eu` og `malaria-pa` (20), `gul-feber-ve` (19), `dengue-fl` og `hanta-ar` (17), `h5n1-us` og `salmonella-eu` (13), `chik-am` og `gul-feber-ss` (12): ingen af de samlede kilder nævner dem med nyt. NaTHNaC's punkt om mæslinger i USA 7. december gentager US CDC's tal pr. 3. december, som allerede står i `maesling-us`.
- `ebola-gb`: patienten blev ifølge WHO DON 630 udskrevet 18. november. Nedtællingen på 42 dage er ikke slut, og hændelsen står åben.
- `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (32) står åbne efter undtagelsen i reglen om `live`, fordi WHO's seneste rapport, DON 624, kalder smitten i WHO's afrikanske region fortsat. Punktet om `gul-feber-gh` venter på ejeren i GENNEMGANG.md.
- `difteri-ng` (75) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet.

**Mediesporet**
- Godkendt `GB>UA` (militær støtte): Storbritannien har under Zelenskyjs besøg i London 7. december lovet en ny pakke Storm Shadow-missiler, der skal leveres fra januar (Geopolitiki https://geopolitiki.com/military/uk-new-storm-shadow-missiles-ukraine-burnham/ , ANI via The Tribune https://www.tribuneindia.com/news/world/zelenskyy-hails-fresh-uk-storm-shadow-missiles-major-aid-from-netherlands-and-norway-during-london-visit , UkrMedia News https://ukrmedia.news/en/economics/uk-to-deliver-new-batch-of-storm-shadow-missiles-to-ukraine/ ). Se Usikkert.
- `SY-YE` står fortsat som afventer og venter på ejerens afgørelse i GENNEMGANG.md. Ingen nye artikler efter 6. december.

**Usikkert**
- `GB>UA`: artiklerne i stregens `art` (ABC, MercoPress, MyJoyOnline, The Guardian) kunne ikke hentes i kørslen, fordi hentningsværktøjet kun tager adresser fra en søgning, og et direkte opslag blev ikke tilladt. Godkendelsen bygger på tre andre medier, fundet ved søgning. De er uenige om, hvem der meddelte leverancen: UkrMedia News skriver Keir Starmer, mens Geopolitiki og ANI skriver premierminister Andy Burnham. Noten nævner derfor ingen person. Ingen af kilderne oplyser antallet af missiler.
- Ebola, mistanke i Australien: NSW Health https://www.health.nsw.gov.au/news/Pages/20261208_00.aspx meldte 8. december, at patienten på NSW Biocontainment Centre på Westmead er testet negativ for ebola og positiv for malaria (også ABC https://www.abc.net.au/news/2026-12-08/nsw-traveller-suspected-ebola-case-returns-negative-result-nsw/107470164 ). Ingen hændelse.
- Kolera i Somalia: NaTHNaC skriver 7. december efter FN, at 42.000 mistænkte tilfælde af akut vandig diarré er meldt i 2026 med en stigning efter oversvømmelser i det sydlige Somalia. FN's egen udmelding er ikke læst, og tallet er ikke skrevet i `kolera`.
- Dengue i Peru og Panama og rabies i Thailand (NaTHNaC 7. december) er ikke taget med efter reglen om den almindelige sæson for kendte sygdomme. Tallene er kun læst hos NaTHNaC.
- `dengue-bd`: DGHS' samlede tal efter 1. december er ikke fundet.
- Sri Lankas forside https://www.dengue.health.gov.lk kunne ikke hentes direkte, og hentningsværktøjet er ikke prøvet.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.


### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nyere end DON 632 fra 4. december, som er brugt), DGHS' mæslinger (ingen meddelelse nyere end 5. december, som er brugt), WHO SEARO nummer 24 (allerede brugt), WHO WPRO nummer 1073 (se Ændret), ECDC's Public health events (to nye poster 8. december, se Ændret og Til gennemgang), UKHSA (kun rutineudgivelser), NaTHNaC (to nye poster 8. december, se Nye og Usikkert), CIDRAP og Hongkong (et udbrud af fnat på et plejehjem, ikke taget med). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden PAHO's liste over epidemiologiske udgivelser https://www.paho.org/en/documents/topics/epidemic-intelligence (situationsrapport 17 om mæslinger 7. december er ny), WHO AFRO's liste over ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 er fortsat nyeste), Indianas sundhedsministeriums mæslingeside og https://globus.nicco.dk/konflikter.json (genereret 8. december kl. 16.23 dansk tid).

**Ændret**
- `maesling-am`: PAHO's regionale situationsrapport 17 https://www.paho.org/sites/default/files/2026/12/pahomeaslessitrep17eng.pdf opgør 60.752 bekræftede tilfælde og 90 dødsfald i 17 lande og territorier fra 4. januar til 28. november: Guatemala 34.949, Mexico 14.167, USA 6.943, Peru 3.232 og Canada 1.128. I uge 45 og 46 kom 963 nye tilfælde, heraf 780 i USA, og seks nye dødsfald, alle i USA. Nyt punkt i forløbet og i grafen, landetallene i `extra` er skiftet til rapport 17, og rapporten står først i `src`. Situationsrapport 16 fra 20. november blev ikke brugt af tidligere kørsler.
- `h9n2-cn`: WHO WPRO nummer 1072 https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261127.pdf og nummer 1073 https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261204.pdf melder hver et nyt tilfælde hos et barn, i Zhejiang (symptomdebut 3. november) og i Guangdong (symptomdebut 15. november). 193 tilfælde siden 2015, heraf 190 i Kina, og 2 dødsfald. To nye punkter, nye tal i `cases` og `extra`. ECDC https://www.ecdc.europa.eu/en/public-health-events/2019-eip-00007/2026-12-08 skriver det samme om Guangdong. Begge udgaver er læst med pdftotext. Tidligere kørsler skrev, at nummer 1072 og 1073 var brugt, men tilfældene stod ikke i hændelsen. `live` står fortsat som `false`, som før.
- `maesling-us`: Indianas sundhedsministerium meldte 4. december delstatens første mæslingeassocierede dødsfald i det igangværende udbrud, medfødte mæslinger hos en beboer i DeKalb County (gengivet af Indiana Capital Chronicle https://indianacapitalchronicle.com/2026/12/04/indiana-reports-first-measles-death-in-years/ , mærket `, medie`). Seneca Countys sundhedsmyndighed meldte samme dag New Yorks andet mæslingeassocierede dødsfald, et uvaccineret barn, og 159 bekræftede tilfælde i countyet siden sommer (WAMC https://wamc.org/2026-12-04/seneca-county-child-with-measles-dies , `, medie`). To nye punkter. Indianas sundhedsministerium https://www.in.gov/health/idepd/diseases-and-conditions-resource-page/measles/ har 370 kendte tilfælde i delstaten pr. 7. december, skrevet i `extra`. US CDC's tal pr. 3. december står uændret, fordi næste opdatering ikke er ude.

**Nye**
- `nipah-in`: mistanke om Nipah i distriktet Jagtial i Telangana, Indien. Telanganas sundhedsdirektorat udsendte 6. december et råd om forebyggelse efter sygdomstilfælde i landsbyerne Atmakur og Raikal hos personer, der havde drukket palmesaft, og den indiske regering har sendt et nationalt udrykningshold (Telangana Today https://telanganatoday.com/telangana-on-high-alert-after-nipah-case-centre-deploys-outbreak-response-team og The South First https://thesouthfirst.com/telangana/telangana-issues-nipah-virus-advisory-in-jagtial-after-illnesses-linked-to-palm-toddy-consumption , begge `, medie`). NaTHNaC https://travelhealthpro.org.uk/rss-outbreaks.php skriver 8. december, at Nipah er meldt i Telangana pr. 2. december. Trinnet er `mistanke`, fordi ingen myndigheds egen meddelelse med laboratoriebekræftelse er fundet, og `gap` siger det.

**Urørt**
- 61 hændelser uden nyt i kilderne. WHO AFRO's ugebulletin for uge 41 er fortsat den nyeste, så `difteri-ng` (75 dage), `difteri-afro`, `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (32 dage) står åbne efter undtagelsen i reglen om `live`, som i morges.
- Kontrollen gav ingen advarsel om tal i `cases` uden opgørelsesdato i denne kørsel, så vagtplanens punkt om tre sådanne hændelser havde intet at tage fat på.

**Mediesporet**
- Afvist `AE-SD`: artiklerne handler om Human Rights Watchs rapport om, at De Forenede Arabiske Emirater har trænet colombianske lejesoldater til at kæmpe for RSF-militsen i Sudan, og om Emiraternes udtræden af Quad-gruppen, ikke om kampe mellem Emiraternes og Sudans styrker (Al Jazeera https://www.aljazeera.com/news/2026/12/7/hrw-accuses-uae-of-training-colombian-fighters-in-sudan-what-we-know , NPR https://www.npr.org/2026/12/08/nx-s1-6068163/uae-trained-colombian-mercenaries-to-fight-sudans-rsf-militia-report-finds ).
- `SY-YE` står fortsat som afventer og venter på ejerens afgørelse i GENNEMGANG.md. Ingen nye artikler efter 6. december.

**Usikkert**
- `maesling-us`: Indianas og Seneca Countys egne meddelelser om dødsfaldene er ikke fundet, så kilderne er medier, der gengiver dem. Indiana Capital Chronicle afviser direkte opslag (403) og er læst med hentningsværktøjet. Capital Chronicle skriver "beboer", Good Morning America "spædbarn", så punktet nævner ikke alderen.
- Kolera i Mozambique: NaTHNaC skriver 8. december 8.479 mistænkte tilfælde og 81 dødsfald i ni provinser i 2026 pr. 22. november. Mozambiques egen opgørelse er ikke læst, og tallet er ikke skrevet i `kolera`.
- Africa CDC's ugerapport er ikke fundet ved søgning i kørslen.
- `dengue-bd`: DGHS' dashboard svarer fortsat 404.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: meningokoksygdom i Usbekistan (ECDC 8. december, ikke taget med) og `nipah-in` (oprettet som mistanke på medier og NaTHNaC).

## 7. december 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nyere end DON 632 fra 4. december, som er brugt), DGHS' mæslinger (ingen meddelelse nyere end 5. december, som er brugt), WHO SEARO nummer 24 (allerede brugt), WHO WPRO nummer 1073 fra 4. december https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261204.pdf (ingen nye humane tilfælde af fugleinfluenza 27. november til 3. december), ECDC's Public health events (intet efter 4. december, som er brugt), UKHSA (kun rutineudgivelser), NaTHNaC (intet nyere end 3. december), CIDRAP (ingen ny hændelse) og Hongkong (intet om smitte). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden insp.cd's medieliste https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=4&_fields=date,source_url (situationsrapport 204 er fortsat nyeste og brugt), ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (opdateret 4. december med tal pr. 2. december, ældre end INSP's rapport 204), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (intet nyt efter salmonellaudbruddet), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt), The Daily Star https://www.thedailystar.net/news/bangladesh/news/dengue-cases-fall-threat-persists-4352981 (DGHS: mindst 2 dødsfald og 2.574 indlagte med dengue 1. til 3. december, men intet samlet tal for året), søgning efter nyt fra WHO, WHO AFRO, WHO EMRO og PAHO (intet nyt efter 4. december) og https://globus.nicco.dk/konflikter.json (genereret 7. december kl. 04.24 dansk tid).

**Ændret**
- Ingen hændelser. Kun `DATA_DATO` og `DATA_TID`.

**Nye**
- Ingen.

**Urørt**
- 63 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-ng` og `ebola-gb` (17), `kolera`, `kolera-ye` og `mpox` (13), `polio-sy`, `difteri-afro` og `mpox-mo` (14), `chik-ch` og `maesling-am` (20), `cre-eu` og `malaria-pa` (19), `gul-feber-ve` (18), `dengue-fl` og `hanta-ar` (16), `h5n1-us` og `salmonella-eu` (12), `chik-am` og `gul-feber-ss` (11): ingen af de samlede kilder nævner dem med nyt.
- `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (31) står åbne efter undtagelsen i reglen om `live`: WHO's seneste rapport, DON 624, kalder smitten i WHO's afrikanske region fortsat. Se Usikkert.
- `difteri-ng` (74) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet.

**Mediesporet**
- Afvist `PK-ZA`: artiklerne handler om angrebet fra militante på mineprojektet Reko Diq i Balochistan, hvor to sydafrikanske ansatte var blandt de dræbte. Sydafrika er kun nævnt, fordi borgere fra landet var blandt ofrene (Deutsche Welle https://www.dw.com/en/car-bomb-used-in-militant-attack-on-pakistani-mine-officials-say/a-80152476 , Punch https://punchng.com/nigeria-condemns-killing-of-south-africans-in-pakistan/ , The Kathmandu Post efter Reuters https://kathmandupost.com/world/2026/12/06/australian-south-african-nationals-among-eight-killed-in-pakistan-s-barrick-s-gold-mine-attack ).
- Afvist `AU-PK` (kom til i konflikter.json genereret kl. 05.27, efter kørslens første commit): samme angreb på Reko Diq, hvor en australsk ansat var blandt de dræbte. Australien er kun nævnt, fordi en borger fra landet var blandt ofrene (Anadolu https://aa.com.tr/en/world/australian-premier-albanese-unequivocally-condemns-pakistan-mine-attack-that-killed-9/4149371 , Deutsche Welle https://www.dw.com/en/car-bomb-used-in-militant-attack-on-pakistani-mine-officials-say/a-80152476 ).
- `SY-YE` står fortsat som afventer og venter på ejerens afgørelse i GENNEMGANG.md. Ingen nye artikler efter 6. december. Intet godkendt (7 bekræftede og 101 mistanker).

**Usikkert**
- `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh`: DON 624 fra 6. november er nu 31 dage gammel og er den eneste kilde, der holder hændelserne åbne. Ingen nyere rapport om gul feber i Burkina Faso, Elfenbenskysten eller Ghana er fundet. Hændelserne står, som forrige kørsler besluttede.
- `dengue-bd`: DGHS' samlede tal efter 1. december er ikke fundet hos The Daily Star eller The Business Standard. `cases` står pr. 1. december.
- Ebola, mistanke i Australien: NSW Health tester en mand fra Mid North Coast, der har arbejdet i DR Congo og fik feber efter hjemkomsten. Han er isoleret og overføres til NSW Biocontainment Centre på Westmead Hospital, husstandens kontakter følges, og svaret ventes mandag aften australsk tid (ABC https://www.abc.net.au/news/2026-12-07/traveller-tested-for-ebola/107468576 , Al Jazeera https://www.aljazeera.com/news/2026/12/6/traveller-returning-from-drc-tested-for-possible-ebola-in-australia ). NSW Health kalder risikoen for befolkningen ubetydelig. Ikke oprettet som hændelse, fordi testsvaret ventes inden for få timer, og tidligere mistænkte tilfælde, der blev testet negative, ikke er taget med. Kl. 17.20-kørslen bør se efter svaret og oprette hændelsen, hvis tilfældet er bekræftet.
- Sri Lankas forside https://www.dengue.health.gov.lk kunne ikke hentes direkte. Hentningsværktøjet er ikke prøvet, fordi det ikke er tilgængeligt i den planlagte kørsel.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nyere end DON 632 fra 4. december, som er brugt), DGHS' mæslinger (ingen meddelelse nyere end 5. december, som er brugt; dagens tal var ikke ude), WHO SEARO nummer 24 og WHO WPRO nummer 1073 (allerede brugt), ECDC's Public health events (tre nye poster 7. december: kolera i Den Dominikanske Republik, se Nye, botulisme efter behandling med botulinumtoksin i Grækenland, se Usikkert, og oversigten over luftvejsvirus), UKHSA (kun rutineudgivelser), NaTHNaC (intet nyere end 3. december) og Hongkong (intet om smitte). Delene `dengue` (404) og `lk` fejlede. Desuden PAHO's liste over alarmer og opdateringer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 4. december), WHO AFRO's side over ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 er fortsat den nyeste), søgning efter Africa CDC's ugentlige rapport (intet nyere fundet), US CDC's Health Alert Network (HAN 00534 fra 4. december, se Ændret), NSW Healths liste over pressemeddelelser https://www.health.nsw.gov.au/news/Pages/default.aspx (se Usikkert), søgning efter nyt om gul feber i Ghana, Elfenbenskysten og Burkina Faso (se Til gennemgang) og https://globus.nicco.dk/konflikter.json (genereret 7. december kl. 16.23 dansk tid).

**Ændret**
- `maesling-us`: nyt punkt 4. december. US CDC har udsendt sundhedsadvarslen HAN 00534 https://www.cdc.gov/han/php/notices/han00534.html om fortsat smitte med mæslinger: et stort udbrud i flere stater, der begyndte i april 2026, er fortsat i gang i 24 stater, og 2026 har det højeste antal tilfælde i 35 år. Tallene i advarslen (6.943 bekræftede tilfælde pr. 3. december, 43 udbrud) er de samme, som allerede står. Adressen er tilføjet `src`. Siden afviser direkte opslag med 403 og er læst med hentningsværktøjet.

**Nye**
- `kolera-do`: ECDC https://www.ecdc.europa.eu/en/public-health-events/2026-fwd-00122/2026-12-07 skriver, at Den Dominikanske Republik 3. december meldte ét bekræftet tilfælde af kolera i provinsen La Altagracia, landets første siden 2023, og at 23 mistænkte tilfælde er meldt i 2026 pr. uge 46. Ingen sekundære tilfælde er fundet, og ECDC vurderer risikoen for rejsende fra EU og EØS som lav. Trin `udbrud`, prikken ved Higüey i La Altagracia, som er tæt på turistområdet Punta Cana.

**Urørt**
- 62 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-ng` og `ebola-gb` (17), `kolera`, `kolera-ye` og `mpox` (13), `polio-sy`, `difteri-afro` og `mpox-mo` (14), `chik-ch` og `maesling-am` (20), `cre-eu` og `malaria-pa` (19), `gul-feber-ve` (18), `dengue-fl` og `hanta-ar` (16), `h5n1-us` og `salmonella-eu` (12), `chik-am` og `gul-feber-ss` (11): ingen af de samlede kilder nævner dem med nyt.
- `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (31) står åbne efter undtagelsen i reglen om `live`, fordi WHO's seneste rapport, DON 624, kalder smitten i WHO's afrikanske region fortsat. Se Til gennemgang.
- `difteri-ng` (74) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet.

**Mediesporet**
- Afvist `IN-PK`: artiklerne handler om angrebet fra militante på mineprojektet Reko Diq i Balochistan, som Pakistans regering beskylder Indiens efterretningstjeneste for at stå bag. Der er ingen rapporterede kampe mellem de to landes styrker, og ophavet er ikke uafhængigt bekræftet (BBC https://www.bbc.co.uk/news/articles/c60rkxvdvp54o , Al Jazeera https://www.aljazeera.com/news-analysis/2026/12/7/pakistans-balochistan-dilemma-shown-up-by-mine-bomb-attack ).
- `SY-YE` står fortsat som afventer og venter på ejerens afgørelse i GENNEMGANG.md. Intet godkendt.

**Usikkert**
- Ebola, mistanke i Australien: NSW Health har 7. december lagt pressemeddelelsen "Possible Ebola case" ud https://www.health.nsw.gov.au/news/Pages/default.aspx , men intet testsvar er fundet hos NSW Health eller i medierne ved denne kørsel (ABC https://www.abc.net.au/news/2026-12-07/traveller-tested-for-ebola/107468576 , newsGP https://www1.racgp.org.au/newsgp/clinical/nsw-man-tested-for-ebola ). Ikke oprettet. Næste kørsel bør se efter svaret.
- Botulisme i Grækenland: ECDC https://www.ecdc.europa.eu/en/public-health-events/2026-fwd-00119/2026-12-07 melder tre sandsynlige tilfælde af botulisme efter behandling med botulinumtoksin type A i november, fra produkter fra samme firma. Ikke taget med, fordi forgiftninger uden for Danmark kun tages med efter en alarm fra WHO. ECDC nævner i baggrunden seks mistænkte danske tilfælde i 2026, som svarer til `botulisme-dk`. Ingen ændring.
- `kolera-do`: at patienten er immunsvækket efter en nyretransplantation, har ECDC fra medier, der citerer sundhedsmyndighederne. Det står derfor i `gap`, ikke som fakta.
- `dengue-bd` og Sri Lankas dagstal: ikke hentet i denne kørsel (hører til kl. 05.20).
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk, og Actions-kørslerne kan ikke læses. Udrulningen følges ved at se, om `DATA_TID` er ændret på https://globus.nicco.dk.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `gul-feber-gh`, Ghana Health Service sagde 2. november, at udbruddet var bragt under kontrol.

## 6. december 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nyere end DON 632 fra 4. december, som er brugt), DGHS' mæslinger (ingen meddelelse nyere end 5. december, som er brugt), WHO SEARO nummer 24 og WHO WPRO nummer 1072 (allerede brugt), ECDC's Public health events (intet efter 4. december, som er brugt), UKHSA (ingen udbrud; ugeoversigten over udbrud under overvågning er fortsat uge 48), NaTHNaC (intet nyere end 3. december), CIDRAP (WHO's nye variant PJ.2.1, se Usikkert; ingen ny hændelse) og Hongkong (intet om smitte). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (redigeret 4. december, se Nye), DK-VET's nyheder https://dkvet.dk/nyheder/ (gav ingen nyhedsliste ved direkte opslag), WHO DON 624 om gul feber https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON624 (se Urørt), WHO's risikovurdering af PJ.2.1 https://cdn.who.int/media/docs/default-source/documents/epp/tracking-sars-cov-2/19112026_pj.2.1_initial_risk_evaluation.pdf , søgning efter ECDC's månedsopdatering om mæslinger (intet efter 6. november; siden https://www.ecdc.europa.eu/en/public-health-events/2011-eip-00003 svarede 429), The Daily Stars og The Business Standards sundhedssider (nyeste denguetal er fra før 1. december, som er brugt), søgning efter WHO EMRO's nyheder (intet om udbrud) og https://globus.nicco.dk/konflikter.json (genereret 6. december kl. 05.23 dansk tid).

**Ændret**
- `maesling-bg`: `live` sat til `false` med et punkt dateret 6. december. ECDC's seneste månedsopdatering er fra 6. november https://www.ecdc.europa.eu/en/public-health-events/2011-eip-00003/2026-11-06 , og søgningen fandt intet nyere. Det følger planen fra kørslerne 4. og 5. december og reglen om en måned uden nyt.

**Nye**
- `salmonella-st19-dk`: Statens Serum Institut https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud/2026_-udbrud-med-salmonella-typhimurium (redigeret 4. december) har registreret 12 tilfælde af samme type Salmonella Typhimurium ST19 mellem 26. oktober og 17. november, 6 mænd og 6 kvinder mellem 8 og 82 år, bosat i hele landet. SSI, Fødevarestyrelsen og DTU Fødevareinstituttet efterforsker, og smittekilden er ikke fundet. Trin `udbrud`, prikken midt i landet.

**Urørt**
- 61 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-ke`, `ebola-ng` og `ebola-gb` (16), `kolera`, `kolera-ye` og `mpox` (12), `polio-sy`, `difteri-afro` og `mpox-mo` (13), `chik-ch` og `maesling-am` (19), `cre-eu` og `malaria-pa` (18), `gul-feber-ve` (17), `dengue-fl` og `hanta-ar` (15), `h5n1-us` og `salmonella-eu` (11), `chik-am` og `gul-feber-ss` (10): ingen af de samlede kilder nævner dem med nyt.
- `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (30) står åbne efter undtagelsen i reglen om `live`: WHO's seneste rapport, DON 624, skriver, at smitten med gul feber fortsætter i WHO's afrikanske region med den seneste aktivitet i Vestafrika, og at fortsat smitte og nye tilfælde er sandsynlige. Søgning efter nyere tal gav intet.
- `difteri-ng` (73) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet.

**Mediesporet**
- Afvist `IR-JO`: artiklerne handler om et amerikansk F-16-fly, der styrtede ned ved Hormuzstrædet. Jordan er kun nævnt, fordi et iransk angreb på en base i Jordan i september beskadigede amerikanske fly (Al Jazeera https://www.aljazeera.com/news/2026/12/5/as-f-16-downed-near-hormuz-how-many-us-aircraft-impacted-in-iran-war , Arab News https://www.arabnews.com/middle-east/f-16-fighter-jet-goes-down-over-the-strait-of-hormuz-and-a-drone-boat-helps-rescue-the-pilot-3015288 ).
- Afvist `AU-US`: artiklerne handler om et hundeangreb i Virginia, en australsk drabssag og et aktieopkøb (The Independent https://www.independent.co.uk/news/world/americas/virginia-dog-attack-cane-corso-b3097317.html , ABC https://www.abc.net.au/news/2026-12-05/mark-of-a-murderer-colleen-egan-andrew-mallard-simon-rochford/107405638 , The Sydney Morning Herald https://www.smh.com.au/business/companies/us-fund-raids-shares-of-australian-gas-giant-santos-20261202-p61iy9.html ). Afgjort på overskrifter og adresser.
- `SY-YE` står som afventer, se Usikkert og Til gennemgang. Intet godkendt (7 bekræftede og 99 mistanker).

**Usikkert**
- `SY-YE`: fire syriske officerer blev dræbt 3. december på en flådebase i Saudi-Arabien. Syrien og Saudi-Arabien kalder det officielt en ulykke under en fælles øvelse, mens syriske embedsmænd over for Reuters og en Houthi-rådgiver over for AFP siger, at det var et Houthi-missilangreb (BBC https://www.bbc.co.uk/news/articles/cmwy8161dg59o ). Financial Times og The New York Times kunne ikke læses. Ophavet er officielt omstridt, og oplysningen kommer gennem nyhedsbureauer, så parret er hverken godkendt eller afvist.
- Covid-19, variant PJ.2.1: WHO vurderer den ekstra risiko som lav. Ikke taget med, se Til gennemgang.
- Sri Lankas forside https://www.dengue.health.gov.lk kunne hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (forespørgslen om tilladelse blev ikke besvaret). `dengue-asien` har fortsat Sri Lankas tal pr. 30. oktober i `cases`.
- `dengue-bd`: DGHS' dagstal efter 1. december er ikke fundet hos The Business Standard eller The Daily Star. `cases` står pr. 1. december.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen, og Actions-kørslerne kan ikke læses. Udrulningen følges ved at se, om `DATA_TID` er ændret på https://globus.nicco.dk.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `SY-YE` (godkend eller afvis), `salmonella-st19-dk` (skal lokale fødevarebårne udbrud med), `maesling-bg` (lukket efter en måned uden nyt) og covid-varianten PJ.2.1.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nyere end DON 632 fra 4. december), DGHS' mæslinger (ingen meddelelse nyere end 5. december, som er brugt; hentet igen kl. 17.24), WHO SEARO nummer 24 og WHO WPRO nummer 1072 (allerede brugt), ECDC's Public health events (intet efter 4. december), UKHSA (ingen udbrud), NaTHNaC (intet nyere end 3. december), CIDRAP (ingen ny hændelse) og Hongkong (intet om smitte). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden insp.cd's medieliste https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=4&_fields=date,source_url (situationsrapport 203 og 204 er nye, se Ændret), WHO's ugentlige situationsrapport for Kenya, uge 48 https://www.afro.who.int/sites/default/files/2026-12/Week%2048%20Situation%20Report.pdf (se Ændret), WHO AFRO's side over ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 er fortsat den nyeste), PAHO's liste over alarmer og opdateringer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter arenavirus 4. december), søgning efter Africa CDC's ugentlige rapport (intet nyere fundet), US CDC's mæslingeside (svarer 403 ved direkte opslag; opdateres om onsdagen, og tallet pr. 3. december er brugt) og https://globus.nicco.dk/konflikter.json (genereret 6. december kl. 16.23 dansk tid).

**Ændret**
- `ebola-drc`: INSP's situationsrapport 203 https://insp.cd/wp-content/uploads/2026/12/SitRep_N203_03-12-2026_corrige.pdf opgør 12.617 bekræftede tilfælde og 6.258 bekræftede dødsfald pr. 3. december (67 nye tilfælde og 49 dødsfald på et døgn), og situationsrapport 204 https://insp.cd/wp-content/uploads/2026/12/SitRep_N204_04-12-2026_corrige_VF.pdf opgør 12.668 og 6.289 pr. 4. december (51 nye tilfælde og 31 dødsfald, heraf 20 i lokalsamfundet; 33 i Nordkivu, 15 i Ituri og 3 i Haut-Uélé). Ingen nye sundhedszoner, fortsat 69 af 178 i otte provinser. Tallene er læst i PDF'erne både som tekst og som billede af forsiden. To nye punkter i forløbet og i talserien, `cases` og `extra` opdateret, og i `src` er situationsrapport 202 erstattet af 204. Punktet 2. december bærer selv rapport 202.
- `ebola-ke`: WHO's situationsrapport for Kenya, uge 48: fortsat 9 bekræftede tilfælde, 2 dødsfald og 7 raske pr. 29. november, intet nyt tilfælde siden 19. oktober, og alle 118 kontakter i Kenya har afsluttet opfølgningen. Nedtællingen på 42 dage var på dag 19 den 30. november. Nyt punkt, `cases` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 61 hændelser uden nyt i kilderne.
- `difteri-ng` (73) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste.

**Mediesporet**
- Afvist `CA-PK`: artiklerne handler om baluchiske separatisters angreb på Barricks mineprojekt Reko Diq i Balochistan, hvor otte gidsler blev dræbt. Canada er kun nævnt som mineselskabets hjemland (Deutsche Welle https://www.dw.com/en/pakistan-3-foreign-nationals-among-8-killed-in-mine-attack/a-80147501 , NPR/Associated Press https://www.npr.org/2026/12/06/g-s1-157719/canadas-barrick-suspends-pakistan-mining-operations-after-militants-kill-8 , CBC https://www.cbc.ca/news/world/pakistan-balochistan-mine-attack-barrick-9.7449456 ).
- Afvist `EG-SD` på ny (det tidligere afslag fra 13. oktober var udløbet): artiklerne handler om kampene i Blue Nile mellem Sudans hær og RSF med SPLM-N, og Egypten nævnes ikke (Radio Dabanga https://www.dabangasudan.org/en/all-news/article/sudan-war-escalates-in-blue-nile-at-least-18-civilians-killed-in-latest-drone-strikes , Anadolu https://aa.com.tr/en/africa/-sudan-says-army-forces-repel-rsf-attack-in-blue-nile/4144244 ; The National https://www.thenationalnews.com/news/mena/2026/12/06/fighting-in-sudans-blue-nile-region-displaces-50000-families/ gav kun sidens ramme).
- `SY-YE` står fortsat som afventer og venter på ejerens afgørelse i GENNEMGANG.md. Den eneste nye artikel (Arab News 6. december) handler om anholdelser for en massakre i Quneitra i 2013. Intet godkendt (7 bekræftede og 103 mistanker).

**Kvalitet**
- Kontrollen viser ingen tal i `cases` uden opgørelsesdato og ingen ændrede gamle punkter. Eneste advarsel er `difteri-ng`, se Urørt. Koordinaterne for de to ændrede hændelser er uændrede.

**Usikkert**
- `ebola-drc`: tekstlaget i situationsrapport 203 har to tal for patienter i isolation, 1.117 og 1.197, mens billedet af siden kun viser 1.117. Tallet er ikke skrevet.
- `ebola-ke`: WHO skriver, at nedtællingen begyndte 12. november, mens punkterne 11. og 20. november knytter den til 11. november. Se Til gennemgang.
- Actions-kørslerne kan fortsat ikke læses (nicco-dk/globus-nicco-dk er ikke givet til kørslen), så udrulningen følges ved at se, om `DATA_TID` er ændret på https://globus.nicco.dk.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `ebola-ke`, dato for nedtællingens start.

## 5. december 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ny DON 632 4. december, se Ændret), DGHS' mæslinger (ingen meddelelse nyere end 3. december, som er brugt), WHO SEARO nummer 24 (allerede brugt; nummer 25 svarer 404), WHO WPRO nummer 1072 (allerede brugt; udgaven 4. december svarer 404), ECDC's Public health events (ugerapporterne om dengue, chikungunya og West Nile 4. december, se Ændret; ebola og H9N2 3. december er læst af forrige kørsel), UKHSA (ingen udbrud), NaTHNaC (intet nyere end 3. december), CIDRAP (ingen ny hændelse) og Hongkong (dengue og chikungunya 4. december: tre importerede denguetilfælde, ingen hændelse; mpox 4. december er brugt). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden WHO DON 632 https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON632 , insp.cd's medieliste https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=4&_fields=date,source_url (situationsrapport 202 er fortsat nyeste), Robert Koch Instituts Epidemiologisches Bulletin 49 https://www.rki.de/DE/Aktuelles/Publikationen/Epidemiologisches-Bulletin/2026/49_26.pdf?__blob=publicationFile&v=1 (se Ændret), GPEI's Polio This Week pr. 2. december https://polioeradication.org/about-polio/polio-this-week/ (se Ændret), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (intet nyt), DK-VET's nyheder https://dkvet.dk/nyheder/ (dværgbændelorm hos ræve på Rømø og i Midtjylland, en kendt parasit hos dyr uden humane tilfælde nævnt, ingen hændelse), The Business Standards sundhedsside https://www.tbsnews.net/bangladesh/health (nyeste denguetal er 1. december, som er brugt), søgning efter ECDC's månedsopdatering om mæslinger og WHO EMRO's nyheder (intet nyt fundet) og https://globus.nicco.dk/konflikter.json (genereret 5. december kl. 04.23 dansk tid).

**Ændret**
- `ebola-drc`: WHO DON 632 4. december https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON632 : samme tal som INSP pr. 2. december (12.550 bekræftede tilfælde og 6.209 dødsfald), 937 nye tilfælde og 531 dødsfald siden DON 630, aktiv smitte i 44 af 69 sundhedszoner, Kiribizi i Nordkivu ramt for første gang siden DON 630, kontaktopfølgning 81 procent. Risikoen fortsat meget høj i DR Congo og høj for Kenya og Nigeria. Nyt punkt og ny kilde i `src`. `cases` er ikke ændret.
- `wnv-eu`: 2.070 lokalt erhvervede tilfælde i 236 områder i 20 lande, ECDC pr. 2. december https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00019/2026-12-04 Grækenland 465 og Frankrig 216. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `dengue-eu`: ingen nye tilfælde, fortsat Italien 76 og Frankrig 8, én aktiv klynge i Italien, der ventes lukket 8. december, ECDC pr. 2. december https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00017/2026-12-04 Sidste ugerapport for sæsonen. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `chik-fr`: ingen nye tilfælde, fortsat 218 i Frankrig, nu i 31 klynger, hvoraf to aktive i Var, ECDC pr. 2. december https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00016/2026-12-04 Sidste ugerapport for sæsonen. Nyt punkt, `cases`, `extra` og `src` opdateret.
- `mpox-de`: RKI's Epidemiologisches Bulletin 49, 3. december: kvindens sekvens er meget nært beslægtet med de fire mænds, ingen nye tilfælde siden 5. november og ingen nye mistænkte tilfælde i omgangskredsen. Nyt punkt og ny kilde i `src`.
- `polio`: GPEI pr. 2. december: Pakistan 10 tilfælde af vild poliovirus type 1 i 2026 (nyt i Khyber Pakhtunkhwa, lammelse 8. november), DR Congo 103 af vaccineafledt type 2, Madagaskar 6 af vaccineafledt type 1, og vaccineafledt type 2 i miljøprøver fra Kisumu og Mombasa. Nyt punkt, `cases` og `extra` opdateret.

**Nye**
- Ingen.

**Urørt**
- 56 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-ke`, `ebola-ng` og `ebola-gb` (15): DON 632 nævner ingen nye tilfælde uden for DR Congo; `kolera` og `kolera-ye` (11), `mpox` (11), `polio-sy` (12), `difteri-afro` (12), `chik-ch` og `maesling-am` (18), `cre-eu` og `malaria-pa` (17), `gul-feber-ve` (16), `dengue-fl` og `hanta-ar` (14), `h5n1-us` og `salmonella-eu` (10), `mpox-mo` (12) og `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (29): ingen af de samlede kilder nævner dem med nyt, og GPEI's oversigt har intet nyt for Syrien.
- `maesling-bg` (34): se Usikkert.
- `difteri-ng` (72) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet.

**Mediesporet**
- Ingen par med status afventer (9 bekræftede og 92 mistanker). Intet godkendt eller afvist.

**Usikkert**
- `chik-fr`: ECDC skrev 32 klynger pr. 25. november https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00016/2026-11-30 og skriver 31 pr. 2. december uden at forklare forskellen. Det gamle punkt er ikke rettet.
- `maesling-bg` (34 dage): ECDC's side for mæslinger under Public health events svarede 429, og søgningen fandt ingen månedsopdatering efter 6. november. Kørslen følger forrige kørsels beslutning: den første kørsel fra 6. december sætter `live` til `false` med et punkt, hvis ECDC stadig er tavs.
- `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (29 dage): seneste kilde er WHO DON 624 fra 6. november. Næste kørsel bør søge efter nyt og ellers lukke dem efter reglen om en måned uden nyt.
- Sri Lankas forside https://www.dengue.health.gov.lk kunne hverken hentes direkte (ingen forbindelse) eller med hentningsværktøjet (forespørgslen om tilladelse blev ikke besvaret).
- `dengue-bd`: DGHS' dagstal efter 1. december er ikke fundet hos The Business Standard eller The Daily Star. `cases` står pr. 1. december.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nyere end DON 632 fra 4. december, som morgenkørslen brugte), DGHS' mæslinger (to nye meddelelser, 4. og 5. december, se Ændret), WHO SEARO nummer 24 og WHO WPRO nummer 1072 (allerede brugt), ECDC's Public health events (intet efter 4. december, som er brugt), UKHSA (ingen udbrud), NaTHNaC (intet nyere end 3. december), CIDRAP (ECDC's opsummering af de fem humane H5N1-tilfælde i Washington og Oregon, som står i `h5n1-wa`; Wisconsins dødsfald, som står i `maesling-us`) og Hongkong (intet nyt efter 4. december). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (opdateret 4. december, se Ændret), PAHO's liste over alarmer og opdateringer https://www.paho.org/en/epidemiological-alerts-and-updates (ny opdatering om arenavirus 4. december, se Til gennemgang), WHO AFRO's side over ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 er fortsat den nyeste), søgning efter Africa CDC's ugentlige rapport (intet nyere fundet) og https://globus.nicco.dk/konflikter.json (genereret 5. december kl. 16.23 dansk tid).

**Ændret**
- `maesling-bd`: DGHS' meddelelser 4. december https://dghs.gov.bd/pages/press-releases/6b140ebf9d4612de64d454cd og 5. december https://dghs.gov.bd/pages/press-releases/6b140f383d4bbba323edbe57 : 272.108 mistænkte og 27.128 bekræftede tilfælde, 1.308 dødsfald blandt mistænkte og 106 blandt bekræftede tilfælde pr. 5. december. Døgnet til 4. december gav 1.094 nye mistænkte, 53 nye bekræftede og 2 dødsfald blandt mistænkte, døgnet til 5. december 867 nye mistænkte, 53 nye bekræftede og 5 dødsfald blandt mistænkte. Tallene er læst i PDF-bilagene både som tekst og som billede, og de bekræftede i alt stemmer med divisionstabellerne. To nye punkter i forløbet og i talserien, `cases`, `extra` (dødsfald, indlagte og udskrevne) og `src` opdateret.
- `maesling-us`: US CDC opgør 6.943 bekræftede tilfælde i 2026 pr. 3. december, heraf 6.924 meldt af 47 jurisdiktioner og 19 hos internationale besøgende. 43 udbrud, og 95 procent af tilfældene (6.613 af 6.943) hører til et udbrud. Tabellen over dødsfald har fortsat 12 i 2026. Siden er læst to gange uafhængigt med hentningsværktøjet. Nyt punkt i forløbet og i talserien, `cases`, `extra` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 54 hændelser uden nyt i kilderne.
- `difteri-ng` (72) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste.
- `maesling-bg` (34) og `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (29): ingen nyt fundet. Kørslen følger morgenkørslens plan og lader dem stå til kørslerne 6. december.

**Mediesporet**
- `EG-SA` afvist på ny (dato 5. december): Egypten er kun nævnt, fordi to egyptiske indbyggere blev såret af nedfaldne dele fra et nedskudt Houthi-krydsermissil over Riyadh 3. december. Læst: https://www.naharnet.com/stories/en/324183-saudi-agency-says-4-injured-by-debris-from-downed-houthi-missile og https://www.al-monitor.com/originals/2026/12/attack-hits-centre-saudi-capital-first-time-houthi-war (desuden Anadolu og Geo News med samme oplysning). Intet godkendt. 9 bekræftede og 97 mistanker står uændret.

**Kvalitet**
- Koordinaterne er tjekket maskinelt for de 33 hændelser med steder i `nodes`: ingen ligger mere end 3 grader fra et af sine steder, og intet tyder på byttet længde- og breddegrad. Kontrollen viser ingen tal i `cases` uden opgørelsesdato. Ingen gamle punkter er ændret.

**Usikkert**
- PAHO's opdatering om arenavirus kunne ikke læses med hentningsværktøjet (forespørgslen om tilladelse blev ikke besvaret), men siden og PDF'en kunne hentes direkte.
- Actions-kørslerne kan fortsat ikke læses (nicco-dk/globus-nicco-dk er ikke givet til kørslen), så udrulningen følges ved at se, om `DATA_TID` er ændret på https://globus.nicco.dk.

**Til gennemgang**
- Nyt i GENNEMGANG.md: Chapare-feber i Bolivia har nu en myndighedskilde i PAHO's opdatering 4. december. Hændelsen er ikke oprettet.

## 4. december 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (delen `who` fejlede med tidsudløb, se Usikkert), DGHS' mæslinger (ingen meddelelse nyere end 3. december, som er brugt), WHO SEARO nummer 24 og WHO WPRO nummer 1072 (allerede brugt; nummer 25 og udgaven 4. december findes ikke endnu), ECDC's Public health events (intet efter 2. december, som er brugt), UKHSA (rekordmange diagnoser af hepatitis B i 2025 og den opdaterede ugeoversigt for uge 48, som er brugt), NaTHNaC (3. december mpox i Tyskland, som står i datasættet), CIDRAP (ingen ny hændelse) og Hongkong (mpox 3. december er brugt; et barn med alvorlig influenza er død, ingen hændelse). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden WHO DON 631 https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON631 (ny, se Til gennemgang), Robert Koch Instituts Epidemiologisches Bulletin 48 https://www.rki.de/DE/Aktuelles/Publikationen/Epidemiologisches-Bulletin/2026/48_26.pdf?__blob=publicationFile&v=3 (se Ændret), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 3. november, intet nyt), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt efter fugleinfluenza i sæler), ECDC's månedsrapport om mæslinger og røde hunde https://measles-rubella-monthly.ecdc.europa.eu/ (data til og med september, ældre end datasættet), søgning efter RIVM's nyheder (intet om udbrud), WHO Kenyas situationsrapport for uge 47 (allerede læst), PAHO's mæslingerapport nummer 15 (ældre end datasættet), søgning efter WHO's mpox-situationsrapport (nummer 69 er brugt), søgning efter gul feber i Vestafrika, søgninger efter DGHS' dengue for 2. og 3. december hos The Business Standard og The Daily Star, og https://globus.nicco.dk/konflikter.json (genereret 4. december kl. 04.23 dansk tid).

**Ændret**
- `mpox-de`: Robert Koch Institut, Epidemiologisches Bulletin 48, 26. november: tre af de fem er raske pr. 20. november, ingen flere tilfælde af klade Ia meldt siden 5. november, og RKI kalder den heteroseksuelle smittesammenhæng usædvanlig. Nyt punkt dateret 26. november og ny kilde i `src`.

**Nye**
- Ingen.

**Urørt**
- 61 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-ke` (14) uden nyt i WHO Kenyas situationsrapport for uge 47; `ebola-ng` og `ebola-gb` (14), `dengue-fl` (13), `gul-feber-ve` (15), `cre-eu` og `malaria-pa` (16), `chik-ch` og `maesling-am` (17), `mpox-mo`, `polio-sy` og `difteri-afro` (11), `kolera` og `mpox` (10) og `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (28): ingen af de samlede kilder nævner dem, og søgningerne gav intet nyere end datasættet.
- `maesling-bg` (33): se Usikkert.
- `difteri-ng` (71) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet.

**Mediesporet**
- Afvist `FR-SY`: artiklerne handler om, at Libanon har udleveret en tidligere syrisk general til Frankrig, sigtet for de kemiske angreb i 2013 (France 24 https://www.france24.com/en/france/20261203-france-holds-former-assad-adviser-for-war-crimes-over-2013-syria-chemical-attacks , Le Monde https://www.lemonde.fr/en/international/article/2026/12/03/syrian-ex-general-accused-of-crimes-against-humanity-for-chemical-attacks-detained-in-france_6793888_4.html , Al Jazeera https://www.aljazeera.com/news/2026/12/2/lebanon-extradites-syrian-general-to-france-over-2013-chemical-attacks ). En retssag, ikke kampe.
- Afvist `GB-UA`: artiklerne handler om russiske angreb på Ukraine, hvor den britiske ambassadørbolig i Kyiv blev beskadiget (Los Angeles Times https://www.latimes.com/world-nation/story/2026-12-02/russian-attacks-in-cities-of-kyiv-kharkiv-kill-total-of-14-people-ukrainian-officials-say , The Guardian https://www.theguardian.com/world/2026/dec/03/ukraine-war-briefing-third-tanker-of-russian-diesel-allowed-under-trump-deal-shifts-away-from-us , Associated Press). Storbritannien og Ukraine er ikke parter mod hinanden.
- Afvist `AL-RU`: artiklerne handler om Polens ønske om at skyde russiske missiler ned over Ukraine og Rubios advarsel på NATO-mødet (Los Angeles Times https://www.latimes.com/world-nation/story/2026-12-02/rubio-warns-against-widening-ukraine-war-as-poland-seeks-missile-shootdowns-at-nato , The Independent https://www.independent.co.uk/news/world/europe/poland-nato-russian-missiles-rubio-b3096071.html , BBC https://www.bbc.com/news/articles/cqe85n2mmkg3o ). Ingen kampe mellem Albaniens og Ruslands styrker.
- Alle tre er afgjort på overskrifter og adresser, som entydigt handler om andet end kampe. Intet godkendt (9 bekræftede og 94 mistanker).

**Usikkert**
- WHO's dataudtræk over DON svarede ikke (tidsudløb ved tre forsøg), og læserens side for DON 632 svarede heller ikke. DON 631 blev fundet ved søgning, og læserens side svarede. Det kan ikke udelukkes, at der er en nyere DON. Næste kørsel bør tjekke listen.
- `maesling-bg` (33 dage): ECDC's månedsopdatering om mæslinger er fortsat 6. november. ECDC har udgivet den 9. oktober og 6. november, så den næste ventes omkring i dag. Kørslen har ladet `live` stå én kørsel endnu. Kl. 17.20-kørslen bør sætte `live` til `false` med et punkt, hvis ECDC ikke har meldt nyt.
- `mpox-de`: RKI skrev 26. november, at sekventeringen af kvindens tilfælde endnu ikke forelå. ECDC skrev 1. december, at virus fra alle fem er meget nært beslægtet. Den nyeste opgørelse, ECDC's, står i `extra`.
- `dengue-bd`: DGHS' dagstal for 2. og 3. december er ikke fundet hos The Business Standard eller The Daily Star. `cases` står pr. 1. december.
- Sri Lankas dagstal kunne ikke hentes direkte (delen `lk` fejlede). Hentningsværktøjet er ikke prøvet i denne kørsel.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: WHO DON 631 om dengue, chikungunya og zika globalt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nyere end DON 631 fra 3. december), DGHS' mæslinger (ingen meddelelse nyere end 3. december, som er brugt; 4. december er fredag), WHO SEARO nummer 24 og WHO WPRO nummer 1072 (allerede brugt), ECDC's Public health events (ebola 3. december, H9N2 3. december og ugerapporterne om dengue, chikungunya og West Nile 4. december; ingen ny hændelse), UKHSA (ingen udbrud), NaTHNaC (intet nyere end 3. december), CIDRAP (ingen ny hændelse) og Hongkong (mpox 4. december, se Ændret). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden insp.cd's medieliste https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=6&_fields=date,source_url og situationsrapport 202, WHO AFRO's side over ugebulletiner https://afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 er fortsat den nyeste), søgning efter Africa CDC's ugerapport (intet fundet), PAHO's side over epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (gav ingen tekst ved direkte opslag, se Usikkert), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/ (læst med hentningsværktøjet: fortsat 6.039 tilfælde pr. 24. november og 12 dødsfald; næste opdatering 4. december er ikke ude), CIDRAP om H5N1 i Oregon og Washington https://www.cidrap.umn.edu/avian-influenza-bird-flu/report-describes-5-human-avian-flu-cases-oregon-washington (bygger på ECDC 2. december, som er brugt), ECDC's månedsrapport om mæslinger https://measles-rubella-monthly.ecdc.europa.eu/ (fortsat data til og med september) og https://globus.nicco.dk/konflikter.json (genereret 4. december kl. 16.23 dansk tid).

**Ændret**
- `ebola-drc`: INSP's situationsrapport 202 https://insp.cd/wp-content/uploads/2026/12/SitRep_N202_02-12-2026_corrige_sources-1.pdf opgør 12.550 bekræftede tilfælde og 6.209 bekræftede dødsfald pr. 2. december, efter 66 nye tilfælde og 47 dødsfald det seneste døgn (42 i Nordkivu, 21 i Ituri og 3 i Haut-Uélé), 27 af dødsfaldene i lokalsamfundet. Nyt punkt i forløbet og i talserien, `cases`, `extra` og `src` opdateret. Situationsrapport 201 står fortsat som kilde på sit eget punkt.
- `mpox-hk`: Hongkongs sundhedsmyndighed CHP 4. december https://www.info.gov.hk/gia/general/202612/04/P2026120400493.htm melder et bekræftet tilfælde hos en 26-årig mand smittet ved seksuel kontakt med høj risiko i Hongkong. 124 tilfælde siden 2022, 96 lokale og 28 importerede. Nyt punkt og ny kilde i `src`. `cases` er ikke ændret.

**Nye**
- Ingen.

**Urørt**
- 60 hændelser uden nyt i kilderne.
- `maesling-us`: US CDC's næste opdatering er ikke ude. Tallet står pr. 24. november.
- `difteri-ng` (71) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste.

**Mediesporet**
- Ingen par med status afventer (9 bekræftede og 99 mistanker). Intet godkendt eller afvist.

**Kvalitet**
- Koordinaterne er tjekket maskinelt mod hændelsernes egne steder i `nodes`: ingen hændelse ligger mere end 3 grader fra et af sine steder, og intet tyder på byttet længde- og breddegrad. Kontrollen viser ingen tal i `cases` uden opgørelsesdato, så der var ingen af den slags at rette. Ingen gamle punkter er ændret.

**Usikkert**
- `maesling-bg` (33 dage): morgenkørslen anbefalede at sætte `live` til `false`, hvis ECDC ikke havde meldt nyt. ECDC's seneste kilde er fra 6. november, så der er endnu ikke gået en måned uden nyt fra kilden, og ECDC's næste månedsopdatering om mæslinger kan komme hvert øjeblik. Siderne for 2. til 4. december under https://www.ecdc.europa.eu/en/public-health-events/2011-eip-00003/ svarede med 429, og listen over Public health events viser ingen ny opdatering om mæslinger siden 6. november. Kørslen har ladet `live` stå. Den første kørsel fra 6. december bør sætte `live` til `false` med et punkt, hvis ECDC stadig er tavs.
- PAHO's side over alarmer og WHO AFRO's ugebulletiner gav ingen nyere udgivelser. PAHO-siden gav ingen tekst ved direkte opslag, og hentningsværktøjet er ikke prøvet på den i denne kørsel.
- Actions-kørslerne kan fortsat ikke læses (nicco-dk/globus-nicco-dk er ikke givet til kørslen), så udrulningen følges ved at se, om `DATA_TID` er ændret på https://globus.nicco.dk.

**Til gennemgang**
- Intet nyt.

## 3. december 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden 24. november; DON 629 og 630 er brugt), DGHS' mæslinger (ingen meddelelse nyere end 30. november, som er brugt), WHO SEARO nummer 24 pr. 30. november (ny, se Ændret; mæslingetallene for Bangladesh er de samme som DGHS' 30. november, som er brugt, og ingen nye mpox-tilfælde i regionen i uge 47 og 48), WHO WPRO nummer 1072 (allerede brugt; ingen nye humane tilfælde af fugleinfluenza 20. til 26. november), ECDC's Public health events (intet nyt efter 2. december, som er brugt), UKHSA (influenza og en klynge af meningitis i London, ingen hændelse; ugeoversigten over udbrud under overvågning er fortsat uge 47 fra 26. november), NaTHNaC (intet efter 1. december), CIDRAP (ECDC's opsummering af de fem tilfælde af A(H5N1) i Washington og Oregon, som er brugt) og Hongkong (intet om smitte). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden ECDC's månedsopdatering om kolera 24. november https://www.ecdc.europa.eu/en/public-health-events/2006-eip-00031/2026-11-24 (se Ændret), ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat opdateret 26. november), WHO Kenyas situationsrapport for uge 46 https://afro.who.int/sites/default/files/2026-11/Week%2047%20Situation%20Report.pdf (intet nyt for `ebola-ke`), Argentinas Boletín Epidemiológico Nacional nr. 834 til 836 (se Ændret), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 3. november, intet nyt), DK-VET's nyheder https://dkvet.dk/nyheder/ (listen kunne nu læses ved direkte opslag; nyeste smittenyhed om fugleinfluenza i sæler er fra 1. oktober og står i datasættet), søgninger efter DGHS' dengue for 2. december og efter mæslinger i Bulgarien, og https://globus.nicco.dk/konflikter.json (genereret 3. december kl. 04.23 dansk tid). RIVM's nyheder https://www.rivm.nl/nieuws gav ingen nyhedsliste ved direkte opslag. Robert Koch Instituts Epidemiologisches Bulletin og WHO EMRO's nyheder er ikke læst i denne kørsel.

**Ændret**
- `dengue-bd`: WHO SEARO nummer 24 https://cdn.who.int/media/docs/default-source/searo/whe/wherepib/2026_24_searo_epi_bulletin.pdf melder 7.224 mistænkte tilfælde i uge 48, 34 procent færre end 10.964 i uge 47 og 75 procent flere end 4.133 i samme uge 2025, og 14 nye dødsfald mod 19 i uge 47 (læst i PDF'ens tekst). Nyt punkt, `extra` og `src` opdateret. `cases` er ikke ændret, fordi DGHS' dagstal for 2. december ikke er fundet hos The Business Standard eller The Daily Star.
- `dengue-asien`: Sri Lanka 2.364 mistænkte tilfælde i uge 47 mod 1.888 i uge 46 og 1.091 i samme uge 2025, WHO SEARO nummer 24 pr. 30. november. Tal for uge 48 foreligger ikke. Nyt punkt, `extra` og `src` opdateret (nummer 23 står fortsat i `src`, fordi `extra` bygger på den).
- `kolera-ye`: 10.790 tilfælde og 36 dødsfald i 2026 pr. 19. oktober, heraf 2.756 nye tilfælde og 9 nye dødsfald 13. til 19. oktober, ECDC's månedsopdatering 24. november efter WHO https://www.ecdc.europa.eu/en/public-health-events/2006-eip-00031/2026-11-24 10.790 minus 2.756 giver 8.034, som er WHO EMRO's tal pr. 13. oktober, så tallene hænger sammen. Nyt punkt, `cases`, `extra` og `src` opdateret.
- `hanta-ar`: 69 tilfælde af hantavirose i 2026 til og med uge 46 mod en median på 58 i 2022 til 2025, Boletín Epidemiológico Nacional nr. 836, udgivet 30. november https://www.argentina.gob.ar/sites/default/files/2026/01/ben_836_se_46_vf.pdf (læst som tekst og som billede af tabellen). Ministeriet kalder årets forekomst inden for det forventede og de seneste fire uger over det forventede. Nyt punkt, `cases`, `extra` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 58 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-ke` (13) uden nyt i WHO Kenyas situationsrapport pr. 15. november og ECDC's ebolaside, som opdateres igen i dag; `ebola-ng` og `ebola-gb` (13) uden nyt på ECDC's ebolaside. `dengue-fl` (12) uden ny ugerapport fra Florida (kommer torsdag). `mpox-mo`, `polio-sy` og `difteri-afro` (10), `gul-feber-ve` (14), `cre-eu` og `malaria-pa` (15), `chik-ch` og `maesling-am` (16) og `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (27): ingen af de samlede kilder nævner dem, og en søgning efter malaria i Panama, mpox i Missouri og gul feber i Vestafrika gav intet nyere end datasættet. Ikke slået op i myndighedernes egne kilder i denne kørsel.
- `maesling-bg` (32): søgningen gav intet nyere end ECDC's månedsopdatering 6. november, som kalder overvågningen aktiv. `live` står, til ECDC's næste månedsopdatering om mæslinger er læst, som forrige kørsel besluttede. Se Usikkert.
- `difteri-ng` (70) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet.

**Mediesporet**
- Afvist `RU>UA` (militær støtte, afvist igen efter udløb): ingen levering af våben, tropper eller udstyr fra Rusland til Ukraine. Artiklerne handler om krigen og Rubios udtalelser om russiske missiler over Polen (Euronews https://www.euronews.com/2026/12/02/rubio-says-not-controversial-if-poland-wants-to-shoot-down-russian-missiles-over-ukraine , ABC https://www.abc.net.au/news/2026-12-03/rubio-ukraine-war-spreadng/107454582 , Politico Europe, Kyiv Post, The Guardian).
- Afvist `JO-SY` (afvist igen efter udløb): artiklerne handler om den tidligere syriske general Bassam al-Hassan, der er anholdt i Libanon (BBC https://www.bbc.co.uk/news/articles/cmly74nvjglzo , Al Jazeera https://www.aljazeera.com/news/2026/12/1/who-is-bassam-al-hassan-the-syrian-general-arrested-in-lebanon , Arab News, Naharnet, The Jerusalem Post). Ingen kampe mellem Jordans og Syriens styrker.
- Afvist `CN-KR`: artiklerne handler om Kim Jong-uns statsbesøg i Kina (Arab News https://www.arabnews.com/world/xi-tells-north-koreas-kim-he-has-chinas-steadfast-support-3014690 , RNZ https://www.rnz.co.nz/news/business/2935351/xi-tells-north-korea-s-kim-he-has-china-s-steadfast-support , The Star, Daily Mirror, Newsweek). Sydkorea er ikke part.
- Alle tre er afgjort på overskrifter og adresser, som entydigt handler om andet end kampe eller militær støtte. Intet godkendt (9 bekræftede og 95 mistanker).

**Usikkert**
- `dengue-bd`: DGHS' dagstal for 2. december er ikke fundet hos The Business Standard eller The Daily Star. `cases` står pr. 1. december.
- `maesling-bg`: 32 dage uden nyt punkt. Kørslen har ikke sat `live` til `false`, fordi forrige kørsler besluttede at vente på ECDC's næste månedsopdatering, som ventes i begyndelsen af december. Næste kørsel bør lukke hændelsen, hvis ECDC ikke melder nyt.
- `kolera-ye`: ECDC nævner Yemen blandt landene med nye tilfælde efter 24. oktober, men afsnittet om Yemen har kun tal pr. 19. oktober.
- `ebola-ke`: ECDC's ebolaside opdateres hver torsdag og var ikke opdateret, da kørslen læste den.
- Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 6c1bcf5, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden 24. november; DON 629 og 630 er brugt), DGHS' mæslinger (tre nye meddelelser for 1., 2. og 3. december, se Ændret), WHO SEARO nummer 24 og WHO WPRO nummer 1072 (allerede brugt), ECDC's Public health events (intet efter 2. december, som er brugt), UKHSA, NaTHNaC (intet efter 1. december), CIDRAP (intet nyt ud over det brugte) og Hongkong (mpox 3. december, se Ændret). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden insp.cd's liste over situationsrapporter https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=6&_fields=date,source_url (situationsrapport 201, se Ændret), UKHSA's ugeoversigt over udbrud under overvågning for uge 48, udgivet 3. december https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026/outbreaks-under-monitoring-week-48-week-ending-29-november-2026 (ebola, A(H5N1) i Kina og USA, Chapare-feber i Bolivia, mpox i Ecuador, Tyskland, Paraguay og Peru, polio i Syrien; alt undtagen Chapare står i datasættet), PAHO's liste over alarmer og opdateringer https://www.paho.org/en/epidemiological-alerts-and-updates (nyeste er alarmen 30. november, som er brugt), WHO AFRO's liste over ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (nyeste er fortsat uge 41), søgning efter Africa CDC's ugerapport (intet nyere fundet) og https://globus.nicco.dk/konflikter.json (genereret 3. december kl. 16.23 dansk tid). Floridas ugerapport om arbovirus for uge 47 findes ikke endnu (404 på den faste adresseform).

**Ændret**
- `maesling-bd`: DGHS' meddelelser 1. december https://dghs.gov.bd/pages/press-releases/6b0e62db16ca1df4d9ee267d , 2. december https://dghs.gov.bd/pages/press-releases/6b10f2cfba9964213100ab74 og 3. december https://dghs.gov.bd/pages/press-releases/6b11429d3d4bbba323ed90ea (PDF-bilagene læst som tekst og som billede). Pr. 3. december 270.147 mistænkte og 27.022 bekræftede tilfælde, 1.301 dødsfald blandt mistænkte og 106 blandt bekræftede tilfælde. 266.428 plus 1.245, 1.304 og 1.170 giver 270.147, og 26.794 plus 76, 82 og 70 giver 27.022. Tre nye punkter, tre nye punkter i talserien, `cases`, `extra` og `src` opdateret. `extra` nævner også tabellen over mæslinge-røde hunde-kampagnen 2026, som meddelelsen 3. december har for første gang.
- `ebola-drc`: 12.484 bekræftede tilfælde og 6.162 bekræftede dødsfald pr. 1. december efter INSP's situationsrapport 201 https://insp.cd/wp-content/uploads/2026/12/SitRep_N201_01-12-2026_PEC_corrigee_VF.pdf (læst som tekst og som billede; 12.426 plus 58 nye giver 12.484, og 6.122 plus 40 giver 6.162). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `mpox-hk`: CHP 3. december https://www.info.gov.hk/gia/general/202612/03/P2026120300701.htm melder et importeret tilfælde hos en 25-årig mand. 123 tilfælde siden 2022, 95 lokale og 28 importerede. Nyt punkt og ny kilde i `src`. `cases` er ikke ændret, fordi CHP ikke opgør årets tal.

**Nye**
- Ingen.

**Urørt**
- 59 hændelser uden nyt i kilderne. `difteri-ng` (70 dage) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste.
- Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato og ingen om ændrede gamle punkter. Ingen nye koordinater.

**Mediesporet**
- Ingen par med status afventer (9 bekræftede og 101 mistanker). Intet godkendt eller afvist.

**Usikkert**
- `maesling-bg` (32 dage): ECDC's månedsopdatering om mæslinger er fortsat ikke kommet efter 6. november. Kørslen har ladet `live` stå, fordi forrige månedsopdatering kom 6. november, og den næste derfor ikke er forsinket endnu. Lukkes ved næste kørsel, hvis ECDC ikke har meldt nyt.
- `maesling-bd`: tabellen over kampagnen i meddelelsen 3. december oplyser ikke, hvilken periode eller aldersgruppe den dækker. Tallene står kun i `extra`.
- `maesling-us`: US CDC's ugentlige tal er ikke læst i denne kørsel. Forrige kørsel skrev, at CDC opdaterer 4. december.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 1a1fde2, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: myndighedskilden til Chapare-feber i Bolivia.

## 2. december 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden 24. november; DON 629 og 630 er brugt), DGHS' mæslinger (ingen meddelelse nyere end 30. november, som er brugt), WHO SEARO nummer 23 (allerede brugt), WHO WPRO nummer 1072 pr. 27. november (ingen nye humane tilfælde af A(H5N1), A(H5N6), A(H5) eller A(H3N8) 20. til 26. november), ECDC's Public health events (posterne 30. november og 1. december, se Ændret og Nye), UKHSA (klyngen af meningitis i London, ingen hændelse), NaTHNaC (1. december dengue i Den Dominikanske Republik og Sri Lanka, ebola i DR Congo med INSP's tal, som er brugt), CIDRAP og Hongkong (mpox 1. december er brugt). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden DGHS' dengue hos The Business Standard (se Ændret), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 3. november, intet nyt) og https://globus.nicco.dk/konflikter.json (genereret 2. december kl. 04.23 dansk tid). DK-VET's nyheder https://dkvet.dk/nyheder/ gav ingen nyhedsliste ved direkte opslag. RIVM, RKI, WHO EMRO og ECDC's MERS-opdatering 30. november er ikke læst i denne kørsel.

**Ændret**
- `dengue-bd`: 182.554 tilfælde og 535 dødsfald i 2026, DGHS gengivet af The Business Standard pr. 1. december https://www.tbsnews.net/bangladesh/health/dengue-death-toll-reaches-535-2-more-die-1619746 og 181.620 og 533 pr. 30. november https://www.tbsnews.net/bangladesh/health/dengue-death-toll-reaches-533-one-more-dies-1618741 (begge læst i sidens rå tekst). 180.686 plus 934 giver 181.620, og 181.620 plus 934 giver 182.554. To nye punkter, to nye punkter i talserien, `cases` og `src` opdateret.
- `wnv-eu`: 2.063 lokalt erhvervede tilfælde i 236 områder i 20 lande, ECDC pr. 25. november https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00019/2026-11-30 Grækenland 464 og Frankrig 210. Nyt punkt, nyt punkt i talserien, `cases`, `extra`, `place` (236 områder, som ECDC skrev allerede 18. november) og `src` opdateret.
- `chik-fr`: 218 lokalt erhvervede tilfælde i 32 klynger, heraf 2 aktive (Cavalaire-sur-Mer 35 og Grimaud 2), ECDC pr. 25. november https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00016/2026-11-30 Nyt punkt, `cases`, `extra` og `src` opdateret.
- `dengue-eu`: ingen nye tilfælde, fortsat Italien 76 og Frankrig 8, ECDC pr. 25. november https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00017/2026-11-30 Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `h5n1-wa`: andet humant tilfælde af A(H5N1) i Oregon, meldt af Oregon Health Authority 25. november, ECDC 1. december https://www.ecdc.europa.eu/en/public-health-events/2024-irv-00003/2026-12-01 Nyt punkt og ny kilde i `src`. `cases` er ikke ændret.
- `shamonda-fr`: ECDC og EFSA's fælles risikovurdering 30. november, ECDC 1. december https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00036/2026-12-01 Nyt punkt og ny kilde i `src`.
- `dengue-asien`: Sri Lanka 112.082 tilfælde og 82 dødsfald pr. 22. november efter National Dengue Control Unit, gengivet af NaTHNaC 1. december https://travelhealthpro.org.uk/rss-outbreaks.php , mærket sekundær. Nyt punkt og ny kilde i `src`. `cases` og talserien er ikke ændret, fordi myndighedens egen side ikke kunne læses (se Usikkert).

**Nye**
- `mpox-de`: mpox klade Ia i Hamburg og Slesvig-Holsten, fem tilfælde meldt 28. oktober til 5. november, tre indlagt, ingen nye tilfælde siden 5. november. ECDC vurderer risikoen for befolkningen som meget lav. Trin `udbrud`, kilde ECDC 1. december https://www.ecdc.europa.eu/en/public-health-events/2026-sti-00021/2026-12-01

**Urørt**
- 53 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-ke`, `ebola-ng` og `ebola-gb` (12) uden nyt efter ECDC's ebolaopdatering 26. november, `dengue-fl` (11) uden ny ugerapport fra Florida (kommer torsdag), `gul-feber-ve` (13), `cre-eu` (14), `malaria-pa` (14), `chik-ch` (15), `maesling-am` (15), `hanta-ar` (20), `gul-feber-bf`, `gul-feber-ci` og `gul-feber-gh` (26) og `kolera-ye` (28): ingen af de samlede kilder nævner dem, og de er ikke slået op enkeltvis i denne kørsel. Forrige rundtur var 30. november kl. 05.20.
- `maesling-bg` (31): ECDC's månedsopdatering om mæslinger 6. november er fortsat den nyeste på listen over Public health events, og ECDC's side svarede med 429 ved opslag efter nyere udgaver. `live` står, til næste månedsopdatering er læst.
- `difteri-ng` (69) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet.

**Mediesporet**
- Ingen par med status afventer (8 bekræftede og 106 mistanker). Intet godkendt eller afvist.

**Usikkert**
- `dengue-asien`: Sri Lankas forside https://www.dengue.health.gov.lk kunne hverken hentes direkte (forbindelsen blev afbrudt) eller gennem hentningsværktøjet (robots.txt kunne ikke læses). Tallet pr. 22. november står derfor kun som punkt efter NaTHNaC.
- `dengue-bd`: The Business Standard skriver 934 nye indlagte både for døgnet til 30. november og for døgnet til 1. december. Summerne stemmer, men The Daily Star er ikke fundet med tallene for de to dage.
- `mpox-de`: trinnet er sat til `udbrud`, ikke `smitte`. ECDC skriver, at virusset tyder på en fælles smittekilde eller direkte smitte, men smittevejen er ikke fastslået. Se Til gennemgang.
- ECDC svarede med 429 (for mange forespørgsler) ved flere opslag. West Nile-rapporten kom igennem ved andet forsøg.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 8bbe72c, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: trinnet for `mpox-de`.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden 24. november; DON 629 og 630 er brugt), DGHS' mæslinger (ingen meddelelse nyere end 30. november, også ved andet opslag kl. 17.24), WHO SEARO nummer 23 og WHO WPRO nummer 1072 (allerede brugt), ECDC's Public health events (ny post 2. december om A(H5N1) i USA, se Ændret), UKHSA (intet om smitte uden for Storbritannien), NaTHNaC (intet efter 1. december) og CIDRAP (mæslinger i USA, se Ændret). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden insp.cd's liste over situationsrapporter https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=6&_fields=date,source_url , US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (gennem hentningsværktøjet), Wisconsins sundhedsministerium, PAHO's liste over alarmer og opdateringer https://www.paho.org/en/epidemiological-alerts-and-updates og https://globus.nicco.dk/konflikter.json (genereret 2. december kl. 16.23 dansk tid). WHO AFRO's ugebulletin og Africa CDC's ugerapport: intet nyere fundet ved søgning.

**Ændret**
- `ebola-drc`: 12.426 bekræftede tilfælde og 6.122 bekræftede dødsfald pr. 30. november efter INSP's situationsrapport 200 https://insp.cd/wp-content/uploads/2026/12/SitRep_N200_30-11-2026_corrige_VF.pdf (læst som tekst og som billede; 12.366 plus 60 nye giver 12.426, og 6.082 plus 40 giver 6.122). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `h5n1-wa`: ECDC 2. december https://www.ecdc.europa.eu/en/public-health-events/2024-irv-00003/2026-12-02 oplyser efter US CDC, at det andet tilfælde i Oregon er en ansat på en malkekvægsbedrift med A(H5) i køerne og fik øjenbetændelse i uge 46, og at USA har 76 humane tilfælde af A(H5) siden 1. april 2024 pr. 27. november. Nyt punkt og ny kilde i `src`. `cases` er ikke ændret.
- `maesling-us`: Wisconsins sundhedsministerium 1. december https://www.dhs.wisconsin.gov/news/releases/120126.htm melder delstatens fjerde dødsfald i 2026, et spædbarn i Grant County med medfødte mæslinger, og 1.143 tilfælde, 26 indlagte og 4 dødsfald i 2026. US CDC's tabel viser nu 12 dødsfald i 2026 (siden opdateret 1. december, bekræftet af CIDRAP https://www.cidrap.umn.edu/measles/wisconsin-baby-dies-congenital-measles-cdc-now-tallies-12-us-deaths ). Tallet for tilfælde er fortsat 6.039 pr. 24. november, og CDC opdaterer igen 4. december. To nye punkter, `extra` og `src` opdateret.

**Nye**
- `cre-am`: PAHO's epidemiologiske alarm 30. november https://www.paho.org/sites/default/files/2026/12/2026-nov-30-phe-epialert-resistant-enterobaterales-final.pdf om Enterobacterales med flere carbapenemaser i Latinamerika og Caribien, udløst af ekstensivt resistent K. pneumoniae med tre carbapenemaser (KPC-3, NDM-1 og OXA-181) og mcr-8 hos en koloniseret patient i Manabí i Ecuador, meldt 29. oktober. Trin `variant`.

**Urørt**
- 58 hændelser uden nyt i kilderne. `difteri-ng` (69 dage) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste, der er fundet. `maesling-bg` (31 dage) står, til ECDC's næste månedsopdatering om mæslinger er læst.
- Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato og ingen om ændrede gamle punkter. Koordinaterne for den nye hændelse er Portoviejo, hovedstaden i Manabí.

**Mediesporet**
- Afvist `CN-JP`: artiklerne handler om en kinesisk statsborger anholdt for at skubbe en kvinde ud foran et tog i Tokyo (BBC https://www.bbc.com/news/articles/c5n4edjzjx7jo , Fox News https://www.foxnews.com/world/chinese-national-arrested-after-19-year-old-woman-fatally-pushed-onto-train-tracks ) og om Kim Jong-uns statsbesøg i Kina (Arab News https://www.arabnews.com/world/north-koreas-kim-jong-un-arrives-in-beijing-for-state-visit-with-xi-3014690 , RTÉ, Daily Mirror). Ingen kampe mellem landenes styrker. Det var det eneste par med status afventer (9 bekræftede og 114 mistanker). Intet godkendt.

**Usikkert**
- `maesling-bd`: DGHS har ingen meddelelse om mæslinger for 1. eller 2. december på listen. Tallet står pr. 30. november.
- `maesling-us`: CIDRAP skriver, at CDC's dødstal i ugevis stod på seks, mens datasættets punkt 25. november har 9 efter CDC's side. US CDC's tal på 12 er læst gennem hentningsværktøjet og bekræftet af CIDRAP, ikke ved direkte opslag (403).
- `cre-am`: én koloniseret patient er grundlaget for prikken i Ecuador. Se Til gennemgang.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit a64ab2e, fordi add_repo ikke findes i kørslen og nicco-dk/globus-nicco-dk ikke er givet til den.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `cre-am`, om hændelsen hører på siden og hvor prikken skal stå.

## 1. december 2026

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden 24. november; DON 629 og 630 er brugt), DGHS' mæslinger (meddelelsen 30. november, se Ændret; ingen meddelelse for 1. december endnu), WHO SEARO nummer 23 og WHO WPRO nummer 1071 (allerede brugt), ECDC's Public health events (nye poster 30. november og 1. december, se Usikkert), UKHSA (1. december en klynge af meningitis i det sydøstlige London, ikke oprettet som hændelse), NaTHNaC (30. november Chapare-feber i Bolivia, dengue i Filippinerne og Ecuador og cVDPV2 i Kampala, se Til gennemgang), CIDRAP og Hongkong (se Ændret). Delene `dengue` (404), `lk` og `ont` fejlede. Desuden insp.cd's liste over situationsrapporter https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=5&_fields=date,source_url (nummer 198 og 199 er nye), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 24. november, som er brugt), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), Africa CDC (ingen ugerapport nyere end INSP's tal fundet i søgningen) og https://globus.nicco.dk/konflikter.json (genereret 1. december kl. 16.23 dansk tid). US CDC's mæslingetal opdateres om onsdagen og er ikke slået op.

**Ændret**
- `maesling-bd`: 266.428 mistænkte og 26.794 bekræftede tilfælde, 1.287 dødsfald blandt mistænkte og 106 blandt bekræftede tilfælde, DGHS pr. 30. november https://dghs.gov.bd/pages/press-releases/6b0d4ee5ace001488a692267 (PDF-bilaget læst som tekst og som billede). Det seneste døgn 1.354 nye mistænkte, 107 nye bekræftede og 4 dødsfald blandt mistænkte. 238.955 indlagt og 229.920 udskrevet. Nyt punkt, nyt punkt i talserien (dødstal 1.393 som summen af de to rækker), `cases`, `extra` og `src` opdateret.
- `ebola-drc`: 12.366 bekræftede tilfælde og 6.082 bekræftede dødsfald pr. 29. november efter INSP's situationsrapport 199 https://insp.cd/wp-content/uploads/2026/11/SitRep_N199_29-11-2026_corrige_VF.pdf og 12.318 og 6.056 pr. 28. november efter situationsrapport 198 https://insp.cd/wp-content/uploads/2026/11/SitRep_N198_28-11-2026_corrige_VF-2.pdf (begge læst som tekst, 199 også som billede; tallene stemmer med døgnets nye tilfælde og dødsfald). To nye punkter, to nye punkter i talserien, `cases`, `extra` og `src` opdateret.
- `mpox-hk`: nyt bekræftet tilfælde hos en 28-årig mand, 122 tilfælde siden 2022, 95 lokale og 27 importerede, CHP 1. december https://www.info.gov.hk/gia/general/202612/01/P2026120100687.htm Nyt punkt og ny kilde i `src`.

**Nye**
- Ingen.

**Urørt**
- 57 hændelser uden nyt i kilderne. `difteri-ng` (68 dage) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste.

**Mediesporet**
- Afvist `UA>RU` (militær støtte): ingen levering af våben eller udstyr fra Ukraine til Rusland. Artiklerne handler om Kim Jong-uns statsbesøg i Kina (The Guardian https://www.theguardian.com/world/2026/dec/01/kim-jong-un-arrives-in-beijing-on-armoured-train-for-first-state-visit-to-china , The Irish Times), om Ukraines kampe mod Rusland (Al Jazeera https://www.aljazeera.com/news/2026/11/27/ukraine-rejects-unfavourable-compromises-as-it-frees-more-territory , Hürriyet Daily News) og om russiske ambitioner (Newsweek).
- Afvist `LB-SY`: Libanons anholdelse af en tidligere syrisk general efterlyst for kemiske angreb, BBC https://www.bbc.co.uk/news/articles/cmly74nvjglzo og The New York Times https://www.nytimes.com/2026/11/30/world/middleeast/bassam-al-hassan-arrested-syria-lebanon.html Ingen kampe mellem landenes styrker.
- Afvist `IL-RU`: artiklerne handler om Israels krav om dødsstraf for en palæstinensisk fange (Al Jazeera https://www.aljazeera.com/news/2026/11/30/israel-to-seek-death-penalty-for-palestinian-in-first-case-under-new-law , The National) og en journalistpris (The Guardian, Al-Monitor). Rusland er ikke part.
- Alle tre er afgjort på overskrifter og adresser, som entydigt handler om andet end kampe eller militær støtte. Intet godkendt.

**Usikkert**
- ECDC's ugerapporter 30. november om West Nile-virus, dengue og chikungunya https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00019/2026-11-30 svarede med 429 (for mange forespørgsler) ved direkte opslag. `wnv-eu`, `dengue-eu` og `chik-fr` er ikke opdateret. ECDC's poster 1. december om mpox klade Ia i Tyskland og A(H5N1) i USA er heller ikke læst af samme grund. Næste kørsel kl. 05.20 bør læse dem.
- Kørslerne 30. november kl. 17.20 og 1. december kl. 05.20 har ikke committet. DGHS' mæslingetal for 30. november er derfor først skrevet nu, og dengue i Bangladesh efter 29. november er ikke ajourført.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 10a9084, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: Chapare-feber i Bolivia efter NaTHNaC, ikke oprettet uden myndighedskilde.
- Nyt i GENNEMGANG.md: to planlagte kørsler uden commit.

## 30. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 og 630 er brugt), DGHS' mæslinger (ingen meddelelse nyere end 29. november, som er brugt), WHO SEARO nummer 23 (allerede brugt; nummer 24 gav 404), WHO WPRO nummer 1071 (allerede brugt; udgaven 27. november gav 404), ECDC's Public health events (intet efter 26. november, som er brugt), UKHSA (intet nyt siden 27. november; ugeoversigten 26. november er brugt), NaTHNaC (intet efter 27. november, som er brugt), CIDRAP (intet nyt ud over det, de forrige kørsler brugte) og Hongkong (intet om smitte). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden DGHS' dengue hos The Business Standard (se Ændret), insp.cd's liste over situationsrapporter https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=5&_fields=date,source_url (nyeste fortsat nummer 197, som er brugt), ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda og ebolaopdateringen 26. november https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-26 (tallene pr. 24. november er ældre end INSP's rapport 197; Kenya fortsat 9 tilfælde, Nigeria 1), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 3. november), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 24. november, som er brugt), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), søgninger efter mpox i Sindh og difteri i Marokko (se Ændret) og https://globus.nicco.dk/konflikter.json (genereret 30. november kl. 04.24 dansk tid). DK-VET's nyheder https://dkvet.dk/nyheder/, RIVM's nyheder https://www.rivm.nl/nieuws, WHO EMRO's nyheder https://www.emro.who.int/media/news/ og Africa CDC's nyheder https://africacdc.org/news/ gav ingen læsbar nyhedsliste ved direkte opslag. Robert Koch Instituts Epidemiologisches Bulletin er ikke læst i denne kørsel.

**Ændret**
- `dengue-bd`: 180.686 tilfælde og 532 dødsfald i 2026 efter 2 nye dødsfald, begge i Dhaka-divisionen, og 978 nye indlagte på et døgn til kl. 8 29. november. 4.168 er fortsat indlagt. DGHS gengivet af The Business Standard, offentliggjort 29. november https://www.tbsnews.net/bangladesh/health/dengue-death-toll-reaches-532-2-more-die-1617571 (læst i sidens rå tekst). 179.708 plus 978 giver 180.686. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.
- `difteri-ma`: `live` sat til `false` efter reglen om en måned uden nyt. Seneste punkt er 30. oktober, og søgning efter sundhedsministeriets tal hos Hespress, le360 og Le Matin gav intet nyere. Nyt punkt med kilde https://fr.hespress.com/494476-diphterie-une-trentaine-de-cas-confirmes-au-maroc-le-ministere-ecarte-tout-foyer-epidemique.html
- `mpox-pk`: `live` sat til `false` efter reglen om en måned uden nyt. Seneste punkt er 29. oktober, seneste omtale med nyt er Dawn 31. oktober, og søgning hos The Express Tribune, Dawn, The News og Geo News gav intet nyere. Nyt punkt med kilde https://tribune.com.pk/story/2637522/mpox-caseload-in-sindh-soars-past-100 Se Til gennemgang.

**Nye**
- Ingen.

**Urørt**
- 57 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `ebola-ke`, `ebola-ng` og `ebola-gb` (10) uden nyt i ECDC's ebolaopdatering 26. november, `gul-feber-ve` (11) uden nyt efter bulletinen for uge 45, `wnv-eu`, `dengue-eu`, `chik-fr` og `cre-eu` (12) uden nyt fra ECDC efter 20. november, `mpox-hk` (12) uden nyt fra CHP, `malaria-pa` (12) uden nyere tal end 16. november, `maesling-am` og `chik-ch` (13) uden nyt fra PAHO eller WHO, `dengue-asien` (14) uden nyt fra National Dengue Control Unit, som ikke kunne læses (se Usikkert), `hanta-ar` (18) uden ny bulletin fundet, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (24) uden ny DON eller ugebulletin fra WHO AFRO, `kolera-ye` (26) uden nyt fra WHO EMRO, `shamonda-fr` (28) uden ny DON, `maesling-bg` (29) uden ny månedsopdatering fra ECDC. `difteri-ng` (67) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist `US>SA` (militær støtte): artiklerne beskriver ingen levering af våben, tropper eller militært udstyr fra USA til Saudi-Arabien. The Hindu https://www.thehindu.com/news/international/saudi-arabia-warns-of-potential-danger-in-yanbu-oil-hub-as-houthi-attacks-continue/article71671139.ece (rå tekst) skriver, at Saudi-Arabien beder lande fra USA til Europa om hjælp mod Houthi-bevægelsen, og nævner Egyptens, Tyrkiets og Storbritanniens bidrag. The Jerusalem Post http://www.jpost.com/middle-east/article-914337 (rå tekst) er en analyse af en saudisk-syrisk forsvarsaftale og nævner kun historiske amerikanske udsendelser. Middle East Eye https://www.middleeasteye.net/news/pakistan-sends-troops-saudi-arabia-houthi-attacks-test-new-defence-pact er afgjort på overskriften (pakistanske tropper).
- Intet godkendt. Det var det eneste par med status afventer (8 bekræftede og 90 mistanker).

**Usikkert**
- `dengue-bd`: kun The Business Standard er læst for 29. november. The Daily Star havde ingen artikel med tallene i søgningen.
- Sri Lankas forside https://www.dengue.health.gov.lk svarede hverken ved direkte opslag eller gennem hentningsværktøjet (robots.txt kunne ikke læses). DGHS' denguedashboard gav 502.
- `mpox-pk` og `difteri-ma` er lukket på tavshed, ikke på en melding om, at udbruddene er slut. Kommer der nyt, åbnes de igen af en senere kørsel.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 470f272, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `mpox-pk` er lukket, mens ejerens afgørelse om Dawns tal står åben.

## 29. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 og 630 er brugt), DGHS' mæslinger (ingen meddelelse nyere end 26. november, som er brugt), WHO SEARO nummer 23 (allerede brugt; nummer 24 gav 404), WHO WPRO nummer 1071 (allerede brugt; udgaverne 25. til 28. november gav 404), ECDC's Public health events (intet efter 26. november, som er brugt), UKHSA (intet nyt siden 27. november; ugeoversigten 26. november er brugt), NaTHNaC (intet efter 27. november, som er brugt), CIDRAP (intet nyt ud over det, de forrige kørsler brugte) og Hongkong (28. november kun en kampagne om hiv). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden DGHS' dengue hos The Daily Star (se Ændret), insp.cd's liste over situationsrapporter https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=5&_fields=date,source_url (nyeste fortsat nummer 196, som er brugt), Venezuelas sundhedsministeriums bulletin for uge 45 https://mpps.gob.ve/wp-content/uploads/2026/11/Boletin-Epidemiologico-SEM-45.pdf (se Urørt), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet om udbrud), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 24. november, som er brugt), søgninger efter mpox i Sindh og difteri i Marokko (se Usikkert) og https://globus.nicco.dk/konflikter.json (genereret 29. november kl. 04.23 dansk tid). RIVM's nyheder https://www.rivm.nl/nieuws gav ingen læsbar nyhedsliste ved direkte opslag. Robert Koch Instituts Epidemiologisches Bulletin er ikke læst i denne kørsel.

**Ændret**
- `dengue-bd`: 179.708 tilfælde og 530 dødsfald i 2026 efter 3 nye dødsfald (2 i Mymensingh- og 1 i Dhaka-divisionen) og 949 nye indlagte på et døgn til kl. 8 28. november. 4.464 er fortsat indlagt. DGHS gengivet af The Daily Star (UNB), offentliggjort 28. november https://www.thedailystar.net/news/healthcare/disease/news/3-more-die-dengue-949-hospitalised-24-hours-4335161 (læst i sidens rå tekst). Tallene for døgnet til 27. november er ikke fundet hos The Daily Star eller The Business Standard, så der er intet punkt for den dag. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 59 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `gul-feber-ve` (10): sundhedsministeriets bulletin for uge 45 melder ingen nye tilfælde og fortsat 17 bekræftede og 8 dødsfald, de tal hændelsen allerede har. `wnv-eu`, `dengue-eu`, `chik-fr` og `cre-eu` (11) uden nyt fra ECDC efter 20. november, `mpox-hk` (11) uden nyt fra CHP, `malaria-pa` (11) uden nyere tal end 16. november, `maesling-am` og `chik-ch` (12) uden nyt fra PAHO eller WHO, `dengue-asien` (13) uden nyt fra National Dengue Control Unit, som ikke kunne læses (se Usikkert), `hanta-ar` (17) uden ny bulletin fundet, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (23) uden ny DON eller ugebulletin fra WHO AFRO, `kolera-ye` (25) uden nyt fra WHO EMRO, `shamonda-fr` (27) uden ny DON, `maesling-bg` (28) uden ny månedsopdatering fra ECDC, `difteri-ma` (30) og `mpox-pk` (31), se Usikkert. `difteri-ng` (66) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat var den nyeste ved forrige kørsel.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (8 bekræftede og 85 mistanker). Intet godkendt eller afvist.

**Usikkert**
- `mpox-pk`: ingen nyere tal end 29. oktober (The Express Tribune) er fundet; artiklen https://tribune.com.pk/story/2637522/mpox-caseload-in-sindh-soars-past-100 er fra 29. oktober og allerede brugt. Kontrollen advarer om 31 dage uden nyt punkt. `live` er ikke sat til `false`, fordi Dawn skrev om et nyt tilfælde 31. oktober, så der er endnu ikke gået en måned uden nyt fra nogen kilde, og fordi ejerens afgørelse om hændelsen står åben i GENNEMGANG.md. Næste kørsel fra 30. november bør sætte `live` til `false`, hvis intet nyt er fundet.
- `difteri-ma`: intet nyere end 30. oktober fundet hos Hespress, le360 eller Le Matin. En måned er gået 30. november. Næste kørsel bør sætte `live` til `false`, hvis intet nyt er fundet.
- `dengue-bd`: kun The Daily Star er læst for 28. november. The Business Standard havde ingen artikel med tallene ved kørslen.
- Sri Lankas forside https://www.dengue.health.gov.lk svarede hverken ved direkte opslag eller gennem hentningsværktøjet (forespørgslen om tilladelse blev ikke besvaret). DGHS' denguedashboard gav 502.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 4e9919f, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 og 630 er brugt), DGHS' mæslinger (tre nye meddelelser for 27., 28. og 29. november, se Ændret), ECDC's Public health events (intet efter 26. november, som er brugt), UKHSA (intet nyt siden 27. november), NaTHNaC (intet efter 27. november, som er brugt), CIDRAP (intet nyt ud over det, de forrige kørsler brugte) og Hongkong (28. november kun en kampagne om hiv). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden insp.cd's liste over situationsrapporter https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=5&_fields=date,source_url (nummer 197 pr. 27. november, se Ændret), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 24. november, som er brugt), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), en søgning efter Africa CDC's ugerapport (ingen ny fundet), en søgning efter mpox i Sindh (intet nyere end 31. oktober) og https://globus.nicco.dk/konflikter.json (genereret 29. november kl. 16.23 dansk tid). US CDC's mæslingetal kommer først i næste uge.

**Ændret**
- `maesling-bd`: DGHS' meddelelser 27. november https://dghs.gov.bd/pages/press-releases/6b080838862c6f28f3d2c9ed , 28. november https://dghs.gov.bd/pages/press-releases/6b08085f5d06f0834d9dc465 og 29. november https://dghs.gov.bd/pages/press-releases/6b0bc8fe16ca1df4d9ed2003 (PDF-bilagene læst som tekst og som billede af begge sider). Pr. 29. november 265.074 mistænkte og 26.687 bekræftede tilfælde, 1.283 dødsfald blandt mistænkte og 106 blandt bekræftede tilfælde, 237.647 indlagte og 228.495 udskrevne. Tre nye punkter, tre nye punkter i talserien, `cases`, `extra` og `src` opdateret. Talseriens dødstal for 28. november er tomt, se Usikkert.

- `ebola-drc`: INSP's situationsrapport 197 https://insp.cd/wp-content/uploads/2026/11/SitRep_N197_27-11-2026_corrigee_VF.pdf (læst som tekst og som billede af første side og tabel 1): 12.254 bekræftede tilfælde og 6.025 bekræftede dødsfald pr. 27. november, 78 nye tilfælde (43 i Nordkivu, 32 i Ituri og 3 i Haut-Uélé) og 47 dødsfald det seneste døgn, heraf 32 i lokalsamfundet, 1.160 i isolation, 3.387 raske og fortsat 69 af 178 sundhedszoner ramt. 12.176 plus 78 giver 12.254, og 5.978 plus 47 giver 6.025. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret (rapport 196 står fortsat som kilde på sit eget punkt).

**Nye**
- Ingen.

**Urørt**
- 58 hændelser uden nyt i kilderne. Rundturen er afgjort i kørslen kl. 05.20.
- `difteri-ng` (66 dage) står åben efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddet igangværende.
- `mpox-pk` (31 dage) og `difteri-ma` (30 dage): urørt i denne kørsel, se Usikkert.

**Mediesporet**
- Afvist `PK-SA`: Pakistan sender omkring 100 soldater til Saudi-Arabien for at styrke forsvaret mod Houthi-bevægelsen under Mekka-pagten. Landene er allierede, ikke parter i kampe mod hinanden, og forbindelsen står allerede som militær støtte under `PK>SA`. Læst i sidens rå tekst: Al Jazeera (efter AFP) https://www.aljazeera.com/news/2026/11/29/pakistan-sends-troops-to-saudi-arabia-to-boost-defences-against-houthis og The Express Tribune https://tribune.com.pk/story/2642946/pakistani-troops-depart-for-saudi-arabia-after-send-off-ceremony-to-strengthen-kingdoms-defence-ispr . Den gamle linje fra 13. oktober er erstattet med den nye dato og grund.
- Afvist `PK-YE`: samme udsendelse. Ingen rapporterede kampe mellem pakistanske styrker og Houthi-bevægelsen. Samme to artikler.
- Afvist `AR-GB`: Havretsdomstolen ITLOS afviste Argentinas krav om at standse en olieboring ud for Falklandsøerne, en retssag. Læst i sidens rå tekst: Hürriyet Daily News https://www.hurriyetdailynews.com/argentina-loses-bid-to-halt-oil-drilling-off-falkland-229950 ; Anadolu https://aa.com.tr/en/world/international-tribunal-rejects-argentinas-bid-to-halt-oil-drilling-near-falkland-islands/4141413 er afgjort på overskrift og resumé.
- Intet godkendt. Det var de eneste tre par med status afventer (8 bekræftede og 87 mistanker).

**Usikkert**
- `maesling-bd`: meddelelsen 28. november har 105 dødsfald blandt bekræftede tilfælde på første side og 106 i divisionstabellen (27. og 29. november har 106 begge steder), og de to sider fordeler døgnets dødsfald blandt mistænkte forskelligt på divisioner. Begge tal står i punktet, og talserien har intet dødstal for 28. november. I meddelelsen 29. november er de samlede mistænkte tilfælde, indlagte og udskrevne steget mere end døgnets nye tal; forskellen ligger i Chattogram-divisionen.
- `mpox-pk` og `difteri-ma`: intet nyt fundet. `live` er ikke sat til `false` i denne kørsel; som kørslen kl. 05.20 skrev, bør næste kørsel fra 30. november sætte `live` til `false`, hvis intet nyt er fundet (for `mpox-pk` står ejerens afgørelse åben i GENNEMGANG.md).
- Sri Lankas forside og DGHS' denguedashboard (502) svarede ikke ved direkte opslag. Hentningsværktøjet er ikke brugt i denne kørsel.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 77c65ff, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.

## 28. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 og 630 er brugt), DGHS' mæslinger (ingen meddelelse nyere end 26. november, som er brugt), WHO SEARO nummer 23 (allerede brugt), WHO WPRO nummer 1071 (allerede brugt; udgaven 27. november https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261127.pdf gav 404), ECDC's Public health events (intet efter 26. november, som er brugt), UKHSA (27. november kun rutineudgivelser; ugeoversigten for uge 47 er brugt), NaTHNaC (intet efter 27. november, som er brugt), CIDRAP (intet nyt ud over det, de forrige kørsler brugte) og Hongkong (27. november myggebårne sygdomme: 2 importerede denguetilfælde og 1 importeret chikungunyatilfælde på en uge, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden GPEI's Polio This Week pr. 25. november https://polioeradication.org/about-polio/polio-this-week/ (rå tekst, se Ændret), DGHS' dengue hos The Business Standard og The Daily Star (ingen tal nyere end 26. november, som er brugt), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 3. november), RIVM's nyheder https://www.rivm.nl/nieuws (intet om udbrud), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 24. november, som er brugt), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), Hongkongs pressemeddelelser om mpox (seneste tilfælde 11. november, allerede brugt), Panamas malaria i medierne (intet nyere end 16. november) og https://globus.nicco.dk/konflikter.json (genereret 28. november kl. 04.23 dansk tid). DK-VET's nyheder https://dkvet.dk/nyheder/ og WHO EMRO's nyheder https://www.emro.who.int/media/news/ gav ingen læsbar liste ved direkte opslag. Robert Koch Instituts Epidemiologisches Bulletin er ikke læst i denne kørsel.

**Ændret**
- `polio`: GPEI's Polio This Week pr. 25. november https://polioeradication.org/about-polio/polio-this-week/ (rå tekst): ingen nye tilfælde af vild poliovirus, fortsat 9 i Pakistan i 2026, og to positive miljøprøver fra Khyber Pakhtunkhwa og Islamabad, indsamlet 20. oktober. Et nyt tilfælde af vaccineafledt type 1 i Lakes i Sydsudan med lammelsesdebut 23. oktober, i alt 20 i 2026, og tre nye af vaccineafledt type 2 i Jonglei, i alt 7. Somalia har fortsat 6 tilfælde af type 2. Vaccineafledt type 2 i miljøprøver fra Kisumu i Kenya (knyttet til en udbredelse fundet i Tanzania), Banadir i Somalia og Kampala i Uganda. Nyt punkt, `cases` (Pakistans dato) og `extra` opdateret.

**Nye**
- Ingen.

**Urørt**
- 59 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `wnv-eu`, `dengue-eu`, `chik-fr` og `cre-eu` (10) uden nyt fra ECDC efter ugerapporterne 20. november, som er brugt, `mpox-hk` (10) uden nyt tilfælde fra CHP, `malaria-pa` (10) uden nyere tal end 16. november, `maesling-am` og `chik-ch` (11) uden nyt fra PAHO eller WHO, `dengue-asien` (12) uden nyt fra National Dengue Control Unit, som ikke kunne læses (se Usikkert), `hanta-ar` (16) uden ny bulletin fundet, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (22) uden ny DON eller ugebulletin fra WHO AFRO, `kolera-ye` (24) uden nyt fra WHO EMRO, `shamonda-fr` (26) uden ny DON, `maesling-bg` (27) uden ny månedsopdatering fra ECDC, `difteri-ma` (29) uden nyere tal end 30. oktober i søgninger efter Marokkos sundhedsministerium, `mpox-pk` (30) uden nyere tal fra Sindhs sundhedsministerium (se Usikkert). `difteri-ng` (65) og `difteri-afro` står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist `IR-IT`: et droneangreb på kuwaitiske militæranlæg 26. november dræbte to italienske teknikere fra Rheinmetall. Italien og Kuwait giver Iran skylden, Iran afviser, ophavet er ikke uafhængigt bekræftet, og angrebet gjaldt ikke italienske styrker. Læst i sidens rå tekst: The Standard (efter AFP) https://www.standardmedia.co.ke/world/article/2001563147/two-italians-killed-in-drone-attack-in-kuwait og Naharnet https://mobile.naharnet.com/stories/en/324051-eu-chief-urges-pressure-on-iran-after-italians-killed-in-drone-strike
- Afvist `IT-KW`: samme angreb. Italien og Kuwait er ikke parter i kampe mod hinanden. The Standard (efter AFP, som ovenfor) og overskriften hos France 24 https://www.france24.com/en/video/20261127-kuwait-two-italians-killed-in-drone-attack
- Afvist `CD-UG`: diplomatisk strid efter den ugandiske hærchefs udtalelser og Ugandas tilbagetrækning fra Lubero. Ugandas styrker står i DR Congo for at støtte den congolesiske hær mod ADF, og ingen kampe mellem landenes styrker er rapporteret. Læst i sidens rå tekst: Arab News (efter AFP) https://www.arabnews.com/world/uganda-to-withdraw-troops-from-dr-congo-amid-diplomatic-spat-3014265 ; Africanews https://www.africanews.com/2026/11/27/uganda-to-withdraw-troops-from-eastern-dr-congo-town-amid-diplomatic-spat/ er afgjort på overskriften.
- Intet godkendt. Det var de eneste tre par med status afventer (8 bekræftede og 87 mistanker).

**Usikkert**
- `mpox-pk`: Dawn skrev 31. oktober https://www.dawn.com/news/2041078/three-year-old-child-tests-positive-for-mpox-in-sindh , at et barn i Karachi testede positiv, og at provinsen har 115 tilfælde og 12 dødsfald i 2026, men uden at nævne, hvem tallene kommer fra. Ikke skrevet. Hændelsen har 30 dage uden nyt punkt i dag og når en måned 29. november. Næste kørsel skal søge igen og ellers sætte `live` til `false`. Se Til gennemgang.
- `difteri-ma` når 30 dage uden nyt punkt 29. november. Næste kørsel skal søge igen og ellers sætte `live` til `false`.
- `dengue-bd`: hverken The Business Standard eller The Daily Star havde DGHS' tal for 27. november ved kørslen. DGHS' denguedashboard gav 502.
- Sri Lankas forside https://www.dengue.health.gov.lk svarede ikke ved direkte opslag og er ikke prøvet gennem hentningsværktøjet i denne kørsel.
- Dawn afviser direkte opslag med 403, men kunne læses gennem hentningsværktøjet.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 2779f44, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `mpox-pk`, skal Dawns 115 tilfælde og 12 dødsfald pr. 31. oktober med, og skal hændelsen lukkes.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 og 630 er brugt), DGHS' mæslinger (ingen meddelelse nyere end 26. november, som er brugt), ECDC's Public health events (intet efter 26. november, som er brugt), UKHSA (intet nyt siden 27. november), NaTHNaC (intet efter 27. november, som er brugt), CIDRAP (intet nyt ud over det, de forrige kørsler brugte; Wisconsins 920 tilfælde og 3 dødsfald står allerede i `maesling-us`) og Hongkong (28. november kun en kampagne om hiv, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden insp.cd's liste over situationsrapporter https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=5&_fields=date,source_url (nyeste nummer 196 pr. 26. november, se Ændret), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 24. november; alarmerne om mpox og A(H5N1) er brugt), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (ugetallet pr. 24. november er brugt, næste ventes i næste uge), søgninger efter Africa CDC's ugerapport (ingen ny fundet), malaria i Panama (intet nyere end tallene pr. 16. november, som er brugt; El País' 6.727 er summen af de syv regioner, der allerede står i `extra`), hantavirus i Argentina (ingen ny bulletin fundet), gul feber i Ghana og Elfenbenskysten (intet nyere end 6. november, som er brugt) og kolera i Zambia (kun NaTHNaC, ingen oprindelig kilde fundet), samt https://globus.nicco.dk/konflikter.json (genereret 28. november kl. 16.23 dansk tid).

**Ændret**
- `ebola-drc`: INSP's situationsrapport 196 https://insp.cd/wp-content/uploads/2026/11/SitRep_N196_26-11-2026_corrige_VF.pdf (læst som tekst og som billede af første side): 12.176 bekræftede tilfælde og 5.978 bekræftede dødsfald pr. 26. november, 87 nye tilfælde (54 i Nordkivu, 27 i Ituri, 3 i Tshopo og 3 i Haut-Uélé) og 35 dødsfald det seneste døgn, heraf 25 i lokalsamfundet, 1.183 i isolation, 3.363 raske og fortsat 69 af 178 sundhedszoner ramt. 12.089 plus 87 giver 12.176, og 5.943 plus 35 giver 5.978. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret (rapport 195 står fortsat som kilde på sit eget punkt).

**Nye**
- Ingen.

**Urørt**
- 59 hændelser uden nyt i kilderne. Rundturen er afgjort i kørslen kl. 05.20.
- `difteri-ng` (65 dage) står åben efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddet igangværende.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (8 bekræftede og 87 mistanker). Intet godkendt eller afvist.

**Usikkert**
- `maesling-bd`: DGHS har ikke lagt meddelelser ud efter 26. november. Tallene tages af næste kørsel, når de kommer.
- `mpox-pk` og `difteri-ma` når 30 dage uden nyt punkt 28. og 29. november. Kørslen kl. 05.20 i morgen skal søge igen og ellers sætte `live` til `false`.
- Hentningsværktøjet er ikke brugt i denne kørsel; alle sider ovenfor er læst ved direkte opslag eller afgjort på søgeresultater.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 67626b8, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.

## 27. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 er brugt), DGHS' mæslinger (ingen meddelelse nyere end 26. november, som er brugt), WHO SEARO nummer 23 (allerede brugt), WHO WPRO nummer 1071 (allerede brugt; næste udgave ventes i dag fredag), ECDC's Public health events (ebola 26. november, se nedenfor; chikungunya 26. november er brugt), UKHSA (ugeoversigten for uge 47 er brugt; ellers kun rutineudgivelser), NaTHNaC (26. november gul feber i Sydsudan, se Nye, og lassafeber i Nigeria, se Nye), CIDRAP (intet nyt ud over det, de forrige kørsler brugte) og Hongkong (intet om smitte). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden ECDC's ebolaopdatering https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-26 (rå tekst, svarede i denne kørsel: 12.021 bekræftede tilfælde og 5.904 dødsfald pr. 24. november, de samme tal som INSP's situationsrapport 194, som `ebola-drc` allerede bruger, og uændrede tal for Kenya, Nigeria og Uganda), DGHS' dengue gengivet af The Business Standard (se Ændret), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om mennesker; nyhederne om sæler med fugleinfluenza og tularæmi hos en hare gælder dyr, og sælerne står allerede i `h5n1-dk`), RIVM's nyheder https://www.rivm.nl/nieuws (kun rapporten NethMap om antibiotikaresistens), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet om udbrud), Sydsudans meldinger gengivet af Radio Tamazuj og Sudans Post (se Nye) og https://globus.nicco.dk/konflikter.json (genereret 27. november kl. 04.23 dansk tid). Robert Koch Instituts Epidemiologisches Bulletin er ikke læst i denne kørsel.

**Ændret**
- `dengue-bd`: 178.140 tilfælde og 527 dødsfald i 2026 efter 1 nyt dødsfald i Dhaka-divisionen og 1.003 nye indlagte på et døgn til kl. 8 26. november. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-rises-527-one-more-dies-1614811 (læst i sidens rå tekst). 177.137 plus 1.003 giver 178.140, og 526 plus 1 giver 527. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.

**Nye**
- `gul-feber-ss`: gul feber i Morobo og Yei counties i Central Equatoria, Sydsudan. Sydsudans nationale folkesundhedsinstitut bekræftede 10. november ved RT-PCR et dødeligt tilfælde hos en 48-årig landmand fra Okaba i Gulumbi Payam, der havde rejst i Ariwara i DR Congo, gengivet af Radio Tamazuj https://www.radiotamazuj.org/en/news/article/fatal-yellow-fever-case-confirmed-in-morobo-county og Sudans Post https://www.sudanspost.com/south-sudan-confirms-yellow-fever-death-in-morobo-county/ (begge læst i sidens rå tekst). NaTHNaC https://travelhealthpro.org.uk/rss-outbreaks.php skriver 26. november, at 9 bekræftede tilfælde, heraf 6 dødsfald, er meldt fra Yei og Morobo i 2026 pr. 22. november. `cases` bruger NaTHNaC mærket `, sekundær`, og `gap` siger, at den oprindelige kilde ikke er fundet. Trin `udbrud`. Prikken står ved Morobo (3,6833 N, 30,7833 Ø), Yei er et sted i hændelsen (4,0950 N, 30,6786 Ø).
- Ikke taget med: lassafeber i Nigeria (NaTHNaC 26. november: 1.226 bekræftede tilfælde og 278 dødsfald pr. 15. november, flere end i samme periode i 2025). Lassafeber er sæsonbetonet i Nigeria, og NCDC's egen vurdering er ikke læst. Se Til gennemgang.

**Urørt**
- 58 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `mpox-pk` (29) uden nyere tal end 29. oktober i søgninger efter Sindhs mpoxtal, `difteri-ma` (28) uden nyere tal end 30. oktober i søgninger efter Marokkos sundhedsministerium, `maesling-bg` (26) uden ny månedsopdatering fra ECDC, `shamonda-fr` (25) og `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (21) uden ny DON, `kolera-ye` (23) uden nyt fra WHO EMRO, `hanta-ar` (15) uden ny bulletin fundet, `dengue-asien` (11) uden nyt fra National Dengue Control Unit, som ikke kunne læses (se Usikkert), `maesling-am` og `chik-ch` (10) uden nyt fra PAHO eller WHO. WHO AFRO's ugebulletin er ikke læst igen i denne kørsel; ved kørslen kl. 17.20 i går var uge 41 fortsat nyeste. `difteri-ng` (64) og `difteri-afro` (42) står derfor fortsat åbne efter undtagelsen i reglen om `live`.

**Mediesporet**
- Afvist `KW-US`: artiklerne handler om iranske droneangreb på Kuwait, hvor to italienere blev dræbt, og om Pentagons undersøgelse af et iransk droneangreb på amerikanske soldater i havnen Shuaiba. Kuwait og USA er ikke parter i kampe mod hinanden. Afgjort på overskrifterne hos The New York Times https://www.nytimes.com/2026/11/26/world/middleeast/italians-killed-iran-drone-attack-kuwait.html og Financial Times https://www.ft.com/content/e5f3128d-5f8b-416c-90d1-2549175cb091 , støttet af CBS News https://www.cbsnews.com/news/pentagon-troops-killed-iran-port-shuaiba-kuwait-families/
- Afvist igen efter udløb `FR-US`: artiklerne handler om en retssag mod Gérard Depardieu (The Irish Times https://www.irishtimes.com/world/europe/2026/11/26/french-actor-gerard-depardieu-to-face-trial-for-rape-court-rules/ ), et forlig om en fransk vingård (The Guardian https://www.theguardian.com/film/2026/nov/25/brad-pitt-angelina-jolie-settle-french-winery-lawsuit ), film og amerikansk indenrigspolitik. Den gamle linje fra 23. oktober er erstattet med den nye dato og grund.
- Intet godkendt. Det var de eneste to par med status afventer (8 bekræftede og 92 mistanker).

**Usikkert**
- `dengue-bd`: The Business Standard skriver for fjerde døgn i træk, at 4.861 er indlagt nu. Tallet er ikke skrevet i punktet.
- `gul-feber-ss`: NaTHNaC's tal pr. 22. november er ikke fundet hos Sydsudans sundhedsministerium, NPHI eller WHO AFRO. Sundhedsministeriets egen meddelelse 10. november er heller ikke fundet; det første tilfælde bygger på to medier, der gengiver den.
- Sri Lankas forside https://www.dengue.health.gov.lk svarede hverken ved direkte opslag eller gennem hentningsværktøjet (forespørgslen om tilladelse blev ikke besvaret). DGHS' denguedashboard gav 502.
- `mpox-pk` og `difteri-ma` når 30 dage uden nyt punkt 28. og 29. november. Kørslen kl. 17.20 eller i morgen skal søge igen og ellers sætte `live` til `false`.
- `ebola-drc`: NaTHNaC's tal pr. 21. november (11.821 og 5.810) er fortsat ikke fundet hos WHO, ECDC eller insp.cd og er ikke skrevet. ECDC 26. november bruger INSP's tal pr. 24. november.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit d4ab815, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: lassafeber i Nigeria, skal den med.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 og 630 er brugt), DGHS' mæslinger (ingen meddelelse nyere end 26. november ved to opslag kl. 17.21 og 17.24), ECDC's Public health events (intet efter 26. november, som er brugt), UKHSA (27. november kun rutineudgivelser), NaTHNaC (27. november difteri i Senegal, se Ændret), CIDRAP (intet nyt ud over det, de forrige kørsler brugte; artiklen om nye mæslingedødsfald i Virginia og Pennsylvania gælder dødsfald, der allerede står i `maesling-us`) og Hongkong (27. november myggebårne sygdomme, kun importerede tilfælde, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden insp.cd's liste over situationsrapporter https://insp.cd/wp-json/wp/v2/media?search=SitRep&per_page=5&_fields=date,source_url (nyeste nummer 195 pr. 25. november, se Ændret), Pennsylvanias sundhedsmyndighed (se Ændret), Senegals sundhedsministerium gengivet af Wakat Séra og SenTV (se Ændret), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 24. november, som er brugt), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), Africa CDC's nyheder https://africacdc.org/news/ (siden gav ingen læsbar liste ved direkte opslag) og https://globus.nicco.dk/konflikter.json (genereret 27. november kl. 16.23 dansk tid).

**Ændret**
- `ebola-drc`: INSP's situationsrapport 195 https://insp.cd/wp-content/uploads/2026/11/SitRep_N195_25-11-2026_corrige_VF.pdf (læst som tekst og som billede af første side): 12.089 bekræftede tilfælde og 5.943 bekræftede dødsfald pr. 25. november, 68 nye tilfælde og 39 dødsfald det seneste døgn, 1.248 i isolation, 3.349 raske og fortsat 69 af 178 sundhedszoner ramt. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret (rapport 194 står fortsat som kilde på sit eget punkt).
- `maesling-us`: Pennsylvanias sundhedsmyndighed 25. november https://www.pa.gov/agencies/health/newsroom/pa-department-of-health-provides-statewide-update-on-measles-out19 (rå tekst): 1.679 tilfælde i 46 counties, 340 indlagte og fortsat 9 bekræftede mæslingeassocierede dødsfald i 2026, 41 nye tilfælde siden 23. november. Nyt punkt, `extra` og `src` opdateret. `cases` og talserien er uændrede (US CDC pr. 24. november).
- `difteri-afro`: Senegals sundhedsministerium opgør i sin bulletin 23. november 619 tilfælde og 18 dødsfald i 65 sundhedsdistrikter i 13 regioner pr. 22. november, flest i Kaolack (127), Dakar (95) og Thiès (74). Gengivet af Wakat Séra https://www.wakatsera.com/senegal-619-cas-de-diphterie-et-18-deces-recenses-dans-13-regions/ og SenTV https://www.sentv.info/diphterie-au-senegal-619-cas-recenses-et-18-deces-les-13-regions-desormais-touchees/ (begge læst i sidens rå tekst), mærket `, medie`, og af NaTHNaC https://travelhealthpro.org.uk/rss-outbreaks.php 27. november. Nyt punkt og `src` opdateret. `cases` (det regionale tal pr. 1. marts) er uændret.

**Nye**
- Ingen.

**Urørt**
- 57 hændelser uden nyt i kilderne. Rundturen er afgjort i kørslen kl. 05.20.
- `difteri-ng` (64 dage) står åben efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddet igangværende.

**Mediesporet**
- Afvist `DK-UA`: artiklerne handler om, at Danmark anklager Rusland for at planlægge et mord på en ukrainsk-amerikansk rapper på dansk jord. Danmark og Ukraine er ikke parter i kampe mod hinanden. Afgjort på overskrift og indledning hos NBC News https://www.nbcnews.com/world/europe/denmark-accuses-russia-plotting-kill-ukrainian-american-rapper-soil-rcna610542 og overskriften hos CBS News https://www.cbsnews.com/news/denmark-accuses-russia-assassination-plot-against-us-ukrainian-citizen/
- Intet godkendt. Det var det eneste par med status afventer (8 bekræftede og 97 mistanker).

**Usikkert**
- `difteri-afro`: Senegals sundhedsministeriums egen bulletin er ikke fundet. Wakat Séra og NaTHNaC kalder de 619 tilfælde bekræftede, SenTV skriver "recensés". Punktet skriver derfor kun tilfælde.
- `maesling-bd`: DGHS havde ikke lagt dagens meddelelse ud ved kørslen. Tallene for 27. november tages af næste kørsel.
- `mpox-pk` når 30 dage uden nyt punkt 28. november og `difteri-ma` 29. november. Kørslen kl. 05.20 i morgen skal søge igen og ellers sætte `live` til `false`.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 806ea67, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.

## 26. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 er brugt), DGHS' mæslinger (meddelelsen 6b06b6c134f2d6299b6ad91e med tallene for 24. november, allerede vurderet kl. 17.20 i går), WHO SEARO nummer 23 (allerede brugt), WHO WPRO nummer 1071 (allerede brugt; næste udgave ventes fredag), ECDC's Public health events (Salmonella Strathcona 25. november, se Ændret; A(H5N1) globalt og A(H9N2) 24. november gælder tilfældene i Guangxi og Henan, som allerede står i `h5n1-gx` og `h9n2-cn` efter WHO WPRO nummer 1071), UKHSA (kun rutineudgivelser; ugeoversigten for denne uge var ikke ude ved kørslen), NaTHNaC (25. november zika i Brasilien, Argentina og Bolivia, mæslinger i USA og kolera i Zambia; intet skrevet, fordi den oprindelige kilde ikke er nævnt), CIDRAP (fugleinfluenza i USA, se Ændret; skruelarve hos kvæg og svin i Texas, kun dyr) og Hongkong (25. november kun RSV, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden ECDC's Salmonella-side https://www.ecdc.europa.eu/en/public-health-events/2023-fwd-00090/2026-11-25 (rå tekst), DGHS' dengue gengivet af The Business Standard (se Ændret), Floridas ugerapport uge 46 https://www.floridahealth.gov/wp-content/uploads/2026/11/fl-arbovirus-report-w46-2026.pdf (se Ændret), ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 16. november, ældre end WHO DON 630), insp.cd's medieliste over situationsrapporter om ebola (nyeste fortsat nummer 168 pr. 29. oktober), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt; nyheden om rævens dværgbændelorm er fra 7. oktober), RIVM's nyheder https://www.rivm.nl/nieuws (intet om udbrud), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet om udbrud), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 24. november, som er brugt) og https://globus.nicco.dk/konflikter.json (genereret 26. november kl. 04.23 dansk tid). Robert Koch Instituts Epidemiologisches Bulletin er ikke læst i denne kørsel.

**Ændret**
- `salmonella-eu`: ECDC https://www.ecdc.europa.eu/en/public-health-events/2023-fwd-00090/2026-11-25 (rå tekst): udbruddet med Salmonella Strathcona ST2559 er fortsat i gang med 270 laboratoriebekræftede tilfælde i 2026 i 14 lande i EU og EØS og 58 i Canada og USA pr. 20. november, ingen dødsfald. Toppen var i august. Desuden 90 tilfælde af monofasisk S. Typhimurium ST34 og 64 af S. Goldcoast fra ti lande, knyttet til små tomater eller rejse til Italien. `live` sat til `true` igen, fordi ECDC kalder udbruddet igangværende. Nyt punkt, `place`, `cases`, `extra`, fire nye steder (Belgien, Tjekkiet, Finland og Spanien, ved hovedstaden som de øvrige lande) og `src` opdateret.
- `dengue-bd`: 177.137 tilfælde og 526 dødsfald i 2026 efter 2 nye dødsfald (1 i Dhaka- og 1 i Mymensingh-divisionen) og 1.152 nye indlagte på et døgn til kl. 8 25. november. 4.861 er fortsat indlagt, og 171.750 er udskrevet i 2026. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/dengue-death-toll-526-2-more-die-1613641 (læst i sidens rå tekst). 175.985 plus 1.152 giver 177.137, og 524 plus 2 giver 526. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.
- `dengue-fl`: Floridas sundhedsmyndighed, ugerapport uge 46 (15. til 21. november) https://www.floridahealth.gov/wp-content/uploads/2026/11/fl-arbovirus-report-w46-2026.pdf (læst som tekst og som billede af siden): 669 lokalt erhvervede tilfælde i 12 counties, 18 nye på en uge, Hillsborough 494 og Pinellas 126, tre med sygdomsdebut i november. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `h5n1-us`: USDA APHIS gengivet af CIDRAP 25. november https://www.cidrap.umn.edu/avian-influenza-bird-flu/uptick-h5n1-avian-flu-activity-continues-across-north-america : 32 fjerkræbesætninger (10 kommercielle og 22 baggårdsbesætninger) og 4,02 millioner fugle på 30 dage, og 26 fund i malkekvægsbesætninger på 30 dage, heraf 17 i Washington. Nyt punkt, `cases` og `src` opdateret, mærket `, sekundær`. Talserien er uændret.

**Nye**
- Ingen.

**Urørt**
- 55 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt), afgjort på de samlede kilder ovenfor og egne søgninger: `dengue-asien` (10) uden nyt fra National Dengue Control Unit, som ikke kunne læses (se Usikkert), `hanta-ar` (14) uden ny bulletin fundet, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (20) uden ny DON eller ugebulletin fra WHO AFRO, `chik-am` (21) uden nyt fra PAHO, `kolera-ye` (22) uden nyt fra WHO EMRO, `shamonda-fr` (24) uden ny DON, `maesling-bg` (25) uden ny månedsopdatering fra ECDC, `difteri-ma` (27) uden nyere tal end 30. oktober, `mpox-pk` (28) uden læst nyere tal (se Usikkert). `difteri-ng` (63) og `difteri-afro` (41) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (8 bekræftede og 86 mistanker). Intet godkendt eller afvist.

**Usikkert**
- Sri Lankas forside https://www.dengue.health.gov.lk svarede hverken ved direkte opslag eller gennem hentningsværktøjet (forespørgslen om tilladelse blev ikke besvaret). Det samme gjaldt Dawns artikel om et nyt mpoxtilfælde i Karachi https://www.dawn.com/news/2007663, så `mpox-pk` er ikke ændret. DGHS' denguedashboard gav 502.
- `mpox-pk` og `difteri-ma` når 30 dage uden nyt punkt 28. og 29. november. Næste kørsler skal søge efter nyt og ellers sætte `live` til `false`.
- `ebola-drc`: NaTHNaC's tal pr. 21. november (11.821 bekræftede og 5.810 dødsfald) er fortsat ikke fundet hos WHO, ECDC eller insp.cd og er ikke skrevet.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit b1044bf, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 er brugt), DGHS' mæslinger (ny meddelelse 26. november, se Ændret), ECDC's Public health events (ebola 26. november, se Usikkert; chikungunya globalt 26. november, se Ændret), UKHSA (ugeoversigten for uge 47, opdateret 26. november, se nedenfor), NaTHNaC (intet efter 25. november, som er set), CIDRAP (intet nyt ud over det, kørslen kl. 05.20 brugte) og Hongkong (25. november kun RSV). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden UKHSA's ugeoversigt uge 47 https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026/outbreaks-under-monitoring-week-47-week-ending-22-november-2026 (ebola i DR Congo med henvisning til INSP's situationsrapport 190, A(H5) i Oregon, kolera i Sydkorea, CCHF i Afghanistan og lungepest på Madagaskar), insp.cd's liste over situationsrapporter (nyeste nummer 194 pr. 24. november, se Ændret og Til gennemgang), ECDC's chikungunyaside https://www.ecdc.europa.eu/en/public-health-events/2025-eip-00043/2026-11-26 (rå tekst), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (opdateret 25. november, læst to gange uafhængigt med hentningsværktøjet efter 403 ved direkte opslag), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 24. november, som er brugt), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), Africa CDC's nyheder https://africacdc.org/news/ (intet nyt med tal) og https://globus.nicco.dk/konflikter.json (genereret 26. november kl. 16.24 dansk tid).

**Ændret**
- `ebola-drc`: INSP's situationsrapport 194 https://insp.cd/wp-content/uploads/2026/11/SitRep_N194_24-11-2026_corrige_VF.pdf (læst som tekst og som billede af første side): 12.021 bekræftede tilfælde og 5.904 bekræftede dødsfald pr. 24. november, 66 nye tilfælde og 37 dødsfald det seneste døgn, 1.092 i isolation, 3.332 raske og 69 af 178 sundhedszoner ramt. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. `cases` bruger nu INSP, som er nyere end WHO DON 630 pr. 17. november.
- `maesling-bd`: DGHS' meddelelse 26. november https://dghs.gov.bd/pages/press-releases/6b0806f005b08a52990f0307 (PDF læst som tekst og som billede): 261.535 mistænkte og 26.476 bekræftede tilfælde, 1.265 dødsfald blandt mistænkte og 106 blandt bekræftede pr. 26. november, døgnet til kl. 8 26. november 1.007 nye mistænkte, 102 nye bekræftede, 7 dødsfald blandt mistænkte og 1 blandt bekræftede. Nyt punkt, nyt punkt i talserien (dødstallet 1.371 er de to rækker lagt sammen efter undtagelsen i reglerne), `cases`, `extra` og `src` opdateret.
- `maesling-us`: US CDC, opdateret 25. november på grund af helligdagen: 6.039 bekræftede tilfælde i 2026 pr. 24. november, heraf 6.021 meldt af 47 jurisdiktioner, 43 udbrud, 97 procent udbrudsrelaterede (5.829 af 6.039) og 9 dødsfald i tabellen. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `chik-am`: ECDC's månedsopdatering https://www.ecdc.europa.eu/en/public-health-events/2025-eip-00043/2026-11-26 (rå tekst): 281.748 tilfælde og 116 dødsfald uden for EU og EØS i 2026 pr. 31. oktober, heraf 225.986 og 116 i Amerika, 10.525 tilfælde og 3 dødsfald i oktober. Nyt punkt, nyt punkt i talserien (samme ECDC-serie som før), `extra` og `src` opdateret. `cases` (PAHO, kun Amerika) er uændret.

**Nye**
- Ingen. Lungepest på Madagaskar (UKHSA uge 47, efter et medie) er ikke taget med, fordi Madagaskar har pest hvert år i sæsonen, og ingen myndighed kalder den usædvanlig.

**Urørt**
- 55 hændelser uden nyt i kilderne. Rundturen er afgjort i kørslen kl. 05.20.
- `difteri-ng` (63 dage) og `difteri-afro` (41 dage) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (8 bekræftede og 100 mistanker). Intet godkendt eller afvist.

**Usikkert**
- ECDC's ebolaopdatering 26. november https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-26 svarede med "The server is temporarily unavailable" ved to direkte opslag, og hentningsværktøjet blev ikke prøvet på den. INSP's egen rapport er brugt i stedet.
- `ebola-drc`: NaTHNaC's tal pr. 21. november (11.821 og 5.810) stammer sandsynligvis fra INSP's situationsrapport 191, som ikke er læst. Ikke skrevet.
- `maesling-bd`: DGHS' meddelelse med overskriften 25. november gentog tallene for 24. november, så døgnet til 25. november er ikke meldt for sig. Det er skrevet i `extra` og i punktet.
- `maesling-us`: US CDC's side siger både "As of November 24" og data "as of 12:00PM on Thursday". Siden bruger 24. november, som står i sætningen med tallet. Næste opdatering ventes 4. december.
- `chik-am`: ECDC skriver nu 20.457 tilfælde i september, mod 20.456 i opdateringen 5. november, og Brasilien med 143.767 tilfælde i 2026 i afsnittet om Amerika, men 135.878 til uge 38 i landeafsnittet. Gamle punkter er ikke rettet.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit c2fa5f0, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: adressen til insp.cd's situationsrapporter i OPDATERING.md finder ikke de nye filnavne.

## 25. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 629 om fugleinfluenza A(H5N1) i USA, offentliggjort 24. november kl. 19 UTC, læserens side svarer, se Ændret; ellers ingen ny DON), DGHS' mæslinger (ingen meddelelse nyere end 24. november, som er brugt), WHO SEARO nummer 23 (allerede brugt), WHO WPRO nummer 1071 (allerede brugt), ECDC's Public health events (intet efter 23. november, som er brugt), UKHSA (24. november kun hedebølger og blodbårne virus; ugeoversigten 19. november er brugt), NaTHNaC (24. november ebola i DR Congo og polio i Syrien, se Usikkert), CIDRAP (tredje mæslingedødsfald i Wisconsin, se Ændret) og Hongkong (24. november en klynge af influenza A på et hospital og et datalæk, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden DGHS' dengue gengivet af The Daily Star (se Ændret), Wisconsins sundhedsministerium (se Ændret), ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 16. november, ældre end WHO DON 630), insp.cd's medieliste over situationsrapporter om ebola (nyeste fortsat nummer 168 pr. 29. oktober), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet om udbrud), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste) og https://globus.nicco.dk/konflikter.json (genereret 25. november kl. 05.23 dansk tid). Statens Serum Instituts liste, DK-VET's nyheder og Sri Lankas forside kunne ikke læses, se Usikkert. RIVM og Robert Koch Instituts Epidemiologisches Bulletin er ikke læst i denne kørsel.

**Ændret**
- `h5n1-wa`: WHO DON 629 https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON629 (læst i WHO's dataudtræk i rå tekst): de tre tilfælde i Washington, meldt til WHO 16. oktober og 4. november. Dødsfaldet er det første i verden efter udsættelse for smittet malkekvæg. Sekventering bekræfter A(H5N1) hos alle tre, virus ligner virus fra malkekvæg i delstaten meget, og der er ingen tegn på smitte mellem mennesker. USA har meldt 75 humane tilfælde af A(H5) siden 2024 pr. 20. november. WHO vurderer risikoen som lav for befolkningen og lav til moderat for personer udsat gennem arbejdet. Nyt punkt, `extra` og `src` opdateret. Sætningen i `gap` om, at det tredje tilfælde kun var bekræftet som A(H5), er fjernet, fordi DON'en bekræfter H5N1. `cases` er uændret.
- `maesling-us`: Wisconsins sundhedsministerium https://www.dhs.wisconsin.gov/news/releases/112426.htm (rå tekst, 24. november): det tredje dødsfald knyttet til udbruddet i 2026, en voksen beboer i Lafayette County. 918 tilfælde og 19 indlagte i 24 counties siden august, 88 nye siden 20. november, og 920 tilfælde, 20 indlagte og 3 dødsfald i hele 2026. Fundet gennem CIDRAP. Nyt punkt, `extra` og `src` opdateret. `cases` og talserien er uændrede (US CDC pr. 19. november).
- `dengue-bd`: 175.985 tilfælde og 524 dødsfald i 2026 efter 4 nye dødsfald (3 i Dhaka- og 1 i Mymensingh-divisionen) og 1.145 nye indlagte på et døgn til kl. 8 24. november. 4.861 er fortsat indlagt, og 170.600 er udskrevet i 2026. DGHS gengivet af The Daily Star (efter UNB) https://www.thedailystar.net/news/healthcare/disease/news/four-die-dengue-1145-hospitalised-24-hours-4332301 (læst i sidens rå tekst). 174.840 plus 1.145 giver 175.985, og 520 plus 4 giver 524. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 56 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt), afgjort på de samlede kilder ovenfor: `dengue-fl` (11) uden ny ugerapport (kommer torsdag), `hanta-ar` (13), `mpox` (14) og `mpox-mo` (15) uden nyt fra ECDC, WHO eller US CDC, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (19) uden ny DON eller ugebulletin fra WHO AFRO, `chik-am` (20) uden nyt fra PAHO, `kolera-ye` (21) uden nyt fra WHO EMRO, `shamonda-fr` (23) uden ny DON, `maesling-bg` (24) uden ny månedsopdatering fra ECDC, `difteri-ma` (26) og `mpox-pk` (27) uden nyere tal, `h5n1-us` (28) uden ny dateret opgørelse fra USDA APHIS. `difteri-ng` (62) og `difteri-afro` (40) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist igen efter udløb `KP-KR`: russiske militærfly i Sydkoreas luftforsvarszone ved Ulleung, hvor en første melding om et nordkoreansk fly blev rettet, Sydkoreas nye sikkerhedsteam og eftersøgningen af et fly bombet af Nordkorea i 1987. Læst i sidens rå tekst: Al Jazeera (efter AP og Reuters) https://www.aljazeera.com/news/2026/11/24/why-s-korea-issued-air-raid-alert-after-russian-jets-flew-near-its-airspace og The Korea Times https://www.koreatimes.co.kr/southkorea/politics/20261124/lees-new-security-team-faces-strains-with-us-tensions-with-north-korea ; NK News https://www.nknews.org/2026/11/seoul-dispatches-team-to-myanmar-to-search-for-plane-bombed-by-north-korea/ er afgjort på overskriften. Den gamle linje fra 13. oktober er erstattet med den nye dato og grund.
- Intet godkendt. Det var det eneste par med status afventer.

**Usikkert**
- `ebola-drc`: NaTHNaC https://travelhealthpro.org.uk/rss-outbreaks.php skriver 24. november 11.821 bekræftede tilfælde og 5.810 dødsfald i DR Congo pr. 21. november, uden at nævne den oprindelige kilde. Hverken WHO, ECDC eller insp.cd har tallet endnu. Tallet er ikke skrevet. WHO DON 630 pr. 17. november står.
- Statens Serum Instituts liste over sygdomsudbrud, DK-VET's nyheder og Sri Lankas forside gav ingen tekst ved direkte opslag, og hentningsværktøjet var ikke tilgængeligt i kørslen (forespørgslen blev ikke godkendt). Ingen af de to veje førte til siderne. DGHS' denguedashboard gav 502.
- `h5n1-us` når 30 dage uden nyt punkt 27. november. Næste kørsler skal søge efter nyt fra USDA APHIS og ellers sætte `live` til `false`.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 4cd5d3a, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: SSI, DK-VET og Sri Lankas forside kunne ikke hentes ad nogen af de to veje i denne kørsel.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen ny DON siden forrige kørsel, DON 629 er brugt), DGHS' mæslinger (en ny meddelelse https://dghs.gov.bd/pages/press-releases/6b06b6c134f2d6299b6ad91e, se Usikkert), ECDC's Public health events (kolera 24. november, se Ændret; fugleinfluenza hos mennesker 24. november og Salmonella Strathcona 25. november er Europa og globalt og ligger til kørslen kl. 05.20), UKHSA (kun rutinerapporter), NaTHNaC (intet efter 24. november, som er set), CIDRAP (intet nyt ud over det, kørslen kl. 05.20 brugte) og Hongkong (intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (to nye alarmer 24. november om mpox og A(H5N1), se Ændret), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (opdateret 20. november med tallene pr. 19. november, som er brugt), US CDC's side om mpox https://www.cdc.gov/monkeypox/situation-summary/index.html (se Ændret), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), Africa CDC's nyheder (intet nyt med tal fundet), ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 16. november, ældre end WHO DON 630), insp.cd's medieliste over situationsrapporter om ebola (nyeste fortsat nummer 168 pr. 29. oktober) og https://globus.nicco.dk/konflikter.json (genereret 25. november kl. 16.23 dansk tid). US CDC's sider er læst med hentningsværktøjet, som virkede i denne kørsel, efter 403 ved direkte opslag.

**Ændret**
- `kolera`: ECDC's månedsopdatering https://www.ecdc.europa.eu/en/public-health-events/2006-eip-00031/2026-11-24 (rå tekst): 319.272 tilfælde og 2.953 dødsfald globalt i 2026 pr. 24. november, 10.973 nye tilfælde og 468 nye dødsfald siden 24. oktober, flest i DR Congo, Nigeria, Tchad, Zambia og Somalia, og et tilfælde i Sydkorea uden udlandsrejse. DR Congo 58.319 tilfælde og 1.718 dødsfald og Nigeria 72.375 og 487 pr. 25. oktober. Nyt punkt, `cases`, `extra` og `src` opdateret. Sætningen i `extra` om, at WHO havde flere dødsfald i Afrika end ECDC globalt, og at Nigeria ikke havde indberettet, er fjernet, fordi den ikke længere passer.
- `h5n1-us`: PAHO's alarm om A(H5N1) https://www.paho.org/sites/default/files/2026/11/2026-11-24-phe-epidemiological-alert-avian-influenza-ah5-final.pdf (PDF læst som tekst): USA har meldt 354 udbrud til WOAH fra 1. januar til 14. november 2026, heraf 278 i fjerkræ og andre tamfugle og 34 i tamme pattedyr. Nyt punkt og `src` opdateret. `cases` er uændret.
- `h5n1-wa`: samme alarm: fire bekræftede humane tilfælde i USA i oktober og november, tre i Washington og ét i Oregon, dødsfaldet 1. november, klade 2.3.4.4b, genotype B3.13, og virus sandsynligvis kommet fra Idaho med kvæg ifølge USDA. 76 humane tilfælde af A(H5) i USA siden april 2022. Nyt punkt, `extra`, `gap` (dødsdatoen kendes nu) og `src` opdateret.
- `mpox-mo`: US CDC https://www.cdc.gov/monkeypox/situation-summary/index.html, opdateret 23. november: over 250 laboratoriebekræftede klade I-tilfælde siden november 2024 i mindst 31 delstater og Puerto Rico, og de fleste nye tilfælde har ikke rejst uden for landet. Nyt punkt, `cases`, `gap` og `src` opdateret.
- `mpox`: PAHO's alarm om mpox https://www.paho.org/sites/default/files/2026/11/24-nov-2026-epi-alert-mpox.pdf (PDF læst som tekst): 3.269 bekræftede tilfælde og 4 dødsfald i 13 lande i Amerika i 2026 til uge 43, over 380 klade Ib-tilfælde i 11 lande, tilsyneladende samfundssmitte med klade Ib i Brasilien (43 tilfælde i Rio de Janeiro) og tegn på samfundssmitte i Canada og Colombia. Nyt punkt og `src` opdateret.

**Nye**
- Ingen. Klade Ib i Brasilien er skrevet i `mpox` og lagt til ejeren, se Til gennemgang.

**Urørt**
- 54 hændelser uden nyt i kilderne. Rundturen er afgjort i kørslen kl. 05.20.
- `difteri-ng` (62 dage) og `difteri-afro` (40 dage) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist igen efter udløb `IR-PK`: dommen i New York over en pakistansk mand for et plot støttet af Iran mod Trump, Irans angreb på Bahrain og Indiens forhold til Israel. Læst: BBC https://www.bbc.co.uk/news/articles/cm15ezz8n394o ; The Express Tribune https://tribune.com.pk/story/2640962/us-judge-hands-pakistani-27-year-sentence-in-trump-assassination-plot er afgjort på overskriften. Den gamle linje fra 26. oktober er erstattet med den nye dato og grund.
- Afvist `BH-KW`: Irans missil- og droneangreb på både Bahrain og Kuwait; landene er ikke parter mod hinanden. Læst: The Jerusalem Post http://www.jpost.com/middle-east/iran-news/article-915324 (overskrift og artikeldata) og Al Jazeera https://www.aljazeera.com/news/liveblog/2026/11/18/iran-war-live-kuwait-says-intercepting-hostile-drone-attacks (overskrift og indledning); The New York Times og The Wall Street Journal har samme indhold i overskriften.
- Intet godkendt. Det var de to par med status afventer.

**Usikkert**
- `maesling-bd`: DGHS' nye meddelelse 6b06b6c134f2d6299b6ad91e har overskriften med datoen 24. november og nøjagtig de samme tal som meddelelsen 24. november, der er brugt (1.283 nye mistænkte, 68 nye bekræftede, 9 dødsfald). Den er ikke skrevet som et nyt døgn. Dagens tal for 25. november var ikke ude ved kørslen.
- `ebola-drc`: NaTHNaC's tal pr. 21. november (11.821 bekræftede og 5.810 dødsfald) er fortsat ikke fundet hos WHO, ECDC eller insp.cd og er ikke skrevet.
- `mpox-mo`: PAHO skriver efter US CDC over 200 klade I-tilfælde og formodet indenlandsk smitte i mindst 16 jurisdiktioner. US CDC's egen side har nu over 250 og nævner ikke antallet af jurisdiktioner. Siden bruger US CDC.
- Kontrollens advarsel om tal i `cases` uden opgørelsesdato gav ingen hændelser i denne kørsel.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 0b4a64f, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `mpox`: skal samfundssmitte med klade Ib i Brasilien have sin egen hændelse?

## 24. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 628 om cVDPV1 i Syrien, offentliggjort 23. november kl. 19 UTC, læserens side svarer, se Ændret; ellers DON 630 fortsat nyeste brugte), DGHS' mæslinger (ingen meddelelse nyere end 23. november, som er brugt), WHO SEARO nummer 23 (allerede brugt), WHO WPRO nummer 1071 (allerede brugt), ECDC's Public health events (intet efter 23. november, som er brugt), UKHSA (kun rutinerapporter 23. november; ugeoversigten 19. november er brugt), NaTHNaC (intet efter 20. november, som er brugt), CIDRAP (nye mæslingedødsfald i Virginia og Pennsylvania, se Ændret; ebola i DR Congo efter seks måneder, se Usikkert) og Hongkong (23. november legionærsyge, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden DGHS' dengue gengivet af The Business Standard (se Ændret), Pennsylvanias og Virginias sundhedsmyndigheder (se Ændret), ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 15. november, ældre end WHO DON 630), Africa CDC's nyhed om seks måneder med ebola https://africacdc.org/news-item/six-months-on-accessing-hard-to-reach-communities-key-to-halting-ebola-outbreak/ (kun afrundede tal), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om smitte hos mennesker), RIVM's nyheder https://www.rivm.nl/nieuws (intet om udbrud), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet om udbrud), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 17. november) og https://globus.nicco.dk/konflikter.json (genereret 24. november kl. 04.23 dansk tid). Robert Koch Instituts Epidemiologisches Bulletin er ikke læst i denne kørsel.

**Ændret**
- `polio-sy`: WHO DON 628 https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON628 (læst i WHO's dataudtræk i rå tekst): tre bekræftede tilfælde af cirkulerende vaccineafledt poliovirus type 1 pr. 13. november og VDPV1 hos tre kontakter uden lammelse. WHO skriver, at isolaterne er genetisk forbundne og viser smitte fra person til person, en ny udbredelse uden forbindelse til VDPV1 i en miljøprøve fra Al-Mayadin i februar 2026. 12 nye tilfælde af akut slap lammelse fra flere steder i Deir Ez Zor 9. til 20. november undersøges. Trinnet flyttet fra `udbrud` til `smitte` på WHO's dokumentation af smitte fra person til person. Nyt punkt, `extra`, `gap`, `naeste` (fordi trinnet flyttede sig) og `src` opdateret. `cases` er uændret (GPEI pr. 18. november, samme tal).
- `dengue-bd`: 174.840 tilfælde og 520 dødsfald i 2026 efter 2 nye dødsfald og 1.367 nye indlagte på et døgn til kl. 8 23. november. 4.929 er fortsat indlagt, og 169.391 er udskrevet i 2026. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-reaches-520-2-more-die-1611626 (læst i sidens rå tekst). 173.473 plus 1.367 giver 174.840, og 518 plus 2 giver 520. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.
- `maesling-us`: Pennsylvanias sundhedsmyndighed https://www.pa.gov/agencies/health/newsroom/pennsylvania-department-of-health-confirms-ninth-measles-associa (rå tekst): niende mæslingeassocierede dødsfald, en uvaccineret beboer i Centre County, 1.638 tilfælde i 46 counties, 330 indlagte og 49 nye tilfælde siden 18. november, pr. 23. november. Virginias sundhedsmyndighed https://www.vdh.virginia.gov/news/public-relations-contacts/2026-news-releases/vdh-1st-measles-death-2026/ (rå tekst, 20. november): delstatens første mæslingeassocierede dødsfald i 2026, et barn mellem 0 og 4 år. Fundet gennem CIDRAP. To nye punkter, `extra` og `src` opdateret. `cases` og talserien er uændrede (US CDC pr. 19. november). CIDRAP's samlede tal på 13 dødsfald meldt af delstaterne er ikke skrevet, fordi det er CIDRAP's egen sammentælling.

**Nye**
- Ingen.

**Urørt**
- 56 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt), afgjort på de samlede kilder ovenfor: `hanta-ar` (12), `mpox` (13) og `mpox-mo` (14) uden nyt fra ECDC, WHO eller US CDC, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (18) uden ny DON eller ugebulletin fra WHO AFRO, `chik-am` (19) uden nyt fra PAHO, `kolera-ye` (20) uden nyt fra WHO EMRO, `shamonda-fr` (22) uden ny DON, `maesling-bg` (23) uden ny månedsopdatering fra ECDC, `difteri-ma` (25) og `mpox-pk` (26) uden nyere tal, `h5n1-us` (27): USDA APHIS' side over fund i fjerkræ gav 403 ved direkte opslag, og en søgning gav ingen dateret opgørelse. `difteri-ng` (61) og `difteri-afro` (39) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist `LY-RU`: Ukraines angreb med syv søgående droner på den russiske korvet Merkury og transportskibet Angara ud for Benghazi 22. november; Libyen er kun stedet. Læst i sidens rå tekst: NBC News https://www.nbcnews.com/world/ukraine/ukraine-sinks-russian-warship-merkury-libya-naval-drones-war-rcna610822 ; The Washington Post https://www.washingtonpost.com/world/2026/11/23/ukraine-says-it-sank-russian-warship-off-coast-libya-far-front-line/ og Le Monde https://www.lemonde.fr/en/le-monde-africa/article/2026/11/23/attacks-on-two-russian-ships-in-libyan-waters-mark-new-turn-in-ukraine-war_6787337_124.html er afgjort på overskriften (Le Monde afviste maskinel hentning).
- Afvist `LY-UA`: samme angreb, Libyen er ikke part. Samme artikler.
- Afvist igen efter udløb `IQ-IR`: irakiske regeringsstyrkers overtagelse af Kataib Hezbollahs højborg Jurf al-Sakhar efter en aftale formidlet af Iran, og et droneangreb på iransk-kurdiske oppositionsbaser i Sulaymaniyah, hvor angriberen ikke er bekræftet. Læst: Al Jazeera https://www.aljazeera.com/news/2026/11/22/what-next-for-iraqs-push-against-militias-following-jurf-al-sakhar-deal og Middle East Eye https://www.middleeasteye.net/live-blog/live-blog-update/two-drones-target-iranian-kurdish-opposition-bases-iraq-sources-say (efter Reuters). The National gav ingen brødtekst ved maskinel hentning.
- Intet godkendt. Det var de tre par med status afventer.

**Usikkert**
- `ebola-drc`: CIDRAP skriver 23. november efter Africa CDC 11.793 bekræftede tilfælde og 5.779 dødsfald "this weekend". Africa CDC's egen side har kun "more than 11 000 cases and 5400 deaths", og opgørelsesdatoen er ikke fundet. Tallet er ikke skrevet. WHO DON 630 pr. 17. november står.
- `polio-sy`: WHO DON 628 minder om, at international spredning af polio fortsat er en international sundhedskrise, og at de midlertidige anbefalinger gælder Syrien. `alvor` er ikke sat; lagt til ejeren i GENNEMGANG.md.
- `h5n1-us`, `mpox-pk` og `difteri-ma` nærmer sig 30 dage uden nyt punkt.
- Sri Lankas forside svarede ikke ved direkte opslag, og DGHS' denguedashboard gav 502.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 806b641.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `polio-sy`: skal hændelsen have `alvor` 4 som `polio`, nu hvor WHO DON 628 henviser til den internationale sundhedskrise?

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 629 om fugleinfluenza A(H5N1) i USA står i WHO's dataudtræk, men offentliggøres først 24. november kl. 19 UTC og er ikke brugt; ellers ingen ny DON siden forrige kørsel), DGHS' mæslinger (meddelelsen 24. november, se Ændret), ECDC's Public health events (intet efter 23. november, som er brugt), UKHSA (24. november kun hedebølger og blodbårne virus), NaTHNaC (intet efter 20. november, som er brugt), CIDRAP (mæslingedødsfald i Virginia og Pennsylvania og ebola efter seks måneder, begge set i forrige kørsel; kort nyt om fugleinfluenza hos et menneske i Oregon, som allerede står i `h5n1-wa` efter Oregon Health Authority og ECDC 23. november) og Hongkong (24. november en klynge af influenza A på et hospital, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), Africa CDC's nyheder https://africacdc.org/news/ (intet nyt med tal), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 17. november), ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 16. november, ældre end WHO DON 630), insp.cd's medieliste over situationsrapporter om ebola (nyeste fortsat nummer 168 pr. 29. oktober) og https://globus.nicco.dk/konflikter.json (genereret 24. november kl. 16.23 dansk tid). US CDC's mæslingetal kommer en gang om ugen, og udgaven pr. 19. november er brugt.

**Ændret**
- `maesling-bd`: DGHS' meddelelse 24. november https://dghs.gov.bd/pages/press-releases/6b055fe805b08a52990dc60c (PDF-bilaget læst som tekst og som billede af siden): 259.190 mistænkte og 26.300 bekræftede tilfælde siden 15. marts, 1.256 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 1.283 nye mistænkte, 68 nye bekræftede og 9 dødsfald blandt mistænkte (3 i Dhaka, 3 i Sylhet, 1 i Chattogram, 1 i Barishal og 1 i Khulna). 231.999 indlagt og 223.158 udskrevet. Bekræftede i alt står som 26.300 i begge tabeller. 257.907 plus 1.283 giver 259.190, og 1.247 plus 9 giver 1.256. Nyt punkt, nyt punkt i talserien (dødstal 1.256 plus 105 efter undtagelsen i reglerne for tal), `cases`, `extra` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 58 hændelser uden nyt i kilderne. Rundturen er afgjort i kørslen kl. 05.20.
- `difteri-ng` (61 dage) og `difteri-afro` (39 dage) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist `HT-US`: dommen i Florida over en præst for medvirken til mordet på Haitis præsident og tre salvadoranske soldater, der døde ved en ulykke i Haiti. Læst: BBC https://www.bbc.com/news/articles/cm702q0lg50po og Al Jazeera (AP) https://www.aljazeera.com/news/2026/11/24/bukele-shares-details-on-deaths-of-salvadoran-troops-in-haiti-intervention
- Afvist `BD-MM`: Den Internationale Domstols afgørelse om folkedrab mod rohingyaerne. Læst: The Jakarta Post http://www.thejakartapost.com/world/2026/11/20/myanmar-guilty-of-genocide-against-rohingya-says-top-un-court og El País https://english.elpais.com/international/2026-11-19/the-uns-top-court-finds-myanmars-military-killed-thousands-of-rohingya-and-subjected-them-to-extreme-violence.html
- Afvist `EE-FI`: Ukraines droneangreb på russiske skibe ud for Libyen og i Den Finske Bugt. Læst: Arab News (Reuters) https://www.arabnews.com/middle-east/ukraine-sinks-russian-warship-in-libya-as-conflict-spreads-beyond-europe-3013640 ; Fox News https://www.foxnews.com/world/zelenskyy-hails-exemplary-ukrainian-operation-sinking-russian-warship-libya er afgjort på overskriften.
- Afvist `GB-IN`: indbrud på et kongeligt landsted i England og en danseforestilling. Læst: NBC News https://www.nbcnews.com/world/united-kingdom/prince-william-princess-kate-home-break-in-sandringham-arrests-police-rcna611060 og Arab News https://www.arabnews.com/world/2-men-arrested-over-suspected-burglary-at-prince-william-and-kates-country-home-in-eastern-england-3013862
- Afvist `DK-US`: det russiske plot mod en ukrainsk-amerikansk rapper i Danmark og sikkerhedsaftalen om Grønland. Læst: CBS News (AFP) https://www.cbsnews.com/news/denmark-accuses-russia-assassination-plot-against-us-ukrainian-citizen/ og The Independent https://www.independent.co.uk/news/world/europe/kyivstoner-russia-assassination-attempt-us-rapper-ukraine-b3088943.html
- Afvist `FI-UA`: det formodede ukrainske droneangreb på fragtskibet Sparta II, der drev ind i finsk farvand. Læst: BBC https://www.bbc.co.uk/news/articles/cj752ddve27ko og Arab News (Reuters) https://www.arabnews.com/world/russian-cargo-ship-under-tow-after-being-hit-by-drones-arrives-in-st-petersburg-3013787 . France 24 afviste maskinel hentning.
- Afvist `LT-RU`: luftalarm i Kaliningrad og russiske påstande om droner fra Litauens retning, som Litauen afviser. Læst: The New Zealand Herald https://www.nzherald.co.nz/world/nato-calls-urgent-meeting-as-russia-tensions-escalate/TJOT7RZCXREU5PYQ3B3KCABYSE/ og The Hindu https://www.thehindu.com/news/international/a-russian-attack-destroyed-an-apartment-building-in-dymer-near-kyiv-killing-two-as-kaliningrad-sounded-a-rare-air-alert/article71731042.ece
- Afvist `RU>EE` (militær støtte): ukrainske angreb på russiske skibe og estiske skibe, der hjalp med at slukke en brand; ingen levering af militært udstyr. Læst: Arab News (Reuters) ovenfor og CNA https://www.channelnewsasia.com/world/russia-starts-towing-ship-hit-drones-in-baltic-finland-says-6573286 (afgjort på overskriften).
- Intet godkendt. Det var de otte par med status afventer.

**Usikkert**
- WHO DON 629 om A(H5N1) i USA er ikke offentliggjort på læserens side endnu og er lagt til næste kørsel.
- Sri Lankas forside svarede ikke ved direkte opslag, og DGHS' denguedashboard gav 502.
- Kørslen arbejder fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 1a80efd, fordi add_repo ikke findes i kørslen.

**Til gennemgang**
- Intet nyt.

## 23. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 630 20. november fortsat nyeste og brugt), DGHS' mæslinger (ingen meddelelse nyere end 21. november, som er brugt), WHO SEARO nummer 23 (allerede brugt), WHO WPRO nummer 1071 for 20. november (nu tilgængelig, se Ændret og Nye), ECDC's Public health events (intet efter 20. november, som er brugt), UKHSA (intet nyt efter 20. november; ugeoversigten 19. november er brugt), NaTHNaC (intet efter 20. november, som er brugt), CIDRAP (ingen nye overskrifter om hændelserne på siden siden forrige kørsel) og Hongkong (22. og 23. november intet om smitte på siden). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden Floridas ugerapport uge 45 https://www.floridahealth.gov/wp-content/uploads/2026/11/fl-arbovirus-report-w45-2026.pdf (se Ændret), DGHS' dengue gengivet af The Business Standard og The Daily Star (se Ændret), Statens Serum Instituts liste over sygdomsudbrud https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud (senest redigeret 3. november, intet nyt), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om smitte hos mennesker), RIVM's nyheder https://www.rivm.nl/nieuws (intet om udbrud), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet om udbrud), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste) og https://globus.nicco.dk/konflikter.json (genereret 23. november kl. 04.23 dansk tid).

**Ændret**
- `dengue-bd`: 173.473 tilfælde og 518 dødsfald i 2026 efter 2 nye dødsfald og 1.519 nye indlagte på et døgn til kl. 8 22. november. 5.070 er fortsat indlagt, og 167.885 er udskrevet i 2026. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-rises-518-two-more-die-1610626 og The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/2-die-dengue-1519-hospitalised-24-hours-4330456 (begge læst i sidens rå tekst, samme tal). 171.954 plus 1.519 giver 173.473, og 516 plus 2 giver 518. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.
- `h9n2-cn`: WHO WPRO nummer 1071 https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261120.pdf (læst med pdftotext): et nyt tilfælde hos et barn i Henan med symptomdebut 24. oktober efter kontakt med fjerkræ på et marked med levende fjerkræ, hvor en miljøprøve ved boden var positiv for influenza A(H9). Alle tre nære kontakter er testet negative, og barnet er rask. 191 tilfælde siden 2015, heraf 188 i Kina, og 2 dødsfald. Nyt punkt, `cases`, `extra` og `src` opdateret; nummer 1070 står fortsat på sit eget punkt.
- `dengue-fl`: Floridas ugerapport uge 45 (8. til 14. november): 651 lokalt erhvervede tilfælde i 12 counties, 27 nye på en uge, Hillsborough 487 og Pinellas 116, DENV-2 i 592 og DENV-3 i 4. 624 plus 27 giver 651. Myndigheden skriver fortsat, at antallet af nye tilfælde under undersøgelse er faldet. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.

**Nye**
- `h5n1-gx`: fugleinfluenza A(H5N1) hos en voksen mand bosat i Quang Ninh i Vietnam, fundet ved sundhedskontrollen i grænsehavnen Dongxing i Guangxi 2. november med symptomdebut 1. november. Prøven ved grænsen var positiv i Kina, senere prøver i Vietnam negative. Ingen kendt kontakt med fjerkræ eller dyr, to husstandskontakter negative. WHO WPRO nummer 1071. Trin `udbrud`, `gap` beskriver den ukendte smittekilde og de negative prøver i Vietnam.

**Urørt**
- 55 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt), afgjort på de samlede kilder ovenfor og søgninger: `hanta-ar` (11) uden nyere Boletín Epidemiológico Nacional fundet, `mpox` (12) uden ny opdatering fra ECDC eller WHO, `mpox-mo` (13) og `h5n1-us` (26) uden nyt fra US CDC i CIDRAP, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (17) uden ny DON eller ugebulletin fra WHO AFRO, `chik-am` (18) uden nyt fra PAHO, `kolera-ye` (19) uden nyt fra WHO EMRO, `shamonda-fr` (21) uden ny DON, `maesling-bg` (22) uden ny månedsopdatering fra ECDC, `difteri-ma` (24) uden nyere tal, `mpox-pk` (25) uden nyere tal fra Sindh fundet ved søgning. `difteri-ng` (60) og `difteri-afro` (38) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist `DK-RU`: et russisk efterretningsplot om at dræbe en ukrainsk-amerikansk rapper i Danmark, som dansk politi forhindrede, og Danmarks udvisning af Ruslands forsvarsattaché, ikke kampe mellem landenes styrker. Læst i sidens rå tekst: https://www.independent.co.uk/news/world/europe/kyivstoner-russia-assassination-attempt-us-rapper-ukraine-b3088943.html og https://www.arabnews.com/world/poland-says-russia-allegedly-twice-tried-to-kill-a-ukrainian-american-rapper-3013591 (efter AP og Reuters). Politico Europe gav ingen tekst ved maskinel hentning.
- Afvist `MC-US`: henrettelser i Texas og Florida og samme russiske plot mod rapperen; Monaco er ikke part. Læst: https://www.latimes.com/world-nation/story/2026-11-19/texas-execution-took-over-hour-as-staff-struggled-to-find-vein og Arab News ovenfor.
- Afvist `AU-GB`: bosætteres brandangreb på landsbyer på Vestbredden efter britiske og australske sanktioner, en nekrolog og en svæveflyulykke i Skotland. Læst: https://www.rte.ie/news/middle-east/2026/1122/1600216-west-bank-fires/ , https://www.arabnews.com/middle-east/israel-investigates-west-bank-fires-blamed-on-settlers-3013496 og https://www.smh.com.au/national/god-s-warrior-fred-nile-was-never-afraid-to-take-up-the-fight-20261122-p5d9da.html ; The Guardian-artiklen er afgjort på adressen.
- Intet godkendt. Det var de tre par med status afventer.

**Usikkert**
- `h5n1-gx`: hændelsen står i Kina ved Dongxing, hvor prøven blev taget og meldt, selv om manden bor i Vietnam. Smittekilden er ukendt, og de senere prøver i Vietnam var negative. Lagt til ejeren i GENNEMGANG.md. Hverken Kinas eller Vietnams egen udmelding er fundet ved søgning.
- Sri Lankas forside https://www.dengue.health.gov.lk/ kunne ikke hentes ad nogen af de to veje: direkte opslag gav nulstillet forbindelse, og hentningsværktøjet kunne ikke læse sidens robots.txt. DGHS' denguedashboard gav 502.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 0c9f247.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `h5n1-gx`: skal tilfældet stå i Kina (Dongxing) eller Vietnam (Quang Ninh)?

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 630 20. november fortsat nyeste brugte; DON 628 om cVDPV1 i Syrien er markeret FREMTID til kl. 19 UTC og er ikke brugt), DGHS' mæslinger (meddelelserne 22. og 23. november, se Ændret), ECDC's Public health events (fugleinfluenza A(H5N1) hos mennesker i USA 23. november, se Ændret; overblikket over luftvejsvirus uge 46 uden betydning for siden), UKHSA (kun rutinerapporter 23. november), NaTHNaC (intet efter 20. november, som er brugt), CIDRAP (mæslinger i Wisconsin og Pennsylvania og ebola i Uganda og Sydsudan, alle allerede dækket af US CDC's tal pr. 19. november, Pennsylvanias ottende dødsfald 18. november og WHO DON 630) og Hongkong (23. november legionærsyge, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 17. november), Africa CDC (ingen ny ugerapport fundet ved søgning), insp.cd's medieliste over DR Congos situationsrapporter (nyeste fortsat nummer 168 pr. 29. oktober), Venezuelas sundhedsministerium (bulletin for uge 45 findes endnu ikke) og https://globus.nicco.dk/konflikter.json (genereret 23. november kl. 16.24 dansk tid).

**Ændret**
- `maesling-bd`: DGHS' meddelelse 22. november https://dghs.gov.bd/pages/press-releases/6b028b30ace001488a650ed4: 256.586 mistænkte og 26.136 bekræftede tilfælde, 1.247 dødsfald blandt mistænkte og 105 blandt bekræftede, 1.162 nye mistænkte, 76 nye bekræftede og 9 dødsfald blandt mistænkte på et døgn (Dhaka 4, Chattogram 3, Sylhet 1, Khulna 1). Meddelelsen 23. november https://dghs.gov.bd/pages/press-releases/6b04194096fdaee72fa96eb8: 257.907 mistænkte og 26.232 bekræftede, 1.321 nye mistænkte, 96 nye bekræftede og ingen nye dødsfald, fortsat 1.247 og 105. 230.791 indlagte og 222.019 udskrevne siden 15. marts. Begge PDF-bilag læst som tekst og som billede, og bekræftede i alt er ens i begge tabeller. 255.424 plus 1.162 giver 256.586, og plus 1.321 giver 257.907. To nye punkter, to nye punkter i talserien (dødstallet 1.352 er de to rækker lagt sammen efter reglen), `cases`, `extra` og `src` opdateret.
- `h5n1-wa`: ECDC 23. november https://www.ecdc.europa.eu/en/public-health-events/2024-irv-00003/2026-11-23 (læst i sidens rå tekst): tilfældet i Morrow County i Oregon er en voksen ansat på en kommerciel malkekvægsbedrift med influenza A(H5) i køerne, fik øjenirritation i uge 45, prøven fra bindehinden blev bekræftet af US CDC, og der er ingen nye tilfælde blandt nære kontakter. Nyt punkt, `gap` præciseret (subtypen er fortsat ikke oplyst, kun A(H5)), ECDC 23. november tilføjet i `src`.

**Nye**
- Ingen.

**Urørt**
- 57 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `h5n1-us` (26) uden nyere opgørelse fra USDA APHIS fundet ved søgning, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (17) uden ny DON eller ugebulletin fra WHO AFRO, `chik-am` (18) uden nyt fra PAHO, `mpox-mo` (13) og `hanta-ar` (11) uden nyt i kilderne ovenfor. De øvrige hændelser i rundturen (`mpox`, `shamonda-fr`, `kolera-ye`, `difteri-ma`, `mpox-pk`, `maesling-bg`) blev slået op kl. 05.20 i dag uden nyt. `difteri-ng` (60) og `difteri-afro` (38) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist `DE-UA` (afvisningen 14. oktober var udløbet): artiklerne handler om Coalition of the Willing-topmødet i Berlin 19. november om støtte til Ukraine og fredsforhandlinger med Rusland og om et prorussisk netværk, der hverver irere til Ruslands skyggekrig, ikke om kampe mellem Tysklands og Ukraines styrker. Læst i sidens rå tekst: Al Jazeera https://www.aljazeera.com/news/2026/11/19/european-leaders-unite-in-berlin-to-reaffirm-support-for-ukraine, BBC https://www.bbc.co.uk/news/articles/ckzd9nln5e6go og The Irish Times https://www.irishtimes.com/opinion/2026/11/23/opinion-the-pro-russian-network-seeking-irish-recruits/
- Intet godkendt. Det var det eneste par med status afventer.

**Usikkert**
- `ebola-drc`: CIDRAP skrev 20. november 11.645 tilfælde og 5.683 dødsfald efter US CDC. US CDC's situationsside gav 403 ved direkte opslag og kom ikke frem ved søgning, så hentningsværktøjet kunne ikke bruges. Opgørelsesdatoen er ukendt, og tallet er ikke skrevet. WHO DON 630 pr. 17. november står.
- Kvalitet: kontrollen viser ingen advarsler om tal i `cases` uden opgørelsesdato, så vagtplanens tre hændelser kunne ikke udpeges. Knudepunkternes koordinater er tjekket mod hændelsernes placering uden tegn på ombyttet længde- og breddegrad; de fjerne knudepunkter hører til hændelser i flere lande.
- Sri Lankas forside svarede ikke ved direkte opslag, og DGHS' denguedashboard gav 502.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 407eca4. GitHubs API afviser opslag i Actions for det repo, så udrulningen kan ikke følges derfra; se GENNEMGANG.md.

**Til gennemgang**
- Nyt i GENNEMGANG.md: kørslen kan ikke følge udrulningen i Actions.

## 22. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 630 20. november fortsat nyeste og brugt), DGHS' mæslinger (meddelelsen 21. november brugt kl. 17.20, ingen nyere), WHO SEARO nummer 23 (allerede brugt), WHO WPRO nummer 1070 (allerede brugt; nummer 1071 for 20. november gav 404), ECDC's Public health events (intet efter 20. november, som er brugt), UKHSA (intet nyt efter 20. november; ugeoversigten 19. november er brugt), NaTHNaC (intet efter 20. november, som er brugt), CIDRAP (ingen nye overskrifter om hændelserne på siden siden forrige kørsel) og Hongkong (intet om smitte i dag og i går). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 15. november, ældre end WHO DON 630), Statens Serum Instituts liste over sygdomsudbrud (intet nyt), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om smitte hos mennesker), RIVM's nyheder https://www.rivm.nl/nieuws (intet om udbrud), US CDC's side om Cyclospora https://www.cdc.gov/cyclosporiasis/cases/index.html (læst med hentningsværktøjet, fortsat opdateret 23. oktober), DGHS' dengue gengivet af The Daily Star (se Ændret) og https://globus.nicco.dk/konflikter.json (genereret 22. november kl. 04.23 dansk tid).

**Ændret**
- `dengue-bd`: 171.954 tilfælde og 516 dødsfald i 2026 efter 3 nye dødsfald (2 i Dhaka- og 1 i Khulna-divisionen) og 1.674 nye indlagte på et døgn til kl. 8 21. november. 5.574 er fortsat indlagt. DGHS gengivet af The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/3-die-dengue-1674-hospitalised-24-hours-4329561 (læst i sidens rå tekst). 170.280 plus 1.674 giver 171.954, og 513 plus 3 giver 516. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 57 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt), afgjort på de samlede kilder ovenfor: `hanta-ar` (10) uden ny bulletin fundet, `mpox` (11) uden ny opdatering fra ECDC eller WHO, `mpox-mo` (12) og `h5n1-us` (25) uden nyt fra US CDC i CIDRAP, `dengue-fl` (15) uden nyere ugerapport fundet, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (16) uden ny DON eller ugebulletin fra WHO AFRO, `chik-am` (17) uden nyt fra PAHO, `kolera-ye` (18) uden nyt fra WHO EMRO, `shamonda-fr` (20) uden ny DON, `maesling-bg` (21) uden ny månedsopdatering fra ECDC, `difteri-ma` (23) og `mpox-pk` (24) uden nyere tal, `cyclospora-us` (30) uden nyt: US CDC's side er fortsat opdateret 23. oktober med 20.996 tilfælde, 1.161 indlagte og 2 dødsfald, og siden opdateres ikke længere ugentligt. `difteri-ng` (59) og `difteri-afro` (37) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist igen efter udløb `MX-US`: den mexicanske hærs anholdelse af en narkoboss på FBI's liste over de mest eftersøgte og den efterfølgende kartelvold i Mexico, ikke kampe mellem Mexicos og USA's styrker. Læst i sidens rå tekst: https://www.euronews.com/2026/11/21/mexico-captures-fbis-most-wanted-cartel-boss-el-chapo-isidro-triggering-violence og https://nyheder.tv2.dk/udland/2026-11-21-mexico-anholder-en-af-fbis-ti-mest-eftersoegte (efter Ritzau); overskriften fra The New York Times i stregens `art` siger det samme.
- Afvist igen efter udløb `IL-JO`: et meningsindlæg om Jordans forhold til Syrien, et meningsindlæg om Gaza, en dom i Jordan for et angreb på en kirke og israelsk opbringning af personer, der krydsede Det Døde Hav fra Jordan. Læst: https://www.arabnews.com/opinion/a-unified-syria-is-jordans-best-security-policy-3012413 (rå tekst) og overskrifterne fra Associated Press og i24NEWS i stregens `art`; i24NEWS afviste maskinel hentning.
- Afvist `GB-JO`: en voldtægtssag ved en britisk domstol, et meningsindlæg om Gaza og et interview. Læst: https://punchng.com/four-convicted-of-sexually-abusing-woman-drugged-by-husband-in-uk/ (rå tekst, Jordan er ikke nævnt) og adresserne fra The Guardian, The Sydney Morning Herald og The Telegraph i stregens `art`; The Guardian svarede ikke med tekst ved maskinel hentning.
- Intet godkendt. Det var de tre par med status afventer.

**Usikkert**
- `dengue-bd`: kun The Daily Star havde 21. november ved gennemgangen; The Business Standard havde endnu ingen artikel for dagen.
- `cyclospora-us`: hændelsen har 30 dage uden nyt punkt i dag og bliver advaret fra i morgen. US CDC skriver, at siden ikke længere opdateres ugentligt, fordi antallet af smittede er faldet markant. `live` er ikke ændret i denne kørsel; næste kørsel vurderer det efter reglen om `live`.
- Dengue i Peru: fortsat ikke oprettet. En søgning gav kun medier og PAHO's ældre situationsrapporter, ikke en peruviansk myndighed, der kalder sæsonen usædvanlig.
- Sri Lankas forside svarede fortsat ikke ved direkte opslag, og DGHS' denguedashboard gav 502.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen, og GitHubs API afviste opslag under begge navne. Kørslen arbejder gennem git mod mikkelnicco/globus-nicco-dk på det seneste commit d629e06.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 630 20. november fortsat nyeste og brugt, ingen ny siden forrige kørsel), DGHS' mæslinger (ingen meddelelse nyere end 21. november, også ved nyt opslag kl. 17.23), ECDC's Public health events (intet efter 20. november, som er brugt), UKHSA (intet nyt efter 20. november), NaTHNaC (intet efter 20. november, som er brugt), CIDRAP (US CDC's mæslingetal, se Ændret) og Hongkong (22. november en sag om invasiv meningokoksygdom, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html og Cyclospora-side https://www.cdc.gov/cyclosporiasis/cases/index.html (begge læst med hentningsværktøjet; direkte opslag gav 403 og tom side), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 17. november), Africa CDC (ingen ugerapport for november fundet) og https://globus.nicco.dk/konflikter.json (genereret 22. november kl. 16.23 dansk tid).

**Ændret**
- `maesling-us`: US CDC's side, opdateret 20. november: 5.838 bekræftede tilfælde i 2026 pr. 19. november, heraf 5.820 meldt af 47 jurisdiktioner, 43 udbrud i 2026, 96 procent af tilfældene (5.629 af 5.838) hører til et udbrud, og 6 dødsfald i tabellen. Tallet stemmer med CIDRAP, der 21. november skrev 5.838 efter 426 nye. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. Fordelingen på udbrud startet i 2025 og 2026 og tallet for internationale besøgende er fjernet fra `extra`, fordi de ikke er læst i den nye udgave.
- `cyclospora-us`: `live` sat til `false` efter reglen om `live`: intet nyt i en måned. US CDC's side er fortsat opdateret 23. oktober og skriver, at den ikke længere opdateres ugentligt, fordi antallet af smittede er faldet markant. Nyt punkt med US CDC som kilde.

**Nye**
- Ingen.

**Urørt**
- 56 hændelser uden nyt i kilderne.
- `difteri-ng` (59 dage) og `difteri-afro` (37 dage) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende.

**Mediesporet**
- Afvist `FI-RU`: formodede ukrainske droneangreb på russiske skibe i Den Finske Bugt, hvoraf et brændende russisk fragtskib på vej mod Kaliningrad drev ind i finsk farvand 21. november, ikke kampe mellem Finlands og Ruslands styrker. Læst: https://www.aljazeera.com/video/newsfeed/2026/11/22/russian-ship-attacked-by-drone-in-baltic-sea-off-finland og Yle https://yle.fi/a/74-20256496 og https://yle.fi/a/74-20256796 om angrebet 12. november på et russisk krigsskib nær Gogland (alle i sidens rå tekst). CNN og France 24 afviste maskinel hentning.
- Intet godkendt. Det var det eneste par med status afventer.

**Usikkert**
- `maesling-us`: US CDC's tabel over indlæggelser har tomme felter for 2026, og dødstallet 6 er mærket som foreløbigt. Wisconsins nye tal efter CIDRAP's overskrift er ikke læst hos delstaten.
- Kvalitet: kontrollen viser ingen advarsler om tal i `cases` uden opgørelsesdato, så vagtplanens tre hændelser kunne ikke udpeges. Knudepunkternes koordinater er tjekket for ombyttet længde- og breddegrad uden fund.
- Dengue i Peru: fortsat ikke oprettet; peruvianske myndigheders egen opgørelse er ikke læst.
- Sri Lankas forside svarede fortsat ikke ved direkte opslag, og DGHS' denguedashboard gav 502.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 3e6684e.

**Til gennemgang**
- Intet nyt.

## 21. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 630 20. november om ebola i DR Congo, Kenya og Nigeria, ny, læserens side svarer, se Ændret), DGHS' mæslinger (meddelelsen 20. november brugt kl. 17.20, ingen nyere), WHO SEARO nummer 23 (allerede brugt), WHO WPRO nummer 1070 (allerede brugt; nummer 1071 for 20. november gav 404), ECDC's Public health events (ugerapporterne 20. november om dengue, chikungunya og West Nile, se Ændret; ebola og H9N2 19. november er brugt), UKHSA (ugeoversigten for uge 46 er brugt; ellers rabies, dødelighed og kuldevarsel), NaTHNaC (20. november: vaccineafledt poliovirus type 2 i en miljøprøve i Israel, se `polio`, og dengue i Peru, se Usikkert), CIDRAP (fugleinfluenza hos et menneske i Oregon, se Ændret; GPEI's ugeoversigt, se Ændret; US CDC's mæslingetal, se Usikkert) og Hongkong (20. november intet nyt om smitte på siden). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden GPEI Polio This Week pr. 18. november https://polioeradication.org/about-polio/polio-this-week/ (se Ændret), RIVM's side om ebola https://www.rivm.nl/en/ebola/current-information (opdatering 12. november, se `ebola-nl`), Oregon Health Authority (se Ændret), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 17. november), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (kun folkesundhedsefterretning og antimikrobiel resistens), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om smitte hos mennesker), RIVM's nyheder https://www.rivm.nl/nieuws (intet om udbrud), DGHS' dengue gengivet af The Business Standard (se Ændret) og https://globus.nicco.dk/konflikter.json (genereret 21. november kl. 04.23 dansk tid).

**Ændret**
- `ebola-drc`: WHO DON 630 https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON630 (læst i WHO's dataudtræk i rå tekst): 11.613 bekræftede tilfælde, heraf 5.678 dødsfald, og 3.148 raske pr. 17. november i 68 sundhedszoner i otte provinser, smitte de seneste 21 dage i 48 zoner. Ituri 7.946 og 3.751, Nordkivu 2.996 og 1.654, Haut-Uélé 534 og 231, Tshopo 109 og 35. Watsa i Haut-Uélé er senest ramt. 452 af 720 dødsfald siden 28. oktober skete i lokalsamfundet. Generaldirektøren fastslog 18. november, at udbruddet fortsat er en international sundhedskrise. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. `alvor` er uændret 4.
- `ebola-ke`: WHO DON 630: fortsat 9 bekræftede tilfælde og 2 dødsfald pr. 17. november, det sidste tilfælde udskrevet 11. november, nedtællingen på 42 dage er i gang, intet nyt tilfælde siden 19. oktober, 135 kontakter, alle færdige med opfølgningen 11. november. Nyt punkt, `cases`, `extra` og `src` opdateret.
- `ebola-ng`: WHO DON 630: patienten udskrevet i Genève 11. november efter to negative PCR-test, alle 62 kontakter færdige med opfølgningen pr. 13. november, nedtællingen på 42 dage er i gang. Nyt punkt og `src`.
- `ebola-gb`: WHO DON 630: Storbritannien meldte 18. november, at sundhedsarbejderen er rask og udskrevet. Nyt punkt, `extra`, `gap` og `src` opdateret. Den britiske regerings egen udmelding er ikke fundet ved søgning på gov.uk.
- `ebola-nl`: lukket som besluttet 20. oktober: 42 dage efter RIVM's melding 10. oktober om negativ test, uden sekundære tilfælde. RIVM's opdatering 12. november nævner ingen nye tilfælde i Nederlandene. Nyt punkt med RIVM som kilde, `live` sat til `false`.
- `wnv-eu`: ECDC 20. november https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00019/2026-11-20 (rå tekst): 2.057 tilfælde i 236 områder i 20 lande pr. 18. november, ét nyt område. Italien 783, Grækenland 463, Frankrig 205, Spanien 150, Rumænien 140, Nederlandene 80. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `dengue-eu`: ECDC 20. november https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00017/2026-11-20 (rå tekst): ingen nye tilfælde pr. 18. november, fortsat Italien 76 og Frankrig 8; to klynger i Italien og én i Frankrig er aktive. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `chik-fr`: ECDC 20. november https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00016/2026-11-20 (rå tekst): 216 tilfælde i Frankrig pr. 18. november efter tre nye, 31 klynger, 10 aktive, Prayssac 40 og Cavalaire-sur-Mer 35. Italiens klynge er lukket. Nyt punkt, `cases`, `extra` og `src` opdateret. `chik-ch` er uændret, ECDC gentager kun de fire tilfælde.
- `dengue-bd`: 170.280 tilfælde og 513 dødsfald i 2026 efter 3 nye dødsfald (2 i Chattogram- og 1 i Barishal-divisionen) og 1.347 nye indlagte på et døgn til kl. 8 20. november. 5.617 fortsat indlagt, 164.150 udskrevet. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-claims-3-more-lives-24hrs-toll-hits-513-1608956 (læst i sidens rå tekst). 168.933 plus 1.347 giver 170.280. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.
- `polio-sy`: GPEI pr. 18. november: tre tilfælde af cirkulerende vaccineafledt poliovirus type 1 i Deir Al Zour med lammelsesdebut 6., 15. og 18. oktober, officielt meldt som en ny udbredelse. Nyt punkt, `cases`, `gap` og `src` opdateret.
- `polio`: GPEI pr. 18. november: Tchad 4 nye tilfælde af vaccineafledt type 2, i alt 13, Nigeria 2 nye af type 3, i alt 19, Syrien 3 af type 1, miljøprøver med type 2 i Israel og Somalia og vild type 1 i miljøprøver i Pakistan, fortsat 9 tilfælde. Nyt punkt og `extra` opdateret.
- `h5n1-wa`: Oregon Health Authority 19. november https://www.oregon.gov/oha/ERD/Pages/OHA-confirms-states-first-human-case-of-avian-influenza-of-2026-11.19.2026.aspx (rå tekst): delstatens første humane tilfælde af højpatogen fugleinfluenza i 2026, knyttet til malkekvæg i Morrow County, milde symptomer, ikke indlagt. Fundet gennem CIDRAP. Nyt punkt, `gap` og `src` opdateret. `cases` gælder Washington og er ikke ændret.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt), afgjort på de samlede kilder ovenfor: `mpox` (10) uden ny opdatering fra ECDC eller WHO, `mpox-mo` (11) og `h5n1-us` (24) uden nyt fra US CDC eller USDA i CIDRAP, `dengue-fl` (14) uden nyere ugerapport fundet, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (15) uden ny DON eller ugebulletin fra WHO AFRO, `chik-am` (16) uden nyt fra PAHO, `kolera-ye` (17) uden nyt fra WHO EMRO, `shamonda-fr` (19) uden ny DON, `maesling-bg` (20) uden ny månedsopdatering fra ECDC, `difteri-ma` (22) og `mpox-pk` (23) uden nyere tal, `cyclospora-us` (29) uden nye tal; den når 30 dage 22. november. `difteri-ng` (58) og `difteri-afro` (36) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 kalder udbruddene igangværende.

**Mediesporet**
- Godkendt `SY>SA` (militær støtte): Syrien har sendt militære rådgivere, trænere og soldater til Saudi-Arabien efter forsvarsaftalen 4. november; en syrisk embedsmand bekræfter over for SANA, at soldater er sendt til træning og rådgivning. Læst: https://www.aljazeera.com/features/2026/11/9/syria-confirms-sending-troops-to-saudi-arabia-amid-battle-against-houthis (efter AP og SANA) og http://www.jpost.com/middle-east/article-914267 (efter Reuters og SANA), begge i sidens rå tekst. Parret var afvist 22. oktober, fordi soldaterne endnu ikke var sendt. Lagt til ejeren i GENNEMGANG.md.
- Afvist igen efter udløb `PL-UA`: russiske missiler mod Ukraine, hvoraf et landede i Polen. Læst: https://www.cbsnews.com/news/ukraine-war-russia-intentional-provocation-poland-missiles-nato/ og BBC's artikel https://www.bbc.co.uk/news/articles/cqx2x9dklxnro (læst 20. november); Le Monde afviste maskinel hentning.
- Afvist igen efter udløb `HT-SV`: salvadoranske soldater udsendt mod bandevold i Haiti, to dræbt under håndtering af sprængstof, og en aftale om fængsler. Læst: https://www.aljazeera.com/news/2026/11/20/two-salvadoran-soldiers-killed-in-haiti-while-handling-explosives og https://www.nbcnews.com/world/haiti/two-salvadorans-killed-haiti-handling-explosives-first-official-deaths-rcna610493
- Afvist `FR-RU`: franske ikke-kæmpende militærfolk i Ukraine og Ruslands reaktion. Læst: https://www.naharnet.com/stories/en/323873-why-france-is-sending-soldiers-into-ukraine-and-how-russia-is-responding (rå tekst) og overskriften fra France 24; France 24 afviste maskinel hentning.
- Afvist igen efter udløb `JP-US`: en overlevende fra Pearl Harbor, kunstig intelligens og en filmrolle. Afgjort på overskrifterne og adresserne i stregens `art` i https://globus.nicco.dk/konflikter.json
- Det var de fem par med status afventer.

**Usikkert**
- `dengue-bd`: kun The Business Standard kunne læses; Dhaka Tribune gav 403, og The Daily Star's artikel for 20. november blev ikke fundet. Dhaka Tribunes overskrift har også 3 dødsfald og 1.347 indlagte.
- `maesling-us`: CIDRAP skriver, at US CDC nu har 5.838 tilfælde efter 426 nye. US CDC's side gav 403 ved direkte opslag og er ikke læst. Tallet er ikke skrevet ind og overlades til kl. 17.20.
- Dengue i Peru: NaTHNaC skriver 112.610 tilfælde og 148 dødsfald i 2026 pr. 8. november, 238 procent over samme periode 2025. Peruvianske myndigheders egen opgørelse er ikke læst, så der er ikke oprettet en hændelse. Overlades til kl. 17.20.
- `wnv-eu`: ECDC har 463 tilfælde i Grækenland pr. 18. november mod 470 pr. 11. november uden forklaring. Begge står, som ECDC skriver dem.
- `SY>SA`: begge artikler bygger på nyhedsbureauer (AP og Reuters) og SANA, men på to forskellige bureauer og en officiel syrisk bekræftelse.
- Sri Lankas forside svarede fortsat ikke ved direkte opslag, og DGHS' denguedashboard gav 502.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen, og GitHubs API afviste opslag under det navn. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 82c4002.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `SY>SA`: tæller syriske rådgivere og trænere i Saudi-Arabien som levering af tropper?

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 630 20. november fortsat nyeste og brugt kl. 05.20, ingen ny siden forrige kørsel), DGHS' mæslinger (meddelelsen 21. november, ny, se Ændret), ECDC's Public health events (intet efter 20. november, som er brugt), UKHSA (intet nyt efter 20. november), NaTHNaC (intet efter 20. november), CIDRAP (Wisconsin og US CDC's mæslingetal, se Usikkert; Uganda og Sydsudan forbereder sig på ebola, ingen tilfælde) og Hongkong (20. november intet nyt om smitte på siden). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (seneste er alarmen 17. november om sæsoninfluenza, intet om hændelserne på siden), Africa CDC's ugerapporter https://africacdc.org/download/africa-cdc-epidemic-intelligence-weekly-report-october-2026/ (nyeste 25. oktober, ingen for november) og US CDC's mæslingeside https://www.cdc.gov/measles/data-research (kunne ikke læses, se Usikkert).

**Ændret**
- `maesling-bd`: DGHS' meddelelse 21. november https://dghs.gov.bd/pages/press-releases/6b015ffb4dd0494621a83be5 (PDF-bilaget læst med pdftotext og som billede af siden): 255.424 mistænkte og 26.060 bekræftede tilfælde, 1.238 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 831 nye mistænkte, 94 nye bekræftede og 2 dødsfald blandt mistænkte, 1 i Dhaka- og 1 i Khulna-divisionen. 228.466 indlagt og 219.718 udskrevet siden 15. marts. Bekræftede i alt er 26.060 i begge tabeller. Nyt punkt, nyt punkt i talserien (255.424 og 1.238 plus 105 giver 1.343), `cases`, `extra` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 57 hændelser uden nyt i kilderne.
- `difteri-ng` (58 dage) og `difteri-afro` (36 dage) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 fortsat er den nyeste og kalder udbruddene igangværende. `cyclospora-us` (29) når 30 dage 22. november.

**Mediesporet**
- Afvist igen efter udløb `DJ-SA`: den saudisk-ledede koalitions angreb på Hodeidah og Houthi-bevægelsens angreb på Saudi-Arabien; Djibouti er hverken part eller nævnt. Læst i sidens rå tekst: https://www.thenationalnews.com/news/2026/11/20/un-yemen-saudi-houthis-hodeidah/ , https://www.al-monitor.com/originals/2026/11/saudi-coalition-launches-special-operation-yemens-houthis-vow-reprisals (efter AFP) og https://gulfnews.com/world/mena/middle-east-war-6-key-updates-uae-residents-need-to-know-this-evening-november-20-1.500755450 ; heller ikke The Hindu og Ynetnews i stregens `art` nævner Djibouti.
- Intet godkendt. Det var det eneste par med status afventer.

**Usikkert**
- `maesling-us`: CIDRAP skriver, at USA nærmer sig 6.000 tilfælde. US CDC's side gav 403 ved direkte opslag, og hentningsværktøjet fik ikke lov til at hente den. Tallet 5.412 pr. 12. november står uændret.
- Dengue i Peru: overladt fra kl. 05.20. Peruvianske myndigheders egen opgørelse er ikke læst, og kun NaTHNaC (sekundær) sammenligner med 2025. Ingen hændelse oprettet.
- Kvalitet: kontrollen viser ingen advarsler om tal i `cases` uden opgørelsesdato i denne udgave, så vagtplanens tre hændelser kunne ikke udpeges. Koordinater er ikke gennemgået ud over `maesling-bd`, som er uændret.
- Sri Lankas forside svarede fortsat ikke ved direkte opslag, og DGHS' denguedashboard gav 502.

**Til gennemgang**
- Intet nyt.

## 20. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 627 17. november fortsat nyeste og brugt), DGHS' mæslinger (meddelelsen 19. november brugt kl. 17.20, ingen nyere), WHO SEARO nummer 23 for 2. til 15. november (ny, se Ændret), WHO WPRO nummer 1070 (allerede brugt; nummer 1071 for 20. november gav 404), ECDC's Public health events (posten om H9N2 19. november https://www.ecdc.europa.eu/en/public-health-events/2019-eip-00007/2026-11-19 gælder samme tilfælde i Hunan, som `h9n2-cn` fik 19. november; ebolaposten 19. november er brugt), UKHSA (ugeoversigten for uge 46 er brugt; ellers kun overvågningsstatistik og influenzavaccination), NaTHNaC (intet efter 19. november, som er brugt; dengue i Indien, se Usikkert), CIDRAP (senatorer beder om en undersøgelse af Cyclospora-udbruddet, ingen nye tal; et dødsfald af mæslinger i Pennsylvania venter på US CDC's ugetal) og Hongkong (19. og 20. november intet om smitte hos mennesker). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 17. november), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (kun folkesundhedsefterretning og antimikrobiel resistens), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om smitte hos mennesker), RIVM's nyheder https://www.rivm.nl/nieuws (intet om udbrud), DGHS' dengue gengivet af The Business Standard og The Daily Star (se Ændret) og https://globus.nicco.dk/konflikter.json (genereret 20. november kl. 04.23 dansk tid).

**Ændret**
- `dengue-bd`: 168.933 tilfælde og 510 dødsfald i 2026 efter 2 nye dødsfald, begge i Dhaka-divisionen, og 1.615 nye indlagte på et døgn til kl. 8 19. november. 5.617 er fortsat indlagt, og 162.806 er udskrevet i 2026. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-510-2-more-die-1607791 og The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/2-more-die-dengue-1615-hospitalised-day-4328146 (begge læst i sidens rå tekst); de to er enige om 168.933, 510, 1.615, 5.617 og Dhaka-divisionen. 167.318 plus 1.615 giver 168.933. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.
- `dengue-bd`: WHO SEARO nummer 23 https://cdn.who.int/media/docs/default-source/searo/whe/wherepib/2026_23_searo_epi_bulletin.pdf (læst med pdftotext): uge 46 gav 12.596 mistænkte tilfælde og 38 dødsfald mod 12.984 og 34 i uge 45 og 6.454 tilfælde i uge 46 2025, og IEDCR melder, at DENV-3 udgør 80,4 procent i 2026, mens DENV-2 var den hyppigste i 2025 (48,5 procent). Nyt punkt 17. november om skiftet i serotype, `extra`, `pathogen` (fra "serotype ikke oplyst" til "overvejende DENV-3") og `src` opdateret. Trinnet er ikke flyttet, fordi kilden ikke dokumenterer ændret smitsomhed.
- `dengue-asien`: WHO SEARO nummer 23 pr. 16. november: Sri Lanka 1.410 mistænkte tilfælde i uge 45 mod 1.324 i uge 44 og 777 i samme uge 2025, og 5.536 tilfælde i oktober. Nyt punkt, `extra` og `src` opdateret. `cases` står fortsat med National Dengue Control Units tal pr. 30. oktober.

**Nye**
- Ingen.

**Urørt**
- 56 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `h5n1-wa` og `mpox-mo` (10) uden nyt fra US CDC eller USDA ved gennemgangen, `dengue-fl` (13) uden ugerapport for uge 45 og 46 (begge adresser gav 404, og søgning gav ingen nyere end uge 44), `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (14) uden ny DON eller ugebulletin fra WHO AFRO, `ebola-gb` (15) uden nyt fra UKHSA, `chik-am` (15) uden nyt fra PAHO efter 20. oktober, `kolera-ye` (16) uden nyt fra WHO EMRO, `shamonda-fr` (18) uden ny DON, `maesling-bg` (19) uden ny månedsopdatering fra ECDC, `difteri-ma` (21) og `mpox-pk` (22) uden nyere tal, `h5n1-us` (23) og `cyclospora-us` (28) uden nye tal; `cyclospora-us` når 30 dage 22. november. `difteri-ng` (57) og `difteri-afro` (35) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 kalder udbruddene igangværende. `ebola-nl` (41) lukkes 21. november som besluttet.

**Mediesporet**
- Afvist `GB-OM`: angreb på tankskibe i Hormuzstrædet nord for Khasab meldt af den britiske flådes UKMTO, en savnet sømand og Omans mægling mellem USA og Iran, ikke kampe mellem Storbritanniens og Omans styrker. Læst: https://www.hurriyetdailynews.com/us-strikes-iran-as-gulf-states-report-new-attacks-229541 , https://www.arabnews.com/middle-east/jordan-coordinates-with-uae-and-oman-in-search-for-missing-sailor-3012969 og https://www.middleeasteye.net/live-blog/live-blog-update/crew-abandon-gas-tanker-hormuz-after-being-hit-projectile-sources-say (alle i sidens rå tekst).
- Afvist `US>IR` (militær støtte): USA's opbygning af styrker omkring Iran, ikke levering af våben eller udstyr fra USA til Iran. Læst: https://www.middleeasteye.net/live-blog/live-blog-update/us-builds-forces-around-iran-can-it-sustain-another-war (rå tekst) og overskrifterne fra Euronews og Hindustan Times.
- Afvist `PK-US`: en dom i USA over en pakistansk statsborger og Pakistans udenrigsminister om regional sikkerhed. Læst: https://www.geo.tv/latest/691558-us-judge-sentences-asif-merchant-to-27-years-over-alleged-iran-backed-plot-to-kill-trump og https://www.euronews.com/2026/11/19/new-regional-security-architecture-will-also-benefit-europe-pakistani-fm-tells-euronews (rå tekst).
- Afvist `FR-GB`: retssager, en kunstsamling og en bunker fra Anden Verdenskrig. Afgjort på overskrifterne og adresserne i stregens `art` i https://globus.nicco.dk/konflikter.json
- Intet godkendt. Det var de fire par med status afventer.

**Usikkert**
- `dengue-bd`: begge medier skriver 5.617 fortsat indlagte 19. november, samme tal som 16. og 18. november. Tallet står, som de skriver det.
- Dengue i Indien: NaTHNaC og WHO SEARO skriver 104.004 tilfælde i 2026 til og med oktober mod 91.015 i samme periode 2025. Ingen myndighed kalder sæsonen usædvanlig, så der er ikke oprettet en hændelse.
- Robert Koch Instituts oversigt over Epidemiologisches Bulletin kunne ikke læses ved direkte opslag. Sri Lankas forside svarede fortsat ikke, og DGHS' denguedashboard gav 502.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 763dddb.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `dengue-asien`: `naeste` siger, at Sri Lanka toppede i september, men WHO SEARO har 5.536 tilfælde i oktober mod National Dengue Control Units 5.230 i september.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 627 17. november fortsat nyeste og brugt), DGHS' mæslinger (meddelelsen 20. november, se Ændret), ECDC's Public health events (intet efter 19. november, som er brugt), UKHSA (20. november kun dødelighedsstatistik og kuldevarsel; ugeoversigten for uge 46 er brugt), NaTHNaC (intet efter 19. november, som er brugt), CIDRAP (Pennsylvanias ottende dødsfald af mæslinger, se Ændret) og Hongkong (20. november: 2 importerede denguetilfælde fra Vietnam og Cambodja, intet på siden berørt). Delene `dengue` (502), `lk` og `ont` fejlede. Desuden WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste; en artikel 20. november om Sydsudans beredskab mod Bundibugyo-virus melder ingen tilfælde), søgning efter Africa CDC's ugentlige rapport (intet nyere fundet), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 17. november), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat 5.412 pr. 12. november, opdateret 13. november, læst med hentningsværktøjet; direkte opslag gav ingen tekst) og https://globus.nicco.dk/konflikter.json (genereret 20. november kl. 16.24 dansk tid).

**Ændret**
- `maesling-bd`: DGHS 20. november: 254.593 mistænkte og 25.966 bekræftede tilfælde, 1.236 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde efter 1.185 nye mistænkte, 85 nye bekræftede og 5 dødsfald blandt mistænkte (2 i Dhaka-, 2 i Sylhet- og 1 i Mymensingh-divisionen) på et døgn til kl. 8 20. november. 227.675 indlagt og 218.910 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6b005daeace001488a64bd39 (PDF-bilaget læst som tekst med pdftotext og som billede af begge sider). Bekræftede i alt står som 25.966 i begge tabeller. Første side nævner kun Sylhet 2 og Dhaka 2 under flest dødsfald, divisionstabellen har desuden 1 i Mymensingh og i alt 5. Nyt punkt, nyt punkt i talserien (dødstallet 1.341 er de to rækker lagt sammen, som `extra` forklarer), `cases`, `extra` og `src` opdateret. Adressen fra 19. november er fjernet fra `src`, fordi punktet 19. november selv bærer den.
- `maesling-us`: Pennsylvanias sundhedsmyndighed bekræftede 18. november delstatens ottende mæslingeassocierede dødsfald, en uvaccineret beboer i Clinton County: 1.589 tilfælde i 46 counties, 315 indlagte, 28 nye tilfælde siden 16. november, dødsfald i Clinton (1), Jefferson (2), Lancaster (3), Mifflin (1) og Montour (1). Kilde: https://www.pa.gov/agencies/health/newsroom/pa-department-of-health-confirms-eighth-measles-associated-death (læst i sidens rå tekst). Fundet gennem CIDRAP. Nyt punkt, `extra` og `src` opdateret. `cases` står fortsat med US CDC's tal pr. 12. november.

**Nye**
- Ingen.

**Urørt**
- 56 hændelser uden nyt i kilderne.
- Rundtur ikke gentaget; kl. 05.20 gennemgik den samme dag. `difteri-ng` (57) og `difteri-afro` (35) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 kalder udbruddene igangværende. `ebola-nl` (41) lukkes 21. november som besluttet.

**Mediesporet**
- Afvist `PL-RU`: et russisk krydsermissil, et formodet missil mere og en drone krænkede polsk luftrum og styrtede ned i det sydøstlige Polen under et russisk angreb på Ukraine, uden skader. Polen kalder det en provokation, men der er ingen kampe eller angreb mellem landenes styrker. Læst: https://www.bbc.co.uk/news/articles/cqx2x9dklxnro (rå tekst) og https://www.aljazeera.com/video/newsfeed/2026/11/20/poland-hit-by-at-least-one-russian-missile-says-polish-govt Afgørelsen er lagt til ejeren i GENNEMGANG.md.
- Afvist igen efter udløb `DJ-YE`: krigen i Yemen mellem Houthi-bevægelsen og regeringsstyrkerne ved Hodeidah og Bab el-Mandeb; Djibouti er ikke nævnt i artiklernes tekst. Læst: https://www.dw.com/en/yemen-anti-houthi-forces-pull-back-as-rebels-advance/a-79953692 , https://naharnet.com/stories/en/323923-saudi-coalition-issues-hodeida-evacuation-warning-sparking-houthi-threats og https://www.irishtimes.com/world/middle-east/2026/11/15/iranian-drone-attacks-on-bahrain-ramp-up-pressure-on-us-to-end-war/ (alle i sidens rå tekst).
- Intet godkendt. Det var de to par med status afventer.

**Kvalitet**
- Kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato, så ingen hændelser fik kilde og dato af den grund. Ingen nye koordinater i kørslen.

**Usikkert**
- `maesling-us`: CIDRAP skriver, at USA har 11 mæslingeassocierede dødsfald i 2026 efter Pennsylvanias ottende, mens US CDC's tabel fortsat har 6. Begge tal står, som kilderne skriver dem; CIDRAP's tal er ikke skrevet ind.
- `PL-RU`: afvisningen bygger på reglen om direkte kampe eller angreb mellem parternes styrker. Se GENNEMGANG.md.
- Repoet er ikke tilføjet som nicco-dk/globus-nicco-dk i kørslen. Opslag i GitHubs API under det navn blev afvist; kørslen arbejder gennem mikkelnicco/globus-nicco-dk, som viderestiller til nicco-dk.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `PL-RU`: skal et russisk missil, der rammer polsk territorium uden at ramme polske styrker, tælle som angreb mellem landene?
- Nyt i GENNEMGANG.md: `tools/par-tjek.json` har `DJ-YE` to gange under `afvist`.

## 19. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 627 17. november fortsat nyeste og brugt), DGHS' mæslinger (meddelelsen 18. november brugt kl. 17.20, ingen nyere), WHO SEARO nummer 22 (allerede brugt; nummer 23 gav 404), WHO WPRO nummer 1070 pr. 13. november (ny, se Ændret; ingen nye H5N1-tilfælde i regionen), ECDC's Public health events (ny post 18. november om carbapenemresistente Enterobacterales, se Ændret; ellers intet efter 16. november, som er brugt), UKHSA (kun vejledninger om virale hæmoragiske febre og SFTS, statistik, radon og kuldevarsel), NaTHNaC (intet efter 18. november, som er brugt; dengue i Vanuatu, se Usikkert), CIDRAP (WHO's tale om ebola og H9N2 i Kina, se Ændret; et dødsfald af mæslinger i Pennsylvania venter på US CDC's ugetal) og Hongkong (et importeret mpoxtilfælde 18. november, se Ændret). Delene `dengue` (404) og `lk` fejlede fortsat. Desuden ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 15. november), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), UKHSA's ugeoversigt https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026 (uge 45 fortsat nyeste, opdateret 12. november), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 17. november), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (kun antimikrobiel resistens og mental sundhed), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om smitte hos mennesker), US CDC's sider om H5 (opdateret 5. november, 74 tilfælde siden 2024) og Cyclospora (opdateret 23. oktober), DGHS' dengue gengivet af The Business Standard og The Daily Star (se Ændret) og https://globus.nicco.dk/konflikter.json (genereret 19. november kl. 04.23 dansk tid).

**Ændret**
- `dengue-bd`: 167.318 tilfælde og 508 dødsfald i 2026 efter 1 nyt dødsfald i Dhaka-divisionen og 1.674 nye indlagte på et døgn til kl. 8 18. november. 5.617 er fortsat indlagt, og 161.193 er udskrevet i 2026. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-rises-508-one-more-dies-1606711 og The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/one-more-dies-dengue-1674-hospitalised-24-hours-4327221 (begge læst i sidens rå tekst); de to er enige om 167.318, 508, 1.674, 5.617 og Dhaka-divisionen. 165.644 plus 1.674 giver 167.318. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.
- `cre-eu`: ECDC offentliggjorde 18. november fjerde opdatering af risikovurderingen https://www.ecdc.europa.eu/en/publications-data/rapid-risk-assessment-carbapenem-resistant-enterobacterales-fourth-update (siden og PDF'en læst i rå tekst): andelen af carbapenemresistente K. pneumoniae-isolater med både yersiniabactin og aerobactin steg fra 3,3 til 21,2 procent mellem 2019 (1.261 isolater) og CRE25 (1.700 isolater) i 29 lande, og andelen af NUTS-2-regioner med mindst ét blaNDM-positivt isolat fra 44,7 til 84,3 procent. ECDC vurderer sandsynligheden for yderligere spredning som høj og risikoen for patienter som meget høj. Hændelsen var sat til ikke i udvikling 16. november med besked om at åbne den igen, når vurderingen kom: `live` er sat til `true`. Nyt punkt, `gap` og `src` opdateret.
- `h9n2-cn`: WHO WPRO nummer 1070 pr. 13. november: et nyt tilfælde hos et barn i Hunan med symptomdebut 20. oktober efter kontakt med husholdningens fjerkræ, rask igen, alle nære kontakter testet negative. 190 tilfælde siden 2015, heraf 187 i Kina, og 2 dødsfald. Kilde: https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261113.pdf (læst med pdftotext). Nyt punkt, `cases`, `extra` og `src` opdateret.
- `mpox-hk`: CHP 18. november: importeret tilfælde hos en 38-årig mand; 121 tilfælde siden 2022, 94 lokale og 27 importerede, og alle 28 tilfælde siden august har oplyst seksuel aktivitet med høj risiko. Kilde: https://www.info.gov.hk/gia/general/202611/18/P2026111800348.htm (læst i sidens rå tekst). Nyt punkt og `src`. `cases` med årets tal pr. 13. oktober er ikke ændret, fordi meddelelsen ikke har et tal for 2026.
- `ebola-drc`: nyt punkt 17. november om WHO's generaldirektørs tale ved IHR-komitéens tredje møde: mere end 11.000 tilfælde og 5.400 dødsfald i 67 sundhedszoner i otte provinser, 400 til 500 nye tilfælde om ugen, to tredjedele af de bekræftede dødsfald uden for behandlingscentrene. Kilde: https://www.who.int/news-room/speeches/item/who-director-general-s-opening-remarks-at-the-third-ihr-emergency-committee-meeting-on-bundibugyo-virus-disease-epidemic-in-the-democratic-republic-of-the-congo---17-november-2026 (læst i sidens rå tekst). `cases` og talserien står fortsat med ECDC's tal pr. 15. november. Komitéens erklæring er ikke fundet.

**Nye**
- Ingen.

**Urørt**
- 53 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `dengue-fl` (12) uden ugerapport for uge 45 og 46 (begge adresser gav 404), `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (13) uden ny DON eller ugebulletin fra WHO AFRO, `ebola-gb` (14) uden nyt fra UKHSA, `chik-am` (14) uden nyt fra PAHO efter 20. oktober, `kolera-ye` (15) uden nyt fra WHO EMRO, `shamonda-fr` (17) uden ny DON; ECDC's side skriver, at en fælles risikovurdering med EFSA ventes 30. november, `maesling-bg` (18) uden ny månedsopdatering fra ECDC, `difteri-ma` (20) uden nyere end 30. oktober ved søgning, `dengue-asien` (20) uden læsbar kilde fra Sri Lanka, `mpox-pk` (21) uden nyere tal end 29. oktober ved søgning, `h5n1-us` (22) og `cyclospora-us` (27) med US CDC's sider uændrede. `difteri-ng` (56) og `difteri-afro` (34) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 kalder udbruddene igangværende. `ebola-nl` (40) lukkes 21. november som besluttet.

**Mediesporet**
- Afvist igen efter udløb `IL-SY`: ukendte bevæbnede mænd skød mod en israelsk patrulje i Deraa, og israelske styrker svarede med beskydning og razziaer, men The National skriver, at Syriens regering ikke har handlet militært mod indtrængningerne. Læst: https://www.thenationalnews.com/news/mena/2026/11/17/syrians-flee-as-israeli-forces-raid-homes-and-shell-farmland-in-south/ og overskrifterne i https://aa.com.tr/en/middle-east/syria-demands-end-to-israeli-incursions-says-force-cannot-legitimize-occupation/4128482 og https://www.arabnews.com/middle-east/syrian-envoy-tells-un-security-council-the-world-has-had-enough-of-israeli-attacks-3012319
- Afvist igen efter udløb `CN-PH`: forhandlinger om en adfærdskodeks for Det Sydkinesiske Hav ved ASEAN-topmødet; det seneste nævnte sammenstød var i juli. Læst: http://www.thejakartapost.com/world/2026/11/16/china-commits-to-early-conclusion-of-south-china-sea-code-philippines-says (efter Reuters) og overskrifterne fra CNA og Taipei Times.
- Afvist igen efter udløb `PS-US`, `MP-US` og `FR-IL`, og afvist `CN-SG` og `CN-UA`: artiklerne handler om Gaza og amerikansk indenrigspolitik, amerikansk politik uden Nordmarianerne, Israels indrejseforbud mod Jean-Luc Mélenchon, en spionagesag om Nvidia-chips og topmødet mellem Trump, Xi og Putin. Afgjort på overskrifterne og adresserne i stregernes `art` i https://globus.nicco.dk/konflikter.json
- Intet godkendt.

**Usikkert**
- `ebola-drc`: WHO's generaldirektør nævner 67 sundhedszoner, mens ECDC pr. 15. november har 68. CIDRAP gengiver talen med 11.536 bekræftede tilfælde og 5.635 dødsfald, men de tal står ikke i WHO's egen tekst og er ikke brugt.
- Dengue i Vanuatu: NaTHNaC skriver 18. november om 476 bekræftede tilfælde i 2026 på fire øer. Ingen myndighed er fundet, der kalder udbruddet usædvanligt, så der er ikke oprettet en hændelse.
- Sri Lankas forside svarede fortsat ikke ved direkte opslag. WHO SEARO nummer 23 gav 404.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 0908015.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 627 17. november fortsat nyeste og brugt), DGHS' mæslinger (meddelelsen 19. november, se Ændret), ECDC's Public health events (ny ebolapost 19. november, se Ændret; posten om H9N2 19. november hører til Asien-gennemgangen kl. 05.20), UKHSA (ugeoversigten over udbrud under overvågning uge 46 https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026/outbreaks-under-monitoring-week-46-week-ending-15-november-2026 med ebola til 14. november og MERS i Qatar, begge allerede på siden), NaTHNaC (19. november: gul feber i Venezuela, se Ændret, og dengue i Indien, der hører til Asien-gennemgangen), CIDRAP (et dødsfald af mæslinger i Pennsylvania venter på US CDC's ugetal) og Hongkong (intet nyt om smitte efter 18. november). Delene `dengue` (404), `lk` og `ont` fejlede fortsat. Desuden Venezuelas sundhedsministeriums bulletin for uge 44 (uge 45 gav 404), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), søgning efter Africa CDC's ugentlige rapport (intet nyere fundet), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (intet efter 17. november) og US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat 5.412 pr. 12. november, opdateret 13. november).

**Ændret**
- `maesling-bd`: DGHS 19. november: 253.408 mistænkte og 25.881 bekræftede tilfælde, 1.231 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde efter 1.235 nye mistænkte, 95 nye bekræftede og 7 dødsfald blandt mistænkte (4 i Dhaka- og 3 i Sylhet-divisionen) på et døgn til kl. 8 19. november. 226.469 indlagt og 217.540 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6afebc852395180813afa52f (PDF-bilaget læst som tekst med pdftotext og som billede af begge sider). Bekræftede i alt står som 25.881 i begge tabeller. Nyt punkt, nyt punkt i talserien (dødstallet 1.336 er de to rækker lagt sammen, som `extra` forklarer), `cases`, `extra` og `src` opdateret. Adressen fra 18. november er fjernet fra `src`, fordi punktet 18. november selv bærer den.
- `ebola-drc`: ECDC 19. november: DR Congo har pr. 17. november meldt 11.504 bekræftede tilfælde og 5.630 dødsfald med data til og med 16. november, 128 nye tilfælde og 64 nye dødsfald siden data til og med 14. november (65 i Nordkivu, 53 i Ituri, 9 i Haut-Uélé og 1 i Tshopo), 1.743 i isolation, 3.142 raske og 81,6 procent af kontakterne fulgt op, fortsat 68 af 178 sundhedszoner. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-19 (læst i sidens rå tekst). Tallene er de samme, som NaTHNaC skrev 18. november. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `gul-feber-ve`: sundhedsministeriets bulletin for uge 44: 1 nyt bekræftet tilfælde med dødelig udgang i Guárico, i alt 17 bekræftede og 8 dødsfald i 2026 (dødelighed 47 procent) i syv delstater: Barinas 4, La Guaira 4, Aragua 3, Monagas 2, Guárico 2, Delta Amacuro 1 og Lara 1. 14.084 prøver undersøgt på INHRR og 56 udbrud blandt aber. Kilde: https://mpps.gob.ve/wp-content/uploads/2026/11/Boletin-Epidemiologico-SEM-44.pdf (læst med pdftotext og som billede af siderne 23 og 24). NaTHNaC har de samme tal pr. 7. november. Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. Adressen for uge 43 er fjernet fra `src`, fordi punktet 12. november selv bærer den.

**Nye**
- Ingen.

**Urørt**
- 55 hændelser uden nyt i kilderne.
- Rundtur ikke gentaget; kl. 05.20 gennemgik den samme dag. `maesling-us` venter på US CDC's ugeopdatering. `difteri-ng` (56) og `difteri-afro` (34) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 kalder udbruddene igangværende. `ebola-nl` (40) lukkes 21. november som besluttet.

**Mediesporet**
- Afvist `CN-RU`: topmødet mellem Trump, Xi og Putin i Shenzhen og Ruslands krig i Ukraine, ikke kampe mellem Kinas og Ruslands styrker. Læst: https://www.cbsnews.com/news/trump-xi-putin-china-apec-summit/ og https://www.npr.org/2026/11/18/nx-s1-6044242/putin-to-meet-with-trump-and-xi-after-ukrainian-attack-on-russian-bridge (begge i sidens rå tekst), overskriften i https://www.nytimes.com/2026/11/19/world/europe/trump-xi-putin-nuclear-weapons-ukraine.html
- Intet godkendt. Det var det eneste par med status afventer.

**Kvalitet**
- Kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato, så ingen hændelser fik kilde og dato af den grund. Ingen nye koordinater i kørslen.

**Usikkert**
- `ebola-drc`: ECDC skriver 64 nye dødsfald, men det samlede dødstal er 62 højere end i opdateringen 16. november (5.568 til 5.630). Begge tal står, som ECDC skriver dem, og forskellen er nævnt i `extra`.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen, og GitHubs API afviste opslag under det navn. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 866258b.

**Til gennemgang**
- Intet nyt.

## 18. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 627 om chikungunya i Schweiz, offentliggjort 17. november kl. 19.00 UTC, læserens side svarer nu, se Ændret), DGHS' mæslinger (meddelelsen 17. november, se Ændret), WHO SEARO nummer 22 (allerede brugt; nummer 23 for 18. november gav 404), WHO WPRO nummer 1068 (allerede brugt; adresserne for 5., 6., 7., 12., 13. og 14. november gav 404), ECDC's Public health events (ingen poster efter 16. november, som er brugt), UKHSA (kun vejledninger om SFTS, statistik og kuldevarsel), NaTHNaC (17. november: kolera i DR Congo, se Ændret, og MERS i Saudi-Arabien med 8 tilfælde pr. 19. oktober, samme antal som på siden), CIDRAP (PAHO om mæslinger, se Ændret; skruelarve i Texas gælder dyr) og Hongkong (kun en øvelse og antibiotikaresistens). Desuden ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 15. november, allerede brugt), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), Africa CDC's vidensbank https://khub.africacdc.org/records/resource/africa-cdc-epidemic-intelligence-weekly-report (nyeste er ebolarapporten 4. november, ældre end ECDC's tal), PAHO's nyheder 17. november (se Ændret), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet nyt om udbrud), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om smitte hos mennesker), DGHS' dengue gengivet af The Business Standard og The Daily Star (se Ændret) og https://globus.nicco.dk/konflikter.json (genereret 18. november kl. 04.23 dansk tid).

**Ændret**
- `chik-ch`: WHO DON 627 17. november: fire lokalt erhvervede tilfælde i samme afgrænsede område i Ticino, bekræftet 9., 13., 22. og 23. oktober, den tidligste med symptomer fra 10. august, alle med godt forløb, ingen flere fundet ved aktiv opsporing, og WHO vurderer risikoen for mere lokal smitte som lav. Kilde: https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON627 (læst i WHO's dataudtræk; læserens side svarer 200). Nyt punkt, `cases`, `gap` og `src` opdateret.
- `maesling-bd`: DGHS 17. november: 250.797 mistænkte tilfælde, 1.218 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde efter 1.228 nye mistænkte, 86 nye bekræftede og 5 dødsfald blandt mistænkte (2 i Sylhet-, 2 i Dhaka- og 1 i Chattogram-divisionen) på et døgn til kl. 8 17. november. 224.080 indlagt og 215.063 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6afc7df1862c6f28f3ce925b (PDF-bilaget læst som tekst med pdftotext og som billede af siden). Bekræftede i alt står ikke i `cases`, se Usikkert. Nyt punkt, nyt punkt i talserien (dødstallet 1.323 er de to rækker lagt sammen, som `extra` forklarer), `cases`, `extra` og `src` opdateret. Adressen fra 16. november er fjernet fra `src`, fordi punktet 16. november selv bærer den.
- `dengue-bd`: 165.644 tilfælde og 507 dødsfald i 2026 efter 5 nye dødsfald, alle i Dhaka-divisionen, og 1.537 nye indlagte på et døgn til kl. 8 17. november. 5.609 er fortsat indlagt, og 159.528 er udskrevet i 2026. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-reaches-507-5-more-die-1605476 og The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/5-more-die-dengue-1537-hospitalised-day-4326296 (begge læst i sidens rå tekst); de to er enige om 165.644, 507, 1.537, 5.609 og at alle dødsfald var i Dhaka-divisionen. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.
- `kolera`: nyt punkt om DR Congo: 65.698 mistænkte tilfælde og 1.892 mistænkte dødsfald pr. 2. november i 22 provinser, hårdest ramt Haut-Katanga, Haut-Lomami, Tanganyika, Nordkivu og Sydkivu. Kilde: NaTHNaC, sekundær, https://travelhealthpro.org.uk/outbreaks (læst i RSS-udtrækket https://travelhealthpro.org.uk/rss-outbreaks.php to gange). `cases` med de globale tal er ikke ændret.
- `maesling-am`: PAHO 17. november: regionen har 58.213 bekræftede tilfælde og 82 dødsfald pr. 13. november mod 12.806 tilfælde i samme periode sidste år, og efter den regionale kommissions møde 10. til 13. november har Bolivia, Mexico og USA mistet status som fri for endemiske mæslinger. Kilder: https://www.paho.org/en/news/17-11-2026-paho-urges-countries-step-efforts-stop-measles-outbreaks-and-move-towards og https://www.paho.org/en/news/17-11-2026-measles-americas-questions-and-answers-technical-reference-journalists-and-public (begge læst i sidens rå tekst). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. Landetallene i `extra` er fortsat fra situationsrapport 15.
- `maesling-us`: nyt punkt om, at USA har mistet status som fri for endemiske mæslinger, fordi smitten har varet uafbrudt fra 20. januar 2025 til 20. januar 2026, PAHO 17. november (spørgsmål og svar ovenfor). `cases` er uændret, US CDC's næste opdatering ventes onsdag.

**Nye**
- Ingen.

**Urørt**
- 51 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `dengue-fl` (11) uden ugerapport for uge 45 (adressen gav 404 og blev ikke fundet ved søgning), `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (12) uden ny DON eller ugebulletin fra WHO AFRO, `ebola-gb` (13) uden nyt fra UKHSA, `chik-am` (13) uden nyt fra PAHO efter 20. oktober, `kolera-ye` (14) uden nyt fra WHO EMRO, `shamonda-fr` (16) uden nyt efter DON 623, `maesling-bg` (17) uden ny månedsopdatering fra ECDC, `difteri-ma` (19) uden nyt fra ministeriet, `dengue-asien` (19) uden læsbar kilde fra Sri Lanka, `mpox-pk` (20) uden nyere tal end 29. oktober, `h5n1-us` (21) uden ny opgørelse, `cyclospora-us` (26) med US CDC's side uændret siden 23. oktober. `difteri-ng` (55) og `difteri-afro` (33) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 kalder udbruddene igangværende. `ebola-nl` (39) lukkes 21. november som besluttet.

**Mediesporet**
- Afvist `ES-MA`: artiklerne handler om migranter, der når De Kanariske Øer, og om den spanske undersøgelse af massetilstrømningen til Ceuta i juli, ikke om kampe eller angreb mellem Spaniens og Marokkos styrker. Læst: https://www.nbcnews.com/world/spain/nearly-2200-migrants-reach-canary-islands-2-days-spain-says-rcna609549, https://www.moroccoworldnews.com/2026/11/346625/ceuta-cenif-accuses-morocco-while-the-cni-points-in-a-different-direction/ og overskriften i https://www.arabnews.com/world/migrant-arrivals-from-africa-to-the-canary-islands-spike-as-spains-general-election-nears-3012585 En søgning gav ingen kampe mellem landenes styrker i vinduet.
- Intet godkendt.

**Usikkert**
- `maesling-bd`: DGHS' meddelelse 17. november har 25.628 bekræftede tilfælde i alt i tabellen på første side og 25.528 i divisionstabellen på anden side (læst både som tekst og som billede). 25.442 pr. 16. november og 86 nye giver 25.528. Kørslen har ikke skrevet et samlet tal for bekræftede i `cases`, men nævner begge i forløbet og `extra`.
- `dengue-bd`: DGHS' tal for døgnet til kl. 8 18. november var ikke ude ved kørslens afslutning. Dashboardet svarede 404.
- Sri Lankas forside https://www.dengue.health.gov.lk/ svarede ikke ved direkte opslag (forbindelsen blev afbrudt). Delene `lk` og `ont` i kildescriptet fejlede også.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 1e4bed7.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `maesling-us`: `naeste` siger, at USA risikerer sin eliminationsstatus, men PAHO meldte 17. november, at den er mistet. Ikke rettet.
- Nyt i GENNEMGANG.md: `maesling-bd`: to forskellige tal for bekræftede tilfælde i alt i DGHS' meddelelse 17. november.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 627 17. november fortsat nyeste og brugt kl. 05.20), DGHS' mæslinger (meddelelsen 18. november, se Ændret), ECDC's Public health events (ny post 18. november om risikovurdering af carbapenemresistente Enterobacterales, hører til Europa-gennemgangen kl. 05.20; ellers intet efter 16. november, som er brugt), UKHSA (kun vejledninger, statistik og kuldevarsel), NaTHNaC (18. november: ebola i DR Congo og malaria i Panama, se Ændret og Nye; dengue i Vanuatu hører til Asien-gennemgangen), CIDRAP (intet nyt, der ikke står på siden) og Hongkong (et importeret mpoxtilfælde 18. november, hører til Asien-gennemgangen). Delene `dengue` (404), `lk` og `ont` fejlede fortsat. Desuden ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 15. november), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), søgning efter Africa CDC's ugentlige rapport (intet nyere fundet), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (to alarmer 17. november om vilde svampe og sæsoninfluenza, se Til gennemgang) og US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat 5.412 pr. 12. november, opdateret 13. november).

**Ændret**
- `maesling-bd`: DGHS 18. november: 252.173 mistænkte og 25.786 bekræftede tilfælde, 1.224 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde efter 1.376 nye mistænkte, 258 nye bekræftede og 6 dødsfald blandt mistænkte (3 i Dhaka-, 2 i Chattogram- og 1 i Khulna-divisionen) på et døgn til kl. 8 18. november. 225.339 indlagt og 216.389 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6afdc22634f2d6299b678990 (PDF-bilaget læst som tekst med pdftotext og som billede af begge sider). Bekræftede i alt står som 25.786 i begge tabeller. Nyt punkt, nyt punkt i talserien (dødstallet 1.329 er de to rækker lagt sammen, som `extra` forklarer), `cases`, `extra` og `src` opdateret. Adressen fra 17. november er fjernet fra `src`, fordi punktet 17. november selv bærer den.
- `ebola-drc`: nyt punkt: DR Congo har meldt 11.504 bekræftede tilfælde og 5.630 dødsfald pr. 16. november i otte provinser. Kilde: NaTHNaC, sekundær, https://travelhealthpro.org.uk/rss-outbreaks.php (læst i RSS-udtrækket to gange). `cases` og talserien står fortsat med ECDC's tal pr. 15. november, fordi DR Congos egen opgørelse ikke er fundet.

**Nye**
- `malaria-pa`: Panamas sundhedsministerium erklærede 16. november alarm for malaria i hele landet efter tilfælde i Ancón ved Panamá by, som ministeriet kalder ikke endemisk, og opgør tilfældene i de mest ramte regioner: Panamá Este 3.053, Kuna Yala 2.016, Darién 1.162, Metropolitana 214, Ngäbe Buglé 145, Panamá Oeste 79 og Veraguas 58. Kilde: https://www.minsa.gob.pa/centro-de-prensa/noticias/minsa-declara-alerta-sanitaria-por-malaria-nivel-nacional (læst i sidens rå tekst). De 161 tilfælde i Ancón står i TVN https://www.tvn-2.com/nacionales/alerta-sanitaria-malaria-minsa-reporta_1_2271354.html og Telemetro https://www.telemetro.com/nacionales/minsa-declara-alerta-sanitaria-malaria-panama-registrar-161-casos-ancon-n6098727 (begge mærket `, medie`, enige om 161, 97, 53 og 11). NaTHNaC 18. november som sekundær kilde. Trin `udbrud`, `gap` udfyldt.

**Urørt**
- 55 hændelser uden nyt i kilderne.
- Rundtur ikke gentaget; kl. 05.20 gennemgik den samme dag. `maesling-us` og `maesling-am` venter på US CDC's ugeopdatering og PAHO's næste situationsrapport. `difteri-ng` (55) og `difteri-afro` (33) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 kalder udbruddene igangværende. `ebola-nl` (39) lukkes 21. november som besluttet.

**Mediesporet**
- Afvist `IE-US`: en irsk mand er sigtet for at have ødelagt et amerikansk militærfly i Shannon Lufthavn; det er ikke kampe mellem landenes styrker. Læst: https://www.cnn.com/2026/11/17/politics/irish-national-charges-destroying-us-military-plane-ireland (overskrift), https://www.euronews.com/2026/11/18/irish-man-charged-with-effectively-destroying-us-military-c-130-aircraft-at-shannon-airpor (overskrift) og søgning, der gav Irish Examiner https://www.irishexaminer.com/news/courtandcrime/arid-41841030.html
- Afvist `SO-US`: USA's fornyede støtte til FN's støttekontor og Den Afrikanske Unions mission mod al-Shabaab og et overfald i Minnesota, ikke kampe mellem Somalias og USA's styrker. Læst: https://www.garoweonline.com/en/news/somalia/somalia-s-fight-against-al-shabaab-gets-us-lifeline-amid-mounting-setbacks og https://www.arabnews.com/world/somalia-welcomes-us-reversal-on-funding-international-military-support-3012345 (samme AFP-tekst), overskriften i https://www.theguardian.com/us-news/2026/nov/15/somali-american-uber-driver-attack-minnesota
- Intet godkendt.

**Kvalitet**
- Kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato, så ingen hændelser fik kilde og dato af den grund. Koordinaterne til `malaria-pa` (Ancón, 8,97 N, 79,55 V) er sat ved Ancón-højen i Panamá by og tjekket for ombytning af længde- og breddegrad.

**Usikkert**
- `malaria-pa`: ministeriets side har hverken antallet i Ancón, et samlet tal for landet eller parasitart. TVN skriver, at 6.727 er summen af de syv regioner og ikke landets samlede tal; kørslen har ikke skrevet et samlet tal.
- `ebola-drc`: NaTHNaC's tal pr. 16. november er ikke fundet hos DR Congos sundhedsministerium eller WHO.
- Euronews' og CNN's artikler om Shannon kunne ikke læses ad nogen af de to veje (hentningsværktøjet gav ingen tilladelse, direkte opslag gav ingen brødtekst); afvisningen bygger på overskrifterne og Irish Examiner.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 2abd791.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `maesling-bd`: meddelelsen 18. november har 25.786 bekræftede i begge tabeller, som nu står i `cases`.
- Nyt i GENNEMGANG.md: PAHO's alarm 17. november om forgiftning med vilde svampe i Amerika er ikke taget med.

## 17. november 2026

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november fortsat nyeste og brugt), DGHS' mæslinger (meddelelsen 16. november allerede brugt, ingen nyere), WHO SEARO nummer 22 (allerede brugt, nummer 23 ventes 18. november), WHO WPRO nummer 1068 (allerede brugt; adresserne for 5., 6., 10., 13. og 14. november gav 404), ECDC's Public health events (ingen poster efter 16. november, som kl. 17.20 brugte), UKHSA (kun statistik og kuldevarsel), NaTHNaC (16. november: kolera i Zambia, se Ændret; dengue i Florida og MERS i Qatar står allerede), CIDRAP (intet nyt, der ikke står på siden) og Hongkong (kun den faste ugemelding om legionærsyge). Desuden UKHSA's ugeoversigt https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026 (uge 45 fra 12. november fortsat nyeste og brugt), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (20. oktober fortsat nyeste), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (polio i Deir Ezzor 9. november fortsat nyeste om udbrud), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om smitte hos mennesker), US CDC's sider om H5 (opdateret 5. november, 74 tilfælde siden 2024, intet nyt) og Cyclospora (opdateret 23. oktober), DGHS' dengue gengivet af The Business Standard og The Daily Star (se Ændret) og https://globus.nicco.dk/konflikter.json (genereret 17. november kl. 04.23 dansk tid).

**Ændret**
- `dengue-bd`: 164.107 tilfælde og 502 dødsfald i 2026 efter 3 nye dødsfald (to i Dhaka-divisionen og ét i Khulna-divisionen) og 1.598 nye indlagte på et døgn til kl. 8 16. november. 5.617 er fortsat indlagt, og 157.988 er udskrevet i 2026. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-crosses-500-3-more-die-1604241 (læst i sidens rå tekst) og The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/3-die-dengue-1598-hospitalised-24-hours-4325376 (læst med hentningsværktøjet); de to er enige om 164.107, 502, 1.598, 5.617 og fordelingen af dødsfald. 162.509 plus 1.598 giver 164.107, og 499 plus 3 giver 502. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.
- `kolera`: nyt punkt om Zambia: 3.099 tilfælde, heraf 437 bekræftede, og 68 dødsfald i 27 distrikter i syv provinser pr. 16. november, siden udbruddet blev erklæret 28. juli. Flest i distrikterne Lusaka (1.959) og Chibombo (371). Kilde: NaTHNaC, sekundær, https://travelhealthpro.org.uk/outbreaks (læst i RSS-udtrækket https://travelhealthpro.org.uk/rss-outbreaks.php to gange). Zambias egen myndighed er ikke fundet.

**Nye**
- Ingen.

**Urørt**
- 55 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `dengue-fl` (10) uden ugerapport for uge 45 (adressen gav 404), `gul-feber-gh`, `gul-feber-ci` og `gul-feber-bf` (11) uden ny DON eller ugebulletin fra WHO AFRO, `ebola-gb` (12) uden nyt fra UKHSA, `maesling-am` og `chik-am` (12) uden nyt fra PAHO efter 6. november og 20. oktober, `chik-ch` (13) uden nyt efter ECDC's ugeside 13. november, `kolera-ye` (13) uden nyt fra WHO EMRO, `shamonda-fr` (15) uden nyt efter DON 623, `maesling-bg` (16) uden ny månedsopdatering fra ECDC, `difteri-ma` (18) uden nyt fra ministeriet (se Til gennemgang), `dengue-asien` (18) uden læsbar kilde fra Sri Lanka, `mpox-pk` (19) uden nyere tal end 98 tilfælde pr. 29. oktober, `h5n1-us` (20) uden ny opgørelse, `cyclospora-us` (25) med US CDC's side uændret siden 23. oktober. `difteri-ng` (54) og `difteri-afro` (32) står åbne efter undtagelsen i reglen om `live`, fordi WHO AFRO's ugebulletin for uge 41 kalder udbruddene igangværende. `ebola-nl` (38) lukkes 21. november som besluttet.

**Mediesporet**
- Afvist `IR-KW`: artiklerne handler om det iranske droneangreb i Port Shuaiba i Kuwait 1. marts, en whistleblowers kritik i 60 Minutes og Golfstaternes nye kommandocenter i Kuwait. En søgning gav ingen angreb mellem Iran og Kuwait i vinduet; de seneste fundne var fra juli og august. Læst: https://www.hindustantimes.com/world-news/us-soldier-kuwait-attack-survivor-us-iran-war-alleges-senior-military-officials-ignored-warnings-before-kuwait-drone-attack-101794802501388.html, https://www.cbsnews.com/video/civilian-u-s-medics-kuwait-attack-drone-strike-chaos-lack-of-preparation/ og https://www.middleeasteye.net/news/gcc-establish-joint-forward-command-center-kuwait
- Afvist igen `US-YE` (afvisningen 14. oktober var udløbet): Houthi-bevægelsens fremrykning mod regeringsstyrkerne i Taiz og ved Bab al-Mandeb og rigsretssagen mod USA's forsvarsminister, ingen angreb mellem amerikanske styrker og Houthi-bevægelsen. Læst: https://www.aljazeera.com/news/liveblog/2026/11/16/live-houthis-advance-in-yemen-as-tankers-hit-sea-mines-in-strait-of-hormuz og https://www.i24news.tv/en/news/analysis-opinion/artc-chokepoints-and-the-vulnerabilities-of-a-global-economy-analysis Ny dato 17. november.
- Intet godkendt.

**Usikkert**
- `kolera`: Zambias tal kommer fortsat kun gennem NaTHNaC; `gap` om forskellen mellem WHO og NaTHNaC står uændret.
- `dengue-bd`: DGHS' tal for døgnet til kl. 8 17. november var ikke ude ved kørslens afslutning. DGHS' denguedashboard svarede med HTTP-fejl 502.
- Sri Lankas forside https://www.dengue.health.gov.lk/ svarede ikke ved direkte opslag. Delene `lk` og `ont` i kildescriptet fejlede også.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 59ac517.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `difteri-ma`: le360 skrev 30. oktober 30 bekræftede tilfælde og tre dødsfald. Ikke rettet.

### Kl. 17.20, Afrika og Amerika: intet nyt
Kildescriptet (WHO DON 626 13. november fortsat nyeste brugbare; DON 627 om chikungunya i Schweiz står i udtrækket med offentliggørelse 17. november kl. 19.00 UTC og er ikke brugt, DGHS' mæslinger uden meddelelse efter 16. november ved to forsøg kl. 17.22 og 17.24, ECDC's Public health events uden poster efter 16. november, UKHSA kun vejledninger om kontaktopsporing ved SFTS uden melding om tilfælde, NaTHNaC uden nyt efter 16. november, CIDRAP uden nyt, der ikke står på siden, Hongkong uden nyt om smitte; delene `dengue` (404), `lk` og `ont` fejlede fortsat), ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (fortsat tallene pr. 15. november), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), søgning efter Africa CDC's ugentlige rapport (ikke fundet), PAHO's epidemiologiske alarmer https://www.paho.org/en/epidemiological-alerts-and-updates (20. oktober fortsat nyeste) og dokumenter om sundhedskriser https://www.paho.org/en/documents/subsite/health-emergencies (situationsrapport 15 om mæslinger 6. november fortsat nyeste), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (5.412 pr. 12. november, allerede brugt), Floridas ugerapport for uge 45 (404), USDA APHIS' side om fjerkræ (tallene står kun i et dashboard, der ikke kunne læses) og https://globus.nicco.dk/konflikter.json (genereret 17. november kl. 16.23 dansk tid, ingen par med status afventer). Kvalitet: kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato; `difteri-ng`, `difteri-afro` og `ebola-nl` står som besluttet. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

## 16. november 2026

### Kl. 00.20, Europa og Danmark: intet nyt
Kildescriptet (WHO DON 626 13. november fortsat nyeste og brugt, DGHS' meddelelse 15. november allerede brugt, SEARO nummer 22 og WPRO nummer 1068 allerede brugt, ECDC's ugerapport ophørt, UKHSA uden nyt om udbrud, NaTHNaC uden nyt efter 12. november, CIDRAP og Hongkong uden nyt for Europa; delene `dengue` (404), `lk` og `ont` fejlede fortsat), ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (opdateret 15. november kl. 16.00, ingen poster efter 13. november), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt), RIVM's ebolaside (opdatering 12. november, næste om to uger), RKI's Epidemiologisches Bulletin 47/2026 udkommer 19. november, søgning efter nyt om Salmonella Strathcona (intet efter ECDC 9. oktober). Kvalitet: koordinater i `nodes` tjekket for ombytning uden fund, ingen advarsler om tal i `cases` uden opgørelsesdato. Kontrollen advarer nu om over 30 dage uden nyt punkt for `myiasis-am`, `difteri-afro` og `salmonella-eu` (31 dage) ud over `difteri-ng`, `cre-eu` og `ebola-nl`; alle seks står urørt og venter på ejerens afgørelse i GENNEMGANG.md. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

### Kl. 05.20, bred gennemgang: intet nyt
Kildescriptet (WHO DON 626 13. november fortsat nyeste og brugt, DGHS' meddelelse 15. november allerede brugt, SEARO nummer 22 og WPRO nummer 1068 allerede brugt, ECDC's ugerapport ophørt, UKHSA uden nyt om udbrud, NaTHNaC uden nyt efter 12. november, CIDRAP uden nyt, der ikke står på siden, Hongkong uden nyt om smitte; delene `dengue` (404), `lk` og `ont` fejlede fortsat), ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (ingen poster efter 13. november), UKHSA's ugeoversigt uge 45 (allerede brugt), WHO AFRO's ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), PAHO's dokumenter om sundhedskriser https://www.paho.org/en/documents/subsite/health-emergencies (situationsrapport 15 om mæslinger 6. november fortsat nyeste), søgning efter Africa CDC's ugentlige rapport (ikke fundet), WHO EMRO's nyheder (intet nyt om udbrud), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), DGHS' dengue i The Daily Star og The Business Standard (intet nyere end tallene til 14. november). Rundtur uden nyt (dage siden seneste punkt): `gul-feber-gh` og `gul-feber-ci` (10), `ebola-gb`, `maesling-am` og `chik-am` (11), `kolera`, `kolera-ye` og `chik-ch` (12), `shamonda-fr` (14), `dengue-asien` (17), `h5n1-us` (19), `cyclospora-us` (24), `myiasis-am`, `difteri-afro` og `salmonella-eu` (31); `ebola-nl`, `cre-eu` og `difteri-ng` venter på ejerens afgørelse i GENNEMGANG.md. Mediesporet: ingen par med status afventer i https://globus.nicco.dk/konflikter.json (genereret 16. november kl. 04.23 dansk tid), intet godkendt eller afvist. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november fortsat nyeste og allerede brugt, intet siden forrige kørsel), DGHS' mæslinger (meddelelsen 16. november med PDF-bilag, se Ændret), WHO SEARO nummer 22 pr. 4. november (allerede brugt, nummer 23 ventes 18. november), WHO WPRO nummer 1068 pr. 29. oktober (allerede brugt; adresserne for 6., 7., 12., 13. og 14. november gav 404), UKHSA (intet om udbrud), NaTHNaC (intet nyt for Asien og Mellemøsten efter 10. november), CIDRAP (intet nyt for Asien og Mellemøsten) og Hongkongs pressemeddelelser (kun den faste ugemelding om legionærsyge 16. november https://www.info.gov.hk/gia/general/202611/16/P2026111600429.htm, ikke taget med). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet nyt om udbrud efter polio i Deir Ezzor og nødplanen for Yemen) og DGHS' dengue gengivet af The Business Standard og bdnews24 (se Ændret).

**Ændret**
- `maesling-bd`: DGHS 16. november: 249.569 mistænkte og 25.442 bekræftede tilfælde, 1.213 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde efter 1.509 nye mistænkte, 173 nye bekræftede og 4 dødsfald blandt mistænkte (2 i Dhaka-divisionen, begge i Dhaka-distriktet, og 1 hver i Chattogram- og Mymensingh-divisionen) på et døgn til kl. 8 16. november. 222.944 indlagt og 213.870 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6afacb4b38bed40d37c544a4 (PDF-bilaget læst som tekst med pdftotext og som billede af siden; døgntallene lagt til 15. november giver de samlede tal). Nyt punkt, nyt punkt i talserien (dødstallet 1.318 er de to rækker lagt sammen, som `extra` forklarer), `cases`, `extra` og `src` opdateret. Adressen fra 15. november er fjernet fra `src`, fordi punktet 15. november selv bærer den. Meddelelsen var ude før kl. 11.20, så kl. 17.20-kørslen har ikke dagens mæslingetal at tage.
- `dengue-bd`: 162.509 tilfælde og 499 dødsfald i 2026 efter 8 nye dødsfald (fem i Dhaka-divisionen og ét hver i Mymensingh-, Chattogram- og Khulna-divisionen) og 1.952 nye indlagte på et døgn til kl. 8 15. november. 5.816 er fortsat indlagt, og 156.194 er udskrevet i 2026. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/dengue-toll-499-8-more-die-1603331 (læst i sidens rå tekst) og bdnews24 https://bdnews24.com/health/ugc2lill4v (læst med hentningsværktøjet); de to er enige om 162.509, 499, 1.952 og fordelingen af dødsfald. Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 50 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `dengue-asien` (17) uden læsbar kilde fra Sri Lanka, `kolera-ye` (12) uden nyt fra WHO EMRO.

**Usikkert**
- Sri Lankas dagstal: forsiden https://www.dengue.health.gov.lk/ svarede ikke ved direkte opslag, og hentningsværktøjet har tidligere afvist den (robots_disallowed). `dengue-asien` er ikke ændret. Delene `dengue` (404), `lk` og `ont` i kildescriptet fejlede også.
- `dengue-bd`: DGHS' tal for døgnet til kl. 8 16. november er ikke fundet i medierne ved kørslens afslutning.
- WHO WPRO's oversigt nummer 1069 er fortsat ikke fundet.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk (omdirigeret til nicco-dk) på det seneste commit ce837b2.

**Til gennemgang**
- Intet nyt.


### Kl. 11.44, ejerens afgørelser i gennemgangen

Ejeren har afgjort de 25 punkter fra GENNEMGANG.md på beslutningssiden Gennemgang globus november 16. november, alle efter forslaget. 22 punkter er fjernet fra GENNEMGANG.md. De tre om Yemen og Argentina står til kilden er læst.

**Nye**
- `difteri-ma`: difteri i Marokko. Sundhedsministeriet meldte 28. september to begrænsede familieklynger i Souss-Massa med 1 laboratoriebekræftet tilfælde og 8 under undersøgelse, heraf 2 døde, gengivet af Morocco World News: https://www.moroccoworldnews.com/2026/09/340086/morocco-reports-two-family-clusters-of-diphtheria-in-souss-massa/ Ministeriets chef for smitsomme sygdomme sagde 30. oktober at der er omkring 30 bekræftede tilfælde i Souss-Massa, Casablanca-Settat og Rabat-Salé-Kénitra og enkelte i Oriental, og at intet epidemisk fokus er fundet, gengivet af Hespress: https://fr.hespress.com/494476-diphterie-une-trentaine-de-cas-confirmes-au-maroc-le-ministere-ecarte-tout-foyer-epidemique.html Trinnet er udbrud fordi tilfældene er laboratoriebekræftede.
- `mpox-pk`: mpox i Sindh i Pakistan. 98 tilfælde og 12 dødsfald i 2026 efter provinsens sundhedsministerium, gengivet af The Express Tribune 29. oktober: https://tribune.com.pk/story/2637522/mpox-caseload-in-sindh-soars-past-100 Klade Ib er påvist ved sekventering af prøver fra Khairpur efter det føderale og Sindhs sundhedsministerium 21. april, gengivet af The News: https://www.thenews.pk/print/1411237-highly-virulent-mpox-virus-strain-clade-1b-detected-in-sindh Beslutningssiden foreslog trinnet mistanke fordi myndighedens tal ikke var fundet. Tallene og de laboratoriebekræftede tilfælde giver trinnet udbrud.
- `gul-feber-bf`: gul feber i Burkina Faso, 15 bekræftede tilfælde og 3 dødsfald i ugen der sluttede 23. august, WHO DON 624: https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON624 Prikken står midt i landet, og det manglende sted står i `gap`.
- `maesling-bg`: mæslinger i Bulgarien, 592 bekræftede tilfælde i 2026 pr. uge 44 og aftagende, ECDC 6. november: https://www.ecdc.europa.eu/en/public-health-events/2011-eip-00003/2026-11-06 Placeret i Vratsa efter ECDC's ugerapport for uge 16.

**Ændret i datasættet**
- `chik-am`: `extra` har fået en linje om Florida: 1 lokalt erhvervet tilfælde i Miami-Dade i 2026 med sygdomsdebut i august pr. uge 43: https://www.floridahealth.gov/wp-content/uploads/2026/11/fl-arbovirus-report-w43-2026.pdf Kørslen 14. november læste 2 tilfælde i ugerapporten for uge 44. Den har globus-chatten ikke kunnet åbne, og tallet rettes når den er læst.
- `salmonella-dk`: punktet 1. november har fået udbrudsarkivets adresse.
- `myiasis-am`, `salmonella-eu` og `cre-eu`: `live` er sat til `false` med et punkt i forløbet efter reglen om en måned uden nyt.
- Uændret efter afgørelsen: `chik-fr` 14. oktober med 163, `mpox` 13. oktober med septemberrapportens tal, `h5n1-dk` og `h5n1-kh` lukket, `difteri-ng` og `difteri-afro` åbne efter den nye undtagelse, og `ebola-nl` lukkes 21. november som besluttet 20. oktober.

**Ændret i mediesporet**
- `tools/ord.json`: Island er taget ud af Islands engelske navne. Så giver Qeshm Island og andre øer ikke falske par.
- `SY>YE` står som afventer, til en kilde uden for AFP bekræfter.

**Ændret i reglerne (OPDATERING.md)**
- `live`: kalder en myndigheds seneste rapport udbruddet igangværende, bliver `live` stående selv om hændelsens egen kilde er tavs.
- ECDC: Public health events afløser ugerapporten. Den udkom til oktober 2026.
- WHO DON: en melding bruges først når læserens side svarer.
- Bangladeshs dengue: DGHS' tal gennem The Daily Star eller The Business Standard, mærket medie. Det gælder til dashboardet findes på en ny adresse.
- Mediesporet: to medier, der gengiver samme bureauartikel, tæller som én kilde.

**Ændret i kildescriptet (tools/hent-kilder.mjs)**
- `ecdc` læser de nyeste poster under Public health events.
- `who` markerer en DON med offentliggørelse i fremtiden eller uden læserens side.
- `dengue` skriver hvad kørslen skal gøre når dashboardet ikke svarer.

**Svar fra ejeren**
- Kørslerne 3. november kl. 00.20 og 05.20 og 9. til 10. november kl. 17.20, 00.20 og 05.20 udeblev. Data er ajour, og vagten virkede. Sker det igen, tjekkes forbruget på kontoen først.

**Til gennemgang**
- Står fortsat: Yemen (`kolera-ye` får nødplanens tal i `gap`, ingen ny hændelse) venter på at WHO EMRO's nyhed om nødplanen er læst. Hantavirus i Argentina (`hanta-ar`) oprettes når sundhedsministeriets bulletin er læst.

### Kl. 12.46, Yemen og Florida efter ejerens afgørelser

Ejeren gav lov til at åbne WHO EMRO's nyhed om nødplanen og Floridas ugerapport for uge 44. Begge er læst.

**Ændret i datasættet**
- `kolera-ye`: `gap` har fået nødplanens tal: over 8.600 mistænkte tilfælde pr. 4. oktober, flere end årets 8.034 pr. 13. oktober, og WHO forklarer ikke forskellen. `cases` er uændret, og der kommer ingen ny hændelse for mæslinger. Nyheden er dateret 4. november 2026 i sidens tekst, så punktet i forløbet passer: https://www.emro.who.int/media/news/who-releases-emergency-response-plan-for-yemen-as-escalating-conflict-threatens-health-services.html
- `chik-am`: Floridalinjen har 2 lokalt erhvervede tilfælde i Miami-Dade i 2026, begge med sygdomsdebut i august, pr. uge 44 (1. til 7. november). Ugerapporten står under kilder: https://www.floridahealth.gov/wp-content/uploads/2026/11/fl-arbovirus-report-w44-2026.pdf

**Til gennemgang**
- De to punkter om Yemen er fjernet fra GENNEMGANG.md. Hantavirus i Argentina står fortsat: kørslen opretter `hanta-ar` når sundhedsministeriets bulletin er læst.

### Kl. 13.15, to smittekørsler i døgnet og datacentre hver søndag

Ejeren har afgjort to kort i Globus-projektet 16. november: datacentrenes ugentlige kørsel bruger Opus 5.5 som smittekørslen (B2-01), og Del C køres først (B2-02).

**Ændret i reglerne**
- `OPDATERING.md`: vagtplanen har to rækker, kl. 05 og kl. 17. Rækkerne kl. 00 og kl. 11 er flyttet ind i dem så intet falder ud. Kl. 05 tager Europa, Danmark, Asien og Mellemøsten med den brede gennemgang, og kl. 17 tager Afrika og Amerika og kvaliteten.
- `DATA_MAX_TIMER` er 13 timer i stedet for 9, og vagten i `udrul.yml` læser grænsen derfra.
- Siden, den engelske tekst og README siger to gange i døgnet.
- `DATACENTRE.md` er ny: arbejdsbeskrivelsen for den ugentlige gennemgang af datacentrene søndag kl. 13.40. Den første kørsel skriver sine forslag i GENNEMGANG.md til ejeren har godkendt den.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november fortsat nyeste, intet siden forrige kørsel), DGHS' mæslinger (meddelelsen 16. november er brugt kl. 11.20, ingen nyere), ECDC's Public health events (ebolaopdateringen 16. november, se Ændret; MERS-månedsopdateringen og luftvejsoversigten 16. november uden nyt for Afrika og Amerika), NaTHNaC (intet nyt efter 12. november), CIDRAP (mæslinger i USA 13. november og ebola 13. november er allerede dækket af US CDC, Wisconsin, Pennsylvania og ECDC) og Hongkong (kun den faste ugemelding om legionærsyge). Desuden WHO AFRO's side over ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), søgning efter Africa CDC's ugentlige rapport (ikke fundet; kun nyheder om ebola), PAHO's dokumenter om sundhedskriser og epidemiologiske alarmer https://www.paho.org/en/documents/subsite/health-emergencies og https://www.paho.org/en/epidemiological-alerts-and-updates (situationsrapport 15 om mæslinger 6. november, dengue og chikungunya 20. oktober og skruelarve 16. oktober fortsat nyeste), US CDC's ebolaside https://www.cdc.gov/ebola/situation-summary/index.html (11.254 bekræftede tilfælde og 5.505 dødsfald i DR Congo pr. 12. november, ældre end ECDC's tal; ingen tilfælde i USA), US CDC's side om H5-overvågning (opdateret 13. november, intet nyt tal), Argentinas Boletín Epidemiológico Nacional nr. 833 (se Nye) og https://globus.nicco.dk/konflikter.json (genereret 16. november kl. 16.23 dansk tid).

**Ændret**
- `ebola-drc`: ECDC 16. november: 11.376 bekræftede tilfælde og 5.568 dødsfald pr. 15. november med data til og med 14. november, 179 nye tilfælde og 97 nye dødsfald siden data til og med 11. november (93 i Ituri, 58 i Nordkivu, 19 i Haut-Uélé og 9 i Tshopo), fortsat 68 af 178 sundhedszoner i otte provinser. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-16 (læst i sidens rå tekst; provinstallene giver tilsammen 11.376 og 5.568). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. `extra` har også UNICEF's tal om børn, gengivet af ECDC.

**Nye**
- `hanta-ar`: hantavirus i Argentina, oprettet efter ejerens afgørelse 16. november, nu hvor sundhedsministeriets bulletin er læst. Boletín Epidemiológico Nacional nr. 833 for uge 43 (25. til 31. oktober), udgivet 11. november, tabel 1 side 9: 64 tilfælde af hantavirose i 2026 mod en median på 49 i 2022 til 2025, stigende for året og over det forventede de seneste fire uger. Kilde: https://www.argentina.gob.ar/sites/default/files/2026/01/ben_833_se_43_11112026-2.pdf (læst som tekst med pdftotext og som billede af siden). NaTHNaC's melding 12. november om 64 bekræftede tilfælde står ved siden af. Trinnet er udbrud. Prikken står midt i landet, fordi bulletinen ikke oplyser provinser, og det står i `gap`.

**Urørt**
- 55 hændelser uden nyt i kilderne. `ebola-ke` og `ebola-ng`: ECDC 16. november gentager det, der allerede står (Kenya 9 tilfælde og 2 dødsfald, sidste patient udskrevet 11. november; Nigerias kontakter afsluttet 13. november).

**Mediesporet**
- Afvist `BH-US`: Irans droneangreb på en amerikansk base i Bahrain 15. november, ikke kampe mellem Bahrain og USA. Angrebene står under de godkendte par `IR-US` og `BH-IR`. Læst: https://www.theguardian.com/world/2026/nov/15/iran-launches-drone-attacks-against-us-military-base-in-bahrain og https://www.washingtonpost.com/world/2026/11/15/iran-targets-bahrain-twice-after-months-quiet-claiming-retaliation-against-us/
- Afvist `EE-RU`: Estland lukker grænseovergangene til Rusland efter et forsøg på brandstiftelse på en dronefabrik, som Estland tilskriver Rusland, og som Rusland afviser. Sabotage uden uafhængigt bekræftet ophav. Læst: https://www.bbc.co.uk/news/articles/cqp83nk673reo og https://www.aljazeera.com/video/newsfeed/2026/11/15/estonia-to-close-border-crossings-with-russia-after-alleged-arson-attack
- Afvist `IQ-US`: droneangreb fra ukendte grupper på gasfeltet Khor Mor og kommentarer til striden mellem USA og Iran, ingen kampe mellem Irak og USA. Læst: https://www.aljazeera.com/news-analysis/2026/11/10/khor-mor-drone-attack-raises-fears-over-iraqs-energy-security og https://www.france24.com/en/tv-shows/t%C3%AAte-%C3%A0-t%C3%AAte/20261113-no-war-and-no-peace-between-the-us-and-iran-cannot-continue-iraqi-fm-says
- Afvist `IR-LB`: artiklerne handler om Israels besættelse af det sydlige Libanon og Irans udtalelser om missilernes rækkevidde, ingen kampe mellem Iran og Libanon. Læst: https://www.france24.com/en/tv-shows/focus/20261112-israeli-occupation-in-southern-lebanon-displaced-families-struggle-to-cope og https://www.thenationalnews.com/news/uk/2026/11/16/iran-boasts-us-airbase-in-britain-is-within-missile-range/
- Afvist igen `GB-IL` (afvisningen 14. oktober var udløbet): israelske angreb i Gaza og en palæstinensisk journalists møde med israelske soldater, ingen kampe mellem Storbritannien og Israel. Ny dato 16. november.
- Intet godkendt.

**Usikkert**
- `hanta-ar`: bulletinens tabel siger ikke selv, om de 64 tilfælde alle er bekræftede; det er NaTHNaC, der kalder dem bekræftede. Dødsfald og provinser er ikke oplyst.
- `ebola-drc`: antallet indlagt i isolation er 1.681 hos ECDC 16. november mod 981 12. november. ECDC forklarer ikke springet. Tallet står, som ECDC skriver det.
- Delene `dengue` (404), `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 3c44849.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `hanta-ar` er oprettet, så punktet om hantavirus i Argentina kan fjernes.

## 15. november 2026

### Kl. 00.20, Europa og Danmark: intet nyt
Kildescriptet (WHO DON 626 13. november fortsat nyeste og brugt, DGHS-meddelelsen 14. november fortsat uden PDF, SEARO nummer 22 og WPRO nummer 1068 allerede brugt, ECDC's ugerapport ophørt, UKHSA og NaTHNaC uden nyt om udbrud, CIDRAP og Hongkong uden nyt for Europa; delene `dengue` (404), `lk` og `ont` fejlede fortsat), ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (opdateret 14. november kl. 16.02, ingen poster efter 13. november; mpox-siden https://www.ecdc.europa.eu/en/public-health-events/2022-sti-00005/2026-11-13 skriver under Key facts 342 klade I-tilfælde i oktober, men 219 i selve teksten og i månedsrapporten, som `mpox` bruger, så intet er ændret), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november) og nyheder (intet om udbrud efter 29. oktober), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt), RIVM's ebolaside (opdatering 12. november, intet om Nederlandene), GOV.UK's søgning efter ebola og UKHSA (intet nyt om `ebola-gb`), RKI's Epidemiologisches Bulletin 47/2026 udkommer 19. november. Kvalitet: koordinater i `lat`, `lon` og `nodes` tjekket for ombytning uden fund, ingen advarsler om tal i `cases` uden opgørelsesdato, `difteri-ng`, `cre-eu` og `ebola-nl` venter fortsat på ejerens afgørelse i GENNEMGANG.md. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november fortsat nyeste og allerede brugt), DGHS' mæslinger (meddelelsen 14. november har nu PDF-bilag, se Ændret), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud; kuldevarsel og statistik), NaTHNaC (intet nyt efter 12. november) og CIDRAP (ebola, mæslinger i USA og H5N1 i Oregon er allerede brugt; se Nye) og Hongkong (intet om smitte 14. og 15. november). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (ingen poster efter 13. november), PAHO's sider om mæslinger og sundhedskriser https://www.paho.org/en/measles-multi-country-outbreak-2026 og https://www.paho.org/en/documents/subsite/health-emergencies (situationsrapport 15 6. november, opdateringen om dengue og chikungunya 20. oktober og alarmen om skruelarve 16. oktober fortsat nyeste), UKHSA's blog om ebolapatienten https://ukhsa.blog.gov.uk/2026/11/05/uk-providing-specialist-care-to-aid-worker-with-ebola/ (intet nyt efter 5. november), US CDC's Cyclospora-side, søgning efter WHO AFRO's ugebulletin (ingen ny fundet), DGHS' dengue gengivet af The Business Standard og The Daily Star og https://globus.nicco.dk/konflikter.json (genereret 15. november kl. 04.24 dansk tid).

**Ændret**
- `maesling-bd`: DGHS 14. november: 246.646 mistænkte og 25.111 bekræftede tilfælde, 1.201 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde efter 1.084 nye mistænkte, 83 nye bekræftede og 2 dødsfald blandt mistænkte (1 hver i Dhaka- og Sylhet-divisionen) på et døgn til kl. 8 14. november. 220.247 indlagt og 211.303 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6af7429288a6e7617aff5e32 (PDF-bilaget læst som tekst med pdftotext og som billede af siden; døgntallene lagt til 13. november giver de samlede tal). Nyt punkt, nyt punkt i talserien (dødstallet 1.306 er de to rækker lagt sammen, som `extra` forklarer), `cases`, `extra` og `src` opdateret. Adressen fra 13. november er fjernet fra `src`, fordi punktet 13. november selv bærer den.
- `dengue-bd`: 160.557 tilfælde og 491 dødsfald i 2026 efter 8 nye dødsfald og 1.674 nye indlagte på et døgn til kl. 8 14. november, 154.151 udskrevet i 2026. DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/dengue-claims-8-more-lives-24hrs-toll-hits-491-1602171 og The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/8-die-1674-hospitalised-dengue-24-hours-4323611 (begge læst i sidernes rå tekst og enige; 158.883 plus 1.674 giver 160.557, og 483 plus 8 giver 491). Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.

**Nye**
- Ingen. Set, men ikke taget med: STEC (E. coli) med 5 bekræftede tilfælde og 1 dødsfald efter besøg på en græskarfarm i San Luis Obispo i Californien (CIDRAP 13. november efter countyets sundhedsmyndighed). Et lokalt fødevareudbrud, som ingen myndighed kalder usædvanligt.

**Urørt**
- 50 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `chik-am` (10) og `maesling-am` (10) uden nyt fra PAHO efter 20. oktober og 6. november, `ebola-gb` (10) uden nyt fra UKHSA efter 5. november, `chik-ch` (11) uden nyt efter ECDC's ugeside 13. november, `kolera` (11) uden ny månedsopgørelse fra ECDC, `kolera-ye` (11) uden nyt fra WHO EMRO, `shamonda-fr` (13) uden nyt efter DON 623, `dengue-asien` (16) uden læsbar kilde fra Sri Lanka, `h5n1-us` (18) uden ny opgørelse, `cyclospora-us` (23) fordi US CDC's side kun kom frem i en forældet udgave (opdateret 15. september), `myiasis-am` (30) uden nyere alarm fra PAHO end 16. oktober, `difteri-afro` (30) uden ny ugebulletin fra WHO AFRO, `salmonella-eu` (30) uden nye poster hos ECDC. `ebola-nl` (36), `cre-eu` (44) og `difteri-ng` (52) venter på ejerens afgørelse.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json. Intet godkendt eller afvist.

**Usikkert**
- `dengue-bd`: The Business Standard og The Daily Star skriver fortsat 5.915 indlagte i øjeblikket, samme tal som 12. og 13. november. Tallet er ikke brugt.
- `myiasis-am`, `difteri-afro` og `salmonella-eu` når 30 dage uden nyt punkt og vil give kontrollens advarsel fra i morgen. Kilderne er tavse; næste kørsel bør søge igen og ellers sætte `live` til false efter reglen.
- Delene `dengue` (404), `lk` og `ont` i kildescriptet fejlede fortsat. Første hentning af DGHS' PDF blev afbrudt af serveren og lykkedes ved næste forsøg.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 5ed0e31.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november fortsat nyeste og allerede brugt, intet siden forrige kørsel), DGHS' mæslinger (meddelelsen 15. november med PDF-bilag, se Ændret), WHO SEARO nummer 22 pr. 4. november (allerede brugt, nummer 23 ventes 18. november), WHO WPRO nummer 1068 pr. 29. oktober (allerede brugt; adresserne for 6., 7., 13. og 14. november gav 404), UKHSA (intet om udbrud), NaTHNaC (intet nyt for Asien og Mellemøsten efter 10. november), CIDRAP (intet nyt for Asien og Mellemøsten) og Hongkongs pressemeddelelser (intet om smitte 14. og 15. november, også tjekket på https://www.info.gov.hk/gia/general/today.htm). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet nyt om udbrud efter polio i Deir Ezzor og nødplanen for Yemen) og DGHS' dengue gengivet af The Daily Star, The Business Standard og Dhaka Tribune (intet tal for døgnet til kl. 8 15. november fundet).

**Ændret**
- `maesling-bd`: DGHS 15. november: 248.060 mistænkte og 25.269 bekræftede tilfælde, 1.209 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde efter 1.414 nye mistænkte, 158 nye bekræftede og 8 dødsfald blandt mistænkte (6 i Dhaka-divisionen, alle i Dhaka-distriktet, og 1 hver i Chattogram- og Khulna-divisionen) på et døgn til kl. 8 15. november. 221.539 indlagt og 212.402 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6af97b5538bed40d37c4b871 (PDF-bilaget læst som tekst med pdftotext og som billede af siden; døgntallene lagt til 14. november giver de samlede tal). Nyt punkt, nyt punkt i talserien (dødstallet 1.314 er de to rækker lagt sammen, som `extra` forklarer), `cases`, `extra` og `src` opdateret. Adressen fra 14. november er fjernet fra `src`, fordi punktet 14. november selv bærer den. Meddelelsen var ude før kl. 11.20, så kl. 17.20-kørslen har ikke dagens mæslingetal at tage.

**Nye**
- Ingen.

**Urørt**
- 51 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `dengue-asien` (16) uden læsbar kilde fra Sri Lanka, `kolera-ye` (11) uden nyt fra WHO EMRO.
- `dengue-bd`: DGHS' tal for døgnet til kl. 8 15. november er ikke fundet i medierne ved kørslens afslutning. The Daily Star 15. november (https://www.thedailystar.net/news/healthcare/news/dengue-claims-eight-more-lives-4324061) gengiver tallene til 14. november, som allerede står.

**Usikkert**
- Sri Lankas dagstal: forsiden https://www.dengue.health.gov.lk/ afbrød forbindelsen ved direkte opslag og blev afvist af hentningsværktøjet (robots_disallowed). `dengue-asien` er ikke ændret. Delene `dengue` (404), `lk` og `ont` i kildescriptet fejlede også.
- WHO WPRO's oversigt nummer 1069 er fortsat ikke fundet.
- Første hentning af DGHS' PDF blev afbrudt af serveren og lykkedes ved næste forsøg.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit d497e70.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november fortsat nyeste, intet siden forrige kørsel), DGHS' mæslinger (meddelelsen 15. november er brugt kl. 11.20, ingen nyere), NaTHNaC (intet nyt efter 12. november), CIDRAP (se Urørt) og Hongkong (intet om smitte). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (ingen poster efter 13. november), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), WHO AFRO's side over ugebulletiner https://www.afro.who.int/health-topics/disease-outbreaks/outbreaks-and-other-emergencies-updates (uge 41 fortsat nyeste), søgninger efter Africa CDC's ugentlige rapport (ikke fundet), PAHO's opdateringer (situationsrapport 15 om mæslinger 6. november, dengue og chikungunya 20. oktober og alarmen om skruelarve 16. oktober fortsat nyeste), søgning på cdc.gov (intet nyt om hændelserne på siden) og https://globus.nicco.dk/konflikter.json (genereret 15. november kl. 16.23 dansk tid).

**Ændret**
- Ingen hændelser.

**Nye**
- Ingen.

**Urørt**
- 52 hændelser uden nyt i kilderne.
- `ebola-drc`: CIDRAP https://www.cidrap.umn.edu/ebola/500-ebola-cases-still-diagnosed-week-amid-escalating-attacks-officials-say gengiver WHO med 11.145 tilfælde og 5.437 dødsfald, færre end ECDC's 11.197 og 5.471 pr. 12. november, som allerede står. Ikke brugt.
- `ebola-ng`, `ebola-ke` og `maesling-us`: CIDRAP's artikler om Nigerias afsluttede opfølgning, Kenyas nedtælling og to nye mæslingedødsfald i Wisconsin og Pennsylvania svarer til punkterne 11. til 13. november.
- `myiasis-am` og `difteri-afro` (30 dage): søgt igen. PAHO's alarm 16. oktober er fortsat den nyeste, mexicanske medier gengiver ældre tal, og WHO AFRO har intet nyere end uge 41 om difteri. Kilderne er tavse, men intet tyder på, at udbruddene er ovre. Se Til gennemgang.

**Mediesporet**
- Godkendt `BH-IR`: Irans Revolutionsgarde siger, at den 15. november angreb en amerikansk radar på Al-Riffa-basen i Bahrain med seks droner, og Bahrains militær siger, at luftforsvaret skød flere iranske angreb ned. Kilder: The Globe and Mail efter Reuters https://www.theglobeandmail.com/world/article-bahrain-intercepts-iranian-aerial-attacks-as-tehran-claims-strikes-on/ og CBS News https://www.cbsnews.com/live-updates/us-iran-war-trump-nuclear-material-no-deal/
- Intet afvist. `BH-IR` var det eneste par med status afventer.

**Usikkert**
- `BH-IR`: angrebet var rettet mod et amerikansk mål i Bahrain, men Bahrains egne styrker skød de iranske droner ned, og Bahrain kalder det angreb på kongeriget. Godkendt som direkte kamp mellem landenes styrker. Ejeren kan flytte parret til afvist, hvis angreb på amerikanske baser i tredjelande ikke skal tælle.
- France 24 og The Guardian kunne ikke læses ved direkte opslag (spærret eller uden tekst). The Washington Post gav ingen tekst.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 63cfded.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `myiasis-am`, `difteri-afro` og `salmonella-eu` har nået 30 dage uden nyt punkt.

## 14. november 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november er brugt af kl. 17.20-kørslen, intet nyere), DGHS' mæslinger (en meddelelse dateret 14. november uden fundet PDF, hører til kl. 17.20-kørslen), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt efter 12. november), CIDRAP (intet nyt for Europa) og Hongkong (intet nyt for Europa). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events med ugesiderne 13. november for chikungunya, dengue og West Nile og månedsrapporten om West Nile 12. november (se Ændret), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november) og nyheder (intet om udbrud efter 29. oktober), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om udbrud), RIVM's ebolaside https://www.rivm.nl/en/ebola/current-information (opdatering 12. november om DR Congo, intet nyt om Nederlandene, næste om to uger). Robert Koch Instituts Epidemiologisches Bulletin 46/2026 er læst af forrige kørsel, 47/2026 udkommer 19. november. Kvalitet: koordinater i `lat`, `lon` og `nodes` er tjekket for ombytning uden fund. Kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato.

**Ændret**
- `wnv-eu`: ECDC 13. november: 2.056 lokalt erhvervede tilfælde og 235 områder i 20 lande pr. 11. november, ét nyt område på en uge. Italien 783, Grækenland 470, Frankrig 201, Spanien 150, Rumænien 140, Nederlandene 76 og Nordmakedonien 71. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00019/2026-11-13 ECDC's månedsrapport 12. november pr. 4. november: 1.883 tilfælde og 148 dødsfald i EU og EØS (Italien 60, Grækenland 53, Nederlandene 10, Rumænien 9, Spanien 7, Frankrig 4, Belgien 2, Bulgarien, Kroatien og Ungarn 1 hver) og 146 tilfælde og 15 dødsfald i kandidatlandene (Nordmakedonien 12, Albanien 2, Kosovo 1). Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00025/2026-11-12 Begge læst i sidernes rå tekst. To nye punkter (11. og 12. november), nyt punkt i talserien, `place`, `cases`, `extra` og `src` opdateret.
- `chik-fr`: ECDC 13. november: 213 lokalt erhvervede tilfælde i Frankrig pr. 11. november efter seks nye, 31 klynger, hvoraf 14 er aktive. En ny klynge i Seine-Saint-Denis er allerede lukket. Prayssac 38 og Cavalaire-sur-Mer 34 tilfælde. Italien fortsat 1. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00016/2026-11-13 (læst i sidens rå tekst). Nyt punkt, `place`, `cases`, `extra` og `src` opdateret. Adressen fra 6. november er fjernet fra `src`, fordi punktet 6. november selv bærer den.
- `dengue-eu`: ECDC 13. november: ingen nye tilfælde pr. 11. november, fortsat Italien 76 og Frankrig 8. Fire klynger i Italien (mod seks ugen før) og én i Frankrig er aktive. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00017/2026-11-13 (læst i sidens rå tekst). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. Adressen fra 6. november er fjernet fra `src`, fordi punktet 4. november selv bærer den.

**Nye**
- Ingen.

**Urørt**
- 49 hændelser uden nyt i kilderne.

**Usikkert**
- `wnv-eu`: ECDC's ugeside nævner ikke, hvilket område der er kommet til. Ingen ny prik.
- `difteri-ng` (51 dage), `cre-eu` (43 dage) og `ebola-nl` (35 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Delene `dengue` (404), `lk` og `ont` i kildescriptet fejlede fortsat. Delen `dghs` fandt ingen PDF i meddelelsen 14. november.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 5a91114.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november fortsat nyeste og allerede brugt), DGHS' mæslinger (meddelelsen 14. november uden fundet PDF, hører til kl. 17.20-kørslen), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt efter 12. november), CIDRAP (se Ændret) og Hongkong (intet nyt efter 13. november). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (ingen poster efter 13. november; MERS-opdateringen 10. november har ingen nye tilfælde), US CDC's mæslingeside, Pennsylvanias og Wisconsins mæslingetal, GPEI Polio This Week https://polioeradication.org/about-polio/polio-this-week/ (opdateret 12. november), Floridas ugerapport uge 44, Venezuelas epidemiologiske bulletiner for uge 42 og 43, ECDC's ugeside om chikungunya 13. november (for `chik-ch`), søgninger efter WHO AFRO's ugebulletin, Africa CDC's ugentlige rapport og PAHO's alarmer (ingen nye fundet) og https://globus.nicco.dk/konflikter.json (genereret 14. november kl. 04.23 dansk tid).

**Ændret**
- `maesling-us`: US CDC 13. november: 5.412 bekræftede tilfælde i 2026 pr. 12. november, heraf 5.394 meldt af 47 jurisdiktioner og 18 hos internationale besøgende, 43 udbrud, 5.216 tilfælde (96 procent) hører til et udbrud, og 6 dødsfald i tabellen. Kilde: https://www.cdc.gov/measles/data-research/index.html (læst to gange med hentningsværktøjet; summerne passer). Pennsylvanias sundhedsmyndighed 13. november: syvende mæslingeassocierede dødsfald, en uvaccineret beboer i Montour County, 1.542 tilfælde i 46 counties, 305 indlagte og 37 nye siden 9. november. Kilde: https://www.pa.gov/agencies/health/newsroom/pa-department-of-health-confirms-seventh-measles-associated-deat Wisconsins sundhedsministerium pr. 13. november: 651 bekræftede tilfælde, 14 indlagte og 2 dødsfald i 2026. Kilde: https://www.dhs.wisconsin.gov/outbreaks/index.htm Begge læst i sidernes rå tekst. Tre nye punkter, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `polio`: GPEI 12. november: et nyt tilfælde af vild poliovirus type 1 i Khyber Pakhtunkhwa i Pakistan, i alt 9 i 2026. Vaccineafledt type 2: DR Congo 102 (9 nye) og Nigeria 37 (1 ny). Vaccineafledt type 3: Nigeria 17 (2 nye) og Niger 3 (1 ny). Vaccineafledt type 1: Sydsudan 19 (1 ny). Afghanistan er ikke nævnt i ugens oversigt, så tallet 50 pr. 6. november står. Kilde: https://polioeradication.org/about-polio/polio-this-week/ (læst i sidens rå tekst, ændret 12. november ifølge sidens metadata). Nyt punkt, `cases` og `extra` opdateret.
- `dengue-fl`: Floridas ugerapport uge 44 (1. til 7. november): 624 lokalt erhvervede tilfælde i 12 counties, 100 nye på en uge, Hillsborough 468 og Pinellas 109. Myndigheden skriver, at antallet af nye tilfælde under undersøgelse er faldet de seneste uger. Kilde: https://www.floridahealth.gov/wp-content/uploads/2026/11/fl-arbovirus-report-w44-2026.pdf (læst med pdftotext; summerne pr. county, debutmåned og serotype giver alle 624). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `gul-feber-ve`: Venezuelas sundhedsministeriums bulletin for uge 42: ingen nye tilfælde, fortsat 14 og 6 dødsfald. Kilde: https://mpps.gob.ve/wp-content/uploads/2026/11/Boletin-Epidemiologico-SEM-42.pdf Bulletinen for uge 43: 2 nye tilfælde, i alt 16 bekræftede og 7 dødsfald i syv delstater, Guárico ny med 1 og La Guaira nu 4, og 56 udbrud blandt aber. Kilde: https://mpps.gob.ve/wp-content/uploads/2026/11/Boletin-Epidemiologico-SEM-43.pdf (begge læst med pdftotext; delstaterne summer til 16). To nye punkter, ny prik i Guárico, nyt punkt i talserien, `place`, `cases`, `extra` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 48 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `chik-ch` (10) uden nyt i ECDC's ugeside 13. november, `kolera` (10) uden ny månedsopgørelse fra ECDC, `kolera-ye` (10) uden nyt fra WHO EMRO, `shamonda-fr` (12) uden nyt efter DON 623, `dengue-asien` (15) uden læsbar kilde fra Sri Lanka, `h5n1-us` (17) uden læst opgørelse fra USDA APHIS (kun medier fundet), `cyclospora-us` (22) fordi US CDC's side ikke kunne hentes i kørslen, `myiasis-am` (29) uden nyere alarm fra PAHO end 16. oktober, `difteri-afro` (29) uden ny ugebulletin fra WHO AFRO, `salmonella-eu` (29) uden nye poster hos ECDC. `ebola-nl` (35), `cre-eu` (43) og `difteri-ng` (51) venter på ejerens afgørelse.

**Mediesporet**
- To par med status afventer. Begge afvist.
- Afvist `GB-US`: mistænkt droneaktivitet over en amerikansk militærbase i Storbritannien og en amerikansk anklage mod tre mænd for at planlægge terrorangreb, blandt andet mod en britisk flybase. Ingen kampe mellem landenes styrker. Kilder: https://www.nbcnews.com/world/united-kingdom/us-charges-3-men-plotting-multiple-terrorist-attacks-planned-attack-uk-rcna608647 https://www.cnn.com/2026/11/13/uk/uk-airbase-usaf-suspected-drone-latam-intl og https://www.ft.com/content/cf902a58-b694-4357-b1b0-07cf8e36c94e
- Afvist `DE-RU`: Ruslands krig i Ukraine, bombetrusler og cyberangreb i Europa og fransk pres på Tyskland om langtrækkende missiler. Ingen kampe mellem Tysklands og Ruslands styrker. Kilder: https://www.aljazeera.com/news/2026/11/13/russias-demands-come-from-different-reality-as-war-efforts-stagnates https://www.newsweek.com/europes-leaders-gather-after-weeks-of-bomb-threats-cyberattacks-12698209 og https://www.ft.com/content/7f61b561-bcbd-4900-afd7-553ff76d6217
- Begge par var afvist i oktober og er udløbet. De har fået ny dato.

**Usikkert**
- `maesling-us`: hentningsværktøjet viste først en forældet udgave af US CDC's side med tallet pr. 5. november og datoen 12. november. En anden adresse til samme side gav udgaven opdateret 13. november, som er brugt.
- `gul-feber-ve`: bulletinerne har ingen udgivelsesdato i teksten. Punkterne er dateret efter PDF-filernes ændringsdato (2. og 12. november).
- `polio-sy`: GPEI har nu en forhåndsmelding om VDPV1 i Deir Ezzor, der tages med i næste uges globale oversigt. `gap` siger, at GPEI endnu ikke har meldt tilfældene. Ikke ændret, fordi det ikke er klart, hvornår meldingen kom på siden.
- Kontrollen kunne ikke nå https://mpps.gob.ve/wp-content/uploads/2026/11/Boletin-Epidemiologico-SEM-43.pdf inden for sin tidsgrænse. Et direkte opslag med `curl` gav 200, og PDF'en er læst.
- US CDC's Cyclospora-side kunne ikke hentes med hentningsværktøjet (anmodningen blev ikke godkendt i tide). Delene `dengue` (404), `lk` og `ont` i kildescriptet fejlede fortsat.
- `difteri-ng` (51 dage), `cre-eu` (43 dage) og `ebola-nl` (35 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit e0f5f6f.

**Til gennemgang**
- Nyt i GENNEMGANG.md: lokalt erhvervet chikungunya i Miami-Dade i Florida (2 tilfælde i 2026 efter ugerapport uge 44). Egen hændelse eller ej.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november fortsat nyeste og allerede brugt, intet siden forrige kørsel), DGHS' mæslinger (meddelelsen 14. november https://dghs.gov.bd/pages/press-releases/6af7429288a6e7617aff5e32 har endnu hverken tekst eller PDF-bilag, hører til kl. 17.20-kørslen), WHO SEARO nummer 22 pr. 4. november (allerede brugt, nummer 23 ventes 18. november), WHO WPRO nummer 1068 pr. 29. oktober (allerede brugt; adresserne for 3. til 14. november gav 404), UKHSA (intet om udbrud), NaTHNaC (intet nyt for Asien og Mellemøsten efter 10. november), CIDRAP (intet nyt for Asien og Mellemøsten) og Hongkongs pressemeddelelser 13. og 14. november (se Ændret). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet nyt om udbrud efter polio i Deir Ezzor), CHP's Avian Influenza Report uge 44 og 45 https://www.chp.gov.hk/files/pdf/2026_avian_influenza_report_vol22_wk45.pdf (ingen nye humane tilfælde i Asien; H9N2-tilfældene i Liaoning og Guangxi står allerede i `h9n2-cn`) og DGHS' dengue gengivet af The Daily Star, The Business Standard og Dhaka Tribune (se Ændret).

**Ændret**
- `mpox-hk`: CHP 13. november: importeret tilfælde hos en 34-årig mand med seksuel kontakt med høj risiko med andre mænd uden for Hongkong, indlagt i isolation i stabil tilstand. Siden 2022 har Hongkong haft 120 tilfælde, 94 lokale og 26 importerede, og alle 27 tilfælde siden august har oplyst seksuel aktivitet med høj risiko. Kilde: https://www.info.gov.hk/gia/general/202611/13/P2026111300642.htm (læst i sidens rå tekst, tallene fundet to gange). Nyt punkt og `src` opdateret. `cases` (årets tal pr. 13. oktober) urørt, fordi meddelelsen ikke oplyser årets samlede tal.
- `dengue-bd`: 158.883 tilfælde og 483 dødsfald i 2026 pr. kl. 8 13. november, DGHS gengivet af The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/2-die-dengue-1255-hospitalised-24-hours-4322891 (læst med hentningsværktøjet og i sidens rå tekst; tallet svarer til 157.628 plus døgnets 1.255 nye indlagte). Nyt punkt i talserien for 13. november, `cases` og `src` opdateret. Punktet 13. november i forløbet stod allerede.

**Nye**
- Ingen.

**Urørt**
- 50 hændelser uden nyt i kilderne.
- `dengue-bd`: DGHS' tal for døgnet til kl. 8 14. november er ikke fundet i medierne ved kørslens afslutning.
- `maesling-bd`: DGHS' meddelelse 14. november er tom. Kl. 17.20-kørslen tager dagens mæslingetal.
- Hongkong: et barn med svær influenza, meldt 13. november, er død (https://www.info.gov.hk/gia/general/202611/13/P2026111300663.htm). Sæsoninfluenza, ikke taget med.

**Usikkert**
- `dengue-bd`: The Daily Star skriver 5.915 fortsat indlagte 13. november, samme tal som 12. november. Tallet er ikke brugt. Det samlede antal tilfælde 13. november står kun hos The Daily Star; The Business Standard og Dhaka Tribune oplyser det ikke.
- Sri Lankas dagstal: forsiden https://www.dengue.health.gov.lk/ kunne ikke nås direkte (forbindelsen blev afbrudt) og er tidligere afvist af hentningsværktøjet (robots_disallowed). `dengue-asien` er ikke ændret. Delene `dengue` (404), `lk` og `ont` i kildescriptet fejlede også.
- WHO WPRO's oversigt nummer 1069 er fortsat ikke fundet.
- `difteri-ng` (51 dage), `cre-eu` (43 dage) og `ebola-nl` (35 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 32e3d26.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 626 13. november fortsat nyeste og allerede brugt, intet siden forrige kørsel), DGHS' mæslinger (meddelelsen 14. november https://dghs.gov.bd/pages/press-releases/6af7429288a6e7617aff5e32 er fortsat tom, uden tekst og PDF-bilag, sidst ændret 13. november kl. 23.02 lokal tid), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt efter 12. november), CIDRAP (se Ændret; mæslinger i USA og H5N1 i Oregon er allerede brugt) og Hongkong (intet nyt efter 13. november). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (ingen poster efter 13. november; ebolaopdateringen 13. november er brugt), NCDC's situationsrapporter og side om ebola (nyeste fundne situationsrapport er 4. november), PAHO's dokumenter om sundhedskriser https://www.paho.org/en/documents/subsite/health-emergencies (situationsrapport 15 om mæslinger 6. november og alarmen om skruelarve 16. oktober fortsat nyeste), søgninger efter WHO AFRO's ugebulletin og Africa CDC's ugentlige rapport (ingen nye fundet) og https://globus.nicco.dk/konflikter.json (genereret 14. november kl. 16.26 dansk tid).

**Ændret**
- `ebola-ng`: NCDC's generaldirektør Jide Idris oplyste på et pressemøde 13. november, at alle 62 kontakter har afsluttet de 21 dages opfølgning uden sekundære tilfælde, at 13 kontakter med feber eller andre symptomer og syv mistænkte tilfælde i Adamawa, Rivers, Borno, Lagos og Ekiti er testet negative, og at patienten er rask og udskrevet fra hospitalet i Schweiz. Nigeria er ikke erklæret fri for ebola. Kilder: https://von.gov.ng/nigeria-completes-ebola-contact-monitoring-ncdc/ og https://leadership.ng/ebola-ncdc-completes-contact-monitoring-records-no-secondary-transmission/ (begge læst i sidernes rå tekst og enige; Tribune Online gengiver det samme). Mærket `, medie`, fordi NCDC's egen udmelding ikke er fundet. Nyt punkt, `extra` og `src` opdateret. `live` og trin urørt.

**Nye**
- Ingen.

**Urørt**
- 51 hændelser uden nyt i kilderne. Rundturen hører til kl. 05.20-kørslen og er ikke gentaget.
- `maesling-bd`: DGHS' meddelelse 14. november er fortsat tom ved kørslens afslutning. Dagens tal er ikke skrevet.
- `ebola-drc`: WHO AFRO's tal fra pressemødet 12. november (11.145 tilfælde og 5.437 dødsfald, gengivet af CIDRAP) er ældre end ECDC's tal pr. 12. november, der allerede står. `ebola-ke`: Kenyas nedtælling på 42 dage står allerede efter ECDC 11. november.

**Mediesporet**
- Ét par med status afventer. Godkendt: ingen.
- Afvist `AF-US`: amerikanske udvisninger af afghanere og Den Internationale Straffedomstols beslutning om at standse efterforskningen af amerikanske soldaters påståede forbrydelser i Afghanistan. Ingen kampe mellem landenes styrker. Kilder: https://www.theguardian.com/us-news/2026/nov/14/afghan-deportations-trump-administration og https://www.aljazeera.com/news/2026/11/14/icc-stops-probe-into-alleged-crimes-by-us-troops-in-afghanistan France 24's artikel kunne ikke hentes (adgang nægtet).

**Usikkert**
- `ebola-ng`: CIDRAP skriver, at patienten blev udskrevet i Schweiz 12. november. NCDC's udmelding, som gengivet, nævner ingen dato for udskrivningen. Punktet nævner derfor ingen dato for den.
- `difteri-ng` (51 dage), `cre-eu` (43 dage) og `ebola-nl` (35 dage) venter fortsat på ejerens afgørelse i GENNEMGANG.md.
- Delene `dengue` (404), `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 6a8ed2d. `gh api` mod repoet afvises af proxyen (omdirigering til et numerisk id), så udrulningen følges med GitHub-værktøjerne.

**Til gennemgang**
- Intet nyt.

## 13. november 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 11. november står på siden, ingen nyere), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud efter ugeoversigten for uge 45, som kl. 17.20-kørslen brugte), NaTHNaC (intet nyt efter hantavirus i Argentina 12. november, der står i GENNEMGANG.md), CIDRAP (intet nyt for Europa; H5N1 hos køer i Oregon hører til Amerika) og Hongkong (intet om udbrud efter mpox 11. november). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (opdateret 12. november kl. 16.00, ingen poster efter dem, tidligere kørsler har brugt eller vurderet), ECDC's månedsrapport om mpox i EU og EØS https://mpox-monthly.ecdc.europa.eu/ (se Ændret), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (læst direkte, nyeste om sygdom er fra 7. oktober, intet nyt), RIVM's ebolaside https://www.rivm.nl/en/ebola/current-information (opdatering 12. november om DR Congo, intet nyt om Nederlandene), GOV.UK's søgning efter ebola (intet nyt om `ebola-gb` efter 5. november) og Robert Koch Instituts Epidemiologisches Bulletin 46/2026 https://www.rki.de/DE/Aktuelles/Publikationen/Epidemiologisches-Bulletin/2026/46_26.pdf (12. november, om HIV i Tyskland 2025, intet for siden). Kvalitet: koordinater i `lat`, `lon` og `nodes` er tjekket for ombytning uden fund. Kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato.

**Ændret**
- `mpox`: ECDC's månedsrapport for oktober 2026 med tilfælde indberettet til og med 11. november: 219 klade I-tilfælde i 15 lande i EU og EØS i oktober, flest i Tyskland (70), mod 407 i 18 lande i september og 361 i 18 lande i august. 2.221 klade I-tilfælde i 24 lande fra november 2025 til oktober 2026. Kilde: https://mpox-monthly.ecdc.europa.eu/ (læst i sidens rå tekst). Nyt punkt dateret 11. november, `extra` og navnet på kilden i `src` opdateret. `cases` (WHO's globale tal) og `gap` urørt.

**Nye**
- Ingen.

**Urørt**
- 50 hændelser uden nyt i kilderne.

**Usikkert**
- `mpox`: ECDC's rapport har ingen udgivelsesdato i sidens tekst, så punktet er dateret efter indberetningsdatoen 11. november. WHO's situationsrapport nummer 70 er fortsat ikke fundet.
- `difteri-ng` (50 dage), `cre-eu` (42 dage) og `ebola-nl` (34 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Delene `dengue`, `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 73475e8.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `mpox`: ECDC har opjusteret klade I-tallene for september (342 i 17 lande til 407 i 18 lande) og august (354 til 361). Punktet 13. oktober er ikke rettet.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 11. november står på siden, ingen nyere), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt efter 12. november; hantavirus i Argentina står i GENNEMGANG.md), CIDRAP (H5N1 i malkekvæg i Oregon, se Ændret; Kenyas nedtælling til erklæringen om ebolafrihed står allerede i `ebola-ke` efter ECDC 11. november) og Hongkong (intet om udbrud). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (ingen poster efter ebola og West Nile 12. november, der er brugt eller vurderet), UKHSA's ugeoversigt uge 45 (allerede brugt), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat 5.182 pr. 5. november, opdateret 6. november), US CDC's Cyclospora-side https://www.cdc.gov/cyclosporiasis/cases/index.html (fortsat 23. oktober), Floridas ugerapport uge 44 (ikke udkommet, adressen gav 404), søgninger efter WHO AFRO's ugebulletin, Africa CDC's ugentlige rapport og PAHO's epidemiologiske alarmer (ingen nyere fundet) og https://globus.nicco.dk/konflikter.json (genereret 13. november kl. 03.23 UTC).

**Ændret**
- `h5n1-wa`: USDA APHIS 10. november: H5N1 bekræftet i en malkekvægsbesætning i Oregon, delstatens første fund i kvæg, fundet ved Oregons løbende overvågning. Malkekvæg i i alt 22 stater er smittet siden marts 2024. Kilde: https://www.aphis.usda.gov/news/agency-announcements/usda-confirms-highly-pathogenic-avian-influenza-dairy-herd-oregon (læst to gange uafhængigt med hentningsværktøjet, direkte opslag giver 403). Nyt punkt, `extra` (19 stater rettet til 22 stater med kilde og dato) og `src` opdateret. Ingen ny prik, fordi APHIS ikke oplyser, hvor i Oregon besætningen er.

**Nye**
- Ingen.

**Urørt**
- 50 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `shamonda-fr` (11) uden nyt efter DON 623, `dengue-fl` (13) uden ugerapport for uge 44, `gul-feber-ve` (14) uden nyere bulletin, `dengue-asien` (14) uden læsbar kilde fra Sri Lanka, `h5n1-us` (16) uden nyere opgørelse fra USDA APHIS fundet, `cyclospora-us` (21) med US CDC's side fortsat pr. 23. oktober, `myiasis-am` (28) uden nyere alarm fra PAHO end 16. oktober, `difteri-afro` (28) uden ny ugebulletin fra WHO AFRO, `salmonella-eu` (28) uden nye poster hos ECDC. `ebola-nl` (34), `cre-eu` (42) og `difteri-ng` (50) venter på ejerens afgørelse.

**Mediesporet**
- Tre par med status afventer. Alle tre afvist.
- Afvist `US-VE`: rigsretssagen mod forsvarsminister Pete Hegseth og en amerikansk rapport om indtægter fra venezuelansk olie. Kommandoaktionen mod Maduro i januar nævnes kun som baggrund, og ingen kampe mellem landenes styrker er rapporteret i vinduet. Kilder: https://tribune.com.pk/story/2639570/pentagon-chief-hegseth-expected-to-face-house-impeachment-vote-this-week https://www.euronews.com/2026/11/10/republican-lawmaker-launched-eight-articles-of-impeachment-against-us-defence-chief-hegset og https://www.aljazeera.com/news/2026/11/12/us-releases-report-on-12bn-from-venezuelan-oil-mineral-resources
- Afvist `GB-RU`: spionagesag, et britisk-ledet nordeuropæisk forsvarssamarbejde, et hypotetisk krigsscenarie og lækkede russiske tabstal i Ukraine, ikke kampe mellem landenes styrker. Kilder: https://www.aljazeera.com/news/2026/11/11/whats-northern-europes-new-drones-and-warships-plan-to-counter-russia https://www.kyivpost.com/post/89903 og https://www.nzherald.co.nz/world/ukraine-war-data-leak-shows-nearly-half-a-million-russians-have-died/PV7WZ6XIVFHHHJKT6POHZOQ3TE/
- Afvist `EG-PS`: israelske luftangreb i Gaza og Board of Peace. Egypten er ikke part: Arab News har kun datolinjen Kairo, og The Express Tribune nævner ikke Egypten. Kilder: https://www.arabnews.com/middle-east/israeli-strikes-kill-three-people-including-two-brothers-in-gaza-medics-say-3011203 og https://tribune.com.pk/story/2639972/board-of-peace-urges-immediate-implementation-of-trumps-gaza-plan-after-israeli-hospital-strike

**Usikkert**
- `h5n1-wa`: CIDRAP skriver 12. november efter USDA APHIS' tabel, at 51 kvægbesætninger er ramt de seneste 30 dage, og at Washington har 43 fund siden 8. oktober. Tabellen er ikke læst i kørslen, så tallene er ikke brugt. United Farm Workers skriver, at humane tilfælde blandt malkearbejdere i Yakima Valley er underrapporterede. Det er ikke bekræftet af en myndighed og er ikke brugt.
- Statens Serum Instituts liste over sygdomsudbrud gav ingen læsbar redigeringsdato ved direkte opslag. Sri Lankas forside https://www.dengue.health.gov.lk/ kunne hverken nås direkte (delen `lk`) eller med hentningsværktøjet (robots_disallowed). Delene `dengue` (404) og `ont` i kildescriptet fejlede også.
- `difteri-ng` (50 dage), `cre-eu` (42 dage) og `ebola-nl` (34 dage) venter fortsat på ejerens afgørelse i GENNEMGANG.md.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 54af3c1.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste, intet siden forrige kørsel), DGHS' mæslinger (meddelelsen 11. november står på siden, ingen nyere), WHO SEARO nummer 22 pr. 4. november (allerede brugt, nummer 23 ventes 18. november), WHO WPRO nummer 1068 pr. 29. oktober (allerede brugt; adresserne for 6., 7. og 13. november gav 404), UKHSA (intet om udbrud), NaTHNaC (intet nyt for Asien og Mellemøsten efter polio i Syrien 10. november, der står i `polio-sy`), CIDRAP og Hongkongs pressemeddelelser (se Urørt). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (nyeste om udbrud er polio i Deir Ezzor 9. november, allerede i `polio-sy`), DGHS' dengue gengivet af The Daily Star og The Business Standard (se Ændret).

**Ændret**
- `dengue-bd`: 157.628 tilfælde og 481 dødsfald i 2026 efter 3 nye dødsfald og 1.960 nye indlagte på et døgn til kl. 8 12. november, 5.915 fortsat indlagt, DGHS gengivet af The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/three-more-die-dengue-1960-hospitalised-24-hours-4322156 og The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-reaches-481-3-more-die-1600496 (dødsfald, nye indlagte og fortsat indlagte stemmer i begge). 483 dødsfald efter 2 nye, begge i Dhaka-divisionen, og 1.255 nye indlagte på et døgn til kl. 8 13. november, DGHS gengivet af The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-483-2-more-die-1601461 Nye punkter 12. og 13. november, `cases`, `pts` (12. november) og `src` opdateret. Intet punkt i `pts` for 13. november, fordi det samlede antal tilfælde ikke er læst i en kilde.

**Nye**
- Ingen.

**Urørt**
- 50 hændelser uden nyt i kilderne.
- `h9n2-cn`: CIDRAP's nyhed om flere H9N2-tilfælde i Kina https://www.cidrap.umn.edu/avian-influenza-bird-flu/more-h9n2-avian-flu-cases-confirmed-china handler om tilfældene i Liaoning og Guangxi, som allerede står i punktet 4. november efter ECDC. Ingen ændring.
- Hongkong: AFCD meldte 13. november H5-fugleinfluenza i to miljøprøver fra Mai Po Nature Reserve, indsamlet 11. november https://www.info.gov.hk/gia/general/202611/13/P2026111300578.htm Fund i vilde fugles miljø uden humane tilfælde og uden fjerkræfarme inden for 3 km. Ikke taget med som ny hændelse, fordi det svarer til den almindelige sæson, og ingen myndighed kalder det usædvanligt.

**Usikkert**
- `dengue-bd`: The Daily Star skriver, at dødsfaldene 12. november var i Dhaka-, Barishal- og Rajshahi-divisionerne, The Business Standard Dhaka-, Mymensingh- og Rajshahi-divisionerne. Divisionerne er derfor udeladt i punktet 12. november.
- En overskrift hos The Business Standard ("Measles: Death toll crosses 1,300 as 5 more die") er set på dengueartiklen 13. november, men artiklen er ikke læst. DGHS' egen meddelelse for 12. eller 13. november findes endnu ikke i kildescriptet, så `maesling-bd` er ikke ændret. Kl. 17.20-kørslen tager dagens mæslingetal.
- Sri Lankas dagstal: delen `lk` i kildescriptet fejlede igen. `dengue-asien` er ikke ændret. Delene `dengue` (404) og `ont` fejlede også.
- WHO WPRO's oversigt nummer 1069 er fortsat ikke fundet.
- Repoet kunne ikke tilføjes med add_repo, fordi værktøjet ikke findes i kørslen. Kørslen har arbejdet i den eksisterende klon, hvor origin peger på https://github.com/nicco-dk/globus-nicco-dk med samme seneste commit d9c5b41 som mikkelnicco/globus-nicco-dk.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 626 om MERS i Qatar 13. november er ny, se Nye), DGHS' mæslinger (meddelelserne 12. og 13. november, se Ændret), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt efter 12. november), CIDRAP (intet nyt for Afrika og Amerika, der ikke er brugt) og Hongkong (mpox og influenza 13. november hører til Asien og er ikke vurderet i denne række). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events med ebolaopdateringen 13. november (se Ændret), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat 5.182 pr. 5. november, læst med hentningsværktøjet), søgninger efter PAHO's alarmer og opdateringer (situationsrapport 15 om mæslinger 6. november fortsat nyeste), WHO AFRO's ugebulletin og Africa CDC's ugentlige rapport (ingen nye fundet) og https://globus.nicco.dk/konflikter.json (genereret 13. november kl. 17.23 dansk tid).

**Ændret**
- `ebola-drc`: ECDC 13. november: 11.197 bekræftede tilfælde og 5.471 dødsfald pr. 12. november med data til og med 11. november, 83 nye tilfælde og 38 nye dødsfald, 41 i Nordkivu, 37 i Ituri og 5 i Haut-Uélé, 3.045 raske. Watsa i Haut-Uélé er ny ramt sundhedszone, så 68 af 178 sundhedszoner er ramt. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-13 (læst i sidens rå tekst, summerne pr. provins passer med de samlede tal). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `maesling-bd`: DGHS 12. november: 244.291 mistænkte og 24.880 bekræftede tilfælde, 1.194 dødsfald blandt mistænkte og 105 blandt bekræftede, efter 1.384 nye mistænkte, 157 nye bekræftede og 4 dødsfald på et døgn. Kilde: https://dghs.gov.bd/pages/press-releases/6af7322696fdaee72fa56a2e DGHS 13. november: 245.562 mistænkte og 25.028 bekræftede tilfælde, 1.199 dødsfald blandt mistænkte og 105 blandt bekræftede, efter 1.271 nye mistænkte, 148 nye bekræftede og 5 dødsfald på et døgn, 219.247 indlagt og 210.401 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6af737049a2bfbb8999f20b5 Begge PDF-bilag er læst som tekst og som billede. To nye punkter, to nye punkter i talserien, `cases`, `extra` og `src` opdateret.

**Nye**
- `mers-qa`: MERS i Qatar. WHO DON 626 13. november: Qatar meldte 29. oktober to laboratoriebekræftede tilfælde, bekræftet 5. og 25. august, de første siden 2022. Begge er mænd over 50 år med erhvervsmæssig kontakt med dromedarer på to adskilte farme, begge udskrevet, og alle 99 kontakter er testet negative. Trin `udbrud`, ikke `live`, som `mers-sa`. Kilde: https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON626 (læst i WHO's dataudtræk og på læserens side).

**Urørt**
- 50 hændelser uden nyt i kilderne. Rundturen hører til kl. 05.20-kørslen og er ikke gentaget.
- ECDC's ugesider 13. november for chikungunya, dengue og West Nile i EU og EØS og månedsrapporten om mpox 13. november er ikke læst, fordi de hører til kl. 00.20-kørslens række.

**Mediesporet**
- Tre par med status afventer. Godkendt: ingen.
- Afvist `EG-IL`: et israelsk luftangreb på Nasser Hospital i Khan Younis i Gaza. Egypten nævnes ikke. Kilder: https://mobile.naharnet.com/stories/en/323723-israeli-strike-on-gaza-hospital-kills-6-people-including-doctor https://www.npr.org/2026/11/12/nx-s1-6038339/israeli-strike-gaza-hospital https://www.dailysabah.com/world/mid-east/israeli-strike-on-gazas-nasser-hospital-kills-6-including-doctor og https://www.ynetnews.com/article/rkunqgvazg
- Afvist `AE-RU`: fredsforhandlinger mellem Rusland og Ukraine i Abu Dhabi med De Forenede Arabiske Emirater som vært. Kilder: https://www.rnz.co.nz/news/world/2549868/russia-and-ukraine-say-some-progress-made-at-talks-us-cites-a-lack-of-trust https://www.npr.org/2026/11/10/nx-s1-6034616/kushner-and-witkoff-renew-peace-talks-to-end-war-between-russia-and-ukraine og https://www.al-monitor.com/originals/2026/11/russia-ukraine-reach-deal-prisoner-swap-us-says-lack-trust-holds-back-talks
- Afvist `GB-PS`: en retssag om et knivangreb i Birmingham, en brandstiftelse udført af bosættere på Vestbredden med datolinjen London og en britisk udtalelse om oversvømmelser i Gaza. Kilder: https://www.independent.co.uk/news/uk/crime/mohammed-alfatih-hamas-bailiff-knife-attack-birmingham-b3084549.html https://www.arabnews.com/middle-east/israeli-settlers-launch-arson-attack-on-scrapyard-in-west-bank-village-3011212 og https://www.ynetnews.com/article/bjoyxuxcgl
- `EG-IL` og `GB-PS` var afvist 14. oktober og er udløbet. De har fået ny dato.

**Usikkert**
- `ebola-drc`: ECDC skriver 13. november 1.676 patienter indlagt i isolation mod 981 dagen før. Springet er ikke forklaret, så tallet er ikke brugt.
- `mers-qa`: WHO oplyser ikke, hvor i Qatar farmene ligger. Prikken står midt i landet, og det står i `gap`. WHO's dataudtræk har udgivelsestidspunktet 13. november kl. 19.00 UTC, senere end kørslen, men læserens side kunne hentes og har hele teksten.
- `maesling-us`: US CDC's ugentlige tal er fortsat ikke opdateret efter 5. november. Ingen ændring.
- `difteri-ng` (50 dage), `cre-eu` (42 dage) og `ebola-nl` (34 dage) venter fortsat på ejerens afgørelse i GENNEMGANG.md.
- Delene `dengue`, `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 2cc3c5d.

**Til gennemgang**
- Intet nyt.

## 12. november 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 11. november står på siden), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud efter 5. november; publikationen om ebola 11. november er en generel oversigt), NaTHNaC (malaria i Panama og dengue i Costa Rica 11. november er almindelig sæson og ikke på siden; resten står allerede på siden eller er tidligere vurderet), CIDRAP (intet nyt for Europa) og Hongkong (intet nyt efter mpox 11. november). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (ingen poster efter ebolaopdateringen 11. november, der er brugt), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), GOV.UK's søgning efter ebola (intet nyt om `ebola-gb` efter 5. november), RIVM's ebolaside https://www.rivm.nl/en/ebola/current-information (fortsat 4. november, intet nyt om Nederlandene) og søgning efter nyt om `pest-irkutsk` (intet efter 12. oktober). Robert Koch Instituts Epidemiologisches Bulletin 46/2026 udkommer torsdag. Kvalitet: koordinater i `lat`, `lon` og `nodes` er tjekket for ombytning uden fund. Kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato.

**Ændret**
- `pest-irkutsk`: `live` sat til `false` efter reglen om en måned uden nyt. Seneste punkt er 12. oktober, WHO har ikke udsendt nyt siden DON 620 10. oktober (WHO's dataudtræk over DON viser ingen nyere melding om Rusland), og søgning gav intet nyt. Nyt punkt med kilde https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON620 Trin og tekster i øvrigt urørt.

**Nye**
- Ingen.

**Urørt**
- 50 hændelser uden nyt i kilderne.

**Usikkert**
- DK-VET's nyheder https://dkvet.dk/nyheder/ gav ved direkte opslag en nyhedsliste fra Københavns Universitet uden nyheder om dyresundhed. `h5n1-dk` er lukket og står urørt.
- `difteri-ng` (49 dage), `cre-eu` (41 dage) og `ebola-nl` (33 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Delene `dengue`, `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit ee85680.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 11. november står på siden), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud efter 5. november), NaTHNaC (intet nyt efter 11. november, der ikke står på siden eller er vurderet), CIDRAP (US CDC har erklæret udbruddet af E. coli og Salmonella fra alfalfaspirer afsluttet; det står ikke på siden. PAHO's kommission drøfter i denne uge USA's status for eliminering af mæslinger) og Hongkong (intet nyt efter mpox 11. november). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (opdateret 11. november kl. 16.00; ugesiderne 6. november for West Nile, se Ændret, chikungunya og dengue, uden nyt for siden), UKHSA's ugeoversigt (uge 44 fortsat nyeste, uge 45 ventes i dag), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat 5.182 pr. 5. november, opdateret 6. november), US CDC's side om mpox https://www.cdc.gov/monkeypox/situation-summary/index.html (se Ændret), US CDC's Cyclospora-side (fortsat 23. oktober), søgninger efter WHO's mpox-situationsrapport nummer 70 (ikke udkommet, nummer 69 14. september er nyeste), WHO AFRO's ugebulletin og PAHO's epidemiologiske alarmer (alarmen om skruelarve 16. oktober fortsat nyeste) og https://globus.nicco.dk/konflikter.json (genereret 12. november kl. 03.23 UTC).

**Ændret**
- `wnv-eu`: ECDC's ugeside for West Nile, uge 45, offentliggjort 6. november med data til og med 4. november: 2.029 lokalt erhvervede tilfælde i 20 lande og 234 berørte områder, ingen nye områder på en uge. Italien 783, Grækenland 469, Frankrig 191, Spanien 149, Rumænien 125, Nederlandene 76 og Nordmakedonien 71. Kilde: https://wnv-weekly.ecdc.europa.eu/ (læst i sidens rå tekst, samme tal i nøgletallene på https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00019/2026-11-06). Nyt punkt 4. november, nyt punkt i talserien, `cases`, `extra` og navnet på kilden i `src` opdateret. Ugen var ikke taget af tidligere kørsler.
- `mpox-mo`: US CDC skriver på siden om den aktuelle situation, opdateret 10. november, at der siden november 2024 er over 190 laboratoriebekræftede klade I-tilfælde i mindst 30 delstater og Puerto Rico, og at formodet indenlandsk smitte er meldt fra 16 jurisdiktioner. Kilde: https://www.cdc.gov/monkeypox/situation-summary/index.html (læst to gange med hentningsværktøjet, direkte opslag giver 403). Nyt punkt, `place`, `cases` og `gap` opdateret.

**Nye**
- Ingen.

**Urørt**
- 49 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `dengue-fl` (12) uden ugerapport for uge 44 (adressen gav 404), `gul-feber-ve` (13) uden nyere bulletin, `dengue-asien` (13) uden læsbar kilde fra Sri Lanka, `h5n1-us` (15) uden nyere opgørelse fundet, `cyclospora-us` (20) med US CDC's side fortsat pr. 23. oktober, `myiasis-am` (27) uden nyere alarm fra PAHO, `difteri-afro` (27) uden ny ugebulletin fra WHO AFRO, `salmonella-eu` (27) uden nye poster hos ECDC, `mpox` (30) uden situationsrapport nummer 70, `shamonda-fr` (10) uden nyt efter DON 623, `ebola-nl` (33), `cre-eu` (41) og `difteri-ng` (49) venter på ejerens afgørelse.

**Mediesporet**
- Fem par med status afventer. Fire af dem var afvist 13. oktober og er udløbet efter 30 dage.
- Godkendt `IR-US`: USA har angrebet iranske luftforsvarssystemer på øen Qeshm i Hormuzstrædet 6. til 8. november, hvilket præsident Trump har bekræftet, og Irans hær siger, at den har skudt en amerikansk MQ-9-drone ned. Det er direkte angreb mellem parternes styrker, så reglen fra 13. oktober er opfyldt. Kilder: https://www.aljazeera.com/news/2026/11/7/qeshm-island-and-hormuz-hit-as-mediators-try-to-prevent-us-iran-escalation og https://tribune.com.pk/story/2639407/no-vital-infrastructure-damaged-in-us-attack-on-qeshm-island-iranian-official (begge læst i sidens rå tekst).
- Afvist `IL-IR`: artiklerne handler om Irans krav ved COP31 om erstatning for tidligere angreb og om spekulation om iranske droneoperationer, uden rapporterede angreb mellem Israel og Iran i vinduet. Kilder: https://www.jpost.com/middle-east/iran-news/article-914620 og https://www.al-monitor.com/originals/2026/11/iran-tells-cop31-it-wants-compensation-environmental-damage-us-israeli-strikes
- Afvist `CN-US`: spionagesagen om Nvidia og et planlagt topmøde, ikke væbnede sammenstød. Kilder: https://www.pbs.org/newshour/world/what-we-know-and-what-we-dont-as-nvidia-investigates-an-alleged-spy-plot-involving-its-ceo og https://www.latimes.com/business/story/2026-11-11/nvidia-scandal-spotlights-growing-espionage-risks-for-ai-firms
- Afvist `GB-IR`: iranske trusler mod amerikanske baser i Europa og en påstået iransk-støttet plan mod en britisk flybase, ikke kampe mellem landenes styrker. Kilder: https://www.hindustantimes.com/world-news/us-news/iran-security-chief-threatens-to-strike-us-military-bases-in-europe-if-used-for-attacks-101794430971247.html og https://punchng.com/iran-security-chief-threatens-us-bases-in-europe-if-used-for-strikes/
- Afvist `AE-UA`: fredsforhandlingerne mellem Rusland og Ukraine i Abu Dhabi. Kilder: https://www.rnz.co.nz/news/world/2549868/russia-and-ukraine-say-some-progress-made-at-talks-us-cites-a-lack-of-trust og https://www.al-monitor.com/originals/2026/11/russia-ukraine-reach-deal-prisoner-swap-us-says-lack-trust-holds-back-talks

**Usikkert**
- `IR-US`: The Wall Street Journals artikel 10. november om udveksling af angreb på øerne kunne ikke læses (betalingsmur), og France 24 afviste opslaget. Godkendelsen bygger på Al Jazeera og The Express Tribune. Præsident Trump kalder krigen "effectively over", så parret kan blive aktuelt at flytte til afvist, hvis to medier beskriver en aftale.
- `mpox-mo`: CDC oplyser ikke et præcist tal eller en dag for opgørelsen. Hentningsværktøjet giver kun korte citater, så tallet er læst som "more than 190" og "at least 30 states plus Puerto Rico" i to uafhængige opslag.
- `mpox` når 31 dage uden nyt punkt i morgen. WHO's situationsrapport nummer 70 er ikke fundet.
- `difteri-ng` (49 dage), `cre-eu` (41 dage) og `ebola-nl` (33 dage) venter fortsat på ejerens afgørelse i GENNEMGANG.md.
- Delene `dengue`, `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 1912b64.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 11. november står på siden, ingen nyere), WHO SEARO nummer 22 (allerede brugt, nummer 23 ventes 18. november), WHO WPRO nummer 1068 (allerede brugt, nummer 1069 dateret 5., 6., 7., 12. og 13. november gav 404), UKHSA, NaTHNaC og CIDRAP (intet nyt for Asien og Mellemøsten, der ikke er brugt; H9N2 i Kina står i `h9n2-cn`) og Hongkongs pressemeddelelser 11. og 12. november (intet om udbrud efter mpox 11. november, der står på siden). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet nyt efter polio i Deir Ezzor), DGHS' denguetal gengivet af The Daily Star og The Business Standard (se Ændret) og søgning efter Sri Lankas dengue-tal (intet nyere end 30. oktober).

**Ændret**
- `dengue-bd`: DGHS 11. november: 155.668 tilfælde og 478 dødsfald i 2026 efter 4 nye dødsfald, alle i Dhaka-divisionen, og 1.900 nye indlagte på et døgn til kl. 8 11. november. 6.067 fortsat indlagt. Kilder: https://www.thedailystar.net/news/bangladesh/news/4-more-die-dengue-4321476 og https://www.tbsnews.net/bangladesh/health/dengue-death-toll-rises-478-4-more-die-1599421 (begge læst i sidens rå tekst, samme tal). Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret. Tallet for 12. november var ikke ude ved kørslen.

**Nye**
- Ingen.

**Urørt**
- 50 hændelser uden nyt i kilderne.

**Usikkert**
- Sri Lankas forside https://www.dengue.health.gov.lk/ kunne ikke nås direkte (delen `lk` fejlede). Delene `dengue` (404) og `ont` i kildescriptet fejlede også. `dengue-asien` står urørt pr. 30. oktober.
- `difteri-ng` (49 dage), `cre-eu` (41 dage) og `ebola-nl` (33 dage) venter fortsat på ejerens afgørelse i GENNEMGANG.md.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit bf0e88d.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (ingen meddelelse nyere end 11. november; DGHS' liste over pressemeddelelser https://dghs.gov.bd/pages/press-releases viser heller ingen for 12. november), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud), NaTHNaC (hantavirus i Argentina 12. november, se Til gennemgang; resten står allerede på siden eller er vurderet), CIDRAP (intet nyt for Afrika og Amerika, der ikke er brugt) og Hongkong (intet om udbrud efter mpox 11. november). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events med ebolaopdateringen 12. november (se Ændret) og månedsrapporten om West Nile 12. november (data pr. 4. november, samme dato som punktet fra kl. 05.20, ikke brugt), UKHSA's ugeoversigt uge 45 https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026/outbreaks-under-monitoring-week-45-week-ending-8-november-2026 (ebola, H9N2 i Kina, CCHF i Mauritanien og chikungunya i Schweiz; intet nyt for siden), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat 5.182 pr. 5. november, opdateret 6. november), søgninger efter PAHO's epidemiologiske alarmer og opdateringer (situationsrapport 15 om mæslinger 6. november fortsat nyeste), WHO AFRO's ugebulletin og Africa CDC's ugentlige rapport (ingen nye fundet) og https://globus.nicco.dk/konflikter.json (genereret 12. november kl. 15.23 UTC).

**Ændret**
- `ebola-drc`: ECDC 12. november: 11.114 bekræftede tilfælde og 5.433 dødsfald pr. 11. november med data til og med 10. november, 72 nye tilfælde og 46 nye dødsfald, 44 i Ituri, 24 i Nordkivu, 3 i Haut-Uélé og 1 i Nord-Ubangi, 981 i isolation og 3.031 raske. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-12 (læst i sidens rå tekst, summerne pr. provins passer med de forrige tal). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `ebola-ng`: ECDC 12. november efter NCDC 11. november: 52 af 62 kontakter har afsluttet de 21 dages karantæne. Kilde: samme ECDC-side. Nyt punkt og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 49 hændelser uden nyt i kilderne. Rundturen hører til kl. 05.20-kørslen og er ikke gentaget.

**Mediesporet**
- Tre par med status afventer. Godkendt: ingen.
- Afvist `IE-IT`: falske bombetrusler sendt med e-mail til skoler i Italien, Skotland og Nordirland, ikke kampe mellem landenes styrker. Kilder: https://www.aljazeera.com/news/2026/11/11/at-least-300-italian-schools-evacuated-after-email-bomb-alerts og https://www.bbc.co.uk/news/articles/cwz0k79pr8z2o (begge læst i sidens rå tekst).
- Afvist `CN-TW`: præsident Xi Jinpings tale om genforening med Taiwan, hvor han lover at gøre det fredeligt, uden rapporterede angreb. Kilder: https://www.aljazeera.com/news/2026/11/12/xi-jinping-says-taiwans-complete-reunification-with-china-will-happen og https://www.straitstimes.com/asia/east-asia/chinas-xi-says-taiwan-reunification-must-happen-as-history-cannot-be-stopped
- Afvist `IQ-LB`: drabet på en tidligere irakisk parlamentariker i Beirut, ikke kampe mellem landenes styrker. Kilder: https://www.aljazeera.com/news/2026/11/11/former-iraqi-awmaker-ahmed-al-alwani-found-dead-in-beirut og https://www.arabnews.com/middle-east/former-iraqi-mp-found-dead-in-beirut-suspect-arrested-3011016

**Usikkert**
- `maesling-us`: US CDC's ugentlige tal, der normalt kommer onsdag, var fortsat ikke opdateret efter 6. november (11. november var Veterans Day). Ingen ændring.
- `maesling-bd`: DGHS' mæslingetal for 12. november var ikke ude ved kørslen.
- `IE-IT`: Le Monde, France 24 og CBS News kunne ikke læses ved direkte opslag. Afvisningen bygger på Al Jazeera og BBC.
- `difteri-ng` (49 dage), `cre-eu` (41 dage) og `ebola-nl` (33 dage) venter fortsat på ejerens afgørelse i GENNEMGANG.md.
- Delene `dengue`, `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 7f359dc.

**Til gennemgang**
- Nyt i GENNEMGANG.md: hantavirus i Argentina, 64 bekræftede tilfælde i 2026 pr. 31. oktober efter NaTHNaC, over det årlige antal i 2022 til 2025. Ingen hændelse oprettet, fordi ministeriets egen opgørelse ikke er læst.

## 11. november 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 10. november står på siden), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud efter 5. november), NaTHNaC (chikungunya i Schweiz, dengue i Italien og ebola i DR Congo står allerede på siden), CIDRAP og Hongkong (kun legionærsyge 9. november). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (opdateret 10. november kl. 16.00) med de nye poster om MERS 10. november (ingen nye tilfælde siden 19. oktober, intet at ændre i `mers-sa`), H5N1 i USA 9. november (se Ændret), luftvejsvirus uge 44 og ebola 10. november (allerede brugt), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), GOV.UK's søgning efter ebola (intet efter 5. november), UKHSA's ugeoversigt (uge 44 fortsat nyeste, næste kommer torsdag), RIVM's ebolaside https://www.rivm.nl/en/ebola/current-information (seneste opdatering 4. november, intet nyt om Nederlandene) og Robert Koch Instituts Epidemiologisches Bulletin 45/2026 (gonoré i 2025, intet om udbrud; 46/2026 er ikke udkommet). Kvalitet: koordinater i `lat`, `lon` og `nodes` er tjekket for ombytning uden fund. Kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato.

**Ændret**
- `h5n1-wa`: ECDC 9. november efter US CDC 6. november: det andet og det tredje tilfælde arbejdede på kommercielle malkekvægsbedrifter med H5N1 i køerne. Det andet tilfælde fik luftvejssymptomer i uge 42, blev indlagt og døde, og H5N1 er bekræftet. Det tredje tilfælde fik øjenbetændelse og testede positiv for A(H5) i uge 43, og prøven er sendt til US CDC. Virus fra det første og det andet tilfælde er sekventeret til klade 2.3.4.4b, genotype B3.13. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2024-irv-00003/2026-11-09 (læst i sidens rå tekst). Nyt punkt dateret 6. november, `extra`, `gap` og `src` opdateret. `cases` urørt (3 tilfælde, 1 dødsfald). Hændelsen hører til Amerika, men opdateringen var ikke taget af kl. 17.20-kørslen.

**Nye**
- Ingen.

**Urørt**
- 50 hændelser uden nyt i kilderne.

**Usikkert**
- DK-VET's nyheder https://dkvet.dk/nyheder/ kunne hverken læses direkte (tom side) eller med hentningsværktøjet (robots).
- `difteri-ng` (48 dage), `cre-eu` (40 dage) og `ebola-nl` (32 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Delene `dengue`, `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 2f547fd.

**Til gennemgang**
- Nyt i GENNEMGANG.md: punktet om kolera og mæslinger i Yemen 10. november siger, at siden ingen hændelse har i Yemen, men `kolera-ye` findes.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 10. november står på siden), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt, nummer 1069 https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261106.pdf gav fortsat 404), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud efter 5. november, ugeoversigten kommer torsdag), NaTHNaC (polio i Syrien, ebola i DR Congo, chikungunya i Schweiz, dengue i Italien og gul feber i Elfenbenskysten står allerede på siden), CIDRAP (H9N2 i Guangxi og Liaoning 10. november efter Hongkongs CHP er de to tilfælde, ECDC meldte 4. november, og står på siden; New World screwworm hos dyr i USA hører ikke til `myiasis-am`, der kun har tilfælde hos mennesker) og Hongkong (intet om smitte). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (opdateret 10. november kl. 16.00, ingen poster efter dem, kl. 00.20-kørslen brugte), ECDC's ebolaside (fortsat 6. november), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), Statens Serum Instituts liste over sygdomsudbrud (intet nyt), søgninger efter PAHO's epidemiologiske opdateringer (mæslingerapport nummer 15 er brugt), WHO AFRO's ugebulletin og Africa CDC's ugentlige rapport (ingen nye fundet), Kenyas sundhedsministerium om ebola (intet nyere end 6. november), WHO's mpox-situationsrapport nummer 70 (404) og https://globus.nicco.dk/konflikter.json (genereret 11. november kl. 03.23 UTC).

**Ændret**
- Ingen hændelser. Kun `DATA_DATO`, `DATA_TID` og `tools/par-tjek.json` (se Mediesporet).

**Nye**
- Ingen.

**Urørt**
- 51 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `dengue-fl` (11) uden ugerapport for uge 44 (https://www.floridahealth.gov/wp-content/uploads/2026/11/fl-arbovirus-report-w44-2026.pdf gav 404), `gul-feber-ve` (12) uden nyere bulletin end uge 41 (adressen for uge 42 fører til en fejlside), `dengue-asien` (12) uden læsbar kilde fra Sri Lanka, `h5n1-us` (14) uden nyere opgørelse fra USDA APHIS gengivet af CIDRAP, `cyclospora-us` (19) uden nyere opdatering hos US CDC, `difteri-afro` (26) uden ny ugebulletin fra WHO AFRO, `myiasis-am` (26) uden nyere alarm fra PAHO (mexicanske medier gengiver fortsat tal pr. uge 40, som står i `gap`), `salmonella-eu` (26) uden nye poster hos ECDC, `mpox` (29) uden situationsrapport nummer 70, `pest-irkutsk` (30) uden ny DON eller ny melding fra WHO, `ebola-nl` (32) uden nyt hos RIVM, `cre-eu` (40) og `difteri-ng` (48) venter på ejerens afgørelse.

**Mediesporet**
- Seks par med status afventer. Fem af dem var afvist 12. oktober og er udløbet efter 30 dage. Alle seks er afvist med datoen 11. november. Godkendt: ingen.
- Afvist `IL-US`: landene er allierede, og artiklerne handler om amerikansk støtte til Israel og en international styrke i Gaza. Kilder: https://www.cnn.com/2026/11/10/politics/video/midterms-congress-election-democrat-israel-iran (overskrift) og https://tribune.com.pk/story/2639446/us-military-preparations-underway-near-gaza-border-for-international-force-deployment-israeli-media
- Afvist `RU-US` og `UA-US`: USA-mæglede fredsforhandlinger mellem Rusland og Ukraine i Abu Dhabi, ikke kampe med amerikanske styrker. Kilder: https://www.dailysabah.com/world/europe/russia-ukraine-resume-us-mediated-peace-talks-after-9-months og https://www.al-monitor.com/originals/2026/11/trump-says-us-seeing-strong-inclination-end-russias-war-ukraine
- Afvist `IR-SA`: angrebene på Saudi-Arabien er udført af Houthi-bevægelsen, og Iran er nævnt om krigen med USA og Israel og om forhandlinger. Kilder: https://www.aljazeera.com/news/2026/11/9/trump-calls-iran-war-effectively-over-after-talks-with-qatar-pm og https://www.thehindu.com/news/international/saudi-arabia-turns-to-syria-for-help-as-fighting-with-houthis-escalates/article71681228.ece
- Afvist `IR-YE`: Yemens regering kræver, at Iran stopper våbenleverancer og trækker sine militære eksperter ud fra Houthi-bevægelsen, men der er ikke rapporteret angreb mellem iranske styrker og Yemens regering. Kilder: https://www.arabnews.com/middle-east/stop-arming-houthis-withdraw-military-experts-yemen-tells-iran-3010633 og https://www.thehindu.com/news/international/saudi-arabia-turns-to-syria-for-help-as-fighting-with-houthis-escalates/article71681228.ece
- Afvist `SA-SY`: landene er allierede, og Syrien har sendt militære rådgivere og vil sende specialstyrker til Saudi-Arabien. Kilder: https://www.aljazeera.com/features/2026/11/9/syria-confirms-sending-troops-to-saudi-arabia-amid-battle-against-houthis og https://www.thehindu.com/news/international/saudi-arabia-turns-to-syria-for-help-as-fighting-with-houthis-escalates/article71681228.ece

**Usikkert**
- `pest-irkutsk` når i morgen over 30 dage uden nyt punkt. Kilderne er tavse, så næste kørsel bør sætte `live` til `false` efter reglen, hvis intet nyt kommer.
- `difteri-ng` (48 dage), `cre-eu` (40 dage) og `ebola-nl` (32 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Sri Lankas forside https://www.dengue.health.gov.lk/ kunne hverken nås direkte (delen `lk` fejlede) eller med hentningsværktøjet (robots). Delene `dengue` (404) og `ont` fejlede også.
- `IL-US`: CNN-indslaget er kun læst som overskrift, og Ynetnews' artikel i stregen gav ingen læsbar tekst.
- US CDC's ugentlige mæslingetal kommer om onsdagen og var ikke ude ved kørslen.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 511ec4a.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 10. november står på siden, ingen nyere), WHO SEARO nummer 22 (allerede brugt), WHO WPRO nummer 1068 (allerede brugt, nummer 1069 dateret 5., 6. og 7. november gav fortsat 404), Hongkongs pressemeddelelser 11. november (kun influenzavaccination, intet om udbrud), UKHSA, NaTHNaC og CIDRAP (intet nyt for Asien og Mellemøsten, der ikke er brugt; H9N2 i Kina er de tilfælde, der står i `h9n2-cn`). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet nyt efter polio i Deir Ezzor og nødplanen for Yemen), DGHS' denguetal gengivet af The Daily Star og The Business Standard (se Ændret), søgninger efter nyt om `pest-irkutsk` (intet efter 12. oktober) og efter Sri Lankas dengue-tal (intet nyere end 30. oktober).

**Ændret**
- `dengue-bd`: DGHS 10. november: 153.768 tilfælde og 474 dødsfald i 2026 efter 8 nye dødsfald, syv i Dhaka-divisionen og ét i Khulna-divisionen, og 1.595 nye indlagte på et døgn til kl. 8 10. november. 6.136 fortsat indlagt. Kilder: https://www.thedailystar.net/news/healthcare/disease/news/8-die-dengue-1595-hospitalised-24-hours-4320151 og https://www.tbsnews.net/bangladesh/health/dengue-death-toll-reaches-474-8-more-die-1598366 (begge læst i sidens rå tekst, samme tal). Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret. Tallet for 11. november var ikke ude ved kørslen.

**Nye**
- Ingen.

**Urørt**
- 50 hændelser uden nyt i kilderne.

**Usikkert**
- `pest-irkutsk`: 30 dage i dag siden seneste punkt 12. oktober, og kilderne er tavse. Kørslen har ladet `live` stå, fordi en hel måned først er gået 12. november. Kørslen kl. 00.20 12. november bør sætte `live` til `false` efter reglen, hvis intet nyt kommer.
- Sri Lankas forside https://www.dengue.health.gov.lk/ kunne hverken nås direkte (forbindelsen fejlede) eller med hentningsværktøjet (tilladelsen blev ikke givet). Delene `dengue` (404), `lk` og `ont` i kildescriptet fejlede. `dengue-asien` står urørt pr. 30. oktober.
- `difteri-ng`, `cre-eu` og `ebola-nl` venter fortsat på ejerens afgørelse i GENNEMGANG.md.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 8c36ba0.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (ny meddelelse 11. november, se Ændret), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet nyt om udbrud), NaTHNaC (intet nyt efter 10. november, der ikke står på siden), CIDRAP (intet nyt for Afrika og Amerika, der ikke er brugt) og Hongkong (mpox 11. november, se Ændret). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events med ebolaopdateringen 11. november (se Ændret), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat pr. 5. november, opdateret 6. november), søgninger efter PAHO's epidemiologiske alarmer og opdateringer (situationsrapport 15 om mæslinger 6. november er brugt), Africa CDC's ugentlige rapport (ikke fundet) og https://globus.nicco.dk/konflikter.json (genereret 11. november kl. 15.24 UTC).

**Ændret**
- `maesling-bd`: DGHS 11. november: 242.907 mistænkte og 24.723 bekræftede tilfælde, 1.190 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde, det seneste døgn 1.351 nye mistænkte, 113 nye bekræftede og 6 dødsfald blandt mistænkte, 2 hver i Dhaka- og Mymensingh-divisionen og 1 hver i Sylhet- og Chattogram-divisionen. 216.806 indlagt og 207.903 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6af459e29a2bfbb8999df659 (bilaget læst som tekst og som billede af første side). Nyt punkt, nyt punkt i talserien (dødstal 1.190 plus 105), `cases`, `extra` og `src` opdateret.
- `ebola-drc`: ECDC 11. november: 11.042 bekræftede tilfælde og 5.387 dødsfald pr. 10. november med data til og med 9. november, 52 nye tilfælde og 33 nye dødsfald, 30 i Ituri, 17 i Nordkivu og 5 i Haut-Uélé, 651 i isolation og 2.990 raske. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-11 (læst i sidens rå tekst, summerne passer med de forrige tal). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `ebola-ng`: ECDC 11. november efter NCDC 10. november: 34 af 62 kontakter har afsluttet de 21 dages karantæne. Kilde: samme ECDC-side, og NCDC's side https://evdmicrosite.ncdc.gov.ng/en/outbreaks/ebola-2026 er sat i `src`. Nyt punkt.
- `ebola-ke`: ECDC 11. november efter Kenyas sundhedsministerium: den sidste patient i behandling er udskrevet, syv af ni tilfælde er raske, og alle kontakter under opfølgning har afsluttet karantænen. Kilde: samme ECDC-side. Nyt punkt, `cases`, `extra` og `src` opdateret. `cases` bygger nu på ECDC i stedet for et medie.
- `mpox-hk`: CHP 11. november: et nyt tilfælde hos en 26-årig mand, 119 tilfælde siden 2022, 94 lokale og 25 importerede. Kilde: https://www.info.gov.hk/gia/general/202611/11/P2026111100713.htm (læst i sidens rå tekst). Nyt punkt og `src` opdateret. `cases` urørt, fordi CHP ikke skriver et tal for 2026.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne. Rundturen hører til kl. 05.20-kørslen og er ikke gentaget.

**Mediesporet**
- Ét par med status afventer. Godkendt: ingen.
- Afvist `GB-IE`: artiklerne handler om falske bombetrusler mod skoler i Italien, Storbritannien og Irland og om høringerne om bombeattentatet i Omagh i 1998, ikke om kampe mellem landenes styrker. Kilder: https://www.aljazeera.com/news/2026/11/11/at-least-300-italian-schools-evacuated-after-email-bomb-alerts og https://www.rte.ie/news/regional/2026/1109/1598575-omagh-bombing-inquiry/ (begge læst i sidens rå tekst).

**Usikkert**
- `maesling-us`: US CDC's ugentlige tal kommer onsdag og var ikke ude ved kørslen. Næste kørsel bør tjekke siden.
- `ebola-ke`: ECDC skriver, at nedtællingen er i gang, men oplyser ikke, hvornår udbruddet kan erklæres slut. Kørslen har ikke selv regnet en dato ud.
- `GB-IE`: CBS News, CNN og France 24 kunne ikke læses ved direkte opslag. Afvisningen bygger på Al Jazeera og RTÉ.
- `pest-irkutsk`: fortsat intet nyt. Kørslen kl. 00.20 12. november bør sætte `live` til `false`, hvis intet nyt kommer.
- `difteri-ng` (48 dage), `cre-eu` (40 dage) og `ebola-nl` (32 dage) venter fortsat på ejerens afgørelse i GENNEMGANG.md.
- Delene `dengue`, `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 9be4a7c.

**Til gennemgang**
- Intet nyt.

## 10. november 2026

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (to nye meddelelser, 9. og 10. november, se Ændret), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt, nummer 1069 dateret 5., 6. og 7. november gav 404), Hongkongs pressemeddelelser (9. november kun legionærsyge, ikke usædvanligt, intet for 10. november endnu), UKHSA, NaTHNaC og CIDRAP (intet nyt for Asien og Mellemøsten, der ikke er brugt). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet nyt om udbrud efter polio i Deir Ezzor, men en nødplan for Yemen, se Til gennemgang) og DGHS' denguetal gengivet af The Daily Star og bdnews24 (se Ændret).

**Ændret**
- `maesling-bd`: DGHS 9. november: 240.199 mistænkte og 24.523 bekræftede tilfælde, 1.179 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde, det seneste døgn 1.359 nye mistænkte, 81 nye bekræftede og 2 dødsfald blandt mistænkte, 1 hver i Dhaka- og Chattogram-divisionen. Kilde: https://dghs.gov.bd/pages/press-releases/6af1a1d994968eb2e9dd16a2 DGHS 10. november: 241.556 mistænkte og 24.610 bekræftede tilfælde, 1.184 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde, det seneste døgn 1.357 nye mistænkte, 87 nye bekræftede og 5 dødsfald blandt mistænkte, heraf 3 i Chattogram-divisionen og 1 hver i Dhaka- og Sylhet-divisionen. 215.540 indlagt og 206.799 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6af2e69616ca1df4d9e4cf31 Begge bilag er læst som tekst og som billede af første side. To nye punkter, to nye punkter i talserien (dødstal 1.179 plus 105 og 1.184 plus 105), `cases`, `extra` og `src` opdateret. Meddelelsen 9. november var ikke taget, fordi kørslen kl. 17.20 9. november ikke blev gennemført.
- `dengue-bd`: DGHS 9. november: 152.173 tilfælde og 466 dødsfald i 2026 efter 5 nye dødsfald, tre i Dhaka-divisionen og ét hver i Mymensingh- og Barishal-divisionen, og 2.260 nye indlagte på et døgn til kl. 8. 6.114 fortsat indlagt. Kilder: https://www.thedailystar.net/news/healthcare/disease/news/5-die-dengue-24-hours-4319351 og https://bdnews24.com/health/vn659dos1n (begge læst i sidens rå tekst, samme tal). Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 49 hændelser uden nyt i kilderne.

**Usikkert**
- `maesling-bd`: DGHS' bilag 9. november har i tabellernes overskrift perioden 9. november kl. 8 til 10. november kl. 8, samme tekst som bilaget 10. november. Tallene i de to bilag er forskellige og hænger sammen med bilaget 8. november, så overskriften i bilaget 9. november ser ud til at være en fejl. Punktet er dateret 9. november efter meddelelsens dato.
- `dengue-bd`: DGHS' tal for 10. november var ikke ude ved kørslen. Bangladeshs denguedashboard svarer fortsat 404 i scriptet.
- `dengue-asien`: Sri Lankas forside kunne fortsat ikke nås (delen `lk` fejlede), så hændelsen står urørt. Delen `ont` fejlede også.
- `difteri-ng` (47 dage), `cre-eu` (39 dage) og `ebola-nl` (31 dage): kontrollen advarer om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Kørslerne kl. 17.20 9. november og kl. 00.20 og 05.20 10. november findes hverken i loggen eller i repoet. Denne kørsel har ikke indhentet deres rækker.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 88126cb.

**Til gennemgang**
- Nyt i GENNEMGANG.md: kolera og mæslinger i Yemen efter WHO EMRO's nødplan, og de tre manglende kørsler.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (ingen meddelelse nyere end 10. november, som står på siden), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (ugeoversigten uge 44 fortsat nyeste, intet nyt om udbrud), NaTHNaC (intet nyt for Afrika og Amerika, der ikke står på siden; denguefeber i Nigeria og CCHF i Mauretanien er ikke taget med, se Nye), CIDRAP og Hongkong. Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events med ebolaopdateringerne 9. og 10. november (se Ændret), ECDC's ebolaside (fortsat 6. november), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), søgninger efter PAHO's epidemiologiske alarmer og opdateringer (intet nyere end 20. oktober om dengue og chikungunya), Africa CDC's ugerapport (ikke fundet), Kenyas sundhedsministerium om ebola (intet nyere end 6. november) og Zambias kolera (intet nyere end 2. november). US CDC's mæslingetal kommer om onsdagen.

**Ændret**
- `ebola-drc`: ECDC 9. november: 10.920 bekræftede tilfælde og 5.323 dødsfald pr. 8. november med data til og med 7. november, 179 nye tilfælde og 93 nye dødsfald siden data til og med 5. november, 99 i Ituri, 68 i Nordkivu, 10 i Haut-Uélé, 1 i Tshopo og 1 i Nord-Ubangi. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-09 ECDC 10. november: 10.990 bekræftede tilfælde og 5.354 dødsfald pr. 9. november med data til og med 8. november, 70 nye tilfælde og 31 nye dødsfald, 40 i Ituri, 23 i Nordkivu, 5 i Haut-Uélé og 2 i Tshopo, 966 i isolation og 2.951 raske. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-10 Begge sider læst i sidens rå tekst, og summerne passer med de forrige tal. To nye punkter, to nye punkter i talserien, `cases`, `extra` og `src` opdateret.
- `ebola-ng`: ECDC 9. november efter NCDC's situationsrapport 5. november: 62 kontakter under opfølgning pr. 5. november, og syv har afsluttet de 21 dages karantæne (seks pr. 4. november på ECDC's side 6. november). Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-09 Nyt punkt og `src` opdateret.

**Nye**
- Ingen. NaTHNaC 9. november melder denguefeber i Nigeria (523 mistænkte tilfælde i 2026) og et nyt dødeligt tilfælde af CCHF i Mauretanien (3 tilfælde og 2 dødsfald i 2026). Begge er kendte sæsonsygdomme, som ingen myndighed kalder usædvanlige, og er ikke taget med.

**Urørt**
- 49 hændelser uden nyt i kilderne. Rundturen hører til kl. 05.20-kørslen og er ikke gentaget.

**Mediesporet**
- Godkendt: ingen.
- Afvist `FR-IR`: Frankrig anklager Irans Revolutionsgarde for et cyberangreb på kølesystemer i omkring 700 supermarkeder, ikke væbnede angreb. Kilder: https://www.hindustantimes.com/world-news/france-blames-iran-for-unprecedented-cyberattack-on-fridges-launches-probe-and-vows-sanctions-101794243778662.html (læst i sidens rå tekst) og overskrifterne hos NPR, The Washington Post, Le Monde, France 24 og Financial Times.
- Afvist `SY>YE`: Syriens udenrigsminister afviser tropper i Yemen, og syriske rådgivere og soldater er sendt til Saudi-Arabien til træning. Kilder: https://www.arabnews.com/middle-east/syria-denies-sending-troops-to-yemen-3010719 og https://www.aljazeera.com/features/2026/11/9/syria-confirms-sending-troops-to-saudi-arabia-amid-battle-against-houthis

**Usikkert**
- `ebola-drc`: ECDC henviser til DR Congos situationsrapporter 175 til 177, men insp.cd's medieliste viser fortsat 168 som nyeste. Tallene er taget fra ECDC.
- FR-IR: NPR, The Washington Post, Le Monde og France 24 kunne ikke læses ad nogen af de to veje. Afvisningen bygger på Hindustan Times' tekst og de øvrige mediers overskrifter.
- `difteri-ng` (47 dage), `cre-eu` (39 dage) og `ebola-nl` (31 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Delene `dengue`, `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 79980b9.

**Til gennemgang**
- Intet nyt.

## 9. november 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (ny meddelelse 8. november, se Ændret), DGHS' denguedashboard (fortsat pr. 25. oktober), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC uge 42 (ophørt), UKHSA (intet om udbrud efter 5. november), NaTHNaC (intet nyt siden 6. november), CIDRAP (intet nyt for Europa) og Hongkong (intet om smitte). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (opdateret 8. november kl. 16.00, ingen poster efter 6. november), GOV.UK's søgning efter ebola (intet efter 5. november), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (intet nyt om smitte hos mennesker), RIVM's ebolaside https://www.rivm.nl/ebola (ændret 12. oktober, intet nyt), Robert Koch Instituts Epidemiologisches Bulletin 46/2026 (ikke udkommet, 404) og AGES' produktadvarsel om salmonella i tomater (se Ændret). Kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato.

**Ændret**
- `maesling-bd`: DGHS 8. november: 238.840 mistænkte og 24.442 bekræftede tilfælde, 1.177 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 1.138 nye mistænkte, 87 nye bekræftede og 2 dødsfald blandt mistænkte, 1 hver i Dhaka- og Mymensingh-divisionen. 212.979 indlagt og 204.049 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6af0b0231fa7480db94dacb9 (bilaget læst som tekst og som billede af første side). Nyt punkt, nyt punkt i talserien (dødstal 1.177 plus 105), `cases`, `extra` og `src` opdateret. Meddelelsen var ikke ude ved kl. 17.20-kørslen og er taget nu.
- `salmonella-eu`: AGES advarede 16. oktober på vegne af Østrigs sundhedsministerium mod rå cocktailtomater fra Ragusa og Caltanissetta på Sicilien. Østrig har 29 tilfælde siden slutningen af juli, heraf 21 mikrobiologisk bekræftede. Kilde: https://www.ages.at/mensch/produktwarnungen-produktrueckrufe/produkt/produktwarnung-salmonellen-in-tomaten-aus-zwei-regionen-in-sizilien (læst i sidens rå tekst). Nyt punkt dateret 16. oktober og `src` opdateret. `cases` urørt, fordi AGES gentager ECDC's tal for Europa.
- `h5n1-kh`: kontrollen advarede om 31 dage uden nyt punkt. WHO WPRO's oversigt nummer 1068 pr. 29. oktober har ingen nye tilfælde i regionen siden tilfældet fra Oddar Meanchey med symptomdebut 24. september, og en søgning gav intet nyere. `live` er sat til `false` efter reglen om en måned uden nyt, med et punkt i forløbet. Kilde: https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261030.pdf

**Nye**
- Ingen.

**Urørt**
- 47 hændelser uden nyt i kilderne.

**Usikkert**
- `difteri-ng` (46 dage) og `cre-eu` (38 dage): kontrollen advarer fortsat. Begge venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- RIVM's side https://www.rivm.nl/ebola/actuele-informatie gav ingen læsbar tekst ved direkte opslag. Hovedsiden er læst.
- Delene `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 11b642e.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `h5n1-kh` er sat til `live:false` efter en måned uden nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 8. november fortsat nyeste og står på siden), DGHS' denguedashboard (fortsat pr. 25. oktober), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC's ugerapport (ophørt), UKHSA (intet om udbrud efter 5. november), NaTHNaC (intet nyt siden 6. november), CIDRAP (intet nyt, der ikke er brugt) og Hongkong (intet om smitte). Desuden ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events med opdateringerne 6. november om ebola (tal pr. 5. november, står på siden), dengue (se Ændret), West Nile-virus (fortsat 2.009 tilfælde pr. 28. oktober) og chikungunya (Frankrig 207 hos ECDC, Santé publique France har 208 pr. 2. november på siden), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), søgninger efter PAHO's epidemiologiske alarmer og opdateringer (20. oktober fortsat nyeste fundne), WHO AFRO's ugebulletin, Africa CDC's ugentlige rapport og WHO's mpox-situationsrapporter (nummer 69 fortsat nyeste), US CDC's side om mpox https://www.cdc.gov/monkeypox/situation-summary/index.html (se Ændret), Kenyas sundhedsministerium gengivet af Kenyans.co.ke (se Ændret), samt søgninger efter nyt om ebola i Storbritannien, pest i Irkutsk, Sri Lankas dengue, Venezuelas gule feber, Cyclospora i USA, skruelarve hos mennesker i Mexico og difteri i Nigeria.

**Ændret**
- `ebola-ke`: Kenyas sundhedsministerium oplyste 6. november gennem generaldirektøren for sundhed, Patrick Amoth, at en sjette patient er rask og udskrives, så én fortsat er i behandling. Fortsat 9 bekræftede tilfælde og 2 dødsfald i én smittekæde, 18 dage uden en ny smittet (seneste 19. oktober), 66 kontakter har afsluttet opfølgningen, og 52 ventes at afslutte karantænen 11. november. Kilde: https://www.kenyans.co.ke/news/129197-kenya-records-6th-ebola-recovery-ministry-outlines-42-day-countdown-ending-outbreak (læst i sidens rå tekst). Nyt punkt, `cases`, `extra` og `src` opdateret.
- `mpox-mo`: US CDC's side om den aktuelle situation, opdateret 2. november, har over 160 laboratoriebekræftede klade I-tilfælde siden november 2024 i mindst 27 delstater og Puerto Rico og formodet indenlandsk smitte i 16 jurisdiktioner. Kilde: https://www.cdc.gov/monkeypox/situation-summary/index.html (læst to gange med hentningsværktøjet, direkte opslag giver 403). Nyt punkt, `cases`, `gap` og `src` opdateret.
- `dengue-eu`: ECDC melder 6. november ingen nye lokalt erhvervede tilfælde pr. 4. november, fortsat Italien 76 og Frankrig 8, med seks aktive klynger i Italien og én i Frankrig. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00017/2026-11-06 (læst i sidens rå tekst). Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 47 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `dengue-asien` (10) uden læsbar kilde fra Sri Lanka, `gul-feber-ve` (10) uden nyere bulletin fundet, `h5n1-us` (12) uden læsbare tal på USDA APHIS' side (tallene står kun i et dashboard), `cyclospora-us` (17), `difteri-afro` (24) og `myiasis-am` (24) uden nyere kilder fundet, `salmonella-eu` (24) uden nye poster hos ECDC, `mpox` (27) uden nyere situationsrapport end nummer 69, `pest-irkutsk` (28) uden ny DON, `ebola-nl` (30) uden nyt hos RIVM, `cre-eu` (38) og `difteri-ng` (46) venter på ejerens afgørelse.

**Usikkert**
- `mpox-mo`: US CDC har to sider med forskellige tal. Siden om klade I-udbruddet https://www.cdc.gov/monkeypox/outbreaks/2023/index.html viser fortsat næsten 130 tilfælde i mindst 26 delstater pr. oktober (opdateret 27. oktober), mens siden om den aktuelle situation (opdateret 2. november) har over 160 i mindst 27 delstater. Siden bruger den nyeste, og forskellen står i `gap`.
- `ebola-ke`: tallene kendes kun gennem Kenyans.co.ke, der gengiver ministeriets udmelding. Ministeriets egen udmelding er ikke fundet. The Nations artikel om samme udmelding kunne ikke hentes (robots_disallowed).
- `ebola-nl` når kontrollens grænse på 30 dage uden nyt punkt i morgen, mens ejerens afgørelse 20. oktober lukker hændelsen 21. november. Se GENNEMGANG.md.
- `difteri-ng`: The Guardian Nigeria gengiver NCDC's generaldirektør for over 10.000 bekræftede tilfælde af difteri i 2026, men artiklen har ingen dato og ingen opgørelsesdato. Ikke brugt.
- Delene `lk` og `ont` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 325f9e1.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (6 bekræftede, 73 mistanker). Intet godkendt eller afvist. `SY>YE` venter fortsat på ejerens afgørelse.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `ebola-nl` når grænsen på 30 dage uden nyt punkt før ejerens lukkedato 21. november.


### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november fortsat nyeste), DGHS' mæslinger (meddelelsen 8. november fortsat nyeste og står på siden), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), Hongkongs pressemeddelelser (kun legionærsyge, ikke usædvanligt), UKHSA, NaTHNaC og CIDRAP (intet nyt for Asien og Mellemøsten, der ikke er brugt). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (se Nye), DGHS' denguetal gengivet af The Daily Star og The Business Standard (se Ændret) og WHO WPRO's oversigter dateret 5., 6. og 7. november (404).

**Ændret**
- `dengue-bd`: DGHS 8. november: 149.913 tilfælde og 461 dødsfald i 2026 efter 3 nye dødsfald, to i Dhaka- og ét i Chattogram-divisionen, og 2.333 nye indlagte på et døgn til kl. 8, årets højeste tal for ét døgn. 6.063 fortsat indlagt. Kilder: https://www.thedailystar.net/news/healthcare/disease/news/3-die-dengue-record-2333-hospitalised-24-hours-4318486 og https://www.tbsnews.net/bangladesh/health/dengue-death-toll-rises-461-3-more-die-1596676 (begge læst i sidens rå tekst, samme tal). Nyt punkt, nyt punkt i talserien, `cases` og `src` opdateret.

**Nye**
- `polio-sy`: Syriens sundhedsministerium og WHO EMRO meldte 9. november vaccineafledt poliovirus type 1 (VDPV1) hos to lammede børn mellem 6 og 13 måneder i Deir Ezzor-provinsen. Mistænkte tilfælde blev først meldt 11. oktober, og en vaccinationskampagne 18. oktober nåede over 34.000 børn under fem år. Kilde: https://www.emro.who.int/media/news/syrian-arab-republic-launches-coordinated-public-health-response-following-poliovirus-detection-in-deir-ezzor.html (læst i sidens rå tekst). Trin `udbrud`, `rel` til `polio`.

**Urørt**
- 49 hændelser uden nyt i kilderne.

**Usikkert**
- `polio-sy`: WHO EMRO oplyser ikke datoer for lammelsesdebut, om virusset er cirkulerende, eller om der er fundet virus i miljøprøver. GPEI har endnu ikke tilfældene. Står i `gap`.
- `dengue-bd`: DGHS' tal for 7. november (147.580 tilfælde og 458 dødsfald ifølge The Daily Star) er ikke sat ind som eget punkt, fordi artiklen ikke selv er dateret. DGHS' tal for 9. november var ikke fundet ved kørslen.
- Bangladeshs denguedashboard https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php svarer nu 404 både i scriptet og direkte. Sri Lankas forside https://www.dengue.health.gov.lk/ kunne fortsat ikke nås direkte, så `dengue-asien` står urørt. Delene `lk`, `ont` og `dengue` i kildescriptet fejlede.
- `difteri-ng` (46 dage) og `cre-eu` (38 dage): kontrollen advarer fortsat. Begge venter på ejerens afgørelse.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 73468b4.

**Til gennemgang**
- Nyt i GENNEMGANG.md: Bangladeshs denguedashboard svarer 404.

## 8. november 2026

### Kl. 00.20, Europa og Danmark: intet nyt
Kildescriptet (WHO DON 625 6. november fortsat nyeste, DGHS 7. november allerede brugt, WHO SEARO nummer 22, WHO WPRO nummer 1068, ECDC uge 42 ophørt, UKHSA, NaTHNaC, CIDRAP og Hongkong uden nyt for Europa; delene `dengue`, `lk` og `ont` fejlede), ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (opdateret 7. november kl. 16.00, ingen poster efter 6. november), ECDC's ebolaside (fortsat pr. 5. november, står på siden), GOV.UK's søgning efter ebola (intet efter 5. november), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder (intet nyt), RIVM's ebolaside og shamondaside https://www.rivm.nl/shamondavirus/actueel (intet nyt om tilfælde hos mennesker, RIVM undersøger antistoffer hos ca. 400 personer med dyrekontakt, resultater ventes i første kvartal 2027, siden er udateret og er ikke brugt) og Robert Koch Instituts Epidemiologisches Bulletin 46/2026 (ikke udkommet, 404). Kontrollen har ingen advarsler om tal i `cases` uden opgørelsesdato. `difteri-ng` (45 dage) og `cre-eu` (37 dage) venter fortsat på ejerens afgørelse. Repoet kunne ikke tilføjes som nicco-dk/globus-nicco-dk (add_repo findes ikke i kørslen), så kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 0f19e8a.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november er fortsat den nyeste), DGHS' mæslinger (meddelelsen 7. november er fortsat den nyeste og står på siden), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt, nummer 1069 https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261106.pdf gav fortsat 404), ECDC uge 42 (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt siden 6. november), CIDRAP (intet nyt, der ikke er brugt) og Hongkongs pressemeddelelser (intet om smitte). Desuden ECDC's side Public health events https://www.ecdc.europa.eu/en/public-health-events (ingen poster efter 6. november), ECDC's ebolaside (fortsat pr. 5. november), ECDC's dengueudtræk https://dengue-weekly.ecdc.europa.eu/case_summary.csv (fortsat Italien 76 og Frankrig 8), UKHSA's ugeoversigt (fortsat uge 44), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste) og PAHO's mæslingerapporter (se Ændret), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste), RIVM's ebolaside (opdatering 4. november, intet nyt om Nederlandene), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder (intet nyt), søgninger efter WHO AFRO's ugebulletin, WHO's mpox-situationsrapporter (nummer 69 er fortsat den nyeste), Africa CDC's ugentlige rapport, fugleinfluenza hos mennesker i Cambodja, USDA APHIS' fund i fjerkræ og ECDC om salmonella, og https://globus.nicco.dk/konflikter.json (genereret 8. november kl. 03.23 UTC).

**Ændret**
- `maesling-am`: PAHO's regionale situationsrapport nummer 15, dateret 5. november: 57.666 bekræftede tilfælde og 81 dødsfald i 17 lande og territorier i Amerika fra 4. januar til 31. oktober, 4,7 gange så mange som i samme periode i 2025. Guatemala 34.748, Mexico 13.761, USA 4.852, Peru 2.862 og Canada 1.126. 547 nye tilfælde og ingen nye dødsfald i uge 41 og 42. Kilde: https://www.paho.org/sites/default/files/2026/11/pahomeaslessitrep15eng.pdf (læst som tekst og som billede af første side). Nyt punkt, nyt punkt i talserien pr. 31. oktober, `cases`, `extra` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 49 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `myiasis-am` (23) uden ny alarm fra PAHO, `difteri-afro` (23) og `difteri-ng` (45) uden nyere ugebulletin fra WHO AFRO fundet, `mpox` (26) uden nyere situationsrapport fra WHO end nummer 69, `pest-irkutsk` (27) uden ny DON, `ebola-nl` (29) uden nyt hos RIVM, `dengue-eu` (11) med de samme tal i ECDC's udtræk, `cre-eu` (37) og `salmonella-eu` (30) uden nye poster hos ECDC, `h5n1-kh` (30) uden nye tilfælde i WHO WPRO nummer 1068, `h5n1-us` (11), `mpox-mo` (10) og `cyclospora-us` (16) uden nyt i dagens kilder.

**Usikkert**
- `maesling-am`: PAHO's rapport nummer 15 er fundet på adressen https://www.paho.org/sites/default/files/2026/11/pahomeaslessitrep15eng.pdf efter samme form som nummer 13. PDF'en er oprettet 6. november. PAHO's tal for USA (4.852 pr. 31. oktober) er lavere end US CDC's 5.182 pr. 5. november, som står i `maesling-us`.
- `h5n1-kh` (30 dage) og `salmonella-eu` (30 dage) når grænsen for kontrollens advarsel om over 30 dage uden nyt punkt i morgen, hvis intet nyt kommer.
- Delene `ont` (svaret kunne ikke læses), `dengue` (HTTP 502) og `lk` i kildescriptet fejlede fortsat. USDA APHIS' side er ikke læst.
- `difteri-ng` (45 dage) og `cre-eu` (37 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Begge venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 79d08fd.

**Mediesporet**
- Afvist: `IR-IS` og `IS-US`. Artiklerne handler om amerikanske angreb på den iranske ø Qeshm (Qeshm Island), og Island er ikke nævnt: Al Jazeera https://www.aljazeera.com/news/liveblog/2026/11/8/iran-war-live-explosions-hit-qeshm-us-moves-to-block-land-supply-routes og CBS News https://www.cbsnews.com/news/u-s-strikes-iran-targets/
- Ikke afgjort: `SY>YE` (militær støtte fra Syrien til Yemen). AFP's oplysninger om syriske soldater i Yemen er gengivet af Al-Monitor https://www.al-monitor.com/originals/2026/11/thousands-syrian-troops-deploy-yemen-saudi-arabia-sources-afp og The Straits Times https://www.straitstimes.com/world/middle-east/syria-denies-plans-to-send-troops-to-yemen-as-saudi-military-ties-deepen men bygger på én kilde, og Syrien afviser dem gennem SANA (Arab News https://www.arabnews.com/middle-east/syria-denies-plans-to-send-troops-to-yemen-3010338). Se Til gennemgang.
- Ingen godkendt. Øvrige: 6 bekræftede, 70 mistanker.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `tools/ord.json` har "Island" som engelsk navn for Island, som rammer ordet for ø. `SY>YE` venter på ejerens afgørelse.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet (WHO DON 625 6. november fortsat nyeste, DGHS' mæslinger 7. november allerede brugt, WHO SEARO nummer 22 allerede brugt, WHO WPRO nummer 1068 allerede brugt, nummer 1069 https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261106.pdf gav fortsat 404, Hongkongs pressemeddelelser uden noget om smitte), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet nyt om udbrud efter 4. november), DGHS' denguetal gengivet af The Daily Star (6. november, 145.906 tilfælde og 455 dødsfald, står allerede på siden, intet nyere fundet), søgning efter nye tilfælde af H5N1 hos mennesker i Cambodja (intet efter det sjette tilfælde i september). Usikkert: Bangladeshs denguedashboard https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php svarede 500 i scriptet og 403 direkte, og Sri Lankas forside https://www.dengue.health.gov.lk/ kunne hverken hentes direkte (ingen forbindelse) eller med hentningsværktøjet (robots_disallowed), så `dengue-asien` står urørt med tallet pr. 30. oktober. Delen `ont` fejlede fortsat. Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit d1dfd44.

### Kl. 17.20, Afrika og Amerika: intet nyt i datasættet
Kildescriptet (WHO DON 625 6. november fortsat nyeste, intet nyt siden forrige kørsel; DGHS' mæslinger: meddelelsen 7. november er fortsat den nyeste, også ved et nyt opslag kl. 17.28, og står på siden; WHO SEARO nummer 22 og WHO WPRO nummer 1068 allerede brugt; UKHSA intet om udbrud; NaTHNaC intet nyt siden 6. november; CIDRAP intet nyt, der ikke er brugt; Hongkong intet om smitte), ECDC's ebolaside https://www.ecdc.europa.eu/en/public-health-events/2026-EIP-00026 (nyeste opdatering fortsat 5. november, står på siden), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober fortsat nyeste), søgninger efter PAHO's epidemiologiske alarmer og opdateringer (20. oktober fortsat nyeste fundne), WHO AFRO's ugebulletin og Africa CDC's ugentlige rapport (intet nyere fundet). US CDC's mæslingetal opdateres om onsdagen og står med tallet pr. 5. november. Usikkert: delene `lk` og `ont` i kildescriptet fejlede fortsat. Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 4976ced.

**Mediesporet**
- Afvist: `GB-PL`. Artiklerne handler om bombetrusler mod et LOT-fly fra London Heathrow til Warszawa, der landede i Modlin 3. november, og om et skyderi i Krakow, ikke om kampe mellem britiske og polske styrker: The Star efter Reuters https://www.thestar.com.my/news/world/2026/11/03/bomb-threats-reported-on-two-passenger-planes-to-warsaw-both-land og Cyprus Mail https://cyprus-mail.com/2026/11/03/three-european-flights-hit-by-bomb-threats-in-two-days
- Ikke afgjort: `SY>YE` venter fortsat på ejerens afgørelse i GENNEMGANG.md. En ny søgning gav ingen uafhængige kilder ud over AFP's oplysninger og Syriens afvisning.
- Ingen godkendt. Øvrige: 6 bekræftede, 75 mistanker.

## 7. november 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (ny DON 625 om ebola 6. november, se Ændret), DGHS' mæslinger (meddelelsen 6. november er fortsat den nyeste og står på siden), WHO SEARO nummer 22, WHO WPRO nummer 1068, ECDC uge 42 (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt for Europa siden 5. november), CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Desuden ECDC's side Public health events https://www.ecdc.europa.eu/en/public-health-events (senest opdateret 6. november kl. 16.00) med de nye poster 6. november om mæslinger i Europa, chikungunya, dengue og West Nile-virus i EU og EØS og lufthavnsmalaria i Frankfurt, BAG's side om chikungunya https://www.bag.admin.ch/en/chikungunya UKHSA's ugeoversigt (fortsat uge 44) og GOV.UK's søgning efter ebola (intet nyt siden 5. november), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), DK-VET's nyheder https://dkvet.dk/nyheder/ (kunne nu hentes direkte, se Ændret), RIVM's ebolaside (opdatering 4. november, intet nyt om Nederlandene) og Robert Koch Instituts Epidemiologisches Bulletin 46/2026 (ikke udkommet, adressen gav 404). Kontrollen giver ingen advarsler om tal i `cases` uden opgørelsesdato, så der var ingen at rette.

**Ændret**
- `ebola-drc`: WHO DON 625 6. november: 10.668 bekræftede tilfælde og 5.198 dødsfald pr. 3. november i 67 sundhedszoner i otte provinser, heraf 51 med nye tilfælde de seneste 21 dage, 335 af 512 dødsfald siden 21. oktober i lokalsamfundet, Yakoma i Nord-Ubangi senest ramt med tre bekræftede tilfælde, ingen nye tilfælde i Kenya og Nigeria. Kilde: https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON625 (læst i WHO's dataudtræk, læserens side svarede med 200). Nyt punkt og `src` opdateret. `cases` urørt, fordi ECDC's tal pr. 5. november er nyere.
- `chik-fr`: ECDC 6. november: 207 lokalt erhvervede tilfælde i Frankrig efter tre nye, 30 klynger, heraf 16 aktive, ny klynge i Drôme, fire lukket. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00016/2026-11-06 Nyt punkt, `rel` og `src` opdateret. `cases` urørt, se Usikkert.
- `malaria-de`: ECDC 6. november: genetiske undersøgelser peger på tre separate introduktioner til Frankfurt Lufthavn, sandsynligvis fra Vestafrika, og at lokale Anopheles-myg har været involveret, kan ikke udelukkes. Fortsat 8 tilfælde og 3 dødsfald. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00026/2026-11-06 Nyt punkt og `src` opdateret.
- `h5n1-dk`: DK-VET's nyheder kunne for første gang i flere kørsler hentes. Der er intet nyt om fugleinfluenza i sæler siden 1. oktober, og Statens Serum Institut har heller intet nyt. `live` er sat til `false` efter reglen om en måned uden nyt, med et punkt i forløbet. Kilde: https://dkvet.dk/nyheder/

**Nye**
- `chik-ch`: fire lokalt erhvervede tilfælde af chikungunya i området Piano di Magadino i Ticino, de første nogensinde i Schweiz, bekræftet af de schweiziske myndigheder 4. november og gengivet af ECDC 6. november: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00016/2026-11-06 BAG bekræfter, at lokale tilfælde for første gang er meldt i Ticino: https://www.bag.admin.ch/en/chikungunya Trinnet `udbrud`, `gap` om, at sygdomsdato og smittekilde ikke er oplyst.
- Ikke taget med: mæslinger i Portugal, hvor ECDC 6. november nævner et igangværende udbrud med 9 nye tilfælde i Lissabon og Vale do Tejo siden 6. oktober, heraf 6 sekundære, og Bulgarien med 592 bekræftede tilfælde i 2026 (aftagende). Se Til gennemgang.

**Urørt**
- 45 hændelser uden nyt i kilderne. `dengue-eu` (fortsat Italien 76 og Frankrig 8, ECDC pr. 4. november) og `wnv-eu` (ECDC's ugeside har fortsat tallene pr. 28. oktober) står allerede med de tal, ECDC skriver. `ebola-nl` uden nyt hos RIVM, lukkes efter planen 21. november. `ebola-gb` uden nyt fra den britiske regering. `salmonella-dk`, `botulisme-dk`, `cchf-es`, `sindbis-de`, `shamonda-fr`, `salmonella-eu`, `cre-eu` og `maesling-il` uden nyt i dagens kilder.

**Usikkert**
- `chik-fr`: ECDC har 207 tilfælde 6. november uden at angive opgørelsesdatoen, mens Santé publique France har 208 pr. 2. november. `cases` står med Santé publique France's tal.
- `chik-ch`: Ticinos egen meddelelse er ikke fundet. SRF og RSI gengiver den 4. november (patienterne har ikke rejst for nylig og har det godt), men det er ikke skrevet på siden, fordi myndighedskilderne ikke siger det.
- `difteri-ng` (44 dage) og `cre-eu` (36 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Begge venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Delene `ont`, `dengue` (HTTP 502) og `lk` i kildescriptet fejlede fortsat.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 719ef53.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `h5n1-dk` er sat til `live:false`, nu hvor DK-VET er læst, så punktet 1. november kan lukkes. Mæslinger i Europa (Portugal og Bulgarien), egen hændelse eller ej.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november er fortsat den nyeste og er brugt kl. 00.20), DGHS' mæslinger (meddelelsen 6. november er fortsat den nyeste og står på siden), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt, nummer 1069 https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261106.pdf gav fortsat 404), ECDC uge 42 (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt siden 6. november), CIDRAP (se Ændret) og Hongkongs pressemeddelelser (intet om smitte). Desuden ECDC's side Public health events https://www.ecdc.europa.eu/en/public-health-events (ingen poster efter dem fra 6. november, som kørslen kl. 00.20 brugte), GPEI's Polio this week https://polioeradication.org/about-polio/polio-this-week/ (se Ændret), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (siden opdateret 4. november, fortsat 4.852 tilfælde pr. 29. oktober, læst med hentningsværktøjet, direkte opslag gav 403), Wisconsins sundhedsministeriums udbrudsside https://www.dhs.wisconsin.gov/outbreaks/index.htm (se Ændret), WHO EMRO's nyheder https://www.emro.who.int/media/news/ (se Ændret), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste) og siden om mæslinger i Amerika, GOV.UK's søgning efter ebola (intet nyt siden 5. november), søgninger efter WHO AFRO's ugebulletin og WHO's mpox-situationsrapporter, og https://globus.nicco.dk/konflikter.json (genereret 7. november kl. 03.23 UTC).

**Ændret**
- `polio`: GPEI's ugeopdatering, gengivet af CIDRAP 6. november https://www.cidrap.umn.edu/cholera/quick-takes-cholera-dr-congo-canada-oks-mrna-flu-flu-covid-vaccines-polio-4-nations: otte nye tilfælde af vild poliovirus type 1 i Afghanistan, i alt 50 i 2026, ét nyt i Khyber Pakhtunkhwa i Pakistan, i alt 8, ni nye af vaccineafledt type 2 i DR Congo, i alt 93, to nye af vaccineafledt type 1 i Oromia i Etiopien, i alt 11, og to miljøprøver med vaccineafledt type 2 i Kampala. Kilde: https://polioeradication.org/about-polio/polio-this-week/ (tallene læst i sidens rå tekst). Nyt punkt 6. november, `cases` og `extra` opdateret.
- `maesling-us`: Wisconsins sundhedsministerium pr. 6. november: 477 tilfælde, 9 indlagte og 1 dødsfald i 2026. Kilde: https://www.dhs.wisconsin.gov/outbreaks/index.htm CIDRAP 6. november gengiver US CDC med 5.182 bekræftede tilfælde i 2026 efter 330 nye på en uge: https://www.cidrap.umn.edu/measles/us-measles-total-2026-tops-5100-cases To nye punkter, `extra` (Wisconsin) og `src` opdateret. `cases` og talserien urørt, fordi US CDC's egen side fortsat viste 4.852 pr. 29. oktober.
- `kolera-ye`: WHO EMRO 4. november: over 8.600 mistænkte tilfælde af kolera og 22.800 tilfælde af mæslinger, heraf 128 dødsfald, meldt i Yemen pr. 4. oktober, og færre meldte tilfælde af kolera siden begyndelsen af oktober. Kilde: https://www.emro.who.int/media/news/who-releases-emergency-response-plan-for-yemen-as-escalating-conflict-threatens-health-services.html Nyt punkt og `src` opdateret. `cases` urørt, se Usikkert.

**Nye**
- Ingen.

**Urørt**
- 47 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `myiasis-am` (22) og `maesling-am` (16) uden nyt hos PAHO, `mpox` (25) uden nyere situationsrapport fra WHO end nummer 69, `difteri-afro` (22) og `difteri-ng` (44) uden nyere ugebulletin fra WHO AFRO fundet, `pest-irkutsk` (26) uden ny DON, `h5n1-kh` (29) uden nyt i WHO WPRO, `ebola-nl` (28) uden nyt hos RIVM ved kørslen kl. 00.20, `dengue-eu` (10), `cre-eu` (36) og `salmonella-eu` (29) uden nye poster hos ECDC, `h5n1-us` (10) og `cyclospora-us` (15) uden nyt i dagens kilder.

**Usikkert**
- `polio`: GPEI's side har overskriften "Country updates as of 04 October 2026", men tallene er nyere end dem fra 28. oktober, og CIDRAP gengiver dem 6. november. Punktet og `cases` er derfor dateret 6. november, den første dag, opdateringen kan ses offentliggjort.
- `maesling-us`: US CDC's 5.182 er kun læst i CIDRAP's gengivelse. US CDC's side kunne kun læses med hentningsværktøjet, som viste tallet pr. 29. oktober. Et nyt opslag med hentningsværktøjet fik ikke adgang. Tallet er ikke sat i `cases` eller talserien.
- `kolera-ye`: WHO EMRO skriver over 8.600 mistænkte tilfælde pr. 4. oktober, mens punktet 13. oktober har 8.034 i 2026. WHO forklarer ikke forskellen, og det er uklart, om tallene dækker samme område og periode. `cases` står fortsat med 8.034.
- insp.cd's medieliste gav et tomt svar, så DR Congos situationsrapport om ebola er ikke tjekket. USDA APHIS' side over fund i fjerkræ gav 403.
- Delene `ont`, `dengue` (HTTP 502) og `lk` i kildescriptet fejlede fortsat.
- `difteri-ng` (44 dage) og `cre-eu` (36 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Begge venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit f9b6732.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (6 bekræftede, 73 mistanker). Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november er fortsat den nyeste og er brugt kl. 00.20), DGHS' mæslinger (meddelelsen 6. november er fortsat den nyeste og står på siden), WHO SEARO nummer 22 (allerede brugt), WHO WPRO nummer 1068 (ingen nye tilfælde af H5N1 eller H5N6 23. til 29. oktober; nummer 1069 https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261106.pdf gav fortsat 404), ECDC uge 42 (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt for Asien og Mellemøsten), CIDRAP (intet om Asien og Mellemøsten) og Hongkongs pressemeddelelser (intet om smitte i dag og i går). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (ingen nyheder efter den om Yemen 4. november, som kørslen kl. 05.20 brugte) og søgninger efter DGHS' denguetal og Sri Lankas denguetal.

**Ændret**
- `dengue-bd`: DGHS gengivet af The Daily Star og The Business Standard 6. november: 3 nye dødsfald, to i Dhaka-divisionen og ét i Khulna-divisionen, og 1.535 nye indlagte på et døgn til kl. 8 6. november, i alt 145.906 tilfælde og 455 dødsfald i 2026, 5.773 fortsat indlagt. Kilder: https://www.thedailystar.net/news/healthcare/disease/news/3-die-1535-hospitalised-dengue-24-hours-4317161 og https://www.tbsnews.net/bangladesh/health/dengue-claims-3-more-lives-24hrs-toll-hits-455-1595006 (de to medier har de samme tal, og bdnews24 har også 455 dødsfald og 145.906 indlagte: https://bdnews24.com/health/5zvdqu2hmp). Nyt punkt 6. november, nyt punkt i talserien, `cases` og `src` opdateret. Kilden er mærket `, medie`, fordi denguedashboardet ikke kunne hentes.

**Nye**
- Ingen.

**Urørt**
- 49 hændelser uden nyt i kilderne. `maesling-bd`, `dengue-asien`, `h5n1-kh`, `h5n1-bd`, `h9n2-cn`, `mers-sa`, `kolera-ye`, `pest-irkutsk`, `polio`, `sfts-th` og `mpox-hk` uden nyt i dagens kilder.

**Usikkert**
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. Tallene 7. november var ikke ude ved kørslen. Dhaka Tribune og Bangladesh Pratidin kunne ikke hentes.
- `dengue-asien`: Sri Lankas National Dengue Control Unit kunne hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (robots). Søgningen gav intet nyere end tallene pr. 30. oktober. Tallet står urørt.
- Delene `ont`, `dengue` (HTTP 502) og `lk` i kildescriptet fejlede fortsat.
- `difteri-ng` (44 dage) og `cre-eu` (36 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Begge venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 29a8792.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 625 6. november er fortsat den nyeste og er brugt kl. 00.20, intet nyt siden forrige kørsel), DGHS' mæslinger (ny meddelelse 7. november, se Ændret), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC uge 42 (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt siden 6. november), CIDRAP (se Ændret) og Hongkongs pressemeddelelser (intet om smitte). Desuden US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (opdateret 6. november, læst to gange med hentningsværktøjet), PAHO's epidemiologiske alarmer og opdateringer https://www.paho.org/en/epidemiological-alerts-and-updates (20. oktober er fortsat den nyeste), ECDC's ebolaside (fortsat tal pr. 5. november, står allerede på siden), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste), søgninger efter WHO AFRO's ugebulletin (uge 41 er fortsat den nyeste fundne), Africa CDC's ugentlige rapport (ikke fundet) og Kenyas sundhedsministerium om ebola (intet nyere end 9 tilfælde), og https://globus.nicco.dk/konflikter.json (genereret 7. november kl. 15.23 UTC).

**Ændret**
- `maesling-bd`: DGHS 7. november, læst i PDF'en som tekst og som billede: 237.702 mistænkte og 24.355 bekræftede tilfælde, 1.175 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 988 nye mistænkte, 61 nye bekræftede og 4 dødsfald blandt mistænkte, 2 hver i Dhaka- og Sylhet-divisionen, heraf 2 i Dhaka-distriktet. 211.865 indlagte og 203.257 udskrevne siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6aef471c1fa7480db94d41dc Nyt punkt, nyt punkt i talserien (dødstallet er de to rækker lagt sammen, 1.280, efter reglen), `cases`, `extra` og `src` opdateret.
- `maesling-us`: US CDC pr. 5. november (siden opdateret 6. november): 5.182 bekræftede tilfælde i 2026, heraf 5.164 meldt af 47 jurisdiktioner og 18 hos internationale besøgende, 43 udbrud i 2026, 96 procent (4.993 af 5.182) hører til et udbrud, 3.608 fra udbrud startet i 2026 og 1.385 fra udbrud startet i 2025, 4 dødsfald. Kilde: https://www.cdc.gov/measles/data-research/index.html Nyt punkt, nyt punkt i talserien 5. november, `cases` og `extra` opdateret. Tallet, som kørslen kl. 05.20 kun kunne læse i CIDRAP's gengivelse, er nu læst hos US CDC selv.

**Nye**
- Ingen.

**Urørt**
- 48 hændelser uden nyt i kilderne. `ebola-drc`, `ebola-ke`, `ebola-ng`, `myiasis-am`, `maesling-am`, `chik-am`, `kolera`, `difteri-afro`, `mpox`, `gul-feber-gh`, `gul-feber-ci` og `gul-feber-ve` uden nyt i dagens kilder.

**Usikkert**
- WHO AFRO's ugebulletin nyere end uge 41 og Africa CDC's ugentlige rapport blev ikke fundet ved søgning.
- Delene `ont`, `dengue` (HTTP 502) og `lk` i kildescriptet fejlede fortsat.
- `difteri-ng` (44 dage) og `cre-eu` (36 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Begge venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit b05dc17.

**Mediesporet**
- Afvist: `IR-MP` (Iran og Nordmarianerne). Artiklerne handler om krigen mellem USA og Iran og de amerikanske midtvejsvalg, og Nordmarianerne er ikke part: Al Jazeera https://www.aljazeera.com/opinions/2026/11/7/how-the-iran-war-helped-democrats-win-the-midterms Le Monde https://www.lemonde.fr/en/international/article/2026/11/01/trump-says-us-still-has-to-take-care-of-one-or-two-targets-in-iran_6768610_4.html The New York Times https://www.nytimes.com/2026/11/04/world/asia/midterms-trump-foreign-policy-world.html (desuden CNN og France 24 efter overskrifterne). Ingen godkendt. Øvrige: 6 bekræftede, 75 mistanker.

**Til gennemgang**
- Intet nyt.

## 6. november 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste), DGHS' mæslinger (meddelelsen 5. november er fortsat den nyeste og står på siden), WHO SEARO nummer 22, WHO WPRO nummer 1068, ECDC uge 42 (ophørt), UKHSA, NaTHNaC (chikungunya i Frankrig 5. november, se Ændret), CIDRAP og Hongkongs pressemeddelelser. Desuden ECDC's side Public health events https://www.ecdc.europa.eu/en/public-health-events (senest opdateret 5. november kl. 16.00) med posterne om H9N2 4. november og de globale månedsopdateringer om chikungunya og dengue 5. november, ECDC's ugeside for chikungunya (fortsat uge 44 pr. 28. oktober), Santé publique France's bulletin 4. november https://www.santepubliquefrance.fr/maladies-a-transmission-vectorielle/chikungunya/bulletin-national/chikungunya-dengue-zika-et-west-nile-en-france-hexagonale-bulletin-de-la-surveillance-renforcee-du-4 (siden og PDF'en læst), UKHSA's ugeoversigt uge 44 https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026/outbreaks-under-monitoring-week-44-week-ending-1-november-2026 (ebola og H5N1 i Washington står allerede med de samme tal), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), RIVM's ebolaside (opdatering 4. november, intet nyt om Nederlandene) og Robert Koch Instituts Epidemiologisches Bulletin 45/2026 (gonorré i 2025, intet om udbrud). Kontrollen giver ingen advarsler om tal i `cases` uden opgørelsesdato, så der var ingen at rette.

**Ændret**
- `chik-fr`: Santé publique France pr. 2. november: 208 lokalt erhvervede tilfælde i 30 episoder efter én ny episode på en uge, i Tarn, Lot, Gard, Gironde, Landes, Pyrénées-Atlantiques, Val-de-Marne, Seine-Saint-Denis, Var og Drôme (Saint-Uze, 2 tilfælde). Kilde: https://www.santepubliquefrance.fr/maladies-a-transmission-vectorielle/chikungunya/bulletin-national/chikungunya-dengue-zika-et-west-nile-en-france-hexagonale-bulletin-de-la-surveillance-renforcee-du-4 Nyt punkt 2. november, `cases`, `extra` (forskellen til ECDC's 204 pr. 28. oktober forklaret) og `src` opdateret.
- `wnv-eu`: Santé publique France pr. 2. november: 212 lokalt erhvervede tilfælde i Frankrig efter 11 nye på en uge, 6 dødsfald, og 15 departementer med tilfælde for første gang. Samme kilde. Nyt punkt 2. november, `extra` og `src` opdateret. `cases` og talserien følger fortsat ECDC's samlede tal pr. 28. oktober.
- `h9n2-cn`: ECDC 26. oktober (to nye tilfælde i Henan og Guizhou, 185 siden 2015) https://www.ecdc.europa.eu/en/public-health-events/2019-eip-00007/2026-10-26 og 4. november (fire nye tilfælde i Liaoning, Guangxi, Hubei og Jiangxi, 189 siden 2015, heraf 186 i Kina, 2 dødsfald) https://www.ecdc.europa.eu/en/public-health-events/2019-eip-00007/2026-11-04 To nye punkter, `cases`, `extra` og `src` opdateret.
- `chik-am`: ECDC's månedsopdatering 5. november: 271.223 tilfælde og 113 dødsfald i 26 lande uden for EU og EØS pr. 30. september, heraf 216.594 tilfælde og 113 dødsfald i Amerika. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2025-eip-00043/2026-11-05 Nyt punkt 5. november, nyt punkt i talserien 30. september (samme serie som ECDC's 250.051 pr. 30. august), `extra` og `src` opdateret. `cases` står med PAHO's tal.

**Nye**
- Ingen. UKHSA uge 44 nævner et enkelt tilfælde af svineinfluenza A(H1N1)v i Santa Catarina i Brasilien med dødelig udgang. Det er et enkeltstående tilfælde uden påvist smitte mellem mennesker og er ikke taget med.

**Urørt**
- 44 hændelser uden nyt i kilderne. `dengue-eu` står allerede med Frankrigs 8 tilfælde, som Santé publique France også har pr. 2. november. `ebola-nl` uden nyt hos RIVM, lukkes efter planen 21. november. `salmonella-dk`, `botulisme-dk`, `cchf-es`, `sindbis-de`, `malaria-de`, `shamonda-fr` og `salmonella-eu` uden nyt i dagens kilder.

**Usikkert**
- `h5n1-dk`: DK-VET's nyheder kunne fortsat hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (robots).
- Delen `ont` (Outbreak News Today) i kildescriptet fejlede med "JSON.parse(...).map is not a function". Kilden er ikke gennemgået i denne kørsel.
- `difteri-ng` (43 dage), `cre-eu` (35 dage) og `h5n1-dk` (36 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 3be4120.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste), DGHS' mæslinger (meddelelsen 5. november er fortsat den nyeste og står på siden), WHO SEARO nummer 22, WHO WPRO nummer 1068, ECDC uge 42 (ophørt), UKHSA, NaTHNaC, CIDRAP og Hongkongs pressemeddelelser. Desuden ECDC's side Public health events https://www.ecdc.europa.eu/en/public-health-events (senest opdateret 5. november kl. 16.00, ingen poster ud over dem, kørslen kl. 00.20 brugte), GOV.UK's søgning efter ebola https://www.gov.uk/api/search.json?q=ebola&order=-public_timestamp (se Nye), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat tal pr. 29. oktober, læst med hentningsværktøjet, direkte opslag gav 403), Pennsylvanias og Wisconsins sundhedsmyndigheder (se Ændret), Floridas ugerapport uge 43 (se Ændret), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste) og mæslingedokumenter (situationsrapport 14 22. oktober er fortsat den nyeste), WHO's nyhed om ebolavacciner 4. november, GPEI's Polio this week, søgninger efter WHO AFRO's ugebulletin, Africa CDC's ugentlige rapport og WHO's mpox-situationsrapporter, og https://globus.nicco.dk/konflikter.json (genereret 6. november kl. 03.23 UTC).

**Ændret**
- `maesling-us`: Pennsylvanias sundhedsmyndighed 4. november: sjette bekræftede mæslingeassocierede dødsfald i delstaten, en uvaccineret beboer i Jefferson County, 1.467 tilfælde i 45 counties og 283 indlagte. Kilde: https://www.pa.gov/agencies/health/newsroom/pa-department-of-health-confirms-sixth-measles-associated-death Wisconsins sundhedsministerium 5. november: et spædbarn er død af mæslinger, det første dødsfald af sin art i delstaten siden 1990, og 431 tilfælde i 13 counties og 9 indlagte pr. 3. november. Kilde: https://www.dhs.wisconsin.gov/news/releases/110526.htm To nye punkter, `extra` og `src` opdateret. I `extra` er US CDC's dødstal for 2026 rettet fra 3 til 4 efter US CDC's tabel (læst to gange), og sætningen om dødsfaldet i Franklin County følger nu delstatens udmelding 4. november om, at det endnu ikke er bekræftet. `cases` urørt, fordi US CDC fortsat har 4.852 pr. 29. oktober.
- `dengue-fl`: Floridas ugerapport uge 43 (25. til 31. oktober): 524 lokalt erhvervede tilfælde i 12 counties efter 39 nye på en uge, Hillsborough 407 og Pinellas 80, 21 positive myggepuljer. Kilde: https://www.floridahealth.gov/wp-content/uploads/2026/11/fl-arbovirus-report-w43-2026.pdf Nyt punkt 31. oktober, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `ebola-drc`: WHO 4. november: to vaccinekandidater mod Bundibugyo-virus, ChAdOx1 og mRNA-1469, anbefales taget med i Tumaini-forsøget. Kilde: https://www.who.int/news/item/04-11-2026-two-new-candidate-vaccines-to-join-ebola-trial-as-treatment-research-advances Den britiske regering 5. november: en britisk læge er evakueret til London med ebola. Kilde: https://www.gov.uk/government/news/uk-citizen-returned-from-drc-for-specialist-ebola-care To nye punkter, nyt sted London med forbindelse fra DR Congo, Storbritannien tilføjet i `note`, `rel` og `src` opdateret. Tallene urørt.

**Nye**
- `ebola-gb`: en britisk læge, der arbejdede med ebolaepidemien i DR Congo, har testet positiv og behandles i højisolationsenheden på Royal Free Hospital i London, den britiske regering 5. november: https://www.gov.uk/government/news/uk-citizen-returned-from-drc-for-specialist-ebola-care Trinnet `udbrud`, `gap` om, at smittetidspunkt, smittested og patientens tilstand ikke er oplyst.

**Urørt**
- 45 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `myiasis-am` (21) og `maesling-am` (15) uden nyt hos PAHO, `mpox` (24) uden ny situationsrapport fra WHO fundet, `difteri-afro` (21), `gul-feber-gh` (23) og `gul-feber-ci` (23) uden nyere ugebulletin fra WHO AFRO fundet, `pest-irkutsk` (25) uden ny DON, `h5n1-kh` (28) uden nye tilfælde i WHO WPRO nummer 1068 (nummer 1069 var ikke udkommet), `ebola-nl` (27) uden nyt hos RIVM ved kørslen kl. 00.20, `kolera-ye` (15), `cyclospora-us` (14) og `salmonella-eu` (28) uden nyt i de samlede kilder. `ebola-ke` og `ebola-ng` har allerede de seneste tal.

**Usikkert**
- `ebola-drc`: CIDRAP gengiver 5. november US CDC med 10.699 tilfælde og 5.202 dødsfald i hele udbruddet. Det er ikke klart, om tallet omfatter Kenya og Uganda, og US CDC's egen side er ikke læst. `cases` står med ECDC's tal for DR Congo pr. 4. november.
- Gul feber i Burkina Faso: NaTHNaC skriver 2. november 15 tilfælde og 3 dødsfald i 2026 pr. 27. oktober. Ingen myndighedskilde er fundet, så hændelsen er ikke oprettet.
- `polio`: GPEI's side Polio this week viste ved maskinel hentning en landeopdatering pr. 4. oktober, ældre end de tal, der står på siden. Ingen ændring.
- Delen `ont` (Outbreak News Today) i kildescriptet fejlede fortsat med "JSON.parse(...).map is not a function", og delene `dengue` (HTTP 502) og `lk` fejlede. Kilderne er ikke gennemgået i denne kørsel.
- `difteri-ng` (43 dage), `cre-eu` (35 dage) og `h5n1-dk` (36 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 5543fb4.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (6 bekræftede, 76 mistanker). Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (ny DON 624 om gul feber i WHO's afrikanske region, se Usikkert), DGHS' mæslinger (meddelelsen 5. november er fortsat den nyeste og står på siden), WHO SEARO nummer 22 (allerede brugt), WHO WPRO nummer 1068 (ingen nye tilfælde af H5N1 eller H5N6 23. til 29. oktober; nummer 1069 https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261106.pdf gav 404 kl. 11.25), ECDC uge 42 (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt for Asien og Mellemøsten siden CCHF i Afghanistan 22. oktober, som er almindelig sæson), CIDRAP (intet om Asien og Mellemøsten) og Hongkongs pressemeddelelser (intet om smitte i dag og i går). Desuden søgninger efter DGHS' denguetal 5. og 6. november og WHO EMRO's nyheder.

**Ændret**
- `dengue-bd`: DGHS gengivet af The Daily Star og The Business Standard 5. november: 7 nye dødsfald, tre i Dhaka-divisionen, tre i Chattogram-divisionen og ét i Khulna-divisionen, og 1.596 nye indlagte på et døgn til kl. 8 5. november, i alt 144.371 tilfælde og 452 dødsfald i 2026, 5.839 fortsat indlagt. Kilder: https://www.thedailystar.net/news/healthcare/disease/news/7-die-dengue-1596-hospitalised-24-hours-4316416 og https://www.tbsnews.net/bangladesh/health/dengue-death-toll-rises-452-7-more-die-1593766 (de to medier har de samme tal). Nyt punkt 5. november, nyt punkt i talserien, `cases` og `src` opdateret. Kilden er mærket `, medie`, fordi denguedashboardet ikke kunne hentes.

**Nye**
- Ingen.

**Urørt**
- 48 hændelser uden nyt i kilderne. `maesling-bd`, `dengue-asien`, `h5n1-kh`, `h9n2-cn`, `mers-sa`, `kolera-ye`, `pest-irkutsk`, `polio` og `mpox-hk` uden nyt i dagens kilder. `gul-feber-gh` og `gul-feber-ci` urørt, se Usikkert.

**Usikkert**
- WHO DON 624 (gul feber i WHO's afrikanske region) står i WHO's dataudtræk med `PublicationDate` 6. november kl. 09.01 UTC, men `PublicationDateAndTime` 6. november kl. 19.00 UTC, og læserens side https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON624 gav 404 ved direkte opslag. Hentningsværktøjet kunne ikke prøves (adgangen blev ikke givet). Meldingen ser derfor ikke ud til at være offentliggjort endnu, og intet er skrevet. Indholdet: 67 bekræftede tilfælde og 18 dødsfald i ni lande fra 1. januar til 12. oktober, heraf Elfenbenskysten 30 bekræftede og 10 døde pr. 23. september, Burkina Faso 15 bekræftede og 3 døde pr. 23. august og Ghana 4 bekræftede og 3 døde pr. 2. september, og WHO vurderede 27. oktober risikoen for regionen som moderat. Kørslen efter kl. 19.00 UTC (kl. 00.20) bør tjekke siden igen og opdatere `gul-feber-ci` og `gul-feber-gh`. Burkina Faso har ingen hændelse, og DON 624 oplyser ikke, hvor i landet tilfældene er.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502, og tallene 6. november var ikke ude ved kørslen.
- `dengue-asien`: Sri Lankas National Dengue Control Unit kunne fortsat ikke hentes direkte (forbindelsen blev afbrudt). Tallet står urørt.
- WHO EMRO's nyhedsside gav HTTP 502 ved direkte opslag, og søgningen gav ingen nye nyheder. Ikke gennemgået.
- Delene `ont`, `dengue` og `lk` i kildescriptet fejlede fortsat.
- `difteri-ng` (43 dage), `cre-eu` (35 dage) og `h5n1-dk` (36 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 54e57df.

**Til gennemgang**
- Nyt i GENNEMGANG.md: WHO's dataudtræk for DON viser meldinger, før læserens side er offentliggjort.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 624 om gul feber i WHO's afrikanske region er nu offentliggjort, se Ændret), DGHS' mæslinger (ny meddelelse 6. november, se Ændret), WHO SEARO nummer 22 og WHO WPRO nummer 1068 (allerede brugt), ECDC uge 42 (ophørt), UKHSA (intet om udbrud), NaTHNaC (intet nyt siden 5. november), CIDRAP (se Ændret) og Hongkongs pressemeddelelser (intet om smitte). Desuden ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda (opdateret 6. november kl. 16.10) og posten https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-06 insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (siden opdateret 4. november, fortsat 4.852 tilfælde pr. 29. oktober og 4 dødsfald, læst med hentningsværktøjet), New Yorks sundhedsministeriums mæslingeside (henviser kun til dashboardet), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste), WHO AFRO's oversigt over ugebulletiner (intet nyere fundet end det, der står på siden) og en søgning efter Africa CDC's ugentlige rapport (ikke fundet), og https://globus.nicco.dk/konflikter.json (genereret 6. november kl. 15.23 UTC).

**Ændret**
- `maesling-bd`: DGHS 6. november: 236.714 mistænkte og 24.294 bekræftede tilfælde siden 15. marts, 1.171 dødsfald blandt mistænkte og 105 blandt bekræftede. Det seneste døgn 1.239 nye mistænkte, 75 nye bekræftede og 4 dødsfald blandt mistænkte, alle i Dhaka-divisionen og Dhaka-distriktet. 210.982 indlagte og 202.394 udskrevne. Kilde: https://dghs.gov.bd/pages/press-releases/6aedeab25d06f0834d93f76e (PDF'en læst som tekst og som billede). Nyt punkt, nyt punkt i talserien (1.276 i grafen er de to dødsrækker lagt sammen), `cases`, `extra` og `src` opdateret.
- `ebola-drc`: ECDC 6. november: 10.741 bekræftede tilfælde og 5.230 dødsfald pr. 5. november med data til og med 4. november, efter 73 nye tilfælde og 32 nye dødsfald, og tal pr. provins. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-06 Nyt punkt, nyt punkt i talserien, `cases`, `extra` og `src` opdateret.
- `gul-feber-ci`: WHO DON 624 6. november: 30 bekræftede tilfælde og 10 dødsfald pr. 23. september i ni distrikter i syv regioner, heraf 18 i Bounkani. WHO vurderede 27. oktober risikoen for regionen som moderat og den globale risiko som lav. Kilde: https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON624 Nyt punkt, `cases` (WHO AFRO's ældre tal pr. 6. september erstattet), `extra` og `src` opdateret. Regeringens 23 tilfælde og 11 dødsfald pr. 14. oktober står fortsat først i `cases`, fordi det er den nyeste opgørelse.
- `gul-feber-gh`: WHO DON 624: 4 PCR-bekræftede tilfælde, heraf 3 dødsfald, pr. 2. september. Samme kilde. Nyt punkt, `extra` og `src` opdateret. `cases` urørt, fordi UNICEF's opgørelse pr. 12. oktober er nyere.
- `maesling-us`: New Yorks sundhedsministerium har 210 tilfælde i delstaten pr. 31. oktober efter 32 nye, gengivet af CIDRAP 3. november: https://www.cidrap.umn.edu/measles/child-dies-measles-new-york-state-first-time-30-years Nyt punkt mærket `, sekundær`, `extra` og `src` opdateret. `cases` urørt.

**Nye**
- Ingen. Gul feber i Burkina Faso og Liberia efter DON 624 er ikke oprettet, se Til gennemgang.

**Urørt**
- 44 hændelser uden nyt i kilderne. `ebola-ke` og `ebola-ng` har allerede de tal, ECDC skriver 6. november. `chik-am`, `maesling-am` og `myiasis-am` uden nyt hos PAHO. `mpox-mo`, `h5n1-wa`, `dengue-fl` og `cyclospora-us` uden nyt i dagens kilder. `kolera`, `difteri-afro` og `mpox` uden nyt fra WHO AFRO eller Africa CDC fundet.

**Usikkert**
- WHO DON 624, som kørslen kl. 11.20 ikke brugte, fordi læserens side gav 404, svarede nu ved direkte opslag kl. 17.23 med datoen 6. november og den fulde tekst. Tallene er læst i sidens rå tekst.
- `gul-feber-ci`: DON 624 har tilfælde i ni distrikter i syv regioner, mens regeringen 14. oktober sagde, at sygdommen holdt sig til Bounkani. Trinnet er ikke flyttet, fordi gul feber ikke smitter mellem mennesker, og trinnet `spredning` kræver smitte i flere led.
- `maesling-us`: New Yorks dashboard kunne ikke læses (direkte opslag gav 403, og hentningsværktøjet fik kun oversigtssiden), så tallet 210 er CIDRAP's gengivelse. CIDRAP skriver, at mindst 8 er døde af mæslinger i USA i år ifølge delstaterne, mens US CDC har 4. Tallet 8 er ikke skrevet, fordi det er CIDRAP's egen optælling.
- WHO AFRO's ugebulletin og Africa CDC's ugentlige rapport: intet nyere end det, der står på siden, blev fundet.
- Delene `ont`, `dengue` (HTTP 502) og `lk` i kildescriptet fejlede fortsat.
- `difteri-ng` (43 dage), `cre-eu` (35 dage) og `h5n1-dk` (36 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit beb35cf.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (6 bekræftede, 83 mistanker). Intet godkendt eller afvist.

**Til gennemgang**
- Nyt i GENNEMGANG.md: gul feber i Burkina Faso efter WHO DON 624, egen hændelse eller ej.

## 5. november 2026

### Kl. 00.20, Europa og Danmark: intet nyt
Kildescriptet (WHO DON 623 2. november er fortsat den nyeste, ingen ny DGHS-meddelelse, WHO SEARO nummer 21, WHO WPRO nummer 1068, ECDC uge 42 og ophørt, UKHSA intet om udbrud, NaTHNaC intet nyt for Europa, Outbreak News Today, CIDRAP, Hongkong), ECDC's Public health events https://www.ecdc.europa.eu/en/public-health-events (kun en ny post 4. november om udsendte eksperter til ebolaudbruddet, ingen nye tal), ECDC's ugesider for West Nile, chikungunya og dengue (fortsat uge 44 pr. 28. oktober), UKHSA's ugeoversigt (fortsat uge 43), Statens Serum Instituts liste over sygdomsudbrud (fortsat redigeret 3. november), RIVM's ebolaside (intet nyt) og Istituto Superiore di Sanitàs West Nile-rapport nummer 14 https://www.epicentro.iss.it/westnile/bollettino/Bollettino_WND_2026_14.pdf med 787 bekræftede tilfælde i Italien pr. 28. oktober, heraf 7 importerede. Det svarer til ECDC's 780 lokalt erhvervede i `wnv-eu`, så tallet fra Outbreak News Today 3. november kræver ingen ændring. Robert Koch Instituts Epidemiologisches Bulletin 45/2026 er ikke udkommet. DK-VET's nyheder kunne fortsat ikke hentes. Kontrollen giver ingen advarsler om tal i `cases` uden opgørelsesdato, og koordinaterne er gennemgået uden fund. `difteri-ng`, `cre-eu` og `h5n1-dk` venter fortsat på ejeren. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit a2f68ff, fordi add_repo ikke findes i kørslen.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste og står på siden), DGHS' mæslinger (meddelelsen 4. november er fortsat den nyeste og står på siden; scriptet kunne ikke hente PDF'en), WHO SEARO nummer 22 (ny, 4. november, se Ændret), WHO WPRO nummer 1068, ECDC uge 42 (ophørt, se GENNEMGANG.md), UKHSA (intet om udbrud), NaTHNaC (kolera i DR Congo 4. november, se Ændret; West Nile-feber i USA 4. november er almindelig sæson og ikke taget med), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Scriptet kunne fortsat ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. Desuden ECDC's side Public health events https://www.ecdc.europa.eu/en/public-health-events (senest opdateret 4. november kl. 16.00; nye poster 4. november om H9N2 og udsendte eksperter, nyeste post om ebola er fortsat 3. november), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat opdateret 30. oktober, læst med hentningsværktøjet, direkte opslag gav 403), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste), WHO's mpox-situationsrapporter (nummer 69 14. september er fortsat den nyeste), søgninger efter WHO AFRO's ugebulletin, nyt om ebola i Kenya og Pakistans ottende poliotilfælde, og https://globus.nicco.dk/konflikter.json (genereret 5. november kl. 03.23 UTC).

**Ændret**
- `dengue-bd`: DGHS gengivet af The Daily Star og The Business Standard 4. november: 6 nye dødsfald, fire i Dhaka-divisionen og to i Khulna-divisionen, og 1.866 nye indlagte på et døgn til kl. 8 4. november, i alt 142.775 tilfælde og 445 dødsfald i 2026, 5.936 fortsat indlagt. Kilder: https://www.thedailystar.net/news/healthcare/disease/news/6-die-dengue-1866-hospitalised-24-hours-4315576 og https://www.tbsnews.net/bangladesh/health/dengue-claims-6-more-lives-24hrs-toll-hits-445-1592496 Desuden WHO SEARO's bulletin 22, situation pr. 2. november: uge 44 gav 12.981 mistænkte tilfælde og 43 nye dødsfald mod 11.548 tilfælde og 36 dødsfald i uge 43. Kilde: https://cdn.who.int/media/docs/default-source/searo/whe/wherepib/2026_22_searo_epi_bulletin.pdf To nye punkter 4. november, nyt punkt i talserien, `cases`, `extra` (ugetallene for uge 40 erstattet af uge 44) og `src` opdateret. Kilden for dagstallene er mærket `, medie`, fordi denguedashboardet ikke kunne hentes.
- `kolera`: NaTHNaC 4. november: DR Congo har 62.036 mistænkte tilfælde og 1.839 mistænkte dødsfald pr. 19. oktober, mod 59.782 tilfælde og 1.818 dødsfald i samme periode i 2025. Kilde: https://travelhealthpro.org.uk/outbreaks (læst i NaTHNaC's RSS) Nyt punkt 4. november, mærket `, sekundær`. `cases` og `extra` urørt, fordi de bygger på WHO's og ECDC's opgørelser.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `myiasis-am` (20), `chik-am` (16) og `maesling-am` (14) uden nyt hos PAHO, `mpox` (23) uden ny situationsrapport fra WHO, `difteri-afro` (20), `gul-feber-gh` (22) og `gul-feber-ci` (22) uden nyere ugebulletin fra WHO AFRO fundet, `pest-irkutsk` (24) uden ny DON, `h5n1-kh` (27) uden nye tilfælde i WHO WPRO nummer 1068, `ebola-nl` (26) uden nyt hos RIVM ved kørslen kl. 00.20, `kolera-ye` (14), `dengue-fl` (12), `cyclospora-us` (13) og `salmonella-eu` (27) uden nyt i de samlede kilder. `ebola-ke` (6) står med 30. oktober: Nation Africa skriver, at der ikke er kommet en ny statusmelding. `maesling-us` venter på US CDC's næste ugeopdatering.

**Usikkert**
- `dengue-bd`: WHO SEARO's bulletin 22 er ikke enig med sig selv om sammenligningen med samme uge i 2025 (side 1: "approximately 2.1 times", side 11: "1.1 times higher", med 6.235 tilfælde i uge 44 2025). Sammenligningen er derfor ikke skrevet. Tallene for uge 43 og 44 er de samme begge steder.
- `polio`: The Express Tribune har 2. november overskriften om Pakistans ottende tilfælde i 2026, men brødteksten kalder tilfældet hos en 13 måneder gammel pige i Bara i Khyber District for årets syvende https://tribune.com.pk/story/2638158/pakistans-polio-tally-reaches-eight-with-new-case-in-k-p-1 The Hans India gengiver Geo News med det ottende https://www.thehansindia.com/news/international/polio-continues-to-haunt-pakistan-despite-nationwide-campaigns-8th-case-reported-in-2026-1138569 NEOC's egen udmelding og GPEI's ugeoversigt er ikke fundet. Ingen ændring, fordi kilderne er uenige om nummeret.
- `ebola-drc`: ministeriets situationsrapporter efter nummer 168 står fortsat ikke i insp.cd's medieliste. Siden følger ECDC's tal pr. 1. november.
- `difteri-ng` (42 dage), `cre-eu` (34 dage) og `h5n1-dk` (35 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 44aaa69.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (7 bekræftede, 70 mistanker). Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste og står på siden), DGHS' mæslinger (meddelelsen 4. november er fortsat den nyeste og står på siden), WHO SEARO nummer 22 (allerede brugt kl. 05.20; Sri Lanka uge 43 og Thailand uge 44 ændrer ikke `dengue-asien`), WHO WPRO nummer 1068 (ingen nye tilfælde af H5N1 eller H5N6 23. til 29. oktober), ECDC uge 42 (ophørt, se GENNEMGANG.md), UKHSA (intet om udbrud), NaTHNaC (intet nyt for Asien og Mellemøsten), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte i dag og i går). Desuden søgninger efter DGHS' denguetal 5. november, WHO EMRO's nyheder og Pakistans ottende poliotilfælde.

**Ændret**
- `polio`: Daily Pakistan 1. november: ifølge Pakistans nationale nødcenter for polioudryddelse, NEOC, er der meldt otte tilfælde i landet i 2026, seks i Khyber Pakhtunkhwa og to i Sindh, det ottende i Khyber District. Kilde: https://en.dailypakistan.com.pk/01-Nov-2026/pakistan-reports-eighth-polio-case-of-2026-detected-in-khyber-district The Hans India gengiver Geo News med det samme ottende tilfælde: https://www.thehansindia.com/news/international/polio-continues-to-haunt-pakistan-despite-nationwide-campaigns-8th-case-reported-in-2026-1138569 Nyt punkt 1. november, mærket `, medie`, og `src` opdateret. `cases` urørt, fordi GPEI fortsat har 7 pr. 28. oktober.

**Nye**
- Ingen.

**Urørt**
- 47 hændelser uden nyt i kilderne. `dengue-bd`, `maesling-bd`, `dengue-asien`, `h5n1-kh`, `h9n2-cn`, `mers-sa`, `kolera-ye`, `pest-irkutsk` og `mpox-hk` uden nyt i dagens kilder.

**Usikkert**
- `polio`: The Express Tribune kalder i brødteksten 2. november tilfældet i Bara for årets syvende, mens overskriften, Daily Pakistan med NEOC som kilde og The Hans India har det ottende. NEOC's egen udmelding og GPEI's ugeoversigt er ikke læst, så `cases` står med GPEI's 7.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502, og tallene 5. november var ikke fundet i medierne ved kørslen.
- `dengue-asien`: Sri Lankas National Dengue Control Unit kunne hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (robots). Tallet pr. 30. oktober står urørt.
- WHO EMRO's nyhedsside gav med hentningsværktøjet kun nyheder fra 2025, så den er ikke gennemgået.
- `difteri-ng`, `cre-eu` og `h5n1-dk`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit dee8a81.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste), DGHS' mæslinger (ny meddelelse 5. november, se Ændret), WHO SEARO nummer 22, WHO WPRO nummer 1068, ECDC uge 42 (ophørt), UKHSA (intet nyt om udbrud), NaTHNaC (intet nyt siden 4. november), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Scriptet kunne fortsat ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. Desuden ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda og posten i Public health events 5. november, insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (opdateret 4. november, men fortsat med tal pr. 29. oktober, læst med hentningsværktøjet), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste), søgninger efter WHO AFRO's ugebulletin, Africa CDC's ugentlige udmeldinger og nyt om ebola i Kenya, og https://globus.nicco.dk/konflikter.json (genereret 5. november kl. 15.24 UTC).

**Ændret**
- `maesling-bd`: DGHS 5. november: 235.475 mistænkte og 24.219 bekræftede tilfælde, 1.167 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 1.327 nye mistænkte, 69 nye bekræftede og 3 dødsfald blandt mistænkte, 2 i Chattogram-divisionen (begge i Chattogram-distriktet) og 1 i Dhaka-divisionen. 209.854 indlagt og 201.153 udskrevet siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6aeca741ace001488a5e2653 (PDF-bilaget læst som tekst og som billede). Nyt punkt i forløbet og i talserien (dødstallet i grafen er de to rækker lagt sammen, 1.272), `cases`, `extra` og `src` opdateret.
- `ebola-drc`: ECDC 5. november: 10.668 bekræftede tilfælde og 5.198 dødsfald pr. 4. november med data til og med 3. november, efter 62 nye tilfælde og 34 nye dødsfald meldt 4. november. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-05 Nyt punkt 5. november, nyt punkt i talserien 3. november, `cases`, `extra` (tal pr. provins) og `src` opdateret.
- `ebola-ke`: Kenyas sundhedsministerium 3. november, gengivet af AP og The Star: fem patienter udskrevet efter negative test, to fortsat i behandling, 46 kontakter løsladt og 52 fortsat under opfølgning. Fortsat 9 bekræftede tilfælde og 2 dødsfald og ingen nye smittede de seneste to uger. Kilder: https://abcnews.com/Health/wireStory/kenya-releases-5-ebola-patients-after-negative-tests-137813664 og https://www.the-star.co.ke/news/infographics/2026-11-04-ebola-response-update-in-kenya Nyt punkt 3. november mærket `, medie`, `cases`, `extra` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 45 hændelser uden nyt i kilderne. `maesling-us` venter på US CDC's næste ugetal, `maesling-am`, `chik-am` og `myiasis-am` uden ny opdatering fra PAHO, `gul-feber-gh`, `gul-feber-ci`, `difteri-afro` og `anthrax-zm` uden nyere ugebulletin fra WHO AFRO fundet, `h5n1-wa` står allerede med 3 tilfælde og 1 dødsfald, `ebola-ng` har allerede ECDC's 62 kontakter og evakueringen til Schweiz.

**Usikkert**
- `ebola-ke`: tallene 3. november kendes kun gennem AP og The Star, der gengiver sundhedsministeriets udmelding. ECDC står fortsat med Kenyas tal pr. 26. oktober.
- `maesling-us`: New York og Pennsylvania har meldt nye dødsfald (Outbreak News Today og CIDRAP 3. og 4. november). US CDC's side viser fortsat tal pr. 29. oktober, så intet er skrevet.
- `difteri-ng`, `cre-eu` og `h5n1-dk`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit d0b8423.

**Mediesporet**
- Afvist `CA-GB` (Canada og Storbritannien): artiklerne handler om en dræbt mor og datter efter et grizzlybjørneangreb i British Columbia (BBC https://www.bbc.co.uk/news/articles/cqvgry8k5d01o og The New York Times https://www.nytimes.com/2026/11/05/world/canada/canada-grizzly-bear-attack-mother-daughter-killed.html), afpresningsskyderier i Surrey (Hindustan Times https://www.hindustantimes.com/world-news/epicentre-of-extortion-violence-in-canada-records-zero-shootings-in-last-3-mths-police-101793887115544.html) og en britisk skuespiller (Euronews). Ingen kampe mellem landene. Intet godkendt. Det var det eneste par med status afventer.

**Til gennemgang**
- Intet nyt.

## 4. november 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste og står på siden), DGHS' mæslinger (meddelelsen 2. november står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1068, ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC (West Nile-feber i Slovakiet 2. november står allerede i `wnv-eu`), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Scriptet kunne fortsat ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. Desuden ECDC's oversigt over ugerapporter, ECDC's side Public health events https://www.ecdc.europa.eu/en/public-health-events (senest opdateret 3. november kl. 16.00), ECDC's ebolaside (fortsat opdateret 30. oktober kl. 16.00), UKHSA's ugeoversigt (uge 43, 29. oktober, er fortsat den nyeste), Statens Serum Instituts liste over sygdomsudbrud (redigeret 3. november, se Ændret) og udbrudsarkiv, Statens Serum Instituts side om ebola (redigeret 22. oktober), RIVM's ebolaside (seneste melding 29. oktober, intet nyt om patienten i Leiden) og Robert Koch Instituts Epidemiologisches Bulletin 43/2026 og 44/2026 (45/2026 er ikke udkommet; Ratgeber Malaria i 44/2026 har de samme 8 tilfælde af lufthavnsmalaria og 3 dødsfald i 2026, som står i `malaria-de`). DK-VET's nyheder kunne fortsat hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (robots).

**Ændret**
- `salmonella-dk`: Statens Serum Institut har 3. november flyttet udbruddet til udbrudsarkivet, hvilket ifølge instituttets liste sker, når efterforskningen er afsluttet. Arkivsiden: 33 tilfælde registreret mellem 18. april og 9. september, 17 drenge og mænd og 16 piger og kvinder, overvejende børn mellem 3 og 15 år og seks voksne mellem 21 og 63 år, primært bosat i Region Hovedstaden og enkelte i Region Sjælland. Patienterne kunne kobles til samme leverandør af skolemad, men en specifik smittekilde er ikke fundet. Kilde: https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud/arkiv/2026_salmonella-enteritidis-i-danmark Nyt punkt 3. november, `cases`, `extra` og `src` opdateret. `live` stod allerede som `false`.
- `shamonda-fr`: ECDC oplyser 30. oktober, at ECDC og EFSA udarbejder en fælles risikovurdering af Shamonda-virus, som ventes offentliggjort 30. november. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00036/2026-10-30 Nyt punkt 30. oktober og `src` opdateret. Trin og `alvor` urørt.
- `cchf-es`: ECDC opgør 23. oktober fortsat 4 lokalt erhvervede tilfælde i Spanien pr. 21. oktober med symptomdebut mellem 11. juni og 7. august og afslutter sine ugerapporter for sæsonen, fordi der ikke er meldt nye tilfælde siden uge 34. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-evd-00018/2026-10-23 Nyt punkt 23. oktober og `src` opdateret. `cases` urørt, fordi siden ikke nævner dødsfaldet.

**Nye**
- Ingen.

**Urørt**
- 45 hændelser uden nyt i kilderne. `wnv-eu`, `dengue-eu` og `chik-fr` står med ECDC's ugeopgørelser pr. 28. oktober, som er de nyeste. `ebola-nl` uden nyt hos RIVM.

**Usikkert**
- ECDC har ifølge oversigten over ugerapporter https://www.ecdc.europa.eu/en/publications-and-data/monitoring/weekly-threats-reports holdt op med at udgive Communicable Disease Threats Report i oktober 2026. Opdateringerne udgives nu dagligt på https://www.ecdc.europa.eu/en/public-health-events Det forklarer, at ugerapporterne for uge 43 og 44 gav HTTP 404. Siden Public health events kan læses direkte, men dens filtre virker ikke ved maskinel hentning, så kun de nyeste poster er gennemgået. Se GENNEMGANG.md.
- `cre-eu`: ingen post om CRE fundet blandt de poster på Public health events, der kunne læses. Ingen ændring.
- Kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato, så kvalitetsopgaven om tre sådanne hændelser havde intet at tage fat på.
- Italien: Outbreak News Today skriver 3. november 787 tilfælde af West Nile-feber. Myndighedens egen opgørelse er ikke læst, og `wnv-eu` står med ECDC's 780 pr. 28. oktober.
- `difteri-ng` (41 dage), `cre-eu` (33 dage) og `h5n1-dk` (34 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 537c940.

**Til gennemgang**
- Nyt i GENNEMGANG.md: ECDC's ugerapport er ophørt, så arbejdsbeskrivelsen og kildescriptet henviser til en kilde, der ikke udkommer mere.
- Nyt i GENNEMGANG.md: `salmonella-dk`, punktet 1. november har Statens Serum Instituts gamle adresse, som nu fører til en fejlside.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste og står på siden), DGHS' mæslinger (meddelelsen 2. november er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1068, ECDC uge 42 (ugerapporten er ophørt, se GENNEMGANG.md), UKHSA (intet om udbrud; ugeoversigten 29. oktober er fortsat den nyeste), NaTHNaC (ebola i DR Congo, kolera i Zambia, gul feber i Venezuela og West Nile-feber i Slovakiet står allerede på siden), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (3. november, påmindelse om mæslinger, intet nyt tilfælde). Scriptet kunne fortsat ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. Desuden ECDC's side Public health events https://www.ecdc.europa.eu/en/public-health-events (senest opdateret 3. november kl. 16.00) med posterne om ebola, fugleinfluenza i USA, luftvejsvirus uge 43 og SARS-CoV-2-varianter 3. november, ECDC's ebolaside (fortsat 30. oktober), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste), søgninger efter WHO AFRO's ugebulletin og WHO's mpox-situationsrapporter (intet nyere fundet), CHP's ugerapport om fugleinfluenza uge 44, Stanislaus County Health Services Agency og https://globus.nicco.dk/konflikter.json (genereret 4. november kl. 03.23 UTC).

**Ændret**
- `ebola-drc`: ECDC 3. november: DR Congo har meldt 10.532 bekræftede tilfælde og 5.126 dødsfald med data til og med 1. november, efter 65 nye tilfælde og 23 nye dødsfald meldt 2. november (39 tilfælde i Nordkivu, 19 i Ituri og 7 i Haut-Uélé). 961 patienter i isolation, 2.834 raske, 84 procent af kontakterne fulgt op, tal pr. provins og fortsat 67 af 178 sundhedszoner. Kilde: https://www.ecdc.europa.eu/en/public-health-events/2026-eip-00026/2026-11-03 Nyt punkt 3. november, nyt punkt i talserien 1. november, `cases`, `extra` og `src` opdateret. Provinstallene giver tilsammen 10.532 tilfælde og 5.126 dødsfald. Det er de samme tal, som NaTHNaC-punktet 3. november har, nu bekræftet af en myndighed.
- `mpox-mo`: Stanislaus County Health Services Agency i Californien melder 29. oktober fire nylige tilfælde af mpox, klade I, to bekræftet af Californiens sundhedsmyndighed CDPH og to, der afventer bekræftende test. Tre af de fire har ikke rejst uden for landet for nylig. Kilde: https://www.schsa.org/news-room/2026/26-06-stanislaus-county-public-health-confirms-four-mpox-cases.shtm Nyt punkt 29. oktober og `src` opdateret. `cases` urørt, fordi US CDC's landstal ikke er opdateret.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `myiasis-am` (19), `maesling-am` (13) og `chik-am` (15) uden nyt hos PAHO, `difteri-afro` (19), `gul-feber-gh` (21) og `gul-feber-ci` (21) uden nyere ugebulletin fra WHO AFRO, `mpox` (22) uden ny situationsrapport fra WHO, `pest-irkutsk` (23) uden ny DON, `h5n1-kh` (26) uden nye tilfælde i WHO WPRO nummer 1068, `kolera-ye` (13), `dengue-fl` (11), `cyclospora-us` (12) og `salmonella-eu` (26) uden nyt i de samlede kilder. Floridas ugerapport kommer om torsdagen. `ebola-nl` (25) blev gennemgået kl. 00.20 i dag. `difteri-ng`, `cre-eu` og `h5n1-dk` venter på ejeren.

**Usikkert**
- `ebola-drc`: ECDC skriver, at situationsrapporten 31. oktober efter en harmonisering af data lagde 314 dødsfald fra Ituri til de samlede tal, og at de ikke indgik i rapporterne 1. og 2. november. CIDRAP gengiver 3. november Al Jazeera med 5.372 dødsfald og 10.444 tilfælde i DR Congo https://www.cidrap.umn.edu/mpox/quick-takes-clade-1-mpox-california-h9n2-avian-flu-cases-china-more-ebola-deaths Siden følger ECDC's 5.126. Situationsrapporterne 169 og frem står ikke i insp.cd's medieliste, så ministeriets egne tal efter 29. oktober er ikke læst.
- `polio`: Outbreak News Today skriver 3. november, at Pakistan har bekræftet årets ottende tilfælde hos en 13 måneder gammel pige i Bara i Khyber District https://outbreaknewstoday.substack.com/p/pakistan-reports-8th-polio-case-of Hverken NEOC's egen udmelding eller et andet medie er fundet, og GPEI's ugeoversigt er ikke opdateret. Ingen ændring.
- Gul feber i Burkina Faso: NaTHNaC skriver 2. november 15 tilfælde og 3 dødsfald i 2026 pr. 27. oktober. Burkina Fasos egen myndighed er ikke fundet ved søgning. Ikke taget med som ny hændelse.
- `ebola-ke`: Kenyas sundhedsministerium ventede at løslade 46 kontakter 3. november. Nation Africa har en artikel om, at der ikke er kommet en ny statusmelding, men den kunne hverken hentes direkte eller med hentningsværktøjet (robots). Ingen ændring.
- `h9n2-cn`: CHP's ugerapport uge 44 melder to nye tilfælde af H9N2 på det kinesiske fastland, en toårig dreng i Hubei og en 77-årig kvinde i Jiangxi med symptomdebut i september https://www.chp.gov.hk/files/pdf/2026_avian_influenza_report_vol22_wk44.pdf Hændelsen står med `live:false` og gælder to bestemte tilfælde, så den er ikke ændret. Enkelttilfælde af H9N2 i Kina er ikke taget med som ny hændelse.
- `difteri-ng` (41 dage), `cre-eu` (33 dage) og `h5n1-dk` (34 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit ccd1aac.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json. Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste og står på siden), DGHS' mæslinger (ny meddelelse 3. november, se Ændret), WHO SEARO nummer 21 (nummer 22 gav HTTP 404 og er ikke udkommet endnu), WHO WPRO nummer 1068 (ingen nye tilfælde af H5N1 eller H5N6 23. til 29. oktober), ECDC uge 42 (ophørt, se GENNEMGANG.md), UKHSA (intet om udbrud), NaTHNaC (intet nyt for Asien og Mellemøsten), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 3. og 4. november (kun påmindelsen om mæslinger 3. november, intet nyt tilfælde). Desuden WHO EMRO's nyheder https://www.emro.who.int/media/news/ (intet om udbrud siden 25. oktober) og søgninger efter DGHS' denguetal hos bdnews24, The Daily Star, The Business Standard og Dhaka Tribune.

**Ændret**
- `maesling-bd`: DGHS' meddelelse 3. november: 232.823 mistænkte og 24.073 bekræftede tilfælde siden 15. marts, 1.158 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 1.318 nye mistænkte, 82 nye bekræftede og 6 dødsfald blandt mistænkte, heraf 5 i Dhaka-divisionen, alle i Dhaka-distriktet, og 1 i Barishal-divisionen. 207.428 indlagt og 198.752 udskrevet. Tallene er læst i PDF'en som tekst og som billede af siden. Kilde: https://dghs.gov.bd/pages/press-releases/6aeac28960eb65489f8b2b98 Nyt punkt 3. november, nyt punkt i talserien (1.158 og 105 lagt sammen til 1.263 efter reglen for denne hændelse), `cases`, `extra` og `src` opdateret.
- `dengue-bd`: DGHS gengivet af bdnews24 3. november: 6 nye dødsfald og 2.010 nye indlagte på et døgn til kl. 8 3. november, heraf 943 i Dhaka-divisionen, i alt 140.909 indlagte og 439 dødsfald i 2026, 5.876 fortsat indlagt. Kilde: https://bdnews24.com/health/puzs2wjl9l The Daily Star har de samme tal for i alt og indlagte nu: https://www.thedailystar.net/news/healthcare/disease/news/6-more-die-dengue-4314526 Nyt punkt 3. november, nyt punkt i talserien, `cases` og `src` opdateret. Kilden er mærket `, medie`, fordi denguedashboardet ikke kunne hentes.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne. `h5n1-kh`, `h9n2-cn`, `mers-sa`, `kolera-ye`, `cchf-ir`, `pest-irkutsk`, `mpox-hk` og `dengue-asien` uden nyt i dagens kilder.

**Usikkert**
- `dengue-asien`: Sri Lankas National Dengue Control Unit kunne hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (robots, også siden /updates/). Tallet pr. 30. oktober står urørt.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. Tallene 4. november var ikke ude ved kørslen.
- `polio`: Outbreak News Today's melding om Pakistans ottende tilfælde i 2026 i Bara i Khyber District er fortsat ikke bekræftet af NEOC eller GPEI. En søgning gav kun ældre artikler. Ingen ændring.
- Libanon: Outbreak News Today gengiver 31. oktober en udtalelse fra Libanons sundhedsministerium om mistænkte tilfælde af trikinose, uden antal og sted. Ikke taget med som ny hændelse, fordi der hverken er bekræftede tilfælde eller tal.
- Rusland: Outbreak News Today gengiver 3. november mediet SHOT med 1.512 tilfælde af hæmoragisk feber med nyresyndrom (hantavirus) i fem regioner i den europæiske del af Rusland. Rospotrebnadzor kalder situationen stabil, og stigningen er sæsonbestemt. Ikke taget med.
- `difteri-ng` (41 dage), `cre-eu` (33 dage) og `h5n1-dk` (34 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit f4843db.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste og står på siden), DGHS' mæslinger (ny meddelelse 4. november, se Ændret), WHO SEARO nummer 21, WHO WPRO nummer 1068, ECDC uge 42 (ophørt, se GENNEMGANG.md), UKHSA (intet om udbrud), NaTHNaC (intet nyt siden 3. november), Outbreak News Today, CIDRAP (fugleinfluenza i Yakima County, dengue i Florida og mæslinger i USA står allerede på siden) og Hongkongs pressemeddelelser. Scriptet kunne fortsat ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. Desuden ECDC's side Public health events https://www.ecdc.europa.eu/en/public-health-events (senest opdateret 4. november kl. 16.00, nyeste post om ebola er fortsat 3. november), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste), US CDC's mæslingeside https://www.cdc.gov/measles/data-research/index.html (fortsat opdateret 30. oktober med 4.852 tilfælde pr. 29. oktober), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste), WHO AFRO's oversigt over udbrud (ugebulletinen for uge 41 er fortsat den nyeste), søgninger efter Africa CDC's ugerapport og nyt om ebola i DR Congo og Kenya (intet nyere fundet) og https://globus.nicco.dk/konflikter.json (genereret 4. november kl. 15.23 UTC).

**Ændret**
- `maesling-bd`: DGHS' meddelelse 4. november: 234.148 mistænkte og 24.150 bekræftede tilfælde siden 15. marts, 1.164 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 1.325 nye mistænkte, 77 nye bekræftede og 6 dødsfald blandt mistænkte, heraf 4 i Dhaka-divisionen, alle i Dhaka-distriktet, og 1 hver i Sylhet- og Khulna-divisionen. Ingen nye dødsfald blandt bekræftede tilfælde. 208.634 indlagt og 199.894 udskrevet. Tallene er læst i PDF'en som tekst og som billede af siden. Kilde: https://dghs.gov.bd/pages/press-releases/6aeafe61617938be5902a145 Nyt punkt 4. november, nyt punkt i talserien (1.164 og 105 lagt sammen til 1.269 efter reglen for denne hændelse), `cases`, `extra` og `src` opdateret.

**Nye**
- Ingen.

**Urørt**
- 47 hændelser uden nyt i kilderne. Rundturen for Afrika og Amerika blev gennemført kl. 05.20 i dag og er ikke gentaget. `maesling-us` venter på US CDC's næste ugeopdatering. `ebola-ke` står med 30. oktober: løsladelsen af de 46 kontakter 3. november er fortsat ikke fundet omtalt.

**Usikkert**
- `ebola-drc`: ministeriets situationsrapporter efter nummer 168 står fortsat ikke i insp.cd's medieliste. Siden følger ECDC's tal pr. 1. november.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. Tallene 4. november er ikke taget i denne kørsel.
- `difteri-ng` (41 dage), `cre-eu` (33 dage) og `h5n1-dk` (34 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit a4b234b.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json. Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

## 3. november 2026

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 623 om Shamonda-virus i Frankrig er ny siden forrige kørsel, se Ændret), DGHS' mæslinger (meddelelsen 2. november, se Ændret), WHO SEARO nummer 21 (nummer 22 ventes 4. november), WHO WPRO nummer 1068 pr. 29. oktober (ingen nye humane tilfælde af fugleinfluenza i regionen), ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC (intet nyt i Asien og Mellemøsten), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 2. november (mpox, se Ændret; svær influenza hos et barn og legionærsyge er almindelige enkelttilfælde). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. Desuden The Daily Star og The Business Standard om dengue i Bangladesh og Outbreak News Today om mistænkt trikinose i Libanon.

**Ændret**
- `maesling-bd`: DGHS' meddelelse 2. november: 231.505 mistænkte og 23.991 bekræftede tilfælde, 1.152 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde, efter 1.492 nye mistænkte, 56 nye bekræftede og 3 dødsfald blandt mistænkte på et døgn, 1 hver i Barishal-, Chattogram- og Rangpur-divisionen. 206.168 indlagte og 197.548 udskrevne siden 15. marts. Kilde: https://dghs.gov.bd/pages/press-releases/6ae9455694e4dab67492e0d8 Nyt punkt 2. november, nyt punkt i talserien (1.152 plus 105 giver 1.257), `cases`, `extra` og `src` opdateret. Tallene er læst to gange: i PDF'ens tekstlag og som billede af siden. Taget i denne kørsel, fordi meddelelsen var ude og ikke var taget kl. 17.20 i går.
- `dengue-bd`: DGHS' daglige melding gengivet af medier: 6 nye dødsfald, tre i Dhaka-divisionen, to i Mymensingh-divisionen og ét i Sylhet-divisionen, og 1.970 nye indlagte i døgnet til kl. 8 2. november, i alt 138.899 tilfælde og 433 dødsfald i 2026. Kilder: The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/6-die-dengue-1970-hospitalised-24-hours-4313826 og The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-433-six-more-die-1590276 begge mærket medie. Nyt punkt 2. november, nyt punkt i talserien, `cases` og `src` opdateret. Tallene er læst i begge artiklers rå tekst og stemmer overens. 136.929 plus 1.970 giver 138.899, og 427 plus 6 giver 433.
- `shamonda-fr`: WHO DON 623 (2. november): Frankrig underrettede WHO 20. oktober, patienten døde 8. oktober, smittekilden og smittevejen er ukendt, overførsel med insekter er mest sandsynlig, smitte gennem fødevarer undersøges, transfusion anses for usandsynlig, virusset er påvist hos dyr i 54 franske departementer pr. 20. oktober, og WHO vurderer, at risikoen endnu ikke kan vurderes pålideligt. Kilde: https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON623 (læserens side svarer nu, teksten er læst i WHO's dataudtræk). Nyt punkt 2. november, `cases` og `src` opdateret. Trin og `alvor` urørt, fordi WHO ikke vurderer risikoen som høj.
- `mpox-hk`: CHP melder 2. november et bekræftet tilfælde hos en 33-årig mand med kontakt med høj risiko med en mand i Hongkong. Siden 2022 har Hongkong haft 118 tilfælde, 92 lokale, 25 importerede og 1 under undersøgelse, og 792 personer med høj risiko er vaccineret siden 28. september. Kilde: https://www.info.gov.hk/gia/general/202611/02/P2026110200650.htm Nyt punkt 2. november, `extra` og `src` opdateret. `cases` står urørt, fordi CHP ikke oplyser et nyt tal for 2026.

**Nye**
- Ingen.

**Urørt**
- 44 hændelser uden nyt i kilderne. `h5n1-kh` uden nyt i WHO WPRO nummer 1068. `dengue-asien` står fortsat med 30. oktober, fordi Sri Lankas side ikke kunne hentes.

**Usikkert**
- Kørslerne kl. 00.20 og 05.20 i dag har hverken skrevet i loggen eller committet. Seneste commit før denne kørsel var kl. 18.27 dansk tid 2. november, så `DATA_TID` var omkring 17 timer gammel, og siden har vist advarslen. Se GENNEMGANG.md.
- `dengue-asien`: Sri Lankas forside kunne hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (robots).
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. Tallene kendes kun gennem medier.
- Libanon: sundhedsministeriet meddelte 31. oktober, at det undersøger mistænkte tilfælde af trikinose, efter Outbreak News Today https://outbreaknewstoday.substack.com/p/lebanon-officials-issue-statement Ingen tal, ingen bekræftelse og ingen smitte mellem mennesker. Ikke taget med.
- WHO EMRO's nyhedsside er ikke læst i denne kørsel. Tidligere kørsler har ikke kunnet læse nye poster dér.
- `difteri-ng`, `cre-eu` og `h5n1-dk`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit bd484e2, som har samme HEAD som nicco-dk/globus-nicco-dk.

**Til gennemgang**
- Nyt i GENNEMGANG.md: kørslerne kl. 00.20 og 05.20 3. november mangler.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 623 2. november er fortsat den nyeste og står på siden), DGHS' mæslinger (meddelelsen 2. november er fortsat den nyeste, også ved nyt opslag kl. 17.29 dansk tid), WHO SEARO nummer 21, WHO WPRO nummer 1068, ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC (se Ændret), Outbreak News Today (mæslingedødsfald i New York, se Ændret), CIDRAP og Hongkongs pressemeddelelser (påmindelse om mæslinger, intet nyt tilfælde). Scriptet kunne fortsat ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. Desuden insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste og står på siden), ECDC's ebolaside (fortsat opdateret 30. oktober kl. 16.00), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste), søgninger efter WHO AFRO's ugebulletin og Africa CDC's ugerapport (intet nyere fundet), søgninger efter nyt om ebola i Kenya og gul feber i Burkina Faso og Elfenbenskysten, New Yorks sundhedsministeriums meddelelse 2. november og https://globus.nicco.dk/konflikter.json (genereret 3. november kl. 15.23 UTC).

**Ændret**
- `maesling-us`: New Yorks sundhedsministerium og Lewis County Public Health melder i en fælles udtalelse 2. november et mæslingeassocieret dødsfald hos et barn i Lewis County, det første kendte i delstaten i over 30 år. Delstaten har 178 tilfælde i år pr. 24. oktober, heraf 8 i New York City. Kilde: https://www.health.ny.gov/press/releases/2026/2026-11-02_measles.htm (403 ved direkte opslag, læst med hentningsværktøjet). CNN https://www.cnn.com/2026/11/02/health/new-york-measles-death og ABC News https://abcnews.com/Health/new-york-state-reports-1st-measles-death-30/story?id=137787620 gengiver det samme, også tallet 178 pr. 24. oktober. Nyt punkt 2. november, `extra` og `src` opdateret. `cases` urørt, fordi US CDC's næste opdatering ikke er ude.
- `kolera`: NaTHNaC melder 2. november, at Zambia har 1.958 tilfælde, heraf 303 bekræftede, og 40 dødsfald i syv provinser pr. 2. november, siden udbruddet blev erklæret 28. juli. Kilde: https://travelhealthpro.org.uk/outbreaks mærket sekundær som de tidligere punkter om Zambia. Tallene er læst i NaTHNaC's RSS-feed https://travelhealthpro.org.uk/rss-outbreaks.php i kildescriptet og ved et nyt direkte opslag. Nyt punkt 2. november.
- `ebola-drc`: NaTHNaC melder 3. november 10.532 bekræftede tilfælde og 5.126 dødsfald pr. 1. november i otte provinser. Kilde: https://travelhealthpro.org.uk/outbreaks mærket sekundær. Læst i RSS-feedet to gange. Nyt punkt 3. november. `cases`, `extra` og talserien står urørt med sundhedsministeriets situationsrapport 168 pr. 29. oktober, fordi ministeriets egen opgørelse for 1. november ikke er offentliggjort på insp.cd.

**Nye**
- Ingen.

**Urørt**
- 45 hændelser uden nyt i kilderne. `ebola-ke` står med 30. oktober: de 46 kontakter, der skulle løslades 3. november, er ikke fundet omtalt endnu.

**Usikkert**
- `ebola-drc`: NaTHNaC oplyser ikke, hvor tallet pr. 1. november kommer fra. Det er derfor kun et punkt i forløbet og ikke skrevet i `cases` eller talserien.
- Gul feber i Burkina Faso: NaTHNaC melder 2. november 15 tilfælde og 3 dødsfald i 2026 pr. 27. oktober. Ingen myndighedskilde fra Burkina Faso, WHO eller WHO AFRO er fundet. Ikke taget med.
- `maesling-bd`: DGHS' meddelelse for 3. november var ikke ude kl. 17.29 dansk tid. Tallene står med 2. november.
- `difteri-ng`, `cre-eu` og `h5n1-dk`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 8e0fec6.

**Mediesporet**
- Godkendt: `DZ>NE` (militær støtte fra Algeriet til Niger). Algeriet sender tropper til Niger efter Nigers anmodning om militær bistand, og den første militærkonvoj nåede Arlit ifølge Reuters 30. oktober: Arab News (Reuters) https://www.arabnews.com/middle-east/first-algerian-troops-arrive-in-niger-where-insurgents-threaten-stability-3009067 BBC https://www.bbc.com/news/articles/cm4g14n1e5wko og Al Jazeera https://www.aljazeera.com/news/2026/10/26/algerias-president-orders-troop-deployment-to-neighbouring-niger
- Intet afvist. `DZ>NE` var det eneste par med status afventer.

**Til gennemgang**
- Intet nyt.

## 2. november 2026

### Kl. 00.20, Europa og Danmark: intet nyt
Kildescriptet (WHO DON 622 23. oktober fortsat nyeste, DGHS' mæslinger 1. november står på siden, WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkong; DGHS' denguedashboard gav HTTP 502 og Sri Lankas side kunne ikke hentes), ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste), ECDC's ebolaside (opdateret 30. oktober kl. 16.00, de samme tal som før), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober står på siden), Statens Serum Instituts liste over sygdomsudbrud (senest redigeret 23. oktober) og nyheder (seneste 29. oktober om vestnilfeber), RIVM's ebolaside (ændret 12. oktober) og en søgning efter nyt om fugleinfluenza i sæler (intet nyere end 1. oktober; DK-VET's nyheder kunne fortsat ikke hentes direkte). Kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato. Repoet arbejdes fortsat gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

**Usikkert**
- `cre-eu`: kontrollen advarer fra i dag om 31 dage uden nyt punkt (seneste 2. oktober, ECDC uge 40). ECDC's varslede opdaterede risikovurdering er ikke fundet ved søgning på ecdc.europa.eu, og ECDC's ugerapport for uge 43 er ikke udkommet. Fordi ECDC selv har varslet en ny vurdering, er `live` ladt stå. Se GENNEMGANG.md.
- `difteri-ng` (39 dage) og `h5n1-dk` (32 dage): venter fortsat på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `cre-eu`, skal `live` sættes til `false`, mens ECDC's varslede risikovurdering ikke er udkommet.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 1. november er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (ugeoversigten 29. oktober er fortsat den nyeste), NaTHNaC, Outbreak News Today (se Ændret), CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. ECDC's ugerapporter for uge 43 og 44 (HTTP 404), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste og står på siden), PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste), WHO AFRO's oversigt over udbrud (ingen ugebulletin nyere end uge 41 fundet), WHO's mpox-situationsrapporter (nummer 69 er fortsat den nyeste fundne), søgninger efter nyt om ebola i Nigeria og Kenya og gul feber i Ghana, og https://globus.nicco.dk/konflikter.json (genereret 2. november kl. 03.24 UTC).

**Ændret**
- `dengue-bd`: DGHS' daglige melding gengivet af medier: 8 nye dødsfald, tre i Dhaka-divisionen, to i Mymensingh-divisionen og ét hver i Chattogram-, Rajshahi- og Khulna-divisionen, og 1.929 nye indlagte i døgnet til kl. 8 1. november, i alt 136.929 tilfælde og 427 dødsfald i 2026. Kilder: The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/8-die-dengue-1929-hospitalised-24-hours-4312811 og The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-427-8-more-die-1589451 begge mærket medie. Nyt punkt 1. november, nyt punkt i talserien, `cases` og `src` opdateret. Tallene er læst i begge artiklers rå tekst og stemmer overens. 135.000 plus 1.929 giver 136.929, og 419 plus 8 giver 427.
- `ebola-ng`: NCDC's generaldirektør Jide Idris oplyser i en erklæring lørdag 31. oktober, at de to mistænkte tilfælde i Adamawa State er testet negative for ebola efter to testrunder, og at tilfældet i Federal Capital Territory fortsat er det eneste bekræftede i Nigeria. Kilder: Vanguard https://www.vanguardngr.com/2026/11/ebola-scare-in-adamawa-ncdc-confirms-negative-tests/ og The Whistler https://thewhistler.ng/nigerias-two-suspected-ebola-cases-test-negative/ begge mærket medie. Nyt punkt 31. oktober, `gap` og `src` opdateret. Trin og `cases` urørt.
- `ebola-ke`: Kenyas sundhedsministerium oplyste 30. oktober på beredskabets niende møde, at landet er gået 10 dage uden nye tilfælde, fortsat med 9 bekræftede tilfælde og 2 dødsfald, at alle 135 kontakter er sporet, at 46 kontakter ventes løsladt 3. november, at alle kontakter ventes at have afsluttet opfølgningen 11. november, og at to af de syv patienter i isolation er testet negative og venter på nye prøver. Kilder: Kenyans.co.ke https://www.kenyans.co.ke/news/129010-moh-release-46-ebola-contacts-quarantine-issues-notice og The Star https://www.the-star.co.ke/news/2026-10-31-ministry-all-ebola-contacts-set-to-leave-quarantine-by-november-11 begge mærket medie. Nyt punkt 30. oktober, `cases` og `src` opdateret.
- `gul-feber-gh` (rundtur, 24 dage): UNICEF's første flash update om udbruddet, rapportdato 19. oktober: 121 mistænkte tilfælde i 7 af Upper West Regions 11 distrikter pr. 12. oktober, heraf 19 IgM-positive og 3 bekræftede i Dakar, alle døde. Wa West, Sissala West og Sissala East står for 86 tilfælde, og 60 er børn under 15 år. Nødvaccinationen begyndte 14. oktober i de tre distrikter og er rettet mod 244.870 personer. Kilde: https://www.unicef.org/media/185146/file/Ghana-Humanitarian-Flash-Update-No.1(Yellow-Fever-Outbreak),1-18-October-2026.pdf.pdf Nyt punkt 14. oktober, `cases`, `extra` og `src` opdateret. Tallene er læst to gange: i PDF'ens tekstlag og som billede af forsiden.

**Nye**
- Ingen.

**Urørt**
- 44 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `myiasis-am` (17) og `maesling-am` (11) og `chik-am` (13) hos PAHO, `difteri-afro` (17) og `gul-feber-ci` (19) i NaTHNaC og WHO AFRO's oversigt, `mpox` (20) hos WHO, `pest-irkutsk` (21) i WHO DON, `h5n1-kh` (24) hos WHO WPRO, `kolera-ye` (11) og `salmonella-eu` (24) og `cyclospora-us` (10) uden nyt i de samlede kilder. `ebola-nl` (23), `cre-eu` (31) og `h5n1-dk` (32) blev gennemgået kl. 00.20 i dag og er ikke slået op igen. `difteri-ng` (39) venter på ejeren.

**Usikkert**
- `gul-feber-gh`: NaTHNaC skriver 28. oktober "121 yellow fever cases (19 confirmed), with three deaths" pr. 19. oktober, mens UNICEF har de 121 som mistænkte pr. 12. oktober, med 19 IgM-positive og 3 bekræftede. Siden følger UNICEF, der gengiver Ghanas sundhedsvæsen. Ghana Health Services egen opgørelse er ikke fundet. Teksten om, at nødvaccinationen forberedes, står fortsat i `extra` fra forrige opdatering, nu efterfulgt af UNICEF's oplysning om, at den begyndte 14. oktober.
- `ebola-ng` og `ebola-ke`: oplysningerne kendes kun gennem medier, der gengiver NCDC og Kenyas sundhedsministerium. Vanguard skriver, at erklæringen kom "yesterday" i en artikel offentliggjort 1. november kl. 02.21 UTC, og The Whistler skriver lørdag. Punktet er dateret 31. oktober.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. Talserien hedder fortsat Indlagte i 2026, mens medierne skriver tilfælde.
- CIDRAP nævner fire lande med nye poliotilfælde i en kort notits. GPEI's ugeoversigt er ikke læst i denne kørsel, og `polio` står urørt.
- `difteri-ng` (39 dage), `cre-eu` (31 dage) og `h5n1-dk` (32 dage): kontrollen advarer om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 2af2d22.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json. Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet siden forrige kørsel), DGHS' mæslinger (meddelelsen 1. november er fortsat den nyeste og står på siden; dagens er normalt ikke ude endnu), WHO SEARO nummer 21 (nummer 22 ventes 4. november), WHO WPRO nummer 1066 (udgaver dateret 23., 24., 29., 30. og 31. oktober gav HTTP 404), ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today (dengue i Bangladesh 1. november står allerede på siden), CIDRAP og Hongkongs pressemeddelelser (2. november, legionærsyge, almindelige enkelttilfælde). DGHS' denguedashboard gav fortsat HTTP 502; The Daily Star https://www.thedailystar.net/news/bangladesh/news/eight-more-die-dengue-4313191 har de samme tal som `dengue-bd` (136.929 og 427 pr. 1. november). Sri Lankas forside kunne hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (robots), så `dengue-asien` står urørt med 30. oktober. WHO EMRO's nyhedsside viste ingen poster nyere end oktober 2025 gennem hentningsværktøjet. En søgning efter nye humane H5N1-tilfælde i Cambodja gav intet efter det sjette tilfælde 28. september. Repoet arbejdes fortsat gennem mikkelnicco/globus-nicco-dk på det seneste commit 44ca153, fordi add_repo ikke findes i kørslen.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ny: DON 623 om Shamonda-virus i Frankrig, se Usikkert), DGHS' mæslinger (meddelelsen 1. november er fortsat den nyeste, også på DGHS' liste over pressemeddelelser kl. 18.26 dansk tid), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud i Afrika eller Amerika), NaTHNaC, Outbreak News Today (se Ændret), CIDRAP (mæslinger i USA over 4.800, US CDC's 4.852 pr. 29. oktober står allerede på siden) og Hongkongs pressemeddelelser. Scriptet kunne fortsat ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. Desuden PAHO's epidemiologiske alarmer og opdateringer (20. oktober er fortsat den nyeste), WHO AFRO's oversigt over ugebulletiner (uge 41 er fortsat den nyeste), en søgning efter Africa CDC's ugerapport (ingen ny fundet), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste og står på siden), Yakima Health Districts side om fugleinfluenza og https://globus.nicco.dk/konflikter.json (genereret 2. november kl. 16.23 UTC). Kørslen startede kl. 18.23 dansk tid og fulgte rækken for kl. 17.

**Ændret**
- `h5n1-wa`: Yakima Health District melder 1. november, at beboeren, der var indlagt med alvorlig sygdom efter udsættelse for smittet malkekvæg, er død af komplikationer til fugleinfluenza, og melder et tredje bekræftet humant tilfælde hos en beboer udsat for smittet malkekvæg, uden alvorlig sygdom eller indlæggelse. Distriktets side har 3 bekræftede humane tilfælde. Kilder: https://www.yakimacounty.us/DocumentCenter/View/46819/110126_Yakima-County-Resident-Dies-from-Complications-of-Avian-Influenza og https://www.yakimacounty.us/3226/Avian-Influenza-Bird-Flu Nyt punkt 1. november, `cases`, `extra` (WSDA's besætninger 27. og 29. oktober efter distriktets tabel), `note`, `gap` og `src` opdateret. Trin urørt. Meddelelsen er læst i PDF'ens tekstlag, og KOMO News og Outbreak News Today gengiver det samme.

**Nye**
- Ingen.

**Urørt**
- 47 hændelser uden nyt i kilderne.

**Usikkert**
- `shamonda-fr`: WHO's dataudtræk har DON 623 "Shamonda virus in human - France" med udgivelsestidspunkt 2. november kl. 19.00 UTC, men læserens side https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON623 gav HTTP 404 kl. 18.27 dansk tid. Teksten oplyser blandt andet, at patienten døde 8. oktober, og at WHO vurderer, at risikoen endnu ikke kan vurderes pålideligt. Ikke skrevet, fordi adressen endnu ikke fører til siden. Næste kørsel kan tage den.
- `maesling-bd`: DGHS' meddelelse for 2. november var ikke på listen kl. 18.26 dansk tid. Tallene står urørt med 1. november.
- `h5n1-wa`: dødsfaldet er dateret 1. november efter meddelelsens "died today". Datoerne for bekræftelsen af andet og tredje tilfælde er ikke oplyst. Washingtons sundhedsministeriums egen opgørelse er ikke læst. Kontrollen fik intet gyldigt svar fra https://www.yakimacounty.us/3226/Avian-Influenza-Bird-Flu, men siden blev læst direkte med curl i kørslen.
- `difteri-ng`, `cre-eu` og `h5n1-dk`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Alle tre venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 2e60b22.

**Mediesporet**
- Afvist: `CO-VE` (Colombia og Venezuela). Den venezuelanske hærs angreb på en ELN-lejr i Apure og en bombe mod colombiansk politi nær grænsen, ikke kampe mellem landenes styrker: The Hindu https://www.thehindu.com/news/international/at-least-19-dead-in-venezuela-army-attack-on-colombian-rebel-camp/article71655211.ece og Hürriyet Daily News https://www.hurriyetdailynews.com/several-dead-in-venezuelan-army-attack-on-colombian-rebel-camp-228882
- Afvist: `ET-SD` (Etiopien og Sudan). Sudan anklager Etiopien for at lade RSF sende droner fra etiopisk område, og Etiopien afviser. Ophavet er ikke uafhængigt bekræftet: Al Jazeera https://www.aljazeera.com/news/2026/11/2/sudan-files-complaints-against-ethiopia-with-un-over-deadly-drone-spree og Arab News https://www.arabnews.com/middle-east/sudan-says-drone-attacks-from-ethiopia-killed-wounded-hundreds-3009282
- Intet godkendt.

**Til gennemgang**
- Intet nyt.

## 1. november 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 31. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud efter ugeoversigten 29. oktober), NaTHNaC, Outbreak News Today (se Ændret), CIDRAP og Hongkongs pressemeddelelser. Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste), ECDC's ebolaside (opdateret 30. oktober kl. 16.00, de samme tal som på siden), Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 23. oktober), siden om salmonellaudbruddet (senest redigeret 1. oktober) og nyheder (vestnilfeber 29. oktober står allerede i `wnv-eu`), RIVM's ebolaside (intet nyt om `ebola-nl` efter 21. oktober) og en søgning efter nyt fra DK-VET og Fødevarestyrelsen om fugleinfluenza i sæler. RKI's næste Epidemiologisches Bulletin ventes 5. november. Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato. Ingen nye koordinater.

**Ændret**
- `salmonella-dk`: `live` sat til `false` efter reglen om en måned uden nyt. Statens Serum Instituts side om udbruddet er senest redigeret 1. oktober med 33 tilfælde, og der er ikke meldt nye tilfælde siden. Udbruddet står fortsat på SSI's liste over aktuelle sygdomsudbrud. Kilde: https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud/2026_salmonella-enteritidis-i-danmark Nyt punkt 1. november.
- `ebola-ng`: NCDC meldte i en ebolaopdatering lørdag 31. oktober to mistænkte tilfælde af ebola i Nordøstnigeria. Begge er isoleret, kontakterne opspores, og prøvesvarene er ikke offentliggjort. Delstaten og en eventuel forbindelse til det bekræftede tilfælde er ikke oplyst. Kilder: NCDC via Tribune Online https://tribuneonlineng.com/ncdc-detects-two-additional-suspected-ebola-cases-in-north-east-nigeria/ og NCDC via Legit.ng https://www.legit.ng/nigeria/1738906-breaking-ncdc-announces-ebola-cases-nigeria/ begge mærket medie. Outbreak News Today har det samme: https://outbreaknewstoday.substack.com/p/nigeria-reports-two-suspected-ebola Nyt punkt 31. oktober, `gap` og `src` opdateret. Trin, `cases` og koordinater står urørt. Taget med uden for rækkens fokus, fordi det kan ændre hændelsen.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.
- `ebola-drc`: ECDC's ebolaside har fortsat 10.274 bekræftede og 4.992 døde med data til 28. oktober. Situationsrapport 168 pr. 29. oktober med 10.351 og 5.026 står allerede på siden. `ebola-nl` (22 dage), `botulisme-dk`, `wnv-eu`, `dengue-eu`, `chik-fr`, `cre-eu`, `salmonella-eu`, `cchf-es`, `malaria-de`, `sindbis-de` og `shamonda-fr`: intet nyt hos RIVM, Statens Serum Institut og ECDC, og ECDC's ugerapport for uge 43 er ikke udkommet.

**Usikkert**
- `h5n1-dk`: 31 dage uden nyt punkt, og kontrollen advarer fra i dag. DK-VET's nyheder kunne hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (siden afviser automatiske opslag), og søgninger gav intet nyere end 1. oktober. Fordi hovedkilden ikke kunne læses, er `live` ladt stå. Se GENNEMGANG.md.
- `ebola-ng`: de to mistænkte tilfælde er kun gengivet af medier. NCDC's egen udmelding står ikke blandt pressemeddelelserne på https://ncdc.gov.ng/news/press, og Legit.ng skriver, at den kom i et opslag på sociale medier. US News' artikel om sagen kunne ikke hentes.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 9b7d406.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `h5n1-dk`, skal `live` sættes til `false`, når DK-VET ikke kan læses.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 31. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21 (nummer 22 gav HTTP 404), WHO WPRO nummer 1066 (udgaver dateret 23. og 30. oktober gav HTTP 404), ECDC uge 42, UKHSA (intet om udbrud efter ugeoversigten 29. oktober), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (31. oktober, et tilfælde af svær influenza hos et barn, almindelig sæson). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste og står på siden), ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste; uge 43 og 44 gav HTTP 404), ECDC's ebolaside (opdateret 30. oktober kl. 16.00, de samme tal som på siden), PAHO's epidemiologiske alarmer og opdateringer (opdateringen om dengue og chikungunya 20. oktober og alarmen om myiasis 16. oktober er fortsat de nyeste), WHO's mpox-situationsrapport (nummer 70 og 71 gav fortsat HTTP 404), en søgning efter WHO AFRO's ugebulletin (ingen nyere fundet), søgninger efter nyt om ebola i Nigeria og Kenya, gul feber i Ghana, klade I-mpox i Californien og skruelarve i Arizona, og https://globus.nicco.dk/konflikter.json (genereret 1. november kl. 03.23 UTC).

**Ændret**
- Ingen hændelser. `DATA_DATO` og `DATA_TID` er sat.

**Nye**
- Ingen.

**Urørt**
- 48 hændelser uden nyt, der kan skrives.
- Rundtur (dage siden seneste punkt): `maesling-am` (10) og `myiasis-am` (16) hos PAHO, `difteri-afro` (16) og `gul-feber-ci` (18) i NaTHNaC og søgningen efter WHO AFRO's bulletin, `mpox` (19) hos WHO og ECDC, `pest-irkutsk` (20) i WHO DON, `dengue-asien` (20) hos WHO SEARO (Sri Lankas side kunne ikke hentes), `h5n1-kh` (23) hos WHO WPRO, `gul-feber-gh` (23) hos Ghanas sundhedsministerium via medier (intet nyere end ministerens briefing 9. oktober) og `salmonella-eu` (23) og `cre-eu` (30) hos ECDC, alle uden nyt. `kolera-ye` (10): intet nyt hos WHO EMRO. `ebola-nl` (22), `h5n1-dk` (31) og `salmonella-dk` blev gennemgået kl. 00.20 i dag og er ikke slået op igen. `difteri-ng` (38) venter på ejeren.

**Usikkert**
- `mpox-mo`: Outbreak News Today skriver 31. oktober, at Stanislaus Countys sundhedsmyndighed har meldt fire tilfælde af klade I-mpox i den seneste uge, to bekræftet som klade I af Californiens sundhedsmyndighed og to under bekræftelse, og at tre af dem ikke har rejst (https://outbreaknewstoday.substack.com/p/california-clade-1-mpox-cases-reported). Myndighedens egen meddelelse er ikke fundet, så intet er skrevet.
- `myiasis-am`: CIDRAP skriver, at skruelarven er nået til Arizona og fundet i en kat i New Mexico. Det er fund i dyr, og hændelsen bygger på PAHO's tal for mennesker. Intet skrevet.
- `ebola-ng`: ingen prøvesvar på de to mistænkte tilfælde i Nordøstnigeria er fundet. ThisDays artikel om to negative mistænkte er fra 26. oktober og handler om tidligere tilfælde. Ingen ændring.
- `ebola-ke`: APO Groups meddelelse om, at 20 kontakter til Kenyas første tilfælde er løsladt fra karantæne, kunne hverken hentes direkte eller med hentningsværktøjet. Ingen ændring.
- `kolera`: NaTHNaC skriver fortsat 1.548 tilfælde og 30 dødsfald i Zambia pr. 27. oktober. Ikke skrevet, fordi Zambias egen opgørelse ikke er hentet.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 1c3b2de.

**Mediesporet**
- Afvist: `BY-UA` (Belarus og Ukraine). Evakuering af beboere fra Olesjky via Belarus: Al Jazeera "Hundreds from Russian-occupied Oleshky land in Belarus en route to Ukraine" https://www.aljazeera.com/news/2026/10/31/hundreds-from-russian-occupied-oleshky-land-in-belarus-en-route-to-ukraine og DR "Tre fly med evakuerede beboere fra Olesjky i Ukraine er ankommet til Belarus" https://www.dr.dk/nyheder/udland/tre-fly-med-evakuerede-beboere-fra-olesjky-i-ukraine-er-ankommet-til-belarus
- Afvist: `DZ-ML` (Algeriet og Mali). Algeriske tropper til Niger og rivaliseringen med Marokko. Mali nævnes kun for droneepisoden i april 2025: Al Jazeera https://www.aljazeera.com/news/2026/10/26/algerias-president-orders-troop-deployment-to-neighbouring-niger BBC https://www.bbc.co.uk/news/articles/cm4g14n1e5wko og Middle East Eye https://www.middleeasteye.net/news/sahel-new-front-rivalry-between-algeria-and-morocco
- Afvist: `GH-US` (Ghana og USA). Drabet på en ghanesisk teenager i New York: Africanews https://www.africanews.com/2026/10/30/ghanaian-teenager-15-shot-dead-near-new-york-school/ og Punch https://punchng.com/trump-promises-visa-police-hunt-ghanaian-teens-killers/
- Intet godkendt.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 31. oktober er fortsat den nyeste og står på siden; dagens er normalt ikke ude endnu), Sri Lankas dagstal (scriptet kunne igen hente siden, se Ændret), WHO SEARO nummer 21 (nummer 22 gav HTTP 404 og ventes 4. november), WHO WPRO nummer 1066 (udgaver dateret 23., 24., 30. og 31. oktober gav HTTP 404), ECDC uge 42, UKHSA (intet om udbrud i Asien eller Mellemøsten), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 31. oktober og 1. november (et tilfælde af svær influenza hos et barn, almindelig sæson, og intet om smitte 1. november). Scriptet kunne fortsat ikke hente DGHS' denguedashboard (HTTP 502). Desuden WHO EMRO's nyheder (intet nyt om hændelserne på siden efter 25. oktober) og søgninger efter DGHS' daglige dengueopgørelse.

**Ændret**
- `dengue-asien`: National Dengue Control Unit, dagsopdatering pr. 30. oktober kl. 24: 106.059 tilfælde og 81 dødsfald i Sri Lanka i 2026. Oktober har hidtil givet 5.339 tilfælde mod 5.230 i hele september. Gampaha 22.215 og Colombo 20.555. Kilde: https://www.dengue.health.gov.lk/wp-content/uploads/2026/10/Daily-Update-2026.-10.-30.pdf Nyt punkt 30. oktober, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. Tallene er læst to gange: i PDF'ens tekstlag og som billede af siden. Adressen er den nyeste på forsiden https://www.dengue.health.gov.lk
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502, så tallet er taget fra DGHS' daglige melding gengivet af medier: 1 nyt dødsfald, i Khulna-divisionen, og 1.633 nye indlagte i døgnet til kl. 8 31. oktober, i alt 419 dødsfald og 135.000 tilfælde i 2026. Kilder: The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/one-dies-dengue-1633-hospitalised-24-hours-4311966 og The Business Standard https://www.tbsnews.net/bangladesh/health/dengue-death-toll-419-one-more-dies-1588696 begge mærket medie. Nyt punkt 31. oktober, nyt punkt i talserien, `cases` og `src` opdateret. Tallene er læst i begge artiklers rå tekst og stemmer overens. 133.367 plus 1.633 giver 135.000, så tallet hænger sammen med punktet 30. oktober.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.

**Usikkert**
- `dengue-bd`: begge medier skriver "1,35,000" tilfælde i alt, et rundt tal. Det er skrevet, som kilderne skriver det, og stemmer med summen af forrige opgørelse og døgnets indlagte. DGHS' egen opgørelse kunne ikke læses, fordi dashboardet gav HTTP 502. Talserien hedder fortsat Indlagte i 2026.
- Libanons sundhedsministerium meldte 30. oktober mistænkte tilfælde af trikinose (fra kød, smitter ikke mellem mennesker) uden antal eller sted, gengivet af Outbreak News Today: https://outbreaknewstoday.substack.com/p/lebanon-officials-issue-statement Ingen hændelse oprettet: tilfældene er ikke bekræftet, der er intet antal, og der er ingen alarm fra WHO.
- Dengue i Ho Chi Minh-byen: 1.785 tilfælde 19. til 25. oktober, 9,7 procent over gennemsnittet for de foregående fire uger, og over 42.500 tilfælde og 11 dødsfald i 2026, ifølge byens myndigheder gengivet af Outbreak News Today: https://outbreaknewstoday.substack.com/p/vietnam-ho-chi-minh-city-reports-dae Ikke skrevet: regntidens almindelige sæson, som myndighederne ikke kalder usædvanlig.
- `difteri-ng` (38 dage) og `h5n1-dk` (31 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Begge venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit e9f7205.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 1. november er ny, se Ændret), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud i Afrika eller Amerika efter ugeoversigten 29. oktober), NaTHNaC, Outbreak News Today (se Ændret), CIDRAP og Hongkongs pressemeddelelser. Scriptet kunne fortsat ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. Desuden WHO AFRO's oversigt over ugebulletiner (uge 41 er fortsat den nyeste), PAHO's epidemiologiske alarmer og opdateringer (opdateringen om dengue og chikungunya 20. oktober er fortsat den nyeste), ECDC's opdateringer om ebola (30. oktober er fortsat den nyeste, med 10.274 bekræftede og 4.992 døde efter data til 28. oktober, ældre end situationsrapport 168 på siden), insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste), Washingtons sundhedsministeriums side om fugleinfluenza, søgninger efter Africa CDC's ugerapport og nyt om ebola i Nigeria og Kenya, og https://globus.nicco.dk/konflikter.json (genereret 1. november kl. 15.23 UTC).

**Ændret**
- `maesling-bd`: DGHS' meddelelse 1. november (døgnet til kl. 8): 230.013 mistænkte og 23.935 bekræftede tilfælde siden 15. marts, 1.149 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 1.353 nye mistænkte, 64 nye bekræftede ifølge oversigtstabellen og 2 dødsfald blandt mistænkte, i Sylhet- og Chattogram-divisionen (Moulvibazar og Khagrachhari). 204.783 indlagte og 196.183 udskrevne. Kilde: https://dghs.gov.bd/pages/press-releases/6ae7606efd9ba07169133c71 med PDF-bilaget https://objectstorage.ap-dcc-gazipur-1.oraclecloud15.com/n/axvjbnqprylg/b/V2Ministry/o/office-dghs/2026/10/5d0218e2-d7d9-48ed-a10f-6fd0f5e519b3.pdf Nyt punkt 1. november, nyt punkt i talserien (dødstallet er de to rækker lagt sammen, 1.254), `cases`, `extra` og `src` opdateret. Tallene er læst to gange: i PDF'ens tekstlag og som billede af siden.
- `h5n1-wa`: Outbreak News Today skriver 1. november, at Yakima Health District i samarbejde med Washingtons sundhedsministerium melder et andet humant tilfælde af fugleinfluenza i Yakima County hos en person udsat for smittet malkekvæg. Patienten er indlagt med alvorlig sygdom og har underliggende sygdomme. Kilde: https://outbreaknewstoday.substack.com/p/h5n1-avian-influenza-2nd-human-case mærket medie. Nyt punkt 1. november, `cases`, `gap` og `src` opdateret. Trin og talserie urørt. Læst to gange uafhængigt med hentningsværktøjet.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.

**Usikkert**
- `maesling-bd`: DGHS' oversigtstabel har 64 nye bekræftede tilfælde i døgnet, mens tabellen over divisioner har 68, og totalen steg fra 23.867 til 23.935, altså 68. Punktet skriver begge tal, som kilden skriver dem.
- `h5n1-wa`: Yakima Health Districts egen meddelelse om det andet tilfælde er ikke fundet ved søgning på yakimacounty.us og doh.wa.gov, og Washingtons sundhedsministeriums side om fugleinfluenza viser fortsat 1 humant tilfælde i 2026. Datoen for udmeldingen og undertypen hos patienten er ikke oplyst. Det står i `gap`. Outbreak News Today nævner 33 smittede malkekvægsbesætninger i Yakima County pr. 29. oktober; tallet er ikke skrevet, fordi WSDA's tabel ikke er læst i denne kørsel.
- ECDC's ebolaside kunne ikke hentes med hentningsværktøjet (tilladelsen udløb); ECDC's side med opdateringer om hændelsen blev læst i stedet.
- `difteri-ng` (38 dage) og `h5n1-dk` (31 dage): kontrollen advarer fortsat om over 30 dage uden nyt punkt. Begge venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 41b09de.

**Mediesporet**
- Afvist: `CA-US` (Canada og USA). Hjemmerøveri i Toronto, told og midtvejsvalg: National Post "Bridle Path home invasion suspect, 23, identified" https://nationalpost.com/news/canada/bridle-path-home-invasion-suspect-23-identified/ og NPR "A Michigan couple hopes Trump's tariffs will pay off" https://www.npr.org/2026/10/27/nx-s1-6015161/michigan-midterm-elections-trump-tariffs-canadian-steel
- Afvist: `AR-BR` (Argentina og Brasilien). Flávio Bolsonaros flugt over Argentina efter valget: Anadolu https://aa.com.tr/en/americas/flavio-bolsonaro-fled-brazil-accompanied-by-former-mossad-agent-report/4107699 og NPR https://www.npr.org/2026/10/27/nx-s1-6019678/bolsonaro-brazil-lula-election-trump
- Intet godkendt.

**Til gennemgang**
- Intet nyt.

## 31. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 30. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud efter ugeoversigten 29. oktober), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet nyt om smitte i Europa). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste; uge 43 og 44 gav HTTP 404), ECDC's ugesider for West Nile, dengue og chikungunya (uge 44 med data til og med 28. oktober, se Ændret), ECDC's ebolaside (opdateret 30. oktober kl. 16.00, de samme tal som på siden), Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 23. oktober, intet nyt) og nyheder, RIVM's ebolaside (intet nyt om `ebola-nl`), Fødevarestyrelsens pressemeddelelser om fugleinfluenza (se Usikkert) og US CDC's side om klade I-mpox (efter kontrollens advarsel, se Ændret). RKI's Epidemiologisches Bulletin 44/2026 blev gennemgået i forrige døgn, og det næste ventes 5. november. Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato. Ingen nye koordinater.

**Ændret**
- `wnv-eu`: ECDC's ugeside for West Nile, uge 44, offentliggjort 29. oktober med data til og med 28. oktober: 2.009 lokalt erhvervede tilfælde i 20 lande og 234 berørte områder, fem nye områder på en uge. Italien 780, Grækenland 463, Frankrig 180, Spanien 149, Rumænien 125, Nederlandene 76 og Nordmakedonien 71. Kilde: https://wnv-weekly.ecdc.europa.eu/ Nyt punkt 28. oktober, nyt punkt i talserien, `place`, `cases`, `extra` og `src` opdateret. Læst to gange i sidens rå tekst.
- `dengue-eu`: ECDC's ugeside for dengue, uge 44, data til og med 28. oktober: Italien 76 lokalt erhvervede tilfælde efter 3 nye og Frankrig 8 efter 1 nyt. Ingen nye klynger. Seks af Italiens syv klynger er aktive, og klyngen i Garbagnate Milanese ved Milano er lukket. I Frankrig er kun klyngen i La Farlède i Var aktiv. Kilde: https://dengue-weekly.ecdc.europa.eu/ Nyt punkt 28. oktober, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. Læst to gange i sidens rå tekst.
- `chik-fr`: ECDC's ugeside for chikungunya, uge 44, data til og med 28. oktober: Frankrig 204 lokalt erhvervede tilfælde efter 22 nye på en uge, fordelt på 29 klynger, hvoraf 19 er aktive. Syv nye klynger: fire i Gironde, én i Var, én i Val-de-Marne og én i Seine-Saint-Denis. Største aktive klynger er Prayssac 36 og Cavalaire-sur-Mer 31 tilfælde, og klyngen i Prignac-et-Marcamps med 30 er lukket. Italien fortsat 1. Kilde: https://chik-weekly.ecdc.europa.eu/ Nyt punkt 28. oktober, `place`, `cases`, `extra` og `src` opdateret. Læst to gange i sidens rå tekst. 182 plus 22 giver 204, så tallene hænger sammen med forrige uge.
- `mpox-mo`: kontrollen advarede om 31 dage uden nyt punkt. US CDC's side om klade I-mpox, opdateret 27. oktober: næsten 130 klade I-tilfælde i mindst 26 delstater og Puerto Rico pr. oktober 2026, og formodet indenlandsk smitte i 15 jurisdiktioner. Kilde: https://www.cdc.gov/monkeypox/outbreaks/2023/index.html Nyt punkt 27. oktober, `place`, `cases`, `note` og `gap` opdateret. Læst to gange uafhængigt med hentningsværktøjet (direkte opslag afvises af US CDC). `live` står.

**Nye**
- Ingen.

**Urørt**
- 43 hændelser uden nyt i kilderne.
- `ebola-drc`: ECDC's ebolaside har fortsat 10.274 bekræftede og 4.992 døde med data til 28. oktober, som på siden. `ebola-ng`: fortsat 62 kontakter pr. 29. oktober. `ebola-ke`: fortsat 9 bekræftede og 2 døde pr. 26. oktober. `ebola-nl`, `salmonella-dk`, `h5n1-dk` og `botulisme-dk`: intet nyt hos RIVM, Statens Serum Institut og DK-VET. `cre-eu`, `salmonella-eu`, `cchf-es`, `malaria-de`, `sindbis-de` og `shamonda-fr`: ingen ny ugerapport fra ECDC.

**Usikkert**
- Fødevarestyrelsen meldte 23. oktober sæsonens første udbrud af højpatogen fugleinfluenza i fjerkræ, 40.000 kalkuner i Bøgelunde i Slagelse Kommune (https://foedevarestyrelsen.dk/nyheder/pressemeddelelser/2026/okt/40000-kalkuner), og 25. oktober 27.000 kalkuner i Stokkemarke på Lolland (https://foedevarestyrelsen.dk/nyheder/pressemeddelelser/2026/okt/27000-kalkuner-lolland). Fødevarestyrelsen kalder det ikke overraskende under efterårstrækket, og truslen fra vilde fugle er fortsat medium. Ikke skrevet: `h5n1-dk` handler om sæler, og forårets fjerkræudbrud står heller ikke på siden. Det er almindelig sæson uden en myndighed, der kalder den usædvanlig.
- ECDC's ugerapport for uge 43 er ikke udkommet, og oversigten viser fortsat uge 42 som den nyeste. ECDC's egne ugesider er udkommet for både uge 43 og 44.
- DK-VET's nyheder https://dkvet.dk/nyheder/ kunne fortsat ikke hentes direkte (forbindelsen blev afbrudt). En søgning gav intet nyere end 1. oktober.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (37 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 2b4b246.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 30. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21 (nummer 22 gav HTTP 404), WHO WPRO nummer 1066 (udgaver dateret 23., 29., 30. og 31. oktober gav HTTP 404), ECDC uge 42, UKHSA (intet nyt om udbrud efter ugeoversigten 29. oktober), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er ny, se Ændret), ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste), WHO AFRO's ugebulletiner (uge 41 er fortsat den nyeste), PAHO's epidemiologiske alarmer og opdateringer (opdateringen om dengue og chikungunya 20. oktober og alarmen om myiasis 16. oktober er fortsat de nyeste), US CDC's mæslingeside (opdateret 30. oktober, se Ændret), GPEI's Polio This Week (opdateret 28. oktober, se Ændret), Floridas ugerapport for uge 42 (se Ændret; uge 43 gav HTTP 404), WHO's mpox-situationsrapport (nummer 70 og 71 gav fortsat HTTP 404), Kenyas sundhedsministerium hos APO Group (intet nyere end 7. oktober), en søgning efter Africa CDC's ugerapport (ingen ny fundet), søgninger efter nyt om gul feber i Ghana og mpox i Sindh i Pakistan, og https://globus.nicco.dk/konflikter.json (genereret 31. oktober kl. 03.23 UTC).

**Ændret**
- `ebola-drc`: situationsrapport 168 pr. 29. oktober, offentliggjort 30. oktober: 10.351 bekræftede tilfælde og 5.026 dødsfald, 77 nye tilfælde (45 i Nordkivu, 28 i Ituri, 3 i Haut-Uélé og 1 i Tshopo) og 34 nye dødsfald, heraf 20 i lokalsamfundet og 14 på behandlingscentre. 1.101 i isolation, 2.788 raske, 84,5 procent af kontakterne fulgt op. Fortsat 67 af 178 sundhedszoner. Kilde: DR Congos sundhedsministerium https://insp.cd/wp-content/uploads/2026/10/final_draft_SitRep_MVEBDB_168_29_10_2026.pdf Nyt punkt i forløbet 30. oktober, `cases`, `extra`, `pts` og `src` opdateret. Tallene er læst to gange: som tekst og som billede af første side. 10.274 plus 77 giver 10.351 og 4.992 plus 34 giver 5.026, så tallene hænger sammen med situationsrapport 167.
- `maesling-us`: US CDC's side, opdateret 30. oktober: 4.852 bekræftede tilfælde i 2026 pr. 29. oktober, heraf 4.834 meldt af 47 jurisdiktioner og 18 hos internationale besøgende, fortsat 43 udbrud, og 96 procent (4.666 af 4.852) hører til et udbrud. Fortsat 3 dødsfald i tabellen. Kilde: https://www.cdc.gov/measles/data-research Nyt punkt 30. oktober, nyt punkt i talserien, `cases` og `extra` opdateret. Læst tre gange uafhængigt med hentningsværktøjet (direkte opslag afvises af US CDC med 403). CIDRAP har samme tal: https://www.cidrap.umn.edu/measles/us-measles-cases-top-4800-disease-surges-multiple-states
- `dengue-fl`: Floridas ugerapport uge 42 (18. til 24. oktober): 485 lokalt erhvervede tilfælde i 12 counties, 60 nye på en uge. Hillsborough 385, Pinellas 67, Miami-Dade 9, Orange 9, Pasco 4, Citrus 3, Manatee 2 og Seminole 2 (ny), og ét hver i Brevard, Broward, Palm Beach og Polk. Kilde: https://www.floridahealth.gov/wp-content/uploads/2026/10/fl-arbovirus-report-w42-2026.pdf Nyt punkt 24. oktober, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. Læst to gange: i PDF'ens tekstlag og som billede af første side. Countytallene giver tilsammen 485.
- `polio`: GPEI's Polio This Week pr. 28. oktober: et nyt tilfælde af vild poliovirus type 1 i Sindh i Pakistan, i alt 7 i 2026. DR Congo 84 tilfælde af vaccineafledt type 2 efter syv nye. Vaccineafledt type 3: Nigeria 15 efter et nyt i Zamfara og Niger 2 efter et nyt i Diffa. Somalia fortsat 6 tilfælde af type 2 og en ny positiv miljøprøve i Banadir. Kilde: https://polioeradication.org/about-polio/polio-this-week/ Nyt punkt 28. oktober, nyt sted Diffa i Niger, `cases` og `extra` opdateret. Læst i sidens rå tekst. Afghanistan er ikke nævnt i ugens opdatering og står fortsat med 42 pr. 21. oktober.

**Nye**
- Ingen. Se Usikkert om mpox i Sindh i Pakistan.

**Urørt**
- 43 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `myiasis-am` (15), `difteri-afro` (15), `gul-feber-ci` (17), `mpox` (18), `pest-irkutsk` (19), `dengue-asien` (19), `h5n1-kh` (22), `gul-feber-gh` (22), `salmonella-eu` (22), `cre-eu` (29) og `chik-am` (11) er slået op i hovedkilden eller de samlede kilder uden nyt, der kan skrives. `ebola-nl` (21), `h5n1-dk` (30) og `salmonella-dk` (30) blev gennemgået kl. 00.20 i dag hos RIVM, DK-VET og Statens Serum Institut uden nyt og er ikke slået op igen. `difteri-ng` (37) venter på ejeren.
- `ebola-ke`: fortsat 9 bekræftede og 2 døde pr. 26. oktober. `ebola-ng`: fortsat 62 kontakter pr. 29. oktober ifølge ECDC.

**Usikkert**
- Mpox i Sindh i Pakistan: Outbreak News Today skriver 28. oktober, at Sindhs sundhedsmyndighed har 98 tilfælde i provinsen, og at tidligere i måneden var der meldt 95 bekræftede tilfælde og 11 dødsfald, med tilfælde i Karachi uden rejsehistorie (https://outbreaknewstoday.substack.com/p/pakistan-nearly-100-mpox-cases-in). Arab News skriver 24. oktober 98 tilfælde og 12 dødsfald "according to official data" uden at nævne myndigheden (https://arabnews.pk/pakistan/infant-dies-of-mpox-in-pakistans-sindh-taking-2027-tally-to-12-3005137). Ingen hændelse oprettet: sundhedsmyndighedens egen opgørelse er ikke fundet, dødstallene er uenige, og kladen er ikke oplyst. Se GENNEMGANG.md.
- `maesling-us`: CIDRAP skriver 30. oktober, at Pennsylvania har 1.426 tilfælde efter 88 nye på en uge, og henviser til delstatens side, som ikke kunne læses (siden indlæses dynamisk). Pennsylvania står fortsat med 1.317 pr. 21. oktober i `extra`.
- `dengue-fl`: Outbreak News Today skriver 30. oktober om 60 nye lokale tilfælde, hvilket svarer til ugerapport uge 42. Ugerapport uge 43 var ikke udkommet.
- `gul-feber-gh`: NaTHNaC skriver fortsat 121 tilfælde, heraf 19 bekræftede, og 3 dødsfald pr. 19. oktober. Ikke skrevet, fordi Ghanas egen opgørelse ikke er fundet.
- `h5n1-dk` og `salmonella-dk`: 30 dage uden nyt punkt. Kontrollen advarer fra i morgen. Er Statens Serum Institut og DK-VET fortsat tavse ved kl. 00.20-kørslen, sættes `live` til `false` efter reglen.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne hverken hentes af scriptet eller med hentningsværktøjet (siden afviser automatiske opslag). Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (37 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 258263c.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (83 mistanker og 8 bekræftede). Intet godkendt eller afvist.

**Til gennemgang**
- Nyt i GENNEMGANG.md: mpox i Sindh i Pakistan, bør det have sin egen hændelse.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 30. oktober er fortsat den nyeste og står på siden; dagens er normalt ikke ude endnu), WHO SEARO nummer 21 (næste udgave ventes 4. november), WHO WPRO nummer 1066 (udgaver dateret 23., 24., 30. og 31. oktober gav HTTP 404), ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 30. og 31. oktober (et tilfælde af svær influenza hos et barn, almindelig sæson). Desuden WHO EMRO's nyheder (siden viste kun ældre poster ved hentning, og en søgning gav intet nyt om hændelserne på siden), en søgning efter kolera i Yemen (intet nyere end WHO EMRO pr. 13. oktober, som på siden) og søgninger efter dengue i Bangladesh og Sri Lanka.

**Ændret**
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502, så tallet er taget fra DGHS' daglige melding gengivet af medier: 133.367 indlagte og 418 dødsfald i 2026 efter 3 nye dødsfald, alle i Dhaka-divisionen, og 1.262 nye indlagte i døgnet til kl. 8 30. oktober. Kilder: The Daily Star https://www.thedailystar.net/news/healthcare/disease/news/3-die-dengue-1262-hospitalised-24-hours-4311326 og bdnews24 https://bdnews24.com/bangladesh/hob4giud0u, begge mærket medie. The Business Standard har de samme tal: https://www.tbsnews.net/bangladesh/health/dengue-claims-3-more-lives-24hrs-toll-hits-418-1587816 Nyt punkt 30. oktober, nyt punkt i talserien, `cases` og `src` opdateret. Tallene er læst i alle tre artikler og stemmer overens.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.

**Usikkert**
- `dengue-bd`: tallene for 26. til 29. oktober mangler, fordi dashboardet har været nede. bdnews24 skriver, at bulletinen dækker "Wednesday morning and Thursday morning", mens The Daily Star og The Business Standard skriver døgnet til kl. 8 30. oktober, som er en fredag. Tallene er ens i alle tre, og punktet er dateret 30. oktober efter de to sidste.
- `dengue-asien`: Sri Lankas side kunne hverken hentes af scriptet eller med hentningsværktøjet (siden afviser automatiske opslag), og søgningen gav ingen nyere opgørelse. Tallet står urørt pr. 12. oktober.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit cefc9c3.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 31. oktober er ny, se Ændret), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud i Afrika eller Amerika), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. insp.cd's medieliste (situationsrapport 168 pr. 29. oktober er fortsat den nyeste og står på siden), WHO AFRO's oversigt over ugebulletiner (uge 41 er fortsat den nyeste), PAHO's epidemiologiske alarmer og opdateringer (opdateringen om dengue og chikungunya 20. oktober er fortsat den nyeste), en søgning efter Africa CDC's ugerapport (ingen ny fundet), Venezuelas sundhedsministeriums epidemiologiske bulletiner for uge 40 og 41 (se Nye) og https://globus.nicco.dk/konflikter.json (genereret 31. oktober kl. 15.23 UTC).

**Ændret**
- `maesling-bd`: DGHS' meddelelse 31. oktober: 228.660 mistænkte og 23.867 bekræftede tilfælde siden 15. marts, 1.147 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 987 nye mistænkte tilfælde, 97 nye bekræftede og 1 dødsfald blandt mistænkte, i Dhaka-divisionen og Dhaka distrikt. 203.528 indlagt og 195.088 udskrevet. Kilde: https://dghs.gov.bd/pages/press-releases/6ae312d1693754e6a6907ba3 Nyt punkt i forløbet og i talserien (dødstallet i grafen er de to rækker lagt sammen, som `extra` forklarer), `cases`, `extra` og `src` opdateret. Tallene er læst to gange: i PDF'ens tekstlag og som billede af første side, og de stemmer med 30. oktober plus døgnets nye.

**Nye**
- `gul-feber-ve`: gul feber i Venezuela, trin udbrud. Venezuelas sundhedsministeriums epidemiologiske bulletin for uge 41, offentliggjort 30. oktober: 2 nye bekræftede tilfælde i ugen, 14 bekræftede tilfælde og 6 dødsfald i 2026 i Barinas (4), Aragua (3), La Guaira (3), Monagas (2), Delta Amacuro (1) og Lara (1), og 52 udbrud blandt aber. Kilde: https://mpps.gob.ve/wp-content/uploads/2026/10/Boletin-Epidemiologico-SEM-41.pdf Bulletinen for uge 40, offentliggjort 23. oktober, havde 12 tilfælde og 4 dødsfald: https://mpps.gob.ve/wp-content/uploads/2026/10/Boletin-Epidemiologico-SEM-40.pdf PAHO's alarm 13. marts har 6 tilfælde og 1 dødsfald i Venezuela i uge 1 til 7 og 32 tilfælde og 19 dødsfald i 2025: https://www.paho.org/sites/default/files/2026/03/2026-march-13-phe-epidemiological-alert-yellow-fever-final.pdf Tallene i uge 41 er læst i PDF'ens tekstlag og som billede af siden, og ugegrafens søjler giver også 14. Kl. 05.20-kørslen 30. oktober lod hændelsen være, fordi en myndighedsopgørelse ikke kunne findes. Den er nu fundet.

**Urørt**
- 46 hændelser uden nyt i kilderne.
- `ebola-drc`: ingen ny situationsrapport efter nummer 168. `ebola-ng` og `ebola-ke`: intet nyt. `maesling-us`: US CDC's ugetal pr. 29. oktober står allerede på siden. `myiasis-am`, `maesling-am` og `chik-am`: ingen nye udgivelser fra PAHO. `gul-feber-gh`, `gul-feber-ci`, `difteri-afro` og `kolera`: ingen ny ugebulletin fra WHO AFRO.

**Usikkert**
- `gul-feber-ve`: bulletinerne angiver kun ugenummeret, ikke datoerne for ugen. Punkterne i forløbet og talserien er derfor dateret efter offentliggørelsen (23. og 30. oktober). Koordinaterne er delstaternes hovedstæder (Barinas, Maracay, La Guaira, Maturín, Tucupita og Barquisimeto), fordi bulletinen ikke oplyser kommunerne.
- `gul-feber-gh`: NaTHNaC skriver fortsat 121 tilfælde, heraf 19 bekræftede, og 3 dødsfald pr. 19. oktober. Ikke skrevet, fordi Ghanas egen opgørelse ikke er fundet.
- `kolera`: NaTHNaC skriver 1.548 tilfælde, heraf 227 bekræftede, og 30 dødsfald i Zambia pr. 27. oktober. Ikke skrevet, fordi Zambias egen opgørelse ikke er hentet.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (37 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- En søgning efter angreb mellem Israel og Qatar gav en side fra Iraqi News dateret 8. oktober 2026 om israelske angreb på Hamas-ledere i Qatar. Den ligger uden for vinduet på 7 dage, og ingen af stregens artikler nævner angreb, så parret er afvist. Siden er ikke læst.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 8c55900.

**Mediesporet**
- Afvist: `IL-QA` (Israel og Qatar). Stregens artikler handler om valget i Israel og andet, fx France 24 "Israeli election: 'Netanyahu did not win, he lost dramatically,' former PM Barak says" https://www.france24.com/en/tv-shows/t%C3%AAte-%C3%A0-t%C3%AAte/20261030-israeli-election-netanyahu-did-not-win-he-lost-dramatically-former-pm-barak-says Al Jazeera https://www.aljazeera.com/news/2026/10/28/balad-leader-blasts-racist-exclusion-of-arab-parties-in-israel og Al-Monitor https://www.al-monitor.com/originals/2026/10/saudi-arabias-kbs-top-turkish-and-pakistani-officials-hold-rare-meeting-iran-what Ingen beskriver angreb mellem Israel og Qatar i vinduet.
- Afvist: `CU-US` (Cuba og USA). Diplomatisk strid og sanktioner: The Wall Street Journal "U.S. Expels Cuban Diplomat After Extraordinary U.N. Verbal Clash" https://www.wsj.com/world/u-s-expels-cuban-diplomat-after-extraordinary-u-n-verbal-clash-e32b0516 Al Jazeera https://www.aljazeera.com/news/2026/10/28/un-votes-to-condemn-embargo-of-cuba-despite-us-lobbying-push og The Guardian https://www.theguardian.com/us-news/2026/oct/23/marco-rubio-cuba-trump Intet godkendt.

**Til gennemgang**
- Intet nyt.

## 30. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 29. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet nyt om udbrud efter ugeoversigten for uge 43, som kl. 17.20-kørslen gennemgik), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet nyt om smitte i Europa). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste; uge 43 og 44 gav HTTP 404), ECDC's ebolaside (opdateret 29. oktober kl. 16.00, se Ændret), RKI's Epidemiologisches Bulletin 44/2026 af 29. oktober (se Ændret), Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 23. oktober, intet nyt), RIVM's ebolaside (intet nyt om `ebola-nl`) og en søgning efter nyt fra DK-VET (intet nyt fundet). Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato, kun den kendte om `difteri-ng` (36 dage). Ingen nye koordinater.

**Ændret**
- `shamonda-fr`: nyt punkt 29. oktober efter RKI's Epidemiologisches Bulletin 44/2026, som gengiver Eurosurveillance: patienten var en stærkt immunsvækket person på 60 til 70 år, fik neurologiske symptomer 23. september og døde to uger senere af svær hjernebetændelse. SHAV-EU1 blev påvist i rygmarvsvæske og isoleret fra væv fra hjernen og rygmarven, og tidlige blodprøver viser smitte allerede 83 dage før de neurologiske symptomer. Mest sandsynlig smittevej er mitter i personens landlige bopælsområde i Rhône-Alpes. Ingen andre humane tilfælde kendt. Kilde: https://www.rki.de/DE/Aktuelles/Publikationen/Epidemiologisches-Bulletin/2026/44_26.pdf?__blob=publicationFile `gap` og `src` opdateret: alder og område er nu oplyst. Læst i PDF'ens tekstlag.
- `ebola-ng`: nyt punkt 29. oktober: ECDC skriver, at 62 kontakter var identificeret og under opfølgning pr. 27. oktober, og at tre af centrets eksperter har været udsendt til Nigeria siden 26. oktober. Kilde: https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda Læst i sidens rå tekst. `cases` er uændret.

**Nye**
- Ingen.

**Urørt**
- 45 hændelser uden nyt i kilderne.
- `ebola-drc`: ECDC's ebolaside har fortsat 10.193 bekræftede og 4.960 døde pr. 28. oktober, som på siden. `ebola-ke`: fortsat 9 bekræftede og 2 døde pr. 26. oktober. `ebola-nl` og `salmonella-dk`: intet nyt hos RIVM og Statens Serum Institut. `wnv-eu`, `dengue-eu`, `chik-fr`, `cre-eu`, `salmonella-eu`, `cchf-es`, `malaria-de` og `sindbis-de`: ingen ny ugerapport fra ECDC.

**Usikkert**
- `ebola-ng`: ECDC's 62 kontakter pr. 27. oktober er flere end de 54 pr. 26. oktober, som ECDC selv skrev dagen før. ECDC forklarer ikke stigningen. Tallet står i forløbet med kilden, `cases` og `extra` er ikke ændret.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 00.20 fredag.
- DK-VET's nyheder https://dkvet.dk/nyheder/ kunne fortsat ikke hentes direkte (ingen forbindelse).
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (36 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 5f95f23.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 29. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet nyt om udbrud efter ugeoversigten for uge 43), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet nyt om smitte). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. insp.cd's medieliste (situationsrapport 166 pr. 27. oktober er fortsat den nyeste og står på siden), ECDC's ebolaside (opdateret 29. oktober kl. 16.00, de samme tal som på siden), WHO AFRO's ugebulletiner (uge 41 er fortsat den nyeste), US CDC's mæslingeside (fortsat opdateret 23. oktober med tal pr. 22. oktober, som på siden), US CDC's side om cyclosporiasis (se Ændret), WHO's mpox-situationsrapport (nummer 70 og 71 gav HTTP 404), PAHO's dokumenter om gul feber (alarmen 13. marts er den nyeste), Statens Serum Instituts liste over aktuelle sygdomsudbrud og nyheder (se Ændret), Floridas ugerapport (uge 42 gav HTTP 404), https://globus.nicco.dk/konflikter.json (genereret 30. oktober kl. 03.23 UTC) og søgninger efter nyt om gul feber i Ghana, Elfenbenskysten og Venezuela, fugleinfluenza i Cambodja, pest i Irkutsk, mæslinger i Pennsylvania, klade I-mpox i USA og skrueflue i USA.

**Ændret**
- `cyclospora-us`: US CDC's side, opdateret 23. oktober: 20.996 laboratoriebekræftede tilfælde smittet i USA i 49 stater plus Washington DC, 1.161 indlagte og 2 dødsfald med sygdomsdebut i sæsonen 1. maj til 31. august. Siden opdateres ikke længere ugentligt, fordi antallet af smittede er faldet markant. Kilde: https://www.cdc.gov/cyclosporiasis/cases/index.html Nyt punkt 23. oktober, nyt punkt i talserien, `cases`, `extra` og `src` opdateret. Tallene er læst to gange uafhængigt med hentningsværktøjet (direkte opslag afvises af US CDC).
- `wnv-eu`: nyt punkt 29. oktober: Statens Serum Institut skriver, at der fortsat ikke er påvist lokal smitte med vestnilvirus hos mennesker i Danmark, og nævner antistofferne hos fire heste i prøver fra efteråret 2025. Kilde: https://www.ssi.dk/aktuelt/nyheder/2026/vestnilfeber-spreder-sig-laengere-nordpaa-i-europa-ssi-foelger-udviklingen `extra` og `src` opdateret. Læst i sidens rå tekst.

**Nye**
- Ingen. NaTHNaC melder 29. oktober 12 bekræftede tilfælde af gul feber og 4 dødsfald i Venezuela i 2026 pr. 10. oktober i delstaterne Aragua, Barinas, Delta Amacuro, La Guaira, Lara og Monagas. Ikke oprettet, fordi hverken Venezuelas sundhedsministerium eller PAHO har en opgørelse, der kunne findes. PAHO's seneste alarm om gul feber i Amerika er fra 13. marts.

**Urørt**
- 45 hændelser uden nyt i kilderne.
- Rundtur (dage siden seneste punkt): `myiasis-am` (14), `difteri-afro` (14), `mpox` (17), `pest-irkutsk` (18), `dengue-asien` (18), `h5n1-kh` (21), `gul-feber-gh` (21), `salmonella-eu` (21), `gul-feber-ci` (16), `dengue-fl` (13), `chik-am` (10), `cre-eu` (28) og `mpox-mo` (30) er slået op i hovedkilden eller de samlede kilder uden nyt, der kan skrives. `ebola-nl` (20), `h5n1-dk` (29) og `salmonella-dk` (29) blev gennemgået kl. 00.20 i dag hos RIVM, DK-VET og Statens Serum Institut uden nyt og er ikke slået op igen. `difteri-ng` (36) venter på ejeren. WHO WPRO nummer 1066 melder intet nyt humant H5N1-tilfælde i Cambodja. Skrueflue er fundet hos dyr i Arizona og hos en kat i New Mexico ifølge CIDRAP, men ingen nye tilfælde hos mennesker, så `myiasis-am` er urørt.

**Usikkert**
- `maesling-us`: Outbreak News Today gengiver 28. oktober Pennsylvanias sundhedsmyndighed med 1.398 tilfælde i 44 counties, 265 indlagte og 5 dødsfald. Myndighedens egen meddelelse er ikke fundet, så Pennsylvania står fortsat med 1.317 pr. 21. oktober.
- `mpox-mo`: US CDC's side om klade I-mpox kunne ikke hentes med hentningsværktøjet (adressen blev afvist og tilladelsen ikke givet i kørslen), og direkte opslag afvises af US CDC. Hændelsen har 30 dage uden nyt punkt og får kontrollens advarsel fra i morgen.
- `gul-feber-gh`: NaTHNaC skriver fortsat 121 tilfælde, heraf 19 bekræftede, og 3 dødsfald pr. 19. oktober. Ikke skrevet, fordi Ghanas egen opgørelse ikke er fundet.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes direkte (ingen forbindelse). Tallene står urørt.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 05.20 fredag.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (36 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 12c94cd.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (89 mistanker og 8 bekræftede). Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 29. oktober er fortsat den nyeste og står på siden; dagens er normalt ikke ude endnu), WHO SEARO nummer 21 (næste udgave ventes 4. november), WHO WPRO nummer 1066 (udgaver dateret 22., 23., 24., 29. og 30. oktober gav HTTP 404), ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 29. og 30. oktober. Desuden WHO EMRO's nyheder (en samlet oversigt over nødsituationer i regionen uden nye tal for hændelserne på siden), ECDC's månedlige MERS-opdatering 19. oktober (8 tilfælde og 1 dødsfald i Saudi-Arabien i 2026, som på siden) og søgninger efter mpox i Hongkong og dengue i Bangladesh og Sri Lanka. Ikke taget med: CHP gengiver 30. oktober Guangdongs sundhedsmyndighed med 1.753 tilfælde af chikungunya i Guangdong i 2026 pr. september, heraf 1.014 i september, og 586 tilfælde af dengue (https://www.info.gov.hk/gia/general/202610/30/P2026103000488.htm). Det er sæsonen for en kendt sygdom, og ingen myndighed kalder den usædvanlig. Usikkert: DGHS' denguedashboard gav fortsat HTTP 502, og søgningen gav kun mediegengivelser fra 2025, så `dengue-bd` står urørt pr. 25. oktober. Sri Lankas side kunne fortsat ikke hentes (ingen forbindelse), så `dengue-asien` står urørt pr. 12. oktober. Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen; kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit cfbe431. 47 hændelser urørt. Til gennemgang: intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 30. oktober er ny, se Ændret), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud i Afrika eller Amerika), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. insp.cd's medieliste (situationsrapport 167 pr. 28. oktober er ny, se Ændret), ECDC's ebolaside (opdateret 30. oktober kl. 16.00), WHO AFRO's ugebulletiner (uge 41 er fortsat den nyeste), PAHO's epidemiologiske alarmer og opdateringer (opdateringen om dengue og chikungunya 20. oktober og alarmen om myiasis 16. oktober er fortsat de nyeste), US CDC's mæslingeside (fortsat opdateret 23. oktober med 4.588 tilfælde pr. 22. oktober, som på siden), en søgning efter Africa CDC's ugerapport (ingen ny fundet) og https://globus.nicco.dk/konflikter.json (genereret 30. oktober kl. 16.23 UTC).

**Ændret**
- `maesling-bd`: DGHS' meddelelse 30. oktober: 227.673 mistænkte og 23.770 bekræftede tilfælde siden 15. marts, 1.146 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 1.316 nye mistænkte tilfælde, 75 nye bekræftede og 2 dødsfald blandt mistænkte, 1 hver i Sylhet- og Khulna-divisionen, i distrikterne Habiganj og Kushtia. 202.639 indlagt og 194.399 udskrevet. Kilde: https://dghs.gov.bd/pages/press-releases/6ae312925f8380a72a5d52a4 Nyt punkt i forløbet og i talserien (dødstallet i grafen er de to rækker lagt sammen, som `extra` forklarer), `cases`, `extra` og `src` opdateret. Tallene er læst to gange: i PDF'ens tekstlag og som billede af første side.
- `ebola-drc`: situationsrapport 167 pr. 28. oktober, offentliggjort 29. oktober: 10.274 bekræftede tilfælde og 4.992 dødsfald, 78 nye tilfælde (40 i Ituri, 30 i Nordkivu, 6 i Haut-Uélé og 2 i Tshopo) og 32 nye dødsfald, heraf 18 i lokalsamfundet og 14 på behandlingscentre. 1.052 i isolation, 2.766 raske, 87,2 procent af kontakterne fulgt op. 67 af 178 sundhedszoner. Kilde: DR Congos sundhedsministerium https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_167_28_10_2026_VF.pdf ECDC's ebolaside har de samme tal med data til 28. oktober. Nyt punkt i forløbet 29. oktober, `cases`, `extra`, `pts` og `src` opdateret. Tallene er læst to gange: som tekst og som billede af første side.

**Nye**
- Ingen.

**Urørt**
- 45 hændelser uden nyt i kilderne.
- `ebola-ng`: ECDC skriver fortsat 62 kontakter, nu pr. 29. oktober, og at patienten er evakueret til Schweiz, som allerede står på siden. `ebola-ke`: fortsat 9 bekræftede og 2 døde pr. 26. oktober. `maesling-us`, `maesling-am`, `chik-am` og `myiasis-am`: ingen nye udgivelser fra US CDC og PAHO. `gul-feber-gh`, `gul-feber-ci`, `difteri-afro` og `kolera`: ingen ny ugebulletin fra WHO AFRO.

**Usikkert**
- `ebola-drc`: situationsrapport 167 skriver, at ingen nye sundhedszoner er ramt på døgnet, men har 67 zoner mod 66 i situationsrapport 166, og Nord-Ubangi står med 6 tilfælde mod 3 uden nye tilfælde på døgnet. Det samlede tal er derfor 3 højere end situationsrapport 166 plus de 78 nye. Rapporten forklarer det ikke. Tallene står, som rapporten skriver dem, og forskellen er nævnt i `extra`.
- NaTHNaC melder dengue i Peru, Colombia og Tchad og kolera i Zambia. Ikke oprettet: dengue er sæson for en kendt sygdom uden en myndighed, der kalder den usædvanlig, og koleraen i Zambia hører under `kolera`, hvor Zambias egen opgørelse ikke er hentet i denne kørsel.
- `maesling-us`: Outbreak News Today skriver om stigende tal i Minnesota og Ohio. US CDC's samlede tal er ikke opdateret, så hændelsen står urørt.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (36 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Al Jazeeras artikel om parret IR-QA kunne ikke hentes med hentningsværktøjet (tilladelsen blev ikke givet i kørslen). Afgørelsen bygger på artiklernes overskrifter og søgeresultater.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 218ca42.

**Mediesporet**
- Afvist: IR-QA (Iran og Qatar). Stregens artikler handler om Qatars mægling mellem Iran og USA og om skibsfarten i Hormuzstrædet, fx Al Jazeera "Qatari officials in Iran in bid to revive ceasefire deal with US" https://www.aljazeera.com/news/2026/10/30/qatari-officials-in-iran-in-bid-to-revive-ceasefire-deal-with-us Financial Times "Qatari mediators return to Tehran in last-ditch effort to broker interim deal" https://www.ft.com/content/293a8f46-dd7d-4d63-a974-150ecafe7e4c og CBS News "Trump predicts Iran war will end soon as Qatar pushes for a deal" https://www.cbsnews.com/live-updates/iran-war-us-trump-diplomacy-threat-resume-attacks/ Ingen beskriver angreb mellem Iran og Qatar i vinduet. Intet godkendt.

**Til gennemgang**
- Intet nyt.

## 29. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 28. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet nyt efter mpox-tilfældet 28. oktober). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste; uge 43 og 44 gav HTTP 404), ECDC's ugesider for West Nile, dengue og chikungunya (uge 43 med data til og med 21. oktober, se Ændret), ECDC's ebolaside (opdateret 28. oktober kl. 16.00, de samme tal som på siden), UKHSA's ugeoversigt over udbrud under overvågning (uge 42 er fortsat den nyeste), Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 23. oktober, intet nyt) og salmonellasiden (senest redigeret 1. oktober, 33 tilfælde som på siden), RIVM's ebolaside (senest ændret 12. oktober, intet nyt om `ebola-nl`). DK-VET's nyheder kunne ikke hentes direkte. RKI's Epidemiologisches Bulletin for 29. oktober var ikke ude kl. 00.20. Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato, kun den kendte om `difteri-ng` (35 dage). Koordinaterne for de to nye steder er tjekket mod lande og byer i samme hændelser.

**Ændret**
- `wnv-eu`: ECDC's ugeside for West Nile, uge 43, offentliggjort 23. oktober med data til og med 21. oktober: 1.965 lokalt erhvervede tilfælde i 20 lande og 229 berørte områder, syv nye områder på en uge. Italien 770, Grækenland 457, Frankrig 173, Spanien 145, Rumænien 125 og Nordmakedonien 71. Slovakiet er kommet til med 1 tilfælde. Kilde: https://wnv-weekly.ecdc.europa.eu/ Nyt punkt 21. oktober, nyt punkt i talserien, nyt sted Slovakiet, `place`, `cases`, `extra` og `src` opdateret. Siden er ikke opdateret siden 14. oktober, fordi ECDC's ugerapport for uge 43 ikke er udkommet, men ECDC's egne ugesider er. Læst to gange i sidens rå tekst.
- `dengue-eu`: ECDC's ugeside for dengue, uge 43, data til og med 21. oktober: Italien 73 lokalt erhvervede tilfælde i syv klynger, heraf seks aktive, og Frankrig 7 i fem klynger efter en ny, aktiv klynge i La Farlède i Var. Kilde: https://dengue-weekly.ecdc.europa.eu/ Nyt punkt 21. oktober, nyt punkt i talserien, nyt sted La Farlède, `cases`, `extra` og `src` opdateret. Læst to gange i sidens rå tekst.
- `chik-fr`: ECDC's ugeside for chikungunya, uge 43, data til og med 21. oktober: Frankrig 182 lokalt erhvervede tilfælde efter 20 nye på en uge, fordelt på 22 klynger, hvoraf 15 er aktive, og en ny klynge i Saint-Jean-Pied-de-Port i Pyrénées-Atlantiques. Prayssac 36 og Prignac-et-Marcamps 30 tilfælde. Italien fortsat 1. Kilde: https://chik-weekly.ecdc.europa.eu/ Nyt punkt 21. oktober, `place`, `cases`, `extra` og `src` opdateret. Læst to gange i sidens rå tekst.

**Nye**
- Ingen.

**Urørt**
- 44 hændelser uden nyt i kilderne.
- `ebola-nl`: intet nyt hos RIVM, lukkes efter planen 21. november. `salmonella-dk`: intet nyt hos Statens Serum Institut. `h5n1-dk` og `botulisme-dk`: intet nyt fundet. `cre-eu`, `salmonella-eu`, `cchf-es`, `malaria-de`, `sindbis-de` og `shamonda-fr`: ingen ny ugerapport fra ECDC.

**Usikkert**
- `chik-fr`: ECDC skriver 182 tilfælde efter 20 nye siden sidste uge, hvilket giver 162 pr. 14. oktober, mens ugerapporten for uge 42 og punktet 14. oktober har 163. Det gamle punkt er ikke rettet, se Til gennemgang.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 00.20 torsdag (HTTP 404, oversigten viser uge 42).
- DK-VET's nyheder https://dkvet.dk/nyheder/ kunne ikke hentes direkte (ingen forbindelse).
- `gul-feber-gh`: NaTHNaC skriver 28. oktober 121 tilfælde, heraf 19 bekræftede, og 3 dødsfald i Upper West Region pr. 19. oktober. Ikke skrevet i denne kørsel, fordi Ghanas egen opgørelse ikke er fundet, og hændelsen hører til kl. 05.20- eller 17.20-kørslen.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (35 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit f95ab8c.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `chik-fr`: ECDC's tal pr. 14. oktober ser ud til at være rettet fra 163 til 162.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 28. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud; ugeoversigten kommer torsdag), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte 29. oktober). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. ECDC's ugerapport for uge 43 og 44 (HTTP 404), ECDC's ebolaside (opdateret 28. oktober kl. 16.00, de samme tal som på siden), insp.cd's medieliste (situationsrapport 166 pr. 27. oktober er ny, se Ændret), US CDC's mæslingeside (fortsat opdateret 23. oktober med tal pr. 22. oktober), GPEI's Polio This Week (pr. 21. oktober, som på siden), WHO's mpox-situationsrapport (nummer 70 og 71 gav HTTP 404), CIDRAP om fugleinfluenza i fjerkræ i USA (se Ændret), https://globus.nicco.dk/konflikter.json (genereret 29. oktober kl. 03.23 UTC) og søgninger efter nyt om gul feber i Ghana, mpox i Sindh og dengue i Sri Lanka.

**Ændret**
- `ebola-drc`: situationsrapport 166 pr. 27. oktober, offentliggjort 28. oktober: 10.193 bekræftede tilfælde og 4.960 dødsfald, 52 nye tilfælde (31 i Ituri, 16 i Nordkivu, 3 i Tshopo og 2 i Haut-Uélé) og 32 nye dødsfald, heraf 20 i lokalsamfundet og 12 på behandlingscentre. 2.749 raske, 85,4 procent af kontakterne fulgt op. Ingen nye sundhedszoner. Kilde: DR Congos sundhedsministerium https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_166_27_10_2026_VF.pdf Nyt punkt i forløbet 28. oktober, `cases`, `extra`, `pts` og `src` opdateret. Tallene er læst to gange: som tekst og som billede af første side, og tallene pr. provins stemmer med de nye tilfælde lagt til situationsrapport 165.
- `h5n1-us`: nyt punkt 28. oktober: 29 fund af H5N1 i fjerkræ på 30 dage, 11 kommercielle og 18 baggårdsflokke, og 1,32 millioner berørte fugle efter USDA APHIS' seneste opdatering. Største udbrud i oktober er en æglæggerfarm med 934.600 høns i Clinton County i Illinois, og store kalkunbesætninger er ramt i Roseau County i Minnesota, Barron County i Wisconsin og Dickey County i North Dakota. Kilde: CIDRAP, medie https://www.cidrap.umn.edu/avian-influenza-bird-flu/avian-flu-activity-increases-midwestern-west-coast-poultry (offentliggjort 28. oktober ifølge sidens tidsstempel). `cases`, `extra`, `nodes` (Clinton County og Roseau County) og `src` opdateret. Talserien er ikke udvidet, fordi den gælder Midtvesten, og CIDRAP's tal gælder hele USA. Læst i sidens rå tekst.

**Nye**
- Ingen. Outbreak News Today skriver 28. oktober om næsten 100 mpox-tilfælde i Sindh i Pakistan. Ikke oprettet, fordi Sindhs eller Pakistans egen opgørelse ikke er fundet, og mpox i Pakistan hører under den globale hændelse `mpox`.

**Urørt**
- 45 hændelser uden nyt i kilderne.
- Rundtur: `gul-feber-gh` (20 dage), `mpox` (16) og `dengue-asien` (17) er slået op uden nyt, der kan skrives. `difteri-ng` (35), `mpox-mo` (29), `h5n1-dk` og `salmonella-dk` (28), `cre-eu` (27), `cyclospora-us` (24), `h5n1-kh` og `salmonella-eu` (20), `ebola-nl` (19), `pest-irkutsk` (17), `myiasis-am` og `difteri-afro` (13 dage siden seneste punkt) er ikke slået op på ny i denne kørsel. De europæiske og danske blev gennemgået kl. 00.20 i dag og de øvrige kl. 05.20 i går uden nyt. WHO WPRO's oversigt nummer 1066 melder intet nyt humant H5N1-tilfælde i Cambodja.
- `gul-feber-gh`: NaTHNaC skriver fortsat 121 tilfælde, heraf 19 bekræftede, og 3 dødsfald pr. 19. oktober. Ikke skrevet, fordi Ghanas egen opgørelse ikke er fundet. De nyeste fundne udmeldinger fra Ghanas sundhedsminister er fra 9. oktober.

**Usikkert**
- `ebola-drc`: tallet for patienter i isolation i situationsrapport 166 er delvis dækket af et ikon i PDF'en (tekstlaget viser "9 36"). Det er ikke skrevet.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes (forbindelsen blev afbrudt). Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (35 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 05.20 torsdag.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 9ffeb60.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json. Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 29. oktober er ny, se Ændret), WHO SEARO nummer 21 (næste udgave ventes 4. november), WHO WPRO nummer 1066 (udgaver dateret 22., 23. og 24. oktober gav fortsat HTTP 404), ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 29. oktober (et tilfælde af alvorlig influenza hos et barn, almindelig sæson, ikke taget med; mpox-tilfældet 28. oktober står allerede på siden). WHO EMRO's nyheder (intet nyt om udbrud; de nyeste handler om overvågning, polio, mangel på brændstof og medicin i Taiz i Yemen og beredskab mod ebola). Søgninger efter Bangladeshs og Sri Lankas denguetal.

**Ændret**
- `maesling-bd`: nyt punkt 29. oktober: 226.357 mistænkte og 23.695 bekræftede tilfælde, 1.144 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 1.251 nye mistænkte tilfælde, 64 nye bekræftede og 7 dødsfald blandt mistænkte, heraf 4 i Dhaka-divisionen og 1 hver i Chattogram-, Barishal- og Khulna-divisionen, flest i Dhaka-distriktet med 3. 201.468 indlagt og 193.301 udskrevet siden 15. marts. Kilde: DGHS https://dghs.gov.bd/pages/press-releases/6ae312715703c40cec848299 `cases`, `extra`, `pts` og `src` opdateret. Grafens dødstal er de to rækker lagt sammen (1.249), som reglen siger. Tallene er læst to gange i PDF-bilaget: som tekst og som billede af siden. Meddelelsen var usædvanligt allerede ude kl. 11.20.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.

**Usikkert**
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502 i scriptet og ved direkte opslag. Søgningen fandt ingen mediegengivelse af DGHS' dagstal efter 25. oktober, der kunne læses. Tallene står urørt pr. 25. oktober.
- `dengue-asien`: Sri Lankas side kunne hverken hentes af scriptet, direkte (forbindelsen blev nulstillet) eller med hentningsværktøjet (tilladelsen til adressen blev ikke givet i kørslen). Seneste tal på siden er pr. 12. oktober.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit cc77cd5.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 29. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet nyt om smitte). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. UKHSA's ugeoversigt over udbrud under overvågning, uge 43, offentliggjort 29. oktober: https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026/outbreaks-under-monitoring-week-43-week-ending-25-october-2026 (ebola, CCHF i Afghanistan og Mauretanien og Shamonda-virus i Frankrig; intet nyere end det, der står på siden). insp.cd's medieliste (situationsrapport 166 pr. 27. oktober er fortsat den nyeste og står på siden), ECDC's ebolaside (fortsat pr. 28. oktober, de samme tal som på siden), US CDC's mæslingeside (fortsat opdateret 23. oktober med tal pr. 22. oktober, som står på siden), PAHO's epidemiologiske alarmer og opdateringer (opdateringen om dengue og chikungunya 20. oktober og alarmen om myiasis 16. oktober er fortsat de nyeste og står på siden), Africa CDC's ugentlige rapport (udgaven 19. oktober er fortsat den nyeste), WHO AFRO's ugebulletiner (intet nyere end uge 41 fundet), en søgning efter nyt om ebola i Kenya (intet nyere end 26. oktober) og https://globus.nicco.dk/konflikter.json (genereret 29. oktober kl. 15.23 UTC).

**Ændret**
- Ingen hændelser. Kun `DATA_DATO` og `DATA_TID`.

**Nye**
- Ingen. UKHSA nævner et bekræftet dødeligt tilfælde af CCHF i Trarza i Mauretanien i ugen til 11. oktober efter Africa CDC, det andet i landet i 2026. Ikke oprettet, fordi enkelte tilfælde af CCHF i Mauretanien er kendt sæson, og ingen myndighed kalder det usædvanligt.

**Urørt**
- 47 hændelser uden nyt i kilderne.

**Usikkert**
- `gul-feber-gh`: NaTHNaC skriver fortsat 121 tilfælde, heraf 19 bekræftede, og 3 dødsfald pr. 19. oktober. Ikke skrevet, fordi Ghanas egen opgørelse ikke er fundet.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 5c167df.

**Mediesporet**
- Godkendt: `SV>HT` (militær støtte fra El Salvador til Haiti). El Salvador har sendt soldater til Haiti, ifølge BBC over 2.000, for at finde fire salvadoranske medlemmer af den FN-støttede Gang Suppression Force, som bander holder som gidsler. Kilder: BBC https://www.bbc.com/news/articles/ck0e075n79j5o og El País https://english.elpais.com/international/2026-10-26/bukele-sends-elite-troops-to-haiti-after-four-salvadoran-soldiers-disappear.html Konfliktparret `HT-SV` er fortsat afvist fra 22. oktober, fordi kampene står mellem soldaterne og bander, ikke mellem landenes styrker.
- Afvist: `JO-LB` (Jordan og Libanon). Artiklerne handler om det uafklarede valg i Israel, og landene er kun nævnt. Kilder: The Express Tribune https://tribune.com.pk/story/2637546/netanyahu-set-to-remain-caretaker-after-inconclusive-israeli-election Arab News https://www.arabnews.com/middle-east/netanyahu-set-to-remain-caretaker-after-inconclusive-israeli-election-3008786 og The Irish Times https://www.irishtimes.com/world/middle-east/2026/10/28/israel-election-netanyahu-set-to-remain-caretaker-prime-minister-after-inconclusive-vote/

**Til gennemgang**
- Intet nyt.

## 28. oktober 2026

### Kl. 00.20, Europa og Danmark: intet nyt
Kildescriptet (WHO DON 622 23. oktober er fortsat den nyeste, ECDC uge 42, UKHSA uden ny ugeoversigt, NaTHNaC, Outbreak News Today, CIDRAP og Hongkong; DGHS' denguedashboard HTTP 502 og Sri Lankas side kunne ikke hentes), ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste, uge 43 gav HTTP 404), ECDC's ebolaside (opdateret 27. oktober kl. 16.30, de samme tal for DR Congo, Kenya og Nigeria som på siden), Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 23. oktober, intet nyt), RIVM's ebolaside (intet nyt om `ebola-nl`) og en søgning efter nyt fra DK-VET (intet nyere end sælerne; nyhedssiden kunne hverken hentes direkte eller med hentningsværktøjet). RKI's næste Epidemiologisches Bulletin kommer 29. oktober og UKHSA's ugeoversigt torsdag. Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato, kun den kendte om `difteri-ng` (34 dage), som venter på ejeren i GENNEMGANG.md.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 27. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud; ugeoversigten kommer torsdag), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste; uge 43 gav HTTP 404), ECDC's ebolaside (senest opdateret 27. oktober kl. 16.30, de samme tal som på siden), insp.cd's medieliste (situationsrapport 164 pr. 25. oktober er fortsat den nyeste og står på siden), WHO's mpox-situationsrapport (nummer 70 gav HTTP 404, 69 er den nyeste), Floridas ugerapport (uge 42 gav HTTP 404), WHO AFRO's ugebulletin uge 41, Kenyas sundhedsministerium hos APO Group (intet nyere), WSDA's side om H5N1 i malkekvæg, https://globus.nicco.dk/konflikter.json (genereret 28. oktober kl. 03.23 UTC) og søgninger efter nyt om gul feber i Ghana og Elfenbenskysten, miltbrand i Zambia, Alongshan-virus i Kina, fugleinfluenza i Cambodja og hos fjerkræ i USA, pest i Irkutsk, cyclospora i USA og skrueflue i USA.

**Ændret**
- `h5n1-wa`: WSDA's tabel over bekræftede malkekvægsbesætninger i Washington viser i Yakima County 2 bekræftet 8. oktober, 1 15. oktober, 5 16. oktober, 1 21. oktober og 17 23. oktober, og i Benton County 1 23. oktober. Kilde: https://agr.wa.gov/departments/animals-livestock-and-pets/avian-health/avian-influenza/hpai-(h5n1)-in-cattle-producer-resources CIDRAP opgør 27. oktober 27 besætninger mod 9 en uge tidligere, alle undtagen én i Yakima County: https://www.cidrap.umn.edu/ebola/quick-takes-ebola-cases-top-10000-new-world-screwworm-texas-new-mexico-more-avian-flu Nye punkter 23. og 27. oktober, `cases`, `extra`, `gap` og `src` opdateret. Tallet 27 står med CIDRAP som kilde, fordi WSDA ikke selv skriver et samlet tal. Forrige kørsels tvivl om Yakima Health Districts tabel er dermed afklaret: tabellen stemmer med WSDA's. Trin og alvor er uændret. Læst i sidernes rå tekst.

**Nye**
- `gul-feber-ci`: gul feber i Elfenbenskysten, trin udbrud. WHO AFRO's ugebulletin uge 41 opgør 14 bekræftede tilfælde (7 PCR-positive og 7 PRNT-positive) og 2 dødsfald i otte sundhedsdistrikter i uge 1 til 34, pr. 6. september: https://iris.who.int/bitstreams/41f85b00-a89e-4d52-9c69-9e3b8f96a164/download Regeringen oplyste på ministerrådsmødet 14. oktober 23 tilfælde og 11 dødsfald i regionen Bounkani, gengivet af Koaci: https://www.koaci.com/article/2026/10/14/cote-divoire/sante/cote-divoire-epidemie-de-fievre-jaune-11-morts-dans-le-bounkani-le-gouvernement-appelle-a-la-vaccination-plus-de-400-000-doses-de-vaccins-disponibles_201605.html og MesVaccins.net: https://www.mesvaccins.net/web/news/24501 NaTHNaC skriver det samme pr. 14. oktober og en igangværende nødvaccination. Tallene er læst i WHO AFRO's PDF som tekst og i artiklernes rå tekst.

**Urørt**
- 45 hændelser uden nyt i kilderne.
- Rundtur, slået op uden nyt: `difteri-ng` 34 dage, `anthrax-zm` 30, `altnv-cn` 30, `mpox-mo` 28, `h5n1-dk` 27, `salmonella-dk` 27, `cre-eu` 26, `cyclospora-us` 23, `h5n1-us` 20, `h5n1-kh` 19, `salmonella-eu` 19, `gul-feber-gh` 19, `ebola-nl` 18, `pest-irkutsk` 16, `dengue-asien` 16, `mpox` 15, `wnv-eu`, `dengue-eu` og `chik-fr` 14, `myiasis-am`, `difteri-afro` og `mpox-hk` 12, `dengue-fl` 11 dage siden seneste punkt.
- `gul-feber-gh`: NaTHNaC skriver 43 mistænkte tilfælde, heraf 3 bekræftede dødsfald, pr. 11. oktober, uden at nævne kilden. Ikke skrevet, fordi Ghanas egen opgørelse ikke er fundet.
- `myiasis-am`: CIDRAP skriver 27. oktober, at fundene af skrueflue i dyr i New Mexico og Texas stiger, 15 i oktober. Hændelsen handler om tilfælde hos mennesker efter PAHO's alarm, og USDA's side kunne ikke hentes (forbindelsen blev afvist), så intet er skrevet.

**Usikkert**
- `gul-feber-ci`: regeringens 23 tilfælde og 11 dødsfald er gengivet af medier, og det oplyses ikke, hvor mange der er laboratoriebekræftet. Sundhedsministeriets egen meddelelse er ikke fundet. Står i `gap`.
- `h5n1-wa`: WSDA's side med tabellen har ingen dato for seneste opdatering.
- `anthrax-zm` og `altnv-cn` har i dag 30 dage uden nyt punkt, og søgninger gav intet nyt. `live` er ladt stå i denne kørsel. Næste kørsel bør sætte `live` til `false` efter reglen, hvis kilderne fortsat er tavse.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Tallene står urørt.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 05.20 onsdag.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (34 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 686a6bb.

**Mediesporet**
- Afvist: `JO-SY` (Jordan og Syrien). Artiklerne handler om Jordans luftangreb 26. oktober mod væbnede grupper i Daraa-provinsen som gengæld for angrebet på en kirke i Karak, om Syriens protest og om lukningen af grænseovergangen ved Nassib. Ingen artikel beskriver kampe mellem Jordans og Syriens styrker. Kilder: The Guardian via AP https://www.theguardian.com/world/2026/oct/26/jordan-attacks-militants-syria-retaliation-for-last-week-church-attack Naharnet via AFP https://naharnet.com/stories/en/323374-syria-condemns-deadly-jordan-airstrikes-as-unacceptable-violation og Al-Monitor https://www.al-monitor.com/originals/2026/10/syria-condemns-deadly-jordan-strikes-unacceptable-violation
- Intet godkendt.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 28. oktober er ny, se Ændret), WHO SEARO nummer 21 (næste udgave ventes 4. november), WHO WPRO nummer 1066 (udgaver dateret 22., 23. og 24. oktober gav HTTP 404), ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 28. oktober (kun et svar i lovgivende råd om influenza). WHO EMRO's nyheder (de nyeste fundne er 14. og 6. oktober og har intet nyere om kolera i Yemen end det, der står på siden) og en søgning efter nyt om ALTNV i Kina (intet nyere end slutningen af september).

**Ændret**
- `maesling-bd`: nyt punkt 28. oktober: 225.106 mistænkte og 23.631 bekræftede tilfælde, 1.137 dødsfald blandt mistænkte og 105 blandt bekræftede tilfælde. Det seneste døgn 1.322 nye mistænkte tilfælde, 90 nye bekræftede og 2 dødsfald blandt mistænkte, 1 hver i Dhaka- og Sylhet-divisionen, i distrikterne Dhaka og Sunamganj. 200.319 indlagt og 192.178 udskrevet siden 15. marts. Kilde: DGHS https://dghs.gov.bd/pages/press-releases/6ae1c71c5f8380a72a5cda10 `cases`, `extra`, `pts` og `src` opdateret. Grafens dødstal er de to rækker lagt sammen (1.242), som reglen siger. Tallene er læst to gange i PDF-bilaget: som tekst og som billede af siden. Kildescriptet fandt ikke tabellen med dødsfald, fordi PDF'ens tekstlag skriver 105 med et bengalsk ciffer til sidst, men billedet viser 105.
- `altnv-cn`: `live` er sat til `false`. Seneste punkt er 28. september, 30 dage siden, og søgninger i denne og de to forrige kørsler fandt intet nyt fra forskerne eller de kinesiske myndigheder. Samme fremgangsmåde som for `cchf-ir` 20. oktober. Ingen andre felter er ændret.

**Nye**
- Ingen.

**Urørt**
- 45 hændelser uden nyt i kilderne.

**Usikkert**
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502 i scriptet og ved direkte opslag. Dhaka Tribunes artikler med DGHS' dagstal kunne hverken hentes direkte eller med hentningsværktøjet. Tallene står urørt pr. 25. oktober.
- `dengue-asien`: Sri Lankas side kunne hverken hentes af scriptet, direkte (forbindelsen blev nulstillet) eller med hentningsværktøjet (siden afviser maskinel læsning). Seneste tal på siden er pr. 12. oktober.
- `anthrax-zm` har i dag 30 dage uden nyt punkt. Hændelsen hører til kl. 17.20-kørslen (Afrika), som bør søge efter nyt og ellers sætte `live` til `false`.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (34 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- WHO WPRO's oversigt over fugleinfluenza for 23. oktober er ikke fundet på den faste adresseform. Nummer 1066 er fortsat den nyeste.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 3a9f1e2.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 28. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 28. oktober (et nyt mpox-tilfælde, se Ændret). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. insp.cd's medieliste (situationsrapport 165 pr. 26. oktober er ny), ECDC's ebolaside (opdateret 28. oktober kl. 16.00), WHO AFRO's oversigt over ugebulletiner (uge 41 er fortsat den nyeste), PAHO (opdateringen om dengue og chikungunya 20. oktober og mæslingerapport 14 er fortsat de nyeste og står på siden), en søgning efter Africa CDC's ugentlige rapport (intet nyt fundet), US CDC's mæslingeside (fortsat opdateret 23. oktober med tal pr. 22. oktober, som står på siden), https://globus.nicco.dk/konflikter.json (genereret 28. oktober kl. 15.23 UTC) og søgninger efter nyt om miltbrand og kolera i Zambia.

**Ændret**
- `ebola-drc`: situationsrapport 165 pr. 26. oktober, offentliggjort 27. oktober: 10.141 bekræftede tilfælde og 4.928 dødsfald, 81 nye tilfælde (36 i Ituri, 36 i Nordkivu, 6 i Haut-Uélé og 3 i Tshopo) og 41 nye dødsfald, heraf 28 i lokalsamfundet. 999 patienter i isolation, 2.708 raske. Ingen nye sundhedszoner. Kilde: DR Congos sundhedsministerium https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_165_26_10_2026.pdf ECDC's ebolaside har de samme tal. Nyt punkt i forløbet 27. oktober, `cases`, `extra`, `pts` og `src` opdateret. Tallene er læst to gange: som tekst og som billede af første side, og tallene pr. provins stemmer med de nye tilfælde lagt til situationsrapport 164.
- `ebola-ng`: nyt punkt 28. oktober: ECDC bekræfter evakueringen af patienten og en nær kontakt til Schweiz 26. oktober og skriver, at 54 kontakter var opsporet og under opfølgning pr. 26. oktober. Kilde: ECDC https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda Tilføjet i `src`. `cases` er uændret.
- `kolera`: nyt punkt 27. oktober: Zambia har 1.548 tilfælde, heraf 227 bekræftede, og 30 dødsfald i 18 distrikter i seks provinser pr. 27. oktober, flest i Lusaka og Chibombo. Kilde: NaTHNaC, sekundær https://travelhealthpro.org.uk/outbreaks Læst i NaTHNaC's egen tekst.
- `anthrax-zm`: `live` er sat til `false`. Seneste punkt er 28. september, 30 dage siden, og søgninger i denne og tidligere kørsler fandt intet nyt fra Zambias myndigheder. Samme fremgangsmåde som for `altnv-cn` i kørslen kl. 11.20. Ingen andre felter er ændret.
- `mpox-hk`: nyt punkt 28. oktober: CHP melder et bekræftet tilfælde hos en 41-årig mand med seksuel kontakt med høj risiko i og uden for Hongkong; smittekilden undersøges. Siden 2022 117 tilfælde, 91 lokale, 25 importerede og 1 under undersøgelse. Kilde: https://www.info.gov.hk/gia/general/202610/28/P2026102800707.htm `extra` og `src` opdateret. `cases` er uændret, fordi meddelelsen ikke oplyser årets samlede tal. Læst i sidens rå tekst.

**Nye**
- Ingen. NaTHNaC melder 27. oktober 4.004 mistænkte tilfælde af dengue i Tchad, heraf 311 bekræftede, og 11 dødsfald pr. 21. oktober. Ikke oprettet, fordi ingen myndighed kalder sæsonen usædvanlig, og Tchads egen opgørelse ikke er fundet.

**Urørt**
- 42 hændelser uden nyt i kilderne.
- `maesling-us`: US CDC's side var kl. 17.30 dansk tid fortsat opdateret 23. oktober. NaTHNaC's 4.588 pr. 23. oktober er det tal, der står på siden.
- `ebola-ke`: ECDC skriver pr. 26. oktober fortsat 9 bekræftede tilfælde og 2 dødsfald, som på siden.

**Usikkert**
- `kolera`: Zambias tal bygger fortsat på NaTHNaC. Zambias sundhedsministerium eller ZNPHI er ikke fundet, og Lusaka Times kunne ikke hentes.
- `ebola-ng`: ECDC skriver 54 kontakter pr. 26. oktober, mens AP gengav sundhedsministerens 52 samme dag. Begge står i forløbet med hver sin kilde.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Tallene står urørt.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (34 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 85764e1.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json. Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

## 27. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud; ugeoversigten kommer torsdag), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (legionærsyge, enkelttilfælde). Scriptet kunne ikke hente DGHS' mæslingemeddelelse 26. oktober (HTTP 500), DGHS' denguedashboard (HTTP 502), Sri Lankas side og NaTHNaC (HTTP 307). ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste), ECDC's ebolaside (senest opdateret 26. oktober kl. 16.30), Statens Serum Instituts liste over aktuelle sygdomsudbrud (fortsat salmonellaudbruddet og ebola, intet nyt), RIVM's side med aktuel information om ebola (nyeste opdatering 21. oktober, intet nyt om `ebola-nl`) og en søgning efter nyt fra DK-VET (intet nyere end sælerne, som står på siden). RKI's næste Epidemiologisches Bulletin kommer 29. oktober. Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato, så vagtplanens opgave med tre sådanne hændelser havde intet at rette. Koordinaterne for de 13 europæiske hændelser er set igennem uden fejl.

**Ændret**
- `ebola-ke`: nyt punkt 26. oktober: ECDC opgør 9 bekræftede tilfælde, heraf 2 dødsfald, pr. 25. oktober, alle knyttet til det første tilfælde. Det seneste tilfælde blev meldt 20. oktober og det andet dødsfald 23. oktober. Kilde: ECDC's ebolaside https://www.ecdc.europa.eu/en/ebola-outbreak-democratic-republic-congo-and-uganda Det andet dødsfald er dermed bekræftet af en myndighed og ikke kun af medier. `extra` og `gap` opdateret, og ECDC's ebolaside tilføjet i `src`. `cases` er uændret, fordi ministeriets opgørelse pr. 26. oktober er nyere. Læst i sidens rå tekst.

**Nye**
- Ingen.

**Urørt**
- 45 hændelser uden nyt i kilderne.
- `wnv-eu`, `dengue-eu`, `chik-fr`, `cre-eu`, `salmonella-eu`, `cchf-es`, `malaria-de`, `sindbis-de` og `shamonda-fr`: ingen ny ugerapport fra ECDC. `ebola-nl`: intet nyt hos RIVM, lukkes efter planen 21. november. `h5n1-dk`, `salmonella-dk` og `botulisme-dk`: intet nyt fra Statens Serum Institut, og DK-VET kunne ikke læses, se Usikkert.

**Usikkert**
- `ebola-drc`: ECDC's ebolaside skriver 9 964 bekræftede tilfælde og 4 851 dødsfald pr. 24. oktober. DR Congos situationsrapport 163, som ECDC bygger på, skriver 4 841 dødsfald i både teksten og tabellerne (læst igen i PDF'en i denne kørsel). Tallet på siden står urørt, fordi ministeriets egen rapport er den oprindelige kilde. Tallet hos ECDC kan være en tastefejl.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 00.20 tirsdag. PDF'en gav HTTP 404, og oversigten viser uge 42 som den nyeste.
- DK-VET's nyheder https://dkvet.dk/nyheder/ kunne hverken hentes direkte (forbindelsen blev afbrudt tre gange) eller med hentningsværktøjet (siden afviser maskinel læsning). En søgning på dkvet.dk gav intet nyere end det, der står på siden.
- `maesling-bd`: DGHS' meddelelse 26. oktober (https://dghs.gov.bd/pages/press-releases/6adf3b37df49aeae52c3ed9d) gav HTTP 500 ved to opslag. Tallene står urørt pr. 25. oktober.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (33 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 4097643.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 26. oktober, se Usikkert), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud; ugeoversigten kommer torsdag), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (legionærsyge, enkelttilfælde). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502), Sri Lankas side og NaTHNaC (HTTP 307). ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste; uge 43 gav HTTP 404), ECDC's ebolaside (senest opdateret 26. oktober kl. 16.30, intet nyt ud over det, der står på siden), insp.cd's medieliste (situationsrapport 163 pr. 24. oktober er fortsat den nyeste og står på siden), WHO's mpox-situationsrapport (nummer 69 er fortsat den nyeste), PAHO (opdateringen om dengue og chikungunya 20. oktober, mæslingerapport 13 og alarmen om myiasis 16. oktober er de nyeste og står på siden; mæslingerapport 14 gav HTTP 404), WHO AFRO og Africa CDC (ingen nyere ugebulletin eller ugerapport fundet), Floridas ugerapport (uge 42 er ikke udkommet), Statens Serum Instituts liste over aktuelle sygdomsudbrud (fortsat salmonellaudbruddet og ebola), https://globus.nicco.dk/konflikter.json (genereret 27. oktober kl. 03.23 UTC), Yakima Health Districts side om fugleinfluenza, WSDA's nyheder og søgninger efter nyt om ebola i Kenya, Nigeria og DR Congo, gul feber i Ghana, miltbrand i Zambia, pest i Irkutsk, fugleinfluenza i Cambodja og Washington, mpox i Hongkong og klade I-mpox i USA og Mexico.

**Ændret**
- `h5n1-wa`: nyt punkt 26. oktober: Washingtons landbrugsministerium WSDA melder H5N1 i en malkekvægsbesætning i Benton County, første fund uden for Yakima County, fundet ved rutineovervågning og bekræftet af NVSL. Besætningen er i karantæne. Kilde: https://agr.wa.gov/about-wsda/news-and-media-relations/news-releases?article=47441 `cases` og `gap` opdateret, kilden tilføjet i `src`. Trin og alvor er uændret. Læst i sidens rå tekst.

**Nye**
- Ingen.

**Urørt**
- 45 hændelser uden nyt i kilderne.
- Rundtur, slået op uden nyt: `difteri-ng` 33 dage, `anthrax-zm` 29, `altnv-cn` 29, `mpox-mo` 27, `h5n1-dk` 26, `salmonella-dk` 26, `cre-eu` 25, `maesling-am` 24, `cyclospora-us` 22, `h5n1-us` 19, `h5n1-kh` 18, `salmonella-eu` 18, `gul-feber-gh` 18, `ebola-nl` 17, `pest-irkutsk` 15, `dengue-asien` 15, `mpox` 14, `wnv-eu`, `dengue-eu` og `chik-fr` 13, `myiasis-am`, `difteri-afro` og `mpox-hk` 11, `dengue-fl` 10 dage siden seneste punkt.

**Usikkert**
- `h5n1-wa`: Yakima Health Districts side https://www.yakimacounty.us/3226/Avian-Influenza-Bird-Flu (opdateret 26. oktober) har en tabel med smittede malkekvægsbesætninger i Yakima County: 2 bekræftet 8. oktober, 1 15. oktober, 5 16. oktober, 1 21. oktober og 17 23. oktober. Capital Press skriver 26. oktober, at USDA siden 8. oktober har bekræftet otte besætninger i Yakima County: https://capitalpress.com/2026/10/26/bird-flu-in-diary-cattle-spreads-to-second-washington-county/ Det er uklart, om tabellens 17 er nye besætninger, så antallet er ikke skrevet på siden. Næste kørsel bør se efter en opgørelse fra WSDA eller USDA.
- `maesling-bd`: DGHS' meddelelse 26. oktober (https://dghs.gov.bd/pages/press-releases/6adf3b37df49aeae52c3ed9d) havde kl. 05.22 fortsat hverken tekst eller PDF-bilag. Tallene står urørt pr. 25. oktober.
- `dengue-asien`: Sri Lankas side kunne hverken hentes af scriptet eller med hentningsværktøjet. Seneste tal på siden er pr. 12. oktober.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 05.20 tirsdag.
- `ebola-drc`: ECDC's ebolaside skriver fortsat 4 851 dødsfald, mens situationsrapport 163 skriver 4 841. Tallet på siden står urørt, se kørslen kl. 00.20.
- DK-VET's nyheder https://dkvet.dk/nyheder/ kunne ikke hentes direkte (forbindelsen blev afbrudt). En søgning gav intet nyt.
- `difteri-ng`: kontrollen advarer fortsat om 33 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 80d2b46.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json. Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelserne 26. og 27. oktober, se Ændret), WHO SEARO nummer 21 (næste udgave ventes 4. november), WHO WPRO nummer 1066 (nummer 1067 med datoerne 21. til 24. oktober gav HTTP 404), ECDC uge 42, UKHSA (intet om udbrud), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 26. og 27. oktober (kun legionærsyge, enkelttilfælde). WHO EMRO's nyheder (intet nyt udbrud; meddelelserne om kolera i Yemen står på siden) og en søgning efter nye tilfælde af fugleinfluenza hos mennesker i Asien uden nyt fund.

**Ændret**
- `maesling-bd`: to nye punkter. 26. oktober: 222.552 mistænkte og 23.478 bekræftede tilfælde, 1.129 dødsfald blandt mistænkte og 104 blandt bekræftede, DGHS: https://dghs.gov.bd/pages/press-releases/6adf3b37df49aeae52c3ed9d 27. oktober: 223.784 mistænkte og 23.541 bekræftede tilfælde, 1.135 dødsfald blandt mistænkte og 105 blandt bekræftede, tallet for dødsfald blandt bekræftede tilfælde har stået på 104 i alle punkter fra 11. til 26. oktober, DGHS: https://dghs.gov.bd/pages/press-releases/6ae063d5011ef1fa8e274eeb `cases`, `extra` (dødsfald, indlagte og udskrevne), `pts` og `src` opdateret. Grafens dødstal er de to rækker lagt sammen (1.233 og 1.240), som reglen siger. Tallene er læst to gange i PDF-bilagene: som tekst og som billede af siden.

**Nye**
- Ingen.

**Urørt**
- 45 hændelser uden nyt i kilderne.

**Usikkert**
- `dengue-bd`: DGHS' denguedashboard gav HTTP 502 både i scriptet og ved direkte opslag. Hentningsværktøjet kunne ikke bruges, fordi adressen ikke var givet af en søgning og tilladelsen ikke kunne gives i en planlagt kørsel. Tallene står urørt.
- `dengue-asien`: Sri Lankas side kunne hverken hentes af scriptet eller direkte (forbindelsen blev afbrudt), og hentningsværktøjet afviste adressen af samme grund. Seneste tal på siden er pr. 12. oktober.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet ved kørslen.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit bb31755.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, intet nyt siden forrige kørsel), DGHS' mæslinger (meddelelsen 27. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (legionærsyge, enkelttilfælde). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502), Sri Lankas side og NaTHNaC (HTTP 307). insp.cd's medieliste (situationsrapport 164 pr. 25. oktober er ny), PAHO's side om mæslinger (situationsrapport 14 22. oktober er ny), WHO AFRO's oversigt over ugebulletiner (uge 41 er fortsat den nyeste), ECDC's nyheder, FN's nyhedstjeneste om ebola i Kenya og DR Congo, https://globus.nicco.dk/konflikter.json (genereret 27. oktober kl. 16.23 UTC) og søgninger efter nyt om ebola i Kenya og Nigeria, fra Africa CDC og fra PAHO. US CDC's mæslingetal opdateres om onsdagen, og tallet pr. 22. oktober står på siden.

**Ændret**
- `ebola-drc`: situationsrapport 164 pr. 25. oktober, offentliggjort 26. oktober: 10.060 bekræftede tilfælde og 4.887 dødsfald, 96 nye tilfælde (58 i Nordkivu, 32 i Ituri og 6 i Tshopo) og 46 nye dødsfald, heraf 40 i lokalsamfundet. Ingen nye sundhedszoner. Kilde: DR Congos sundhedsministerium https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_164_25_10_2026.pdf Nyt punkt i forløbet 26. oktober, `cases`, `extra`, `pts` og `src` opdateret. Tallene er læst to gange: som tekst og som billede af første side, og tallene pr. provins stemmer med de nye tilfælde lagt til situationsrapport 163.
- `maesling-am`: PAHO's regionale situationsrapport 14, udgivet 22. oktober: 56.753 bekræftede tilfælde og 81 dødsfald i 17 lande og territorier fra 4. januar til 17. oktober. Guatemala 34.535 tilfælde og 53 dødsfald, Mexico 13.691 og 23. Kilde: https://www.paho.org/sites/default/files/2026/10/paho-measles-sitrep14.pdf Nyt punkt i forløbet 22. oktober, `cases`, `extra`, `pts` og `src` opdateret. Læst to gange: som tekst og som billede af første side.
- `ebola-ng`: nyt punkt 27. oktober: ECDC sender i denne uge et hold eksperter til Nigeria, som rådgiver EU-delegationen i Abuja, og de nigerianske myndigheder er tilbudt støtte. Kilde: ECDC https://www.ecdc.europa.eu/en/news-events/ecdc-deploy-experts-ebola-cases-emerge-kenya-and-nigeria Tilføjet i `src`. `cases` er uændret.

**Nye**
- Ingen.

**Urørt**
- 43 hændelser uden nyt i kilderne.
- `ebola-ke`: FN's nyhedstjeneste gengiver 27. oktober WHO med 9 bekræftede tilfælde og 2 dødsfald, de samme tal som på siden: https://news.un.org/en/story/2026/10/1168676 Intet nyt ud over det.

**Usikkert**
- `ebola-drc`: første side i situationsrapport 164 har intet tal for patienter i isolation, så det er ikke skrevet.
- `dengue-bd`: DGHS' denguedashboard gav fortsat HTTP 502. Tallene står urørt.
- `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Seneste tal på siden er pr. 12. oktober.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt (33 dage). Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 9934b9c.

**Mediesporet**
- Afvist: `SD-SS` (Sudan og Sydsudan). Artiklerne handler om droneangrebet 19. oktober på Amiet-markedet i Abyei, som Sydsudan tilskriver Sudans hær uden at fremlægge beviser, mens en sudanesisk officer siger, at målet var brændstof til RSF, og FN ikke nævner ophavet. Angreb på civile med ophav, der ikke er uafhængigt bekræftet, afvises efter ejerens afgørelse 13. oktober. Kilder: Al Jazeera https://www.aljazeera.com/news/2026/10/21/drone-attack-in-disputed-sudan-south-sudan-border-region-kills-at-least-153 Deutsche Welle https://www.dw.com/en/sudan-drone-strike-kills-around-150-in-abyei-market/a-79716587 og Reuters via The Globe and Mail https://www.theglobeandmail.com/world/article-abyei-south-sudan-drone-market/
- Intet godkendt.

**Til gennemgang**
- Intet nyt.

## 26. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 25. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (ugeoversigten 22. oktober for uge 42 er læst af tidligere kørsler), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. ECDC's oversigt over ugerapporter (uge 42 er fortsat den nyeste) og ebolaside (Kenya pr. 22. oktober og DR Congo pr. 21. oktober, de samme som på siden), Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 23. oktober, fortsat salmonellaudbruddet og ebola) og salmonellasiden (senest redigeret 1. oktober, 33 tilfælde, som på siden), DK-VET's nyheder (intet nyt efter dværgbændelorm hos ræve), RIVM's ebolaside (nyeste opdatering 21. oktober, intet nyt om `ebola-nl`) og søgninger efter nyt fra ECDC og Statens Serum Institut uden fund. RKI's næste Epidemiologisches Bulletin kommer 29. oktober. Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato, så vagtplanens opgave med tre sådanne hændelser havde intet at rette. Koordinaterne for de europæiske hændelser er set igennem uden fejl.

**Ændret**
- Ingen hændelser. Kun `DATA_DATO` og `DATA_TID`.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.
- `wnv-eu`, `dengue-eu`, `chik-fr`, `cre-eu`, `salmonella-eu`, `malaria-de`, `sindbis-de` og `shamonda-fr`: ingen ny ugerapport fra ECDC. `ebola-nl`: intet nyt hos RIVM, lukkes efter planen 21. november. `h5n1-dk`, `salmonella-dk` og `botulisme-dk`: intet nyt fra DK-VET og Statens Serum Institut.

**Usikkert**
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 00.20 mandag. PDF'en gav HTTP 404, og oversigten viser uge 42 som den nyeste.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit f6030f7.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 25. oktober er fortsat den nyeste og står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (ugeoversigten 22. oktober for uge 42 er læst af tidligere kørsler), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502), Sri Lankas side og NaTHNaC (HTTP 307). ECDC's ugerapport for uge 43 (PDF'en gav HTTP 404), insp.cd's medieliste (rapporten pr. 23. oktober er fortsat den nyeste og står på siden), WHO's mpox-situationsrapport (nummer 69 er fortsat den nyeste og står på siden), PAHO (opdateringen om dengue og chikungunya 20. oktober og mæslingerapport 13 er de nyeste og står på siden; rapport 14 gav HTTP 404), WHO AFRO og Africa CDC (ingen nyere ugebulletin eller ugerapport fundet), Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 23. oktober) og DK-VET's nyheder (intet nyt), https://globus.nicco.dk/konflikter.json (genereret 26. oktober kl. 03.23 UTC) og søgninger efter nyt om ebola i Kenya, Nigeria og DR Congo, miltbrand i Zambia, gul feber i Ghana, pest i Irkutsk, fugleinfluenza i Washington og klade I-mpox i USA.

**Ændret**
- `ebola-ke`: `cases` er nu 9 bekræftede tilfælde, heraf 2 dødsfald, Kenyas sundhedsministerium pr. 23. oktober gengivet af Anadolu, medie: https://www.anews.com.tr/world/2026/10/24/kenya-records-second-ebola-death-a-65-year-old-woman Den 65-årige kvinde, der var Kenyas tredje bekræftede tilfælde, døde sent fredag 23. oktober, og syv patienter er i behandling på to isolationsenheder. Voice of Nigeria gengiver de samme tal 25. oktober: https://von.gov.ng/kenya-records-second-ebola-death-confirms-nine-cases/ Nyt punkt i forløbet 24. oktober, `extra` og `gap` opdateret, begge kilder tilføjet i `src`. Læst i sidernes rå tekst. Dødsfaldet var ikke med i de forrige kørsler.
- `ebola-ng`: nyt punkt 25. oktober: NCDC's generaldirektør Jide Idris oplyser, at 53 primære kontakter følges (9 flere end de 44), at ingen kontakter er testet positive eller har symptomer, og at et mistænkt tilfælde i Rivers State er testet negativt, gengivet af Premium Times: https://www.premiumtimesng.com/health/health-news/920133-updated-ebola-nigeria-identifies-53-contacts-linked-to-confirmed-case.html og AFP via Citizen Digital: https://citizen.digital/article/nigeria-widens-hunt-for-possible-ebola-cases-n392729 `extra` opdateret, begge kilder tilføjet i `src`. `cases` er uændret.

**Nye**
- Ingen.

**Urørt**
- 44 hændelser uden nyt i kilderne.
- Rundtur, slået op uden nyt: `difteri-ng` 32 dage, `anthrax-zm` 28, `altnv-cn` 28, `mpox-mo` 26, `h5n1-dk` 25, `salmonella-dk` 25, `cre-eu` 24, `maesling-am` 23, `cyclospora-us` 21, `h5n1-us` 18, `h5n1-kh` 17, `salmonella-eu` 17, `gul-feber-gh` 17, `ebola-nl` 16, `pest-irkutsk` 14, `dengue-asien` 14, `mpox` 13, `wnv-eu`, `dengue-eu` og `chik-fr` 12, `h5n1-wa` 11, `myiasis-am`, `difteri-afro` og `mpox-hk` 10 dage siden seneste punkt.

**Usikkert**
- `ebola-ke`: Kenyas sundhedsministeriums egen udmelding om det andet dødsfald er ikke fundet. Tallet bygger på to medier, der gengiver den. US News' gengivelse af Reuters kunne ikke hentes.
- `ebola-ng`: Daily Nigerian skriver, at patientens tilstand er i bedring. Det er kun ét medie og er ikke taget med.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 05.20 mandag.
- `difteri-ng`: kontrollen advarer fortsat om over 30 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 1532ba1.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json. Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 25. oktober er fortsat den nyeste og står på siden; dagens er normalt ikke ude endnu), WHO SEARO nummer 21, WHO WPRO nummer 1066 (nummer 1067 med datoerne 22., 23. og 24. oktober gav HTTP 404), ECDC uge 42, UKHSA, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 23. til 26. oktober (intet nyt om mpox; legionærsyge og et tilfælde af melioidose er enkelttilfælde). WHO EMRO's nyheder (meddelelserne om kolera i Yemen står på siden, intet nyere fundet), GPEI (ugeoversigten 21. oktober står på siden; Outbreak News Todays seks nye tilfælde i Afghanistan 24. oktober er de samme) og søgninger efter nyt om fugleinfluenza hos mennesker i Asien, Nipah, pest i Irkutsk og kolera i Yemen uden nyt fund.

**Usikkert**
- `dengue-bd`: DGHS' denguedashboard https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php gav HTTP 502 ved fem direkte opslag mellem kl. 11.20 og 11.32, og hentningsværktøjet gav en gammel udgave pr. 12. april. Tallet pr. 25. oktober står urørt. Ingen medier med tal efter 25. oktober fundet.
- `dengue-asien`: Sri Lankas side https://www.dengue.health.gov.lk kunne hverken hentes direkte (forbindelsen blev afbrudt) eller med hentningsværktøjet (siden afviser maskinel læsning). Seneste tal på siden er pr. 12. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 3c2e1ac.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (en ny meddelelse 26. oktober, se Usikkert), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (intet om udbrud), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (legionærsyge, enkelttilfælde). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. DR Congos situationsrapporter gennem insp.cd's medieliste (en ny rapport pr. 24. oktober, indarbejdet), WHO AFRO (ugebulletinen for uge 41 er fortsat den nyeste), Africa CDC (ingen ny ugerapport fundet), PAHO (opdateringen om dengue og chikungunya 20. oktober er fortsat den nyeste og står på siden), US CDC (mæslingetallet opdateres om onsdagen, tallet pr. 22. oktober står på siden), https://globus.nicco.dk/konflikter.json (genereret 26. oktober kl. 15.23 UTC) og søgninger efter nyt om ebola i Kenya og Nigeria.

**Ændret**
- `ebola-drc`: 9.964 bekræftede tilfælde og 4.841 dødsfald, DR Congos sundhedsministerium pr. 24. oktober, situationsrapport 163: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_163_24_10_2026.pdf 88 nye tilfælde på et døgn (44 i Ituri, 39 i Nordkivu og 5 i Haut-Uélé) og 38 nye dødsfald, heraf 26 i lokalsamfundet og 12 på behandlingscentre. 1.008 isolerede og 2.670 raske. Nyt punkt i forløbet (25. oktober, rapportens udgivelsesdato) og i talserien (24. oktober). `cases` og `extra` opdateret, og situationsrapport 162 er erstattet af 163 i `src`. Punktet 24. oktober bærer selv adressen til 162. Tallene er læst i PDF'ens tekst og som billede af første side, og provinsernes tal summer til de samlede.
- `ebola-ng`: nyt punkt 26. oktober: patienten og hendes mand er fløjet fra Abuja til Schweiz, efter at hendes tilstand er bedret. Schweiz overtager behandlingen, og Nigeria følger fortsat 52 kontakter (manden er den 53.). WHO's regionaldirektør for Afrika, Mohamed Janabi, siger, at Nigeria nu ikke har tilfælde af ebola, og sundhedsminister Muhammad Pate, at udbruddet tidligst kan erklæres slut 7. december, hvis der ikke kommer flere tilfælde. Kilder: AP via WSLS: https://www.wsls.com/health/2026/10/26/nigeria-evacuates-ebola-patient-to-switzerland-as-authorities-monitor-52-contacts/ og Nairametrics: https://nairametrics.com/2026/10/26/fg-says-nigeria-could-declare-ebola-outbreak-over-by-december-7 The Guardian Nigeria bekræfter evakueringen og de 52 kontakter: https://guardian.ng/features/health/prof-janabi-congratulates-nigeria-on-the-evacuation-of-ebola-patients `extra` opdateret, AP og Nairametrics tilføjet i `src`. `cases`, trin og `live` er uændret.
- `ebola-ke`: `cases` er fortsat 9 bekræftede tilfælde og 2 dødsfald, nu Kenyas sundhedsministerium pr. 26. oktober gengivet af Reuters og The Standard. Nyt punkt 26. oktober: de første 20 kontakter er løsladt fra karantæne efter 21 dages opfølgning uden symptomer, og 98 er stadig i karantæne og løslades i fire hold fra 3. november, ifølge generaldirektøren for sundhed, Patrick Amoth. Kilder: Reuters via KSL: https://www.ksl.com/article/51641130/kenya-releases-first-ebola-contacts-from-quarantine-milestone-in-containment-efforts og The Standard: https://www.standardmedia.co.ke/health/health-science/article/2001560902/first-20-ebola-contacts-return-home-as-98-remain-in-quarantine `extra` opdateret, begge kilder tilføjet i `src`. Læst i sidernes rå tekst.

**Nye**
- Ingen. NaTHNaC melder kolera i Zambia (1.207 tilfælde pr. 21. oktober siden 28. juli). Det falder ind under den globale hændelse `kolera`, og Zambias sundhedsministeriums egen opgørelse er ikke hentet, så den er ikke taget med som egen hændelse.

**Urørt**
- 43 hændelser uden nyt i kilderne, heraf i Afrika og Amerika `difteri-ng`, `difteri-afro`, `anthrax-zm`, `gul-feber-gh`, `myiasis-am`, `maesling-us`, `maesling-am`, `chik-am`, `dengue-fl`, `h5n1-us`, `h5n1-wa`, `mpox-mo` og `cyclospora-us`.

**Usikkert**
- `maesling-bd`: DGHS har lagt en meddelelse om mæslinger ud 26. oktober (https://dghs.gov.bd/pages/press-releases/6adf3b37df49aeae52c3ed9d), men den havde ved to opslag kl. 17.21 og 17.25 hverken tekst eller PDF-bilag. Tallene står urørt pr. 25. oktober. Næste kørsel bør hente bilaget.
- `ebola-ng`: evakueringen og WHO's udtalelse kendes kun gennem medier. Sundhedsministerens udmelding er lagt på X, som ikke bruges som kilde, og WHO AFRO's egen udmelding er ikke fundet.
- `ebola-ke`: 20 løsladte og 98 i karantæne er 118, mens ministeriet 23. oktober opgjorde 135 kontakter. Ministeriet forklarer ikke forskellen. Ingen ændring af de ældre tal.
- `difteri-ng`: kontrollen advarer fortsat om 32 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 0015f61.

**Mediesporet**
- Afvist `JO-SA`: artiklerne handler om skudangrebet på en kirke i Karak i Jordan og Saudi-Arabiens fordømmelse, fx Reuters via Hindustan Times: https://www.hindustantimes.com/world-news/jordanian-forces-arrest-3-suspects-in-karak-church-attack-that-killed-9-101792990491040.html og Arab News: https://www.arabnews.com/saudi-arabia/saudi-arabia-condemns-cowardly-jordan-church-attack-amid-international-outcry-3007957
- Afvist `IR-PK`: artiklerne handler om Pakistans mægling mellem Iran og USA og den åbne grænse, fx Arab News: https://www.arabnews.com/world/iran-to-pakistans-army-chief-no-talks-with-washington-before-our-demands-are-met-3007469 og Geo News: https://www.geo.tv/latest/688233-iran-says-border-with-pakistan-open-lpg-exports-face-no-restrictions
- Afvist `KR>UA`: artiklerne handler om en diplomatisk strid om nordkoreanske krigsfanger, hvor Sydkorea kalder sin ambassadør hjem, ikke om militær støtte, fx The Straits Times: https://www.straitstimes.com/asia/east-asia/south-korea-recalls-ambassador-from-ukraine-amid-n-korea-prisoners-wrangle og Deutsche Welle: https://www.dw.com/en/germanys-merz-heads-to-asia-as-security-issues-loom-large/a-79764065
- Godkendt: ingen.

**Til gennemgang**
- Intet nyt.

## 25. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 23. oktober er fortsat den nyeste og står på siden) og dengue (dashboardet pr. 24. oktober, står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (ugeoversigten 22. oktober for uge 42 er læst af tidligere kørsler), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. ECDC's oversigt over ugerapporter og nyheder (intet efter trusselsvurderingen om ebola i Kenya og Nigeria 23. oktober), ECDC's ebolaside (tal pr. 20. oktober og Kenya pr. 22. oktober, de samme som på siden), Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 23. oktober, fortsat salmonellaudbruddet og ebola; nyheden om Campylobacter i dansk kylling på siden er fra 26. september 2025 og ikke et aktuelt udbrud), DK-VET's nyheder (intet nyt efter dværgbændelorm hos ræve), RIVM's ebolaside (senest 21. oktober om Nigeria, intet nyt om `ebola-nl`). RKI's næste Epidemiologisches Bulletin kommer 29. oktober. Kvalitet: kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato, så vagtplanens opgave med tre sådanne hændelser havde intet at rette. Én advarsel om `difteri-ng`, se Usikkert.

**Ændret**
- Ingen hændelser. Kun `DATA_DATO` og `DATA_TID`.

**Nye**
- Ingen.

**Urørt**
- 46 hændelser uden nyt i kilderne.
- `wnv-eu`, `dengue-eu`, `chik-fr`, `cre-eu`, `salmonella-eu`, `cchf-es`, `malaria-de`, `sindbis-de` og `shamonda-fr`: ingen ny ugerapport fra ECDC. `ebola-nl`: intet nyt hos RIVM, lukkes efter planen 21. november. `h5n1-dk`, `salmonella-dk` og `botulisme-dk`: intet nyt fra DK-VET og Statens Serum Institut.

**Usikkert**
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 00.20 søndag. PDF'en og de forventede adresser for rapportens side gav HTTP 404, og oversigten viser uge 42 som den nyeste.
- `difteri-ng`: kontrollen advarer om 31 dage uden nyt punkt (seneste 24. september). Søgninger efter nyt fra NCDC og Plateau State gav intet nyere end 24. september; de øvrige fund var ældre artikler fra 2024 og 2025. `live` er ikke sat til `false`, fordi WHO AFRO's ugebulletin for uge 41, udgivet i oktober, beskriver udbruddet som igangværende og det største i regionen i år, så kilderne ikke er tavse om, at det er i gang, kun om nye tal. Lagt til ejerens afgørelse i GENNEMGANG.md.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 855e67d.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `difteri-ng`: skal `live` sættes til `false` efter over 30 dage uden nye tal, når WHO AFRO's seneste bulletin beskriver udbruddet som igangværende?

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 23. oktober er fortsat den nyeste og står på siden) og dengue (dashboardet pr. 24. oktober, står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (ugeoversigten 22. oktober for uge 42 er læst af tidligere kørsler), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Sri Lankas side kunne ikke hentes af scriptet. ECDC's oversigt over ugerapporter og nyheder (uge 42 er fortsat den nyeste, intet efter trusselsvurderingen om ebola 23. oktober), insp.cd's medieliste (situationsrapport 161 er fortsat den nyeste), Floridas ugerapporter (uge 42 er ikke udkommet, adressen gav HTTP 404), WHO AFRO's ugebulletiner (intet nyere end uge 41 fundet), Africa CDC (ingen ny ugerapport fundet), PAHO (opdateringen om dengue og chikungunya 20. oktober er den nyeste og står på siden), https://globus.nicco.dk/konflikter.json (genereret 25. oktober kl. 03.23 UTC) og søgninger efter nyt om ebola, miltbrand i Zambia, Alongshan-virus i Kina, mpox i Missouri og Cyclospora i USA. Statens Serum Institut og DK-VET er læst af kl. 00-kørslen og ikke igen.

**Ændret**
- Ingen hændelser. Kun `DATA_DATO`, `DATA_TID` og `tools/par-tjek.json`.

**Nye**
- Ingen. NaTHNaC og Outbreak News Today melder Usutu-virus i Italien (18 tilfælde pr. 14. oktober), krim-kongo-feber i Afghanistan (1.669 mistænkte januar til september), hantavirus i Argentina og Naegleria fowleri i Argentina. Det er kendt sæson eller enkelttilfælde, som ingen myndighed kalder usædvanlig, og de er ikke taget med.

**Urørt**
- 46 hændelser uden nyt i kilderne.
- Rundtur, slået op uden nyt: `difteri-ng` 31 dage, `anthrax-zm` 27, `altnv-cn` 27, `mpox-mo` 25, `h5n1-dk` 24, `salmonella-dk` 24, `cre-eu` 23, `maesling-am` 22, `cyclospora-us` 20, `h5n1-us` 17, `h5n1-kh` 16, `salmonella-eu` 16, `gul-feber-gh` 16, `ebola-nl` 15, `pest-irkutsk` 13, `dengue-asien` 13, `mpox` 12, `wnv-eu`, `dengue-eu` og `chik-fr` 11 dage siden seneste punkt. `cyclospora-us`: Healio 6. oktober handler om salatudbruddet, der blev erklæret afsluttet 11. september, og står allerede på siden. `anthrax-zm`: intet nyere end Lusaka Times 30. september, som står i `src`.
- `wnv-eu`: Outbreak News Today skriver 25. oktober 195 tilfælde i Frankrig. ECDC's tal for Frankrig er 159 pr. 14. oktober. Hændelsen bygger på ECDC's samlede opgørelse og ændres, når ugerapporten for uge 43 kommer.
- `dengue-fl`: Floridas ugerapport for uge 42 er ikke udkommet.
- `maesling-bd`: ingen ny meddelelse fra DGHS efter 23. oktober.

**Usikkert**
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 05.20 søndag. PDF'en gav HTTP 404, og oversigten viser uge 42 som den nyeste.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober. Næste kørsler bør søge efter nyt og ellers sætte `live` til `false` efter reglen.
- `difteri-ng`: venter fortsat på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 067aa47.

**Mediesporet**
- Afvist `FR-IT`: artiklerne handler om voldelige demonstrationer og sammenstød med politiet i Frankrig og Italien, fx Le Monde: https://www.lemonde.fr/en/international/article/2026/10/18/second-day-of-street-clashes-in-milan_6758735_4.html og The Guardian: https://www.theguardian.com/world/2026/oct/20/milan-luxury-shops-close-italy-to-deploy-troops-youth-protests-europe
- Afvist `EG>SA`: Arab News skriver 18. oktober, at Egypten lover al nødvendig støtte, og at præsidenten har bedt parlamentet om tilladelse til forsvarstiltag, hvis Saudi-Arabien beder om det: https://www.arabnews.com/middle-east/egypt-says-to-provide-all-necessary-support-to-saudi-arabia-to-defend-its-security-3006984 The Hindu skriver 24. oktober, at Egypten har foreslået at sende tropper: https://www.thehindu.com/news/international/houthis-attack-yemens-aden-say-saudi-strikes-kill-16/article71620895.ece og The Jerusalem Post, at Egypten overvejer det: https://www.jpost.com/middle-east/article-912298 Al Jazeera melder 19. oktober, at parlamentet har udskudt afstemningen: https://www.aljazeera.com/news/2026/10/19/egyptian-parliament-delays-vote-on-military-support-for-saudi-arabia Kun Kurdistan24 skriver, at to egyptiske C-130H er landet på King Fahd Air Base: https://www.kurdistan24.net/en/story/946890 Det er ét medie, så levering er ikke beskrevet af to.
- Godkendt: ingen.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (to nye meddelelser 24. og 25. oktober, indarbejdet) og dengue (dashboardet pr. 25. oktober, indarbejdet), WHO SEARO nummer 21 (læst af tidligere kørsler, Bangladeshs tal er ældre end DGHS' egne), WHO WPRO nummer 1066 (nummer 1067 med datoerne 22., 23. og 24. oktober gav HTTP 404), ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte i dag og i går). WHO EMRO's nyheder (meddelelserne om kolera i Yemen og Taiz står på siden, intet nyere fundet) og søgninger efter nye humane tilfælde af fugleinfluenza og Nipah i Asien og efter Sri Lankas denguetal uden nyt fund.

**Ændret**
- `maesling-bd`: 221.164 mistænkte og 23.400 bekræftede tilfælde, 1.123 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 25. oktober: https://dghs.gov.bd/pages/press-releases/6addcfd3582bde01e1b26036 To nye punkter i forløbet og i talserien: 24. oktober (219.884 mistænkte, 23.324 bekræftede, 1.118 dødsfald blandt mistænkte, 8 nye dødsfald blandt mistænkte, heraf 3 i Dhaka-divisionen, alle i Dhaka-distriktet): https://dghs.gov.bd/pages/press-releases/6add8808ffd11fcb4bddc6db og 25. oktober (1.280 nye mistænkte, 76 nye bekræftede og 5 dødsfald blandt mistænkte). `cases` og `extra` opdateret (indlagte 196.703 og udskrevne 188.674 pr. 25. oktober), og meddelelsen 25. oktober har erstattet 23. oktober i `src`. Punktet 23. oktober bærer selv sin adresse. Dødstallet i grafen er de to rækker lagt sammen (1.222 og 1.227), som `extra` forklarer. Tallene er læst i PDF-bilagenes tekst og som billede af første side.
- `dengue-bd`: 123.948 indlagte og 384 dødsfald i 2026, DGHS pr. 25. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 2.249 nye indlagte og 7 nye dødsfald på et døgn, og uge 43 har indtil videre 2.249 tilfælde og 7 dødsfald. Nyt punkt i forløbet og i talserien, `cases` opdateret. Læst i scriptets udtræk og i sidens rå tekst.

**Nye**
- Ingen.

**Urørt**
- 44 hændelser uden nyt i kilderne, heraf i Asien og Mellemøsten `dengue-asien`, `h5n1-kh`, `pest-irkutsk`, `altnv-cn`, `mers-sa` og `kolera-ye`.

**Usikkert**
- `dengue-asien`: Sri Lankas dengueside https://www.dengue.health.gov.lk/ kunne hverken hentes af scriptet eller direkte (ingen forbindelse), og hentningsværktøjet afviste den (robots_disallowed). Tallene står fortsat pr. 12. oktober.
- `difteri-ng`: kontrollen advarer fortsat om 31 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 6ca32e4.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 25. oktober er fortsat den nyeste og indarbejdet af kl. 11-kørslen), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Scriptet kunne ikke hente DGHS' denguedashboard (HTTP 502) og Sri Lankas side. DR Congos situationsrapporter gennem insp.cd's medieliste (en ny rapport pr. 23. oktober, indarbejdet), WHO AFRO (ingen ugebulletin nyere end uge 41 fundet), Africa CDC (ingen ny ugerapport fundet), PAHO (nyheden om dengue og chikungunya 21. oktober er fortsat den nyeste og står på siden), US CDC's mæslingeside (svarer, opdateres om onsdagen, tallet pr. 22. oktober står på siden), Floridas ugerapport for uge 42 (HTTP 404, ikke udkommet), https://globus.nicco.dk/konflikter.json (genereret 25. oktober kl. 15.24 UTC) og søgninger efter nyt om ebola i Kenya og Nigeria uden fund efter 23. oktober.

**Ændret**
- `ebola-drc`: 9.876 bekræftede tilfælde og 4.803 dødsfald, DR Congos sundhedsministerium pr. 23. oktober, situationsrapport 162: https://insp.cd/wp-content/uploads/2026/10/SITREP_MVEBDB_163_23_10_2026.pdf 60 nye tilfælde på et døgn (29 i Nordkivu, 28 i Ituri, 2 i Haut-Uélé og 1 i Tshopo) og 46 nye dødsfald, heraf 31 i lokalsamfundet og 15 på behandlingscentre. 1.018 isolerede og 2.646 raske. Nyt punkt i forløbet (24. oktober, rapportens udgivelsesdato) og i talserien (23. oktober). `cases` og `extra` opdateret, og situationsrapport 161 er erstattet af den nye i `src`. Punktet 23. oktober bærer selv adressen til 161. Tallene er læst i PDF'ens tekst og som billede af første side, og provinsernes tal summer til de samlede.

**Nye**
- Ingen. Outbreak News Today melder et salmonellaudbrud på et hospital i Escazú i Costa Rica efter en alarm fra USA's ambassade. Det er ikke taget med, fordi ingen myndighedskilde er læst, og udbruddet er afgrænset til ét hospital.

**Urørt**
- 45 hændelser uden nyt i kilderne, heraf i Afrika og Amerika `ebola-ke`, `ebola-ng`, `kolera`, `difteri-afro`, `anthrax-zm`, `gul-feber-gh`, `myiasis-am`, `maesling-us`, `maesling-am`, `dengue-fl`, `chik-am`, `h5n1-us`, `h5n1-wa`, `mpox-mo` og `cyclospora-us`.

**Usikkert**
- `ebola-drc`: rapporten pr. 23. oktober har filnavnet 163, men kalder sig selv SitRep nummer 162 (161 var pr. 22. oktober). Kørslen kalder den 162 efter rapporten selv. Resuméet skriver desuden "Au 22 octobre" om de samlede tal, mens tabellen og overskriften siger 23. oktober, og tabellens bundlinje siger 63 af 167 sundhedszoner mod 66 af 178 i resuméet. Tallene stemmer med 161 plus døgnets nye, så datoen 23. oktober er brugt.
- `difteri-ng`: kontrollen advarer fortsat om 31 dage uden nyt punkt. Venter på ejerens afgørelse i GENNEMGANG.md. Ingen ændring.
- `anthrax-zm` og `altnv-cn` når 30 dage uden nyt punkt 28. oktober.
- ECDC's ugerapport for uge 43 er fortsat ikke i scriptets udtræk.

**Mediesporet**
- Afvist `CN-KP`: Kim Jong-uns besøg i Kina og indvielse af en grænsebro, fx Reuters: https://www.reuters.com/business/aerospace-defense/north-koreas-kim-jong-un-returns-china-after-war-memorial-visit-state-media-says-2026-10-24/ og NBC News: https://www.nbcnews.com/world/north-korea/north-korean-leader-kim-jong-un-visits-china-inaugurate-new-cross-bord-rcna605386
- Afvist `GR-JO`: skyderiet ved en kirkebegravelse i Jordan, ikke kampe mellem landene, fx The Guardian: https://www.theguardian.com/world/2026/oct/24/seven-killed-and-40-injured-after-gunmen-open-fire-at-church-funeral-in-jordan og Al Jazeera: https://www.aljazeera.com/news/2026/10/24/jordans-king-abdullah-orders-firm-response-after-deadly-church-attack
- Afvist `IQ-IR`: droneangreb på iransk-kurdiske oppositionslejre i det irakiske Kurdistan uden identificeret angriber, fx Shafaq News: https://shafaq.com/en/Kurdistan/Drones-strike-Iranian-Kurdish-opposition-camp-near-Erbil og Reuters gengivet af Newsquawk: https://www.newsquawk.com/headlines/drone-attack-on-iranian-kurdish-opposition-camp-west-of-iraqs-erbil-according-to-reports samt politisk strid (The National: https://www.thenationalnews.com/news/mena/2026/10/23/iran-deliberately-undermining-iraqs-security-says-al-zaidi-adviser/). Middle East Eye's artikel kunne ikke hentes.
- Afvist `ET-KE`: etniske sammenstød i Moyale og flygtninge til Kenya, fx Al Jazeera: https://www.aljazeera.com/news/2026/10/22/hundreds-of-ethiopians-cross-into-kenya-to-flee-regional-fighting og The Standard: https://www.standardmedia.co.ke/rift-valley/article/2001560704/army-deployed-in-moyale-as-ethiopians-flee-tribal-violence-seek-refuge
- Godkendt: ingen.

**Til gennemgang**
- Intet nyt.

## 24. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (ny DON 622 om ebola i DR Congo, Kenya og Nigeria 23. oktober, indarbejdet), DGHS' mæslinger (meddelelsen 23. oktober er fortsat den nyeste og står på siden) og dengue (dashboardet pr. 23. oktober, står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (ugeoversigten for uge 42 er læst), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. ECDC's nyheder (trusselsvurdering om ebola i Kenya og Nigeria 23. oktober, indarbejdet) og ECDC's ebolaside (tal til 20. oktober, de samme som på siden), Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 23. oktober, fortsat kun salmonellaudbruddet og ebola, salmonellasiden uændret siden 1. oktober), DK-VET's nyheder (intet nyt efter dværgbændelorm hos ræve 7. oktober), RIVM's ebolaside (nyeste opdatering 21. oktober om Nigeria, intet nyt om `ebola-nl`) og insp.cd's medieliste (situationsrapport 159 er fortsat den nyeste). RKI's næste Epidemiologisches Bulletin kommer 29. oktober. Kvalitet: kontrollen gav ingen advarsler, heller ingen om tal i `cases` uden opgørelsesdato, så vagtplanens opgave med tre sådanne hændelser havde intet at rette.

**Ændret**
- `ebola-drc`: nyt punkt 23. oktober efter WHO DON 622: https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON622 WHO bekræfter sundhedsministeriets tal pr. 20. oktober (9.704 bekræftede tilfælde og 4.687 dødsfald i 66 sundhedszoner i otte provinser), 307 af de 482 dødsfald siden 8. oktober skete i lokalsamfundet, 30.130 kontakter følges med en opfølgningsgrad på 79,7 procent mod målet på 95, og vaccineforsøget TUMAINI (fase 2/3) begyndte 23. oktober med de første deltagere i Bunia. DON 622 tilføjet i `src`. `cases` er uændret. Læst i WHO's dataudtræk som rå tekst.
- `ebola-ke`: `cases` er nu 9 bekræftede tilfælde, heraf 1 dødsfald, ECDC pr. 23. oktober: https://www.ecdc.europa.eu/en/news-events/importation-ebola-cases-kenya-and-nigeria-ecdc-assesses-threat i stedet for mediegengivelsen. To nye punkter 23. oktober: WHO DON 622 (de otte sekundære tilfælde er fire familiemedlemmer og fire sundheds- og plejearbejdere, alle i karantæne ved symptomdebut, og 709.093 rejsende er screenet pr. 22. oktober) og ECDC's trusselsvurdering (risikoen lav for rejsende fra Europa til de berørte områder og meget lav for befolkningen i EU og EØS). Første sætning i `gap` er tilpasset, og begge kilder er tilføjet i `src`. Læst i sidernes rå tekst.
- `ebola-ng`: to nye punkter 23. oktober: WHO DON 622 (44 kontakter følges pr. 20. oktober, smittekilden og rejsen undersøges) og ECDC's trusselsvurdering (risikoen lav for rejsende fra Europa, ingen rejserestriktioner). Begge kilder tilføjet i `src`. `cases` og `gap` er uændrede.

**Nye**
- Ingen.

**Urørt**
- 43 hændelser uden nyt i kilderne.
- `wnv-eu`, `dengue-eu`, `chik-fr`, `cre-eu`, `salmonella-eu`, `cchf-es`, `malaria-de`, `sindbis-de` og `shamonda-fr`: ingen ny ugerapport fra ECDC. `ebola-nl`: intet nyt hos RIVM, lukkes efter planen 21. november. `h5n1-dk`, `salmonella-dk` og `botulisme-dk`: intet nyt fra DK-VET og Statens Serum Institut.

**Usikkert**
- ECDC's ugerapport for uge 43 var ikke udkommet kl. 00.20 lørdag, selv om den normalt kommer fredag. Både PDF'en og rapportens side gav HTTP 404, og oversigten viser uge 42 som den nyeste. Næste kørsel bør se efter den.
- `ebola-ke`: WHO's DON 622 opgør Kenyas tal pr. 20. oktober og ECDC pr. 23. oktober. De er ens, så `cases` følger den nyeste.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 37f4f1a.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er den nyeste og indarbejdet af kl. 00-kørslen), DGHS' mæslinger (meddelelsen 23. oktober er fortsat den nyeste og står på siden) og dengue (dashboardet pr. 23. oktober, står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066 (nummer 1067 med datoen 23. oktober gav HTTP 404), ECDC uge 42, UKHSA (ugeoversigten for uge 42 er læst), NaTHNaC (læst direkte i RSS'en), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte til siden). Sri Lankas side kunne ikke hentes af scriptet. ECDC's oversigt over ugerapporter og ebolasiden (tal til 20. oktober og Kenya pr. 22. oktober, de samme som på siden), insp.cd's medieliste (situationsrapport 159 er fortsat den nyeste), WHO AFRO's ugebulletiner (uge 41 er fortsat den nyeste), PAHO (opdateringen om dengue og chikungunya 20. oktober er indarbejdet, intet nyere), US CDC's mæslingeside (viste fortsat tallet pr. 15. oktober), WHO's mpox-situationsrapporter (nummer 70 findes ikke), https://globus.nicco.dk/konflikter.json og søgninger efter nyt om ebola i Kenya og Nigeria, kolera i Zambia, difteri i Nigeria og gul feber i Ghana. Statens Serum Institut og DK-VET er læst af kl. 00-kørslen og ikke igen.

**Ændret**
- `maesling-us`: nyt punkt 23. oktober. CIDRAP gengiver US CDC's seneste opdatering med 4.588 bekræftede tilfælde i 2026, 178 nye på en uge og 43 udbrud: https://www.cidrap.umn.edu/measles/us-measles-cases-hit-4588-more-twice-last-year-s-total Kilden er tilføjet i `src`. `cases` og talserien er uændrede, fordi US CDC's egen side https://www.cdc.gov/measles/data-research/index.html fortsat viste 4.410 pr. 15. oktober (opdateret 16. oktober), da den blev læst gennem hentningsværktøjet. Direkte gav siden HTTP 403. Tallene er læst i CIDRAP's rå tekst.
- `kolera`: nyt punkt 21. oktober. NaTHNaC melder 1.207 tilfælde, heraf 207 bekræftede, og 25 dødsfald i Zambia i 16 distrikter i seks provinser siden 28. juli, flest i Lusaka (658) og Chibombo (258): https://travelhealthpro.org.uk/outbreaks Læst to gange, i scriptets udtræk og direkte i RSS'en. `cases`, `gap` og `src` er uændrede.

**Nye**
- Ingen.

**Urørt**
- 44 hændelser uden nyt i kilderne.
- Rundtur, slået op uden nyt: `difteri-ng` 30 dage, `anthrax-zm` 26, `altnv-cn` 26, `mpox-mo` 24, `h5n1-dk` 23, `salmonella-dk` 23, `cre-eu` 22, `maesling-am` 21, `cyclospora-us` 19, `h5n1-us` 16, `h5n1-kh` 15, `salmonella-eu` 15, `gul-feber-gh` 15, `ebola-nl` 14, `pest-irkutsk` 12, `dengue-asien` 12 og `mpox` 11 dage siden seneste punkt. De fleste er slået op i kilderne i går kl. 05.20 og i dag i de samlede kilder ovenfor. `cre-eu` og `salmonella-eu` venter på ECDC's ugerapport for uge 43.
- Mediesporet: ingen par med status afventer i https://globus.nicco.dk/konflikter.json (genereret 24. oktober kl. 02.24 UTC). Intet godkendt eller afvist.

**Usikkert**
- `maesling-us`: US CDC's eget tal på 4.588 kunne ikke læses på myndighedens side. Næste kørsel bør læse siden igen og opdatere `cases` og talserien, når tallet står dér.
- `gul-feber-gh`: NaTHNaC skriver 22. oktober 43 mistænkte tilfælde, heraf tre bekræftede dødsfald, i Upper West Region pr. 11. oktober og en top i midten af september. Sundhedsministeren oplyste 88 mistænkte i regionen 9. oktober (Graphic Online: https://www.graphic.com.gh/news/health/yellow-fever-situation-under-control-health-minister.html). Tallene er ikke forenelige, og NaTHNaC's oprindelige kilde er ikke nævnt, så hændelsen er ikke ændret.
- `kolera`: Zambias egen myndighed (ZNPHI) er fortsat ikke fundet med et tal fra oktober. Forskellen mellem WHO's og NaTHNaC's datoer for udbruddets start i `gap` står uafklaret.
- `difteri-ng`: 30 dage uden nyt punkt. Søgningen gav intet nyere end WHO AFRO's tal pr. uge 34 og NCDC's udtalelse 28. august. `live` er ikke ændret, fordi grænsen i reglen er over 30 dage, og fordi udbruddet efter alle kilder er i gang. Kontrollen advarer fra i morgen, og kørslen skal da tage stilling.
- ECDC's ugerapport for uge 43 var fortsat ikke udkommet kl. 05.20 lørdag. PDF'en gav HTTP 404, og oversigten viser uge 42 som den nyeste.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 92008f3.

**Mediesporet**
- Ingen par afventede tjek. Godkendt: ingen. Afvist: ingen.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste), DGHS' mæslinger (meddelelsen 23. oktober er fortsat den nyeste og står på siden, dagens er normalt ikke ude kl. 11) og dengue (dashboardet pr. 23. oktober, står på siden), WHO SEARO nummer 21 (læst i PDF'en: Bangladeshs tal er ældre end DGHS' egne på siden, og bulletinen har ingen tal for Sri Lanka efter uge 37), WHO WPRO nummer 1066 (nummer 1067 med datoerne 22., 23. og 24. oktober gav HTTP 404), ECDC uge 42 (uge 43 er fortsat ikke i scriptets udtræk), UKHSA, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (CHP 23. oktober: to importerede denguetilfælde, ingen lokale, intet til siden). WHO EMRO's nyheder (intet nyere end meddelelsen om Taiz, som står på siden) og søgninger efter nye humane tilfælde af fugleinfluenza i Asien og efter Sri Lankas denguetal uden fund. Sri Lankas dengueside https://www.dengue.health.gov.lk/ kunne hverken hentes af scriptet eller direkte (forbindelsen afbrudt), så `dengue-asien` står fortsat pr. 12. oktober. NaTHNaC's RSS gav HTTP 307 i scriptet. Repoet arbejdes fortsat gennem mikkelnicco/globus-nicco-dk, fordi add_repo ikke findes i kørslen.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (DON 622 23. oktober er fortsat den nyeste, også i WHO's dataudtræk kl. 17.23), DGHS' mæslinger (meddelelsen 23. oktober er fortsat den nyeste, også på DGHS' liste over pressemeddelelser) og dengue (dashboardet pr. 24. oktober, indarbejdet), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42, UKHSA, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Scriptet kunne ikke hente Sri Lankas side og NaTHNaC's RSS (HTTP 307). DR Congos situationsrapporter gennem insp.cd's medieliste (160 og 161 er nye, indarbejdet), US CDC's mæslingeside (opdateret 23. oktober, indarbejdet), WHO AFRO's oversigt over udbrud og nødsituationer (ingen ugebulletin nyere end uge 41 fundet, seneste poster 23. og 24. oktober handler om polio, malaria og vaccination), Africa CDC (ingen ny ugerapport fundet), PAHO (nyheden om dengue og chikungunya 21. oktober er den nyeste og står på siden), https://globus.nicco.dk/konflikter.json og søgninger efter nyt om ebola i Kenya og Nigeria uden fund efter 23. oktober.

**Ændret**
- `ebola-drc`: 9.816 bekræftede tilfælde og 4.757 dødsfald, DR Congos sundhedsministerium pr. 22. oktober, situationsrapport 161: https://insp.cd/wp-content/uploads/2026/10/SITREP_MVEBDB_161_22_10_2026.pdf 51 nye tilfælde på et døgn (27 i Ituri, 20 i Nordkivu og 4 i Haut-Uélé) og 30 nye dødsfald. To nye punkter i forløbet og i talserien: situationsrapport 160 pr. 21. oktober (9.765 og 4.727): https://insp.cd/wp-content/uploads/2026/10/SITREP_MVEBDB_160_21_10_2026.pdf og situationsrapport 161. `cases` og `extra` opdateret, og situationsrapport 159 er erstattet af 161 i `src`. Punktet 21. oktober bærer selv adressen til 159. Tallene er læst i PDF'ernes tekst og som billede af første side.
- `maesling-us`: 4.588 bekræftede tilfælde i 2026, heraf 4.570 meldt af 47 jurisdiktioner, og 43 udbrud, US CDC pr. 22. oktober (siden opdateret 23. oktober): https://www.cdc.gov/measles/data-research/index.html 96 procent af tilfældene (4.404 af 4.588) hører til et udbrud, og 18 er hos internationale besøgende. Nyt punkt i forløbet og i talserien, `cases` og `extra` opdateret. Siden er læst to gange gennem hentningsværktøjet, fordi den afviser direkte opslag med HTTP 403. Tallet stemmer med CIDRAP's gengivelse, som allerede står på siden.
- `dengue-bd`: 121.699 indlagte og 377 dødsfald i 2026, DGHS pr. 24. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.898 nye indlagte og 6 nye dødsfald på et døgn, uge 42 har indtil videre 11.387 tilfælde og 35 dødsfald. Nyt punkt i forløbet og i talserien, `cases` opdateret. Læst i scriptets udtræk og i sidens rå tekst.

**Nye**
- Ingen.

**Urørt**
- 43 hændelser uden nyt i kilderne, heraf i Afrika og Amerika `ebola-ke`, `ebola-ng`, `kolera`, `difteri-ng`, `difteri-afro`, `anthrax-zm`, `gul-feber-gh`, `mpox`, `polio`, `dengue-fl`, `maesling-am`, `h5n1-us`, `cyclospora-us` og `myiasis-am`.
- `maesling-bd`: DGHS' meddelelse for 24. oktober var ikke ude kl. 17.25. Tallene står pr. 23. oktober.

**Usikkert**
- `ebola-drc`: situationsrapport 160 melder 71 nye tilfælde og 41 nye dødsfald, men det samlede tal (9.765 og 4.727) er kun 61 tilfælde og 40 dødsfald højere end i situationsrapport 159. Forskellen ligger i Nordkivu, som står med 2.163 tilfælde mod 2.146 plus 27 nye. Rapporten forklarer det ikke. Tallene står, som rapporten skriver dem, og forskellen er nævnt i `extra`.
- `difteri-ng`: 30 dage siden seneste punkt 24. september. Kontrollen advarer fra i morgen, og kl. 00- eller 05-kørslen skal tage stilling til `live`.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 40e9e1f.

**Mediesporet**
- Ingen par med status afventer i https://globus.nicco.dk/konflikter.json (genereret 24. oktober kl. 14.23 UTC). Godkendt: ingen. Afvist: ingen.

**Til gennemgang**
- Intet nyt.

## 23. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 22. oktober er fortsat den nyeste og står på siden) og dengue (dashboardet pr. 22. oktober, står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42 (uge 43 kommer fredag), UKHSA (ugeoversigten for uge 42 er læst af kl. 17-kørslen), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 7. oktober, intet nyt), DK-VET's nyheder (intet nyt), RIVM's ebolaside (nyeste opdatering 21. oktober om Nigeria, intet nyt om `ebola-nl`), RKI's Epidemiologisches Bulletin 43/2026 22. oktober (Verdenspoliodagen og elektroniske anmeldelser, intet udbrud) og ECDC's nyheder (Shamonda-virus 22. oktober, indarbejdet). Kvalitet: kontrollen gav ingen advarsler, heller ingen om tal i `cases` uden opgørelsesdato, så vagtplanens opgave med tre sådanne hændelser havde intet at rette.

**Ændret**
- Ingen eksisterende hændelser.

**Nye**
- `shamonda-fr`: første dokumenterede infektion med Shamonda-virus hos et menneske, en stærkt immunsvækket patient behandlet på Hospices civils de Lyon, der døde i begyndelsen af oktober. Meldt af de franske sundhedsmyndigheder i en pressemeddelelse fra Frankrigs landbrugsministerium 22. oktober: https://agriculture.gouv.fr/virus-shamonda-une-premiere-detection-chez-letre-humain og fulgt op af ECDC samme dag: https://www.ecdc.europa.eu/en/news-events/severely-ill-patient-france-becomes-first-ever-human-infected-shamonda-virus Trinnet er `udbrud` (ét laboratoriebekræftet tilfælde, ingen smitte mellem mennesker). Første punkt i forløbet har trinnet `reservoir` for fundet hos landbrugsdyr i Europa fra juli, efter ECDC. Begge sider er læst som rå tekst. Placeret i Lyon, hvor patienten blev behandlet. Smittestedet er efter myndighedernes hypotese det østlige Frankrig, og det står i `gap`.
- Set, men ikke taget med: Usutu-virus i Italien, 18 tilfælde i 2026 pr. 14. oktober (NaTHNaC 22. oktober), som ingen myndighed kalder usædvanligt.

**Urørt**
- 45 hændelser uden nyt i kilderne.
- `ebola-nl`: intet nyt hos RIVM, lukkes efter planen 21. november. `h5n1-dk` og `salmonella-dk`: intet nyt fra DK-VET og Statens Serum Institut. `wnv-eu`, `chik-fr`, `dengue-eu`, `cre-eu` og `salmonella-eu` venter på ECDC's ugerapport fredag.

**Usikkert**
- `shamonda-fr`: det er ikke fastslået, om virusset forårsagede dødsfaldet, og patientens alder og bopæl er ikke oplyst. Pressemeddelelsen ligger på landbrugsministeriets side, men er udsendt af sundhedsmyndighederne sammen med sundhedsministeriets krisecenter.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 7260bb2.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 22. oktober er fortsat den nyeste og står på siden) og dengue (dashboardet pr. 22. oktober, står på siden), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42 (uge 43 kommer i dag), UKHSA (ugeoversigten for uge 42 er læst af kl. 17-kørslen 22. oktober), Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte i dag og i går). Scriptet kunne ikke hente Sri Lankas side og NaTHNaC's RSS (HTTP 307, og direkte gav det et tomt svar). DR Congos situationsrapporter gennem insp.cd's medieliste (159 er fortsat den nyeste), ECDC's ebolaside (tal pr. 19. oktober, ældre end dem på siden) og ECDC's nyheder (intet efter Shamonda-virus 22. oktober), Africa CDC's ugerapport (den nyeste på siden er udgaven 11. oktober, som er læst), PAHO (myiasis 16. oktober og dengue og chikungunya 20. oktober er indarbejdet, ingen ny situationsrapport om mæslinger), US CDC's mæslingeside (fortsat pr. 15. oktober, opdateret 16. oktober), Pennsylvanias sundhedsmyndighed, Floridas ugerapport uge 41, WHO's mpox-situationsrapporter (nummer 70 findes fortsat ikke), GPEI og søgninger efter nyt om ebola i Kenya og Nigeria.

**Ændret**
- `dengue-fl`: 425 lokalt erhvervede tilfælde i 11 counties, Floridas sundhedsmyndighed pr. 17. oktober, ugerapport uge 41: https://www.floridahealth.gov/wp-content/uploads/2026/10/fl-arbovirus-report-w41-2026.pdf 57 nye på en uge. Hillsborough 346, Pinellas 51, Miami-Dade 9, Orange 8, Pasco 4 og Citrus 2, mens Brevard, Broward, Manatee, Palm Beach og Polk har ét hver. Brevard, Citrus og Manatee er nye. Nyt punkt i forløbet og i talserien, `cases` og `extra` opdateret, og ugerapport uge 40 er erstattet af uge 41 i `src`. Punktet 10. oktober bærer selv adressen til uge 40. Tallene er læst i PDF'ens tekst og som billede af første side. Outbreak News Today nævner 22. oktober et humant tilfælde af østlig hesteencephalitis (EEE) i Florida. Ugerapporten har ét humant fund i 2026, men ingen i uge 41, og det er ikke en del af denguehændelsen.
- `maesling-us`: Pennsylvania 1.317 tilfælde i 43 counties, 251 indlagte og 5 bekræftede mæslingeassocierede dødsfald, delstatens sundhedsmyndighed 21. oktober: https://www.pa.gov/agencies/health/newsroom/pa-department-of-health-nurses-surpass-10-000-mmr-vaccines-admin 31 nye tilfælde siden 19. oktober, og Washington County er kommet til. Nyt punkt i forløbet, `extra` og `src` opdateret. Dødsfaldet i Franklin County undersøges fortsat af delstaten (CIDRAP 20. oktober). `cases` er uændret, fordi US CDC's landstal fortsat er pr. 15. oktober.

**Nye**
- Ingen. Set, men ikke taget med: syfilis i Costa Rica (Outbreak News Today 22. oktober), som ikke er et udbrud af den slags, siden viser, og mæslinger i Kentucky med 174 tilfælde (Outbreak News Today 19. oktober), som hører under landstallet i `maesling-us`.

**Urørt**
- 44 hændelser uden nyt i kilderne.
- Rundtur, slået op uden nyt: `kolera` 15 dage, `difteri-ng` 29, `mpox` 10, `anthrax-zm` 25, `pest-irkutsk` 11, `ebola-nl` 13, `cre-eu` 21, `h5n1-dk` 22, `salmonella-dk` 22, `h5n1-kh` 14, `altnv-cn` 25, `dengue-asien` 11, `kolera-ye` 10, `maesling-am` 20, `h5n1-us` 15, `mpox-mo` 23, `cyclospora-us` 18, `salmonella-eu` 14 og `gul-feber-gh` 14 dage siden seneste punkt. `kolera`, `cre-eu` og `salmonella-eu` venter desuden på ECDC's ugerapport i dag. De nyeste fund om `gul-feber-gh` (sundhedsministerens pressemøde 9. oktober), `pest-irkutsk` (Bernama 9. oktober) og `h5n1-us` (CIDRAP 8. oktober) står allerede på siden.
- `ebola-drc`, `ebola-ke` og `ebola-ng`: intet nyere end tallene på siden. Situationsrapport 160 er ikke i insp.cd's medieliste.

**Usikkert**
- `difteri-ng`: 29 dage uden nyt punkt. NCDC's seneste situationsrapporter, som søgningen gav, er fra januar, og intet nyere end WHO AFRO's tal pr. uge 34 er fundet. Næste kørsel får kontrollens advarsel om 30 dage og skal tage stilling til `live`.
- `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Hører til kl. 11-kørslen.
- NaTHNaC's RSS https://travelhealthpro.org.uk/rss-outbreaks.php gav HTTP 307 i scriptet og et tomt svar direkte, og hentningsværktøjets opslag af https://travelhealthpro.org.uk/outbreaks blev ikke godkendt i tide. NaTHNaC er derfor ikke læst i denne kørsel.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit ba2e6d7.

**Mediesporet**
- To par havde status afventer i https://globus.nicco.dk/konflikter.json (genereret 23. oktober kl. 02.25 UTC).
- Afvist: `FR-US`. Artiklerne handler om Donald Trumps udtalelser om urolighederne i Frankrig og om en retssag i Massachusetts, ikke om kampe mellem landenes styrker (The Guardian 19. oktober: https://www.theguardian.com/us-news/2026/oct/19/trump-france-protests og RNZ 22. oktober: https://www.rnz.co.nz/news/world/2093680/looksmaxxing-influencer-clavicular-brings-dog-to-court-pleads-not-guilty-to-2025-rape-in-massachusetts).
- Afvist: `IL>PS` (militær støtte). Artiklerne handler om bosættervold på Vestbredden og en diplomatisk strid mellem Storbritannien og Israel, ikke om levering af våben, tropper eller udstyr fra Israel til Palæstina (The Daily Star 22. oktober: https://www.thedailystar.net/opinion/views/news/israeli-settler-terror-thrives-impunity-and-silence-4305016 og Anadolu 7. oktober: https://aa.com.tr/en/middle-east/explainer-how-a-dispute-over-illegal-israeli-settlements-led-to-a-britain-israel-diplomatic-crisis/4081445).
- Godkendt: ingen.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 22. oktober er fortsat den nyeste og står på siden, dagens er normalt ikke ude kl. 11) og dengue (dashboardet pr. 22. oktober, står på siden), WHO SEARO nummer 21 (tallene for Bangladesh er ældre end DGHS' egne på siden), WHO WPRO nummer 1066 (nummer 1067 med dagens dato gav HTTP 404 kl. 11.22), ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte i dag og i går). GPEI's Polio This Week pr. 21. oktober: https://polioeradication.org/about-polio/polio-this-week/ og WHO EMRO's nyheder: https://www.emro.who.int/media/news/ Søgning efter nye humane tilfælde af fugleinfluenza i Asien uden fund.

**Ændret**
- `polio`: Afghanistan 42 tilfælde af vild poliovirus type 1 i 2026, GPEI pr. 21. oktober: https://polioeradication.org/about-polio/polio-this-week/ Seks nye i Kabul, Kandahar og Nangarhar med lammelsesdebut i august og september. Vaccineafledte tilfælde opdateret efter samme side: type 2 DR Congo 77, Nigeria 36, Tchad 9, Mali 5, Sydsudan 4 og Togo 3, type 1 Sydsudan 18 og Madagaskar 4, type 3 Nigeria 14 og Tchad 1. Somalia (pr. 14. oktober) og Den Centralafrikanske Republik (pr. 7. oktober) står med deres gamle datoer, fordi siden ikke nævner dem i denne uge. GPEI har fortsat ikke Pakistans syvende tilfælde med, så Pakistan står med 6 efter GPEI pr. 14. oktober og 7 efter landets polioprogram pr. 19. oktober. Nyt punkt i forløbet, `cases` og `extra` opdateret. Tallene er læst i sidens rå tekst.
- `kolera-ye`: nyt punkt 22. oktober. WHO EMRO skriver, at mistænkte tilfælde af kolera er faldet de seneste uger, men at den begrænsede adgang til sundhedsvæsenet kan påvirke indberetningen i Taiz, og at over 256.000 mennesker er fordrevet fra 1. august til 19. oktober: https://www.emro.who.int/media/news/fuel-and-medical-supply-shortages-threaten-lifesaving-health-services-in-yemens-taiz-as-access-remains-severely-restricted.html Kilden er tilføjet i `src`, og `gap` nævner, at der ingen nye tal er. `cases` er uændret. Læst i sidens rå tekst.

**Nye**
- Ingen. Set, men ikke taget med: krim-kongo-blødningsfeber i Afghanistan, 1.669 mistænkte tilfælde og 71 dødsfald fra januar til september efter WHO, gengivet af NaTHNaC 22. oktober. Sygdommen er endemisk i Afghanistan, og ingen myndighed kalder årets tal usædvanlige.

**Urørt**
- 44 hændelser uden nyt i kilderne, heraf i Asien og Mellemøsten `h5n1-kh`, `h5n1-bd`, `h9n2-cn`, `sfts-th`, `altnv-cn`, `pest-irkutsk`, `maesling-bd`, `dengue-bd`, `dengue-asien`, `mers-sa` og `mpox-hk`.

**Usikkert**
- `dengue-asien`: Sri Lankas dengueside https://www.dengue.health.gov.lk/ kunne hverken hentes af scriptet, direkte (forbindelsen afbrudt) eller med hentningsværktøjet (afvist af sidens robots.txt). Tallene står fortsat pr. 12. oktober.
- `polio`: GPEI's side nævner ikke Pakistans tal i denne uge, så Pakistan står med GPEI's tal pr. 14. oktober.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 867b45b.

**Til gennemgang**
- Intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (ny meddelelse 23. oktober, indarbejdet) og dengue (dashboardet pr. 23. oktober, indarbejdet), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42 (uge 43 var endnu ikke ude kl. 17.25), UKHSA, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte til siden). Scriptet kunne ikke hente Sri Lankas side og NaTHNaC's RSS (HTTP 307). DR Congos situationsrapporter gennem insp.cd's medieliste (159 er fortsat den nyeste), ECDC's ebolaside (pr. 21. oktober med tal til 20. oktober, de samme som på siden), WHO AFRO (ingen ugebulletin nyere end uge 41 fundet), Africa CDC (ingen ny ugerapport fundet, kun pressebriefinger gengivet af medier), PAHO (opdateringen om dengue og chikungunya 20. oktober er indarbejdet, intet nyere), US CDC's mæslingeside (fortsat pr. 15. oktober, opdateret 16. oktober) og søgninger efter nyt om ebola i Kenya og Nigeria.

**Ændret**
- `maesling-bd`: 218.870 mistænkte og 23.273 bekræftede tilfælde, 1.110 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 23. oktober: https://dghs.gov.bd/pages/press-releases/6adb514d582bde01e1b1b8ab 1.110 nye mistænkte og 25 nye bekræftede tilfælde på et døgn og 7 dødsfald blandt mistænkte: 3 i Sylhet-divisionen, 2 i Dhaka-divisionen og 1 hver i Chattogram- og Mymensingh-divisionen. 194.633 indlagt og 186.798 udskrevet siden 15. marts. Nyt punkt i forløbet og i talserien (dødstallet 1.214 er de to rækker lagt sammen efter reglen), `cases`, `extra` og `src` opdateret. Punktet 22. oktober bærer selv den gamle adresse. Tallene er læst i PDF-bilaget som tekst og som billede af begge sider.
- `dengue-bd`: 119.801 indlagte og 371 dødsfald i 2026, DGHS pr. 23. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.299 nye indlagte og 3 nye dødsfald på et døgn, uge 42 har indtil videre 9.489 tilfælde og 29 dødsfald. Nyt punkt i forløbet og i talserien, `cases` opdateret. Læst i scriptets udtræk og i sidens rå tekst.
- `ebola-ke`: nyt punkt 23. oktober. Generaldirektøren for sundhed Patrick Amoth oplyser på responsens dag 17, at der fortsat er 9 bekræftede tilfælde, heriblandt det første tilfælde, der døde 5. oktober, at alle 135 kontakter er opsporet, at de otte patienter i behandling er stabile, og at de første kontakter løslades fra karantæne 25. oktober, gengivet af The Star, medie: https://www.the-star.co.ke/news/2026-10-23-ebola-all-135-contacts-traced-as-kenya-reports-no-new-cases `cases` samler nu tilfælde og dødsfald efter samme udmelding, `extra`, `gap` og `src` opdateret. Læst i sidens rå tekst.
- `ebola-ng`: nyt punkt 23. oktober. Schweiz' udenrigsministerium oplyser, at patienten er hustru til en ansat ved Schweiz' ambassade i Abuja, at parret rejste i Uganda, men ingen af dem i DR Congo, at hendes mand er isoleret uden symptomer, og at Schweiz overvejer at hente hende hjem, gengivet af AFP via Vanguard, medie: https://www.vanguardngr.com/2026/10/ebola-patient-in-nigeria-is-swiss-had-not-visited-drc-foreign-ministry/ og Reuters via Arab News, medie: https://www.arabnews.pk/world/nigeria-ebola-patient-did-not-travel-to-congo-swiss-government-says-3005034 Reuters skriver desuden, at WHO og Africa CDC 22. oktober ikke havde bekræftede oplysninger om, at hun var i DR Congo, og at Ugandas regeringstalsmand siger, at Uganda ingen tilfælde har. `gap` beskriver nu modstriden med Ugandas sundhedsministerium og de forskellige oplysninger om nationalitet. Begge kilder tilføjet i `src`. `cases` er uændret. Læst i sidernes rå tekst.

**Nye**
- Ingen.

**Urørt**
- 42 hændelser uden nyt i kilderne.
- `ebola-drc`: situationsrapport 160 findes endnu ikke i insp.cd's medieliste. `maesling-us`: US CDC's side står fortsat pr. 15. oktober. `maesling-am`, `chik-am`, `myiasis-am`: intet nyt fra PAHO efter 20. oktober.

**Usikkert**
- `ebola-ng`: patientens tilstand gengives forskelligt i nigerianske medier (svigt af flere organer efter NCDC 21. oktober, tegn på bedring i en henvisning til en anden artikel hos Vanguard). Ingen ændring i tilstanden på siden, før NCDC's egen udmelding findes. Nationaliteten og rejseruten er uafklaret og står i `gap`.
- `maesling-us`: US CDC's ugentlige opdatering mangler nu to dage efter det sædvanlige onsdagstal. Næste kørsel bør se efter den.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 15b371b.

**Mediesporet**
- Ingen par havde status afventer i https://globus.nicco.dk/konflikter.json (genereret 23. oktober kl. 14.23 UTC). Godkendt: ingen. Afvist: ingen.

**Til gennemgang**
- Intet nyt.

## 22. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (ny meddelelse 21. oktober, indarbejdet) og dengue (dashboardet pr. 21. oktober, står på siden), WHO SEARO nummer 20, WHO WPRO nummer 1066, ECDC uge 42 (uge 43 kommer fredag), UKHSA (ingen ny ugeoversigt, den kommer torsdag), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte til siden). Sri Lankas side kunne ikke hentes af scriptet. Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 7. oktober, intet nyt), DK-VET's nyheder (nyeste er dværgbændelorm hos ræve 7. oktober, som ikke er smitteudbrud hos mennesker, og fugleinfluenza i sæler 1. oktober, som står på siden), RKI's Epidemiologisches Bulletin 42/2026 15. oktober (STIKO's anbefaling af vaccination mod influenza A(H5) til udsatte faggrupper, intet udbrud) og ECDC's nyheder (intet nyt efter 1. oktober). Kvalitet: koordinaterne i alle 45 hændelser er sammenholdt med deres knuder uden fund, og kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato.

**Ændret**
- `maesling-bd`: 216.765 mistænkte og 23.212 bekræftede tilfælde, 1.101 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 21. oktober: https://dghs.gov.bd/pages/press-releases/6ad8f82c5703c40cec8212f5 997 nye mistænkte og 13 nye bekræftede tilfælde på et døgn og 1 dødsfald blandt mistænkte, i Habiganj i Sylhet-divisionen. 192.695 indlagt og 185.110 udskrevet siden 15. marts. Nyt punkt i forløbet og i talserien (dødstallet 1.205 er de to rækker lagt sammen efter reglen), `cases`, `extra` og `src` opdateret. Punktet 20. oktober bærer selv den gamle adresse. Tallene er læst i PDF-bilaget som tekst og som billede af første side. Meddelelsen hører normalt til kl. 17-kørslen, men var ude nu.

**Nye**
- Ingen. Set, men ikke taget med: NaTHNaC meldte 21. oktober ét tilfælde af cirkulerende vaccineafledt poliovirus type 2 i Kenya i 2026. Det hører under `polio`, når GPEI's ugeoversigt nævner det, og overlades til kl. 05-kørslen.

**Urørt**
- 44 hændelser uden nyt i kilderne.
- `ebola-nl`: RIVM's ebolaside kunne ikke hentes i denne kørsel, se Usikkert. Lukkes efter planen 21. november. `h5n1-dk` og `salmonella-dk`: intet nyt fra DK-VET og Statens Serum Institut. `wnv-eu`, `chik-fr`, `dengue-eu`, `cre-eu` og `salmonella-eu` venter på ECDC's ugerapport fredag.

**Usikkert**
- RIVM's side https://www.rivm.nl/ebola/actuele-informatie kunne hverken hentes direkte (forbindelsen afbrudt) eller med hentningsværktøjet (afvist af sidens robots.txt). Den engelske side er senest opdateret 11. juni og nævner ikke patienten.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 85f4a0a.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 21. oktober er fortsat den nyeste og står på siden) og dengue (dashboardet pr. 21. oktober, står på siden), WHO SEARO nummer 21 (ny, 21. oktober, men tallene for Bangladesh er ældre end DGHS' egne på siden, og Sri Lanka har ingen data efter uge 37), WHO WPRO nummer 1066, ECDC uge 42 (uge 43 kommer fredag), UKHSA (ingen ny ugeoversigt endnu, den kommer torsdag), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte til siden). Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapporter gennem insp.cd's medieliste (159 er ny), GPEI's Polio This Week (fortsat pr. 14. oktober), US CDC's mæslingeside (fortsat pr. 15. oktober, opdateret 16. oktober), Africa CDC's nyheder, PAHO's mæslingeside (ingen ny situationsrapport fundet) og søgninger efter nyt om ebola i Kenya og Nigeria og polio i Pakistan.

**Ændret**
- `ebola-drc`: 9.704 bekræftede tilfælde og 4.687 dødsfald, DR Congos sundhedsministerium pr. 20. oktober, situationsrapport 159: https://insp.cd/wp-content/uploads/2026/10/SITREP_MVEBDB_159_20_10_2026.pdf 67 nye tilfælde på et døgn, 37 i Ituri, 29 i Nordkivu og 1 i Tshopo, og 41 nye dødsfald, heraf 23 i lokalsamfundet og 18 på behandlingscentre. Ingen nye sundhedszoner. Nyt punkt i forløbet og i talserien, `cases` og `extra` opdateret, og situationsrapport 158 er erstattet af 159 i `src`. Punktet 20. oktober bærer selv adressen til 158. Tallene er læst som tekst og som billede af første side.

**Nye**
- Ingen. Set, men ikke taget med: Mauretanien melder et tilfælde af Rift Valley-feber og endnu et af krim-kongo-blødningsfeber (Outbreak News Today 21. oktober), som ikke er usædvanligt for sæsonen ifølge nogen myndighed, og NaTHNaC's melding om vaccineafledt poliovirus type 2 i Kenya, som GPEI endnu ikke har med.

**Urørt**
- 44 hændelser uden nyt i kilderne.
- `polio`: Pakistans syvende tilfælde i Karachi står allerede som punkt 19. oktober. GPEI's oversigt er fortsat pr. 14. oktober, så `cases` er uændret. `ebola-ke`: fortsat 9 tilfælde, Premium Times via AllAfrica 21. oktober. `ebola-ng`: fortsat ét tilfælde. Daily Trust skriver 21. oktober, at NCDC oplyser, at patientens tilstand er forværret. Ikke indarbejdet, fordi NCDC's egen udmelding ikke er fundet. `maesling-us` og `maesling-am`: ingen nye opgørelser fra US CDC og PAHO.
- Rundtur: hændelserne uden nyt punkt i 10 dage blev slået op af kørslen kl. 05.20 21. oktober uden nyt. I denne kørsel er `h5n1-us` søgt hos CIDRAP uden en dateret ny melding, `maesling-am` hos PAHO uden ny situationsrapport, og `polio` hos GPEI. `dengue-fl` venter på Floridas ugerapport torsdag, `kolera`, `cre-eu` og `salmonella-eu` på ECDC's ugerapport fredag.

**Usikkert**
- `ebola-ng`: patientens tilstand er kun oplyst gennem Daily Trust, medie. Ingen ændring.
- `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Hører til kl. 11-kørslen.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 903e8ab, som er det samme commit som nicco-dk/globus-nicco-dk viser.

**Mediesporet**
- To par havde status afventer i https://globus.nicco.dk/konflikter.json (genereret 22. oktober kl. 02.23 UTC).
- Afvist: `FR-PS`. Artiklerne handler om bosætteres angreb på europæiske diplomater og en fransk borgmester på Vestbredden og om en amerikansk kandidat, der blev tilbageholdt, ikke om kampe mellem franske og palæstinensiske styrker (RTÉ 21. oktober: https://www.rte.ie/news/us/2026/1021/1596309-brad-lander/ og Reuters via Al-Monitor 18. oktober: https://www.al-monitor.com/originals/2026/10/us-wants-israel-crack-down-settler-violence-west-bank-rubio-says).
- Afvist: `SY>SA`. Syrien overvejer militær hjælp til Saudi-Arabien, og landene har drøftet at sende op til 10.000 syriske soldater til krigen mod Houthi-bevægelsen, men ingen levering af våben, tropper eller udstyr er beskrevet (Reuters via Middle East Eye 7. oktober: https://www.middleeasteye.net/live-blog/live-blog-update/syria-weighs-military-aid-saudi-arabia-amid-yemen-war-sources-say og CBS News 21. oktober: https://www.cbsnews.com/live-updates/iran-war-trump-us-ceasefire-talks-ongoing/).
- Godkendt: ingen.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 21. oktober er fortsat den nyeste og står på siden, dagens er normalt ikke ude kl. 11) og dengue (dashboardet pr. 21. oktober, står på siden), WHO SEARO nummer 21 (21. oktober, tallene for Bangladesh er ældre end DGHS' egne på siden), WHO WPRO nummer 1066 (ingen nye humane tilfælde 9. til 15. oktober, nummer 1067 ventes fredag), ECDC uge 42, UKHSA (ugeoversigten for uge 42 var ikke lagt ud kl. 11.25, seneste er uge 41), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 21. og 22. oktober (et dødsfald efter influenza hos et barn 21. oktober, almindelig sæson, intet om smitte til siden). Søgninger efter nyt om fugleinfluenza hos mennesker i Kambodja og Kina, polio i Pakistan, pest i Irkutsk, mpox i Hongkong og dengue i Sri Lanka, uden nyere udmeldinger end dem på siden. Urørt: 45 hændelser, heraf rundturen `pest-irkutsk` 10 dage, `h5n1-kh` 13, `dengue-asien` 10 og `altnv-cn` 24 dage siden seneste punkt. Usikkert: Sri Lankas dengueside https://www.dengue.health.gov.lk/ kunne hverken hentes af scriptet, direkte (forbindelsen afbrudt) eller med hentningsværktøjet (afvist af sidens robots.txt), så `dengue-asien` står fortsat med tal pr. 12. oktober. WHO EMRO's nyhedsside gav kun en gammel udgave gennem hentningsværktøjet. Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 121005b. Til gennemgang: intet nyt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (ny meddelelse 22. oktober, indarbejdet) og dengue (dashboardet pr. 22. oktober, indarbejdet), WHO SEARO nummer 21, WHO WPRO nummer 1066, ECDC uge 42 (uge 43 kommer fredag), UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte til siden). Sri Lankas side kunne ikke hentes af scriptet. UKHSA's ugeoversigt for uge 42, lagt ud 22. oktober: https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026/outbreaks-under-monitoring-week-42-week-ending-16-october-2026 (ebola, fugleinfluenza i Washington, MERS og argentinsk hæmoragisk feber, som er endemisk, intet nyt til siden). DR Congos situationsrapporter gennem insp.cd's medieliste (159 er fortsat den nyeste), Africa CDC's ugerapport (udgaven 11. oktober, ældre end tallene på siden), WHO AFRO (ugebulletinen for uge 41 er indarbejdet 21. oktober, ingen nyere fundet), PAHO (opdateringen om dengue og chikungunya 20. oktober er indarbejdet), US CDC's mæslingeside (fortsat pr. 15. oktober, opdateret 16. oktober) og søgninger efter nyt om ebola i Kenya og Nigeria.

**Ændret**
- `maesling-bd`: 217.760 mistænkte og 23.248 bekræftede tilfælde, 1.103 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 22. oktober: https://dghs.gov.bd/pages/press-releases/6ad9f6519422db94cd42950c 995 nye mistænkte og 36 nye bekræftede tilfælde på et døgn og 2 dødsfald blandt mistænkte, begge i Dhaka-distriktet. 193.608 indlagt og 185.927 udskrevet siden 15. marts. Nyt punkt i forløbet og i talserien (dødstallet 1.207 er de to rækker lagt sammen efter reglen), `cases`, `extra` og `src` opdateret. Punktet 21. oktober bærer selv den gamle adresse. Tallene er læst i PDF-bilaget som tekst og som billede af første side.
- `dengue-bd`: 118.502 indlagte og 368 dødsfald i 2026, DGHS pr. 22. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.512 nye indlagte og 4 nye dødsfald på et døgn, uge 42 har indtil videre 8.190 tilfælde og 26 dødsfald. Nyt punkt i forløbet og i talserien, `cases` opdateret. Læst i scriptets udtræk og i sidens rå tekst.
- `ebola-ng`: nyt punkt 21. oktober. NCDC oplyser på et beredskabsmøde, at patientens tilstand er forværret til svigt af flere organer, og at 44 nære kontakter følges, gengivet af Blueprint, medie: https://blueprint.ng/ncdc-reveals-real-identify-of-ebola-patient-in-dire-situation-us-issues-health-advisory/ Daily Trust skrev det samme 21. oktober. Kilden er tilføjet i `src`. `cases` er uændret.

**Nye**
- Ingen.

**Urørt**
- 42 hændelser uden nyt i kilderne.
- `ebola-drc`: situationsrapport 160 findes endnu ikke i insp.cd's medieliste. `ebola-ke`: fortsat 9 bekræftede tilfælde og 1 dødsfald. Sundhedsministeriet skriver ifølge Citizen Digital 22. oktober, at der ingen nye tilfælde er, og at de otte patienter i behandling er stabile: https://citizen.digital/article/kenya-reports-zero-new-ebola-cases-as-govt-says-end-of-outbreak-within-reach-n392534 `maesling-us`: US CDC havde kl. 17.30 endnu ikke opdateret onsdagens tal, siden står fortsat pr. 15. oktober.

**Usikkert**
- `ebola-ng`: patientens tilstand er kun oplyst gennem medier, der gengiver NCDC. NCDC's egen udmelding er ikke fundet.
- `maesling-us`: US CDC's ugentlige opdatering mangler en dag efter det sædvanlige. Næste kørsel bør se efter den.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit f135158.

**Mediesporet**
- Ét par havde status afventer i https://globus.nicco.dk/konflikter.json (genereret 22. oktober kl. 15.23 UTC).
- Afvist: `HT-SV`. Fire salvadoranske soldater fra den FN-støttede Gang Suppression Force, som støtter Haitis sikkerhedsstyrker, blev angrebet og bortført af kriminelle bander nær Croix-des-Bouquets, og El Salvador har indledt en redningsaktion. Det er ikke kampe mellem de to landes styrker eller med en myndighed, der kontrollerer Haiti (AP via Al Jazeera 22. oktober: https://www.aljazeera.com/news/2026/10/22/el-salvadors-bukele-threatens-haitian-gangs-over-abducted-soldiers og Anadolu 22. oktober: https://aa.com.tr/en/americas/bukele-threatens-haitian-gangs-over-4-salvadorans-held-hostage/4096542).
- Godkendt: ingen.

**Til gennemgang**
- Intet nyt.

## 21. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS (ingen ny meddelelse efter 20. oktober), DGHS' dengue (dashboardet pr. 20. oktober, står på siden), WHO SEARO nummer 20, WHO WPRO nummer 1066, ECDC uge 42 (uge 43 kommer fredag), UKHSA (ingen ny ugeoversigt, den kommer torsdag), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 7. oktober, intet nyt), DK-VET's nyheder (intet nyt), RIVM's ebolaside (seneste opdatering 19. oktober, intet nyt om `ebola-nl`) og DR Congos situationsrapporter gennem insp.cd's medieliste (157 er fortsat den nyeste). Outbreak News Today meldte 20. oktober et ebolatilfælde i Abuja og Kenyas niende tilfælde. Begge er alvorlige og er taget med uanset vagtplanens række.

**Ændret**
- `ebola-ke`: 9 bekræftede tilfælde, Kenyas sundhedsministerium gengivet af Blueprint, medie, pr. 20. oktober: https://blueprint.ng/kenya-confirms-9th-ebola-case-as-authorities-trace-135-contacts/ Det niende tilfælde er en 24-årig mand, nært familiemedlem til det første tilfælde, som testede positiv 19. oktober efter at have fået symptomer i karantæne. Alle ni tilfælde hører til én klynge, og 134 af 135 kontakter er opsporet og i karantæne. WHO AFRO skriver samme dag, at Kenya har meldt ni tilfælde: https://afro.who.int/countries/nigeria/news/nigeria-confirms-imported-case-ebola-bundibugyo-virus-disease Nyt punkt i forløbet, `cases`, `extra`, `gap`, `rel` og `src` opdateret. Dødstallet 1 står fortsat med Associated Press pr. 18. oktober, fordi ingen kilde gentager et samlet dødstal 20. oktober. Tallene er læst i Blueprints rå tekst og bekræftet af Eastleigh Voice gennem hentningsværktøjet.
- `cchf-ir`: `live` er sat til `false`. Kontrollen ville advare om over 30 dage uden nyt punkt (seneste 20. september). Kl. 11.20-kørslen 20. oktober søgte på engelsk og persisk, og denne kørsel søgte på engelsk, uden nyt fra de iranske myndigheder. Udbruddet er ikke erklæret afsluttet. Ingen andre felter er ændret.
- `ebola-drc`: `ebola-ng` er tilføjet i `rel`. Ingen tal er ændret.

**Nye**
- `ebola-ng`: et importeret tilfælde af ebola (Bundibugyo-virus) i Abuja, Nigeria. Nigerias føderale sundhedsministerium bekræftede tilfældet 20. oktober: https://health.gov.ng/fg-confirms-ebola-disease-case-in-fct-activates-public-health-response/ Patienten er en kvinde, der kom med fly fra Uganda, og 44 nære kontakter er identificeret. WHO AFRO oplyser samme dag, at hun fik symptomer 7. oktober, fire dage efter ankomsten, søgte behandling på et privathospital i Abuja 11. oktober, og at Nigeria er det femte land, der har påvist virus under udbruddet: https://afro.who.int/countries/nigeria/news/nigeria-confirms-imported-case-ebola-bundibugyo-virus-disease Trinnet er `udbrud`, fordi der endnu ikke er påvist smitte i Nigeria. Begge sider er læst som rå tekst.

**Urørt**
- 41 hændelser uden nyt i kilderne.
- `ebola-nl`: RIVM har intet nyt efter 10. oktober og lukkes efter planen 21. november. `wnv-eu`, `chik-fr`: NaTHNaC har tal pr. land fra 12. til 16. oktober, men ECDC's ugerapport, som hændelserne bygger på, kommer først fredag. `chik-am`: 29 dage siden seneste punkt (22. september). Næste kørsel skal tage stilling til `live`.
- Kontrollen gav ingen advarsler om tal i `cases` uden opgørelsesdato, så vagtplanens opgave med tre sådanne hændelser havde intet at rette.

**Usikkert**
- `ebola-ng`: smittekilden er ikke fastslået, og det er ikke oplyst, hvor i Uganda patienten rejste fra. Uganda erklærede sit udbrud slut i september ifølge RIVM. Det står i `gap`. Rutens knude for Uganda er sat ved Kampala som landets hovedstad, ikke som et kendt opholdssted.
- `ebola-ke`: Kenyas sundhedsministeriums egen udmelding om det niende tilfælde er ikke fundet. Eastleigh Voice afviser direkte opslag (403) og er læst med hentningsværktøjet.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 577d2e6.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (ingen meddelelse nyere end 20. oktober) og dengue (dashboardet pr. 20. oktober, står på siden), WHO SEARO nummer 20, WHO WPRO nummer 1066, ECDC uge 42 (uge 43 kommer fredag), UKHSA (ingen ny ugeoversigt, den kommer torsdag), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapporter gennem insp.cd's medieliste (157 er fortsat den nyeste), ECDC's ebolaside (opdateret 20. oktober, samme tal som på siden), WHO AFRO's ugentlige situationsrapport for Kenya 5. til 16. oktober (ældre end tallene på siden), PAHO's epidemiologiske alarmer og opdateringer (ny opdatering om dengue og chikungunya 20. oktober, indarbejdet) og ECDC's månedlige globale oversigt over chikungunya (fortsat pr. 30. august). Søgninger efter nyt om ebola i Kenya og Nigeria, gul feber i Ghana, difteri i Nigeria og Marokko, miltbrand i Zambia, mpox i USA og fugleinfluenza i fjerkræ i USA. Statens Serum Institut, DK-VET og RIVM blev gennemgået af kørslen kl. 00.20 og er ikke slået op igen.

**Ændret**
- `chik-am`: 213.919 mistænkte tilfælde, heraf 78.481 bekræftede, og 88 dødsfald i 20 lande og territorier i Amerika fra uge 1 til uge 38 2026, PAHO pr. 20. oktober: https://www.paho.org/sites/default/files/2026/10/2026-20-october-phe-dengue-chkvfinalen.pdf Nyt punkt i forløbet, `cases`, `extra` og `src` opdateret med landetal for Brasilien, Bolivia, Fransk Guyana og Costa Rica fra samme rapport. ECDC's globale tal 250.051 tilfælde og 87 dødsfald pr. 30. august omfatter også lande uden for Amerika. Det står i `extra`, og talserien er ikke forlænget med PAHO's tal, fordi de to opgørelser ikke kan sammenlignes. Tallene er læst i PDF'ens tekst.
- `ebola-ng`: nyt punkt i forløbet 20. oktober. Ugandas sundhedsministerium oplyser, at der ikke er aktive tilfælde af ebola i Uganda, og at patienten havde været i det østlige DR Congo i forretningsøjemed og rejste gennem Uganda i begyndelsen af oktober uden symptomer. Gengivet af Daily Monitor: https://www.monitor.co.ug/uganda/news/national/uganda-urges-calm-confirms-no-active-ebola-cases-in-country-5639738 og af Punch via Parrot Nigeria: https://parrotnigeria.com/2026/10/21/ebola-uganda-seeks-nigerian-womans-travel-history-from-fg/ `gap` og `src` opdateret. Knuder og rute er ikke ændret.

**Nye**
- Ingen. Set, men ikke taget med: difteri i Marokko (se Til gennemgang), Outbreak News Today 20. oktober om et udbrud af dengue på Marshalløerne og CIDRAP om medfødte mæslinger i Pennsylvania (hører under `maesling-us`, hvis US CDC nævner det).

**Urørt**
- 43 hændelser uden nyt i kilderne.
- Rundtur: `difteri-ng` 27 dage siden seneste punkt, `anthrax-zm` 23, `altnv-cn` 23, `mpox-mo` 21, `h5n1-dk` 20, `salmonella-dk` 20, `cre-eu` 19, `maesling-am` 18, `cyclospora-us` 16, `kolera` 13, `h5n1-us` 13, `h5n1-kh` 12, `salmonella-eu` 12, `gul-feber-gh` 12, `dengue-fl` 11 og `ebola-nl` 11. Slået op i denne kørsel uden nyt: `difteri-ng` (seneste fundne udmelding fra NCDC er fra begyndelsen af september), `anthrax-zm`, `gul-feber-gh` (sundhedsministerens tal 9. oktober står på siden), `maesling-am` (PAHO's situationsrapport 14 findes endnu ikke), `mpox-mo`, `h5n1-us` og `h5n1-kh` (WHO WPRO nummer 1066). `dengue-fl` venter på Floridas ugerapport torsdag, `salmonella-eu`, `cre-eu` og `kolera` på ECDC's ugerapport fredag. De øvrige er gennemgået af kørslen kl. 00.20 eller tidligere uden nyt.
- `ebola-drc`: situationsrapport 158 findes endnu ikke i insp.cd's medieliste. `ebola-ke`: fortsat 9 tilfælde. ECDC skriver 8 tilfælde pr. 20. oktober, og Reuters gengiver sundhedsministeriet med 9 samme dag.

**Usikkert**
- `ebola-ng`: Nigerias sundhedsministerium skriver, at patienten kom med fly fra Uganda. Ugandas sundhedsministerium skriver ifølge medierne, at hun var i det østlige DR Congo og kun rejste gennem Uganda. Ministeriets egen udmelding er ikke fundet på https://health.go.ug/press-statements/ Rutens knude står fortsat ved Kampala, og forskellen står i `gap`.
- `chik-am`: grafen har ECDC's globale tal og er ikke forlænget. Ejeren kan overveje, om talserien skal skifte til PAHO's tal for Amerika.
- Sri Lankas side er ikke prøvet med hentningsværktøjet i denne kørsel, fordi `dengue-asien` hører til kl. 11-kørslen.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 624856b.

**Mediesporet**
- Ét par havde status afventer.
- Afvist: `GB-SA`. Storbritannien sender Typhoon-kampfly til Saudi-Arabien for at forsvare landet mod Houthi-bevægelsens angreb, og flyene skal ikke angribe mål i Yemen. Landene er allierede og kæmper ikke mod hinanden (Deutsche Welle 21. oktober: https://www.dw.com/en/united-kingdom-uk-saudi-arabia-houthis-yemen/a-79718467 og AFP via The New Zealand Herald 20. oktober: https://www.nzherald.co.nz/world/uk-to-deploy-fighter-jets-to-help-protect-saudi-arabia-from-houthi-attacks/PJ556AD6GRGSZCNE2SESMLYBDE/). Udsendelsen kan senere dukke op som militær støtte `GB>SA`, som afgøres efter reglen for militær støtte.
- Godkendt: ingen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: difteri i Marokko, egen hændelse eller fortsat kun omtale i `difteri-afro`.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 20. oktober er fortsat den nyeste, dagens er normalt ikke ude kl. 11) og dengue (dashboardet pr. 20. oktober, står på siden), WHO SEARO nummer 20 (nummer 21 findes endnu ikke på den faste adresse), WHO WPRO nummer 1066, ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 20. og 21. oktober (intet om smitte). WHO EMRO's nyheder (kolera i Yemen 13. oktober står på siden, og WHO EMRO skriver, at der ikke er bekræftet tilfælde af ebola i regionen), GPEI's ugeoversigt (fortsat Afghanistan 36 og Pakistan 6 tilfælde af vild poliovirus type 1, som på siden) og søgninger efter nyt om fugleinfluenza hos mennesker i Kina, Nipah og polio i Pakistan. Usikkert: Sri Lankas dengueside https://www.dengue.health.gov.lk/ kunne hverken hentes af scriptet, direkte (forbindelsen afbrudt) eller med hentningsværktøjet (afvist af sidens robots.txt), så `dengue-asien` står urørt med tal pr. 12. oktober. Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 9feadd7.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 20. oktober er fortsat den nyeste på listen https://dghs.gov.bd/pages/press-releases kl. 17.22, også ved direkte opslag) og dengue (dashboardet pr. 21. oktober, indarbejdet), WHO SEARO nummer 20, WHO WPRO nummer 1066, ECDC uge 42, UKHSA (ingen ny ugeoversigt), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte til siden). Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapporter gennem insp.cd's medieliste (158 er ny), WHO AFRO's ugebulletin for uge 41 (lagt ud 21. oktober, indarbejdet), Africa CDC's nyheder (intet nyt efter meldingerne om Kenya), PAHO's epidemiologiske alarmer og opdateringer (opdateringen om dengue og chikungunya 20. oktober er indarbejdet af kørslen kl. 05.20), US CDC's mæslingeside (fortsat pr. 15. oktober, opdateret 16. oktober) og søgninger efter nyt om ebola i Kenya og Nigeria.

**Ændret**
- `ebola-drc`: 9.637 bekræftede tilfælde og 4.646 dødsfald, DR Congos sundhedsministerium pr. 19. oktober, situationsrapport 158: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_158_19_10_2026.pdf 85 nye tilfælde på et døgn, 43 i Ituri, 33 i Nordkivu, 6 i Haut-Uélé, 2 i Tshopo og 1 i Nord-Ubangi, og 44 nye dødsfald, heraf 29 i lokalsamfundet og 15 på behandlingscentre. Ingen nye sundhedszoner. Nyt punkt i forløbet og i talserien, `cases` og `extra` opdateret, og situationsrapport 157 er erstattet af 158 i `src`. Punktet 19. oktober bærer selv adressen til 157. Tallene er læst som tekst og som billede af første side.
- `dengue-bd`: 116.990 indlagte og 364 dødsfald i 2026, DGHS pr. 21. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.373 nye indlagte og 7 nye dødsfald på et døgn, uge 42 har indtil videre 6.678 tilfælde og 22 dødsfald. Nyt punkt i forløbet og i talserien. Læst i scriptets udtræk og i sidens rå tekst.
- `kolera`: nyt punkt 5. oktober for Zambia: 573 tilfælde, heraf 115 laboratoriebekræftede, og 15 dødsfald i 12 distrikter i fem provinser, WHO AFRO's ugebulletin uge 41: https://iris.who.int/bitstreams/41f85b00-a89e-4d52-9c69-9e3b8f96a164/download `gap` og `src` opdateret. `cases` er uændret med de globale tal.
- `gul-feber-gh`: nyt punkt 22. september: 42 mistænkte tilfælde og 13 dødsfald i syv distrikter i Upper West Region fra 30. august til 22. september, 13 IgM-positive og 3 PCR-bekræftede, alle døde, WHO AFRO's ugebulletin uge 41 (samme adresse). `extra` og `src` opdateret. Punktet er sat ind i datoorden før punktet 8. oktober.
- `difteri-ng`: `cases` er nu 16.997 tilfælde og 596 dødsfald i 2026 til og med uge 34 (23. august), WHO AFRO's ugebulletin uge 41, i stedet for mediets "over 10.000 bekræftede". Nyt punkt 23. august sat ind i datoorden, `extra` med fordelingen på stater og `src` opdateret.
- `maesling-us`: `extra` siger nu, at US CDC har 3 dødsfald i 2026 i sin tabel (siden opdateret 16. oktober), ikke 2. Læst to gange med hentningsværktøjet. Tallene for tilfælde er uændrede, fordi US CDC endnu ikke har opdateret onsdagens tal.

**Nye**
- Ingen.

**Urørt**
- 39 hændelser uden nyt i kilderne.
- `maesling-bd`: DGHS' meddelelse for 21. oktober var ikke på listen kl. 17.22. `ebola-ke`: fortsat 9 tilfælde. WHO AFRO's ugebulletin har kun tal pr. 11. oktober. `ebola-ng`: intet nyt efter 20. oktober. `maesling-us`: US CDC opdaterer om onsdagen ved middagstid amerikansk østkysttid, efter denne kørsel.

**Usikkert**
- `kolera`: WHO AFRO (573 tilfælde og 15 dødsfald pr. 5. oktober) og NaTHNaC (909 tilfælde og 25 dødsfald, 14. oktober) er uenige om Zambia. Ingen af tallene er sat i `cases`, og forskellen står i `gap`.
- `difteri-ng`: WHO AFRO's tabel har en kolonne med 12.491 "bekræftede" tilfælde, mens teksten siger, at kun 0,4 procent er laboratoriebekræftet. Kolonnen er derfor ikke brugt.
- `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Hører til kl. 11-kørslen og er ikke prøvet med hentningsværktøjet.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit d0cecda.

**Mediesporet**
- Ingen par havde status afventer i https://globus.nicco.dk/konflikter.json (genereret 21. oktober kl. 14.23 UTC). Intet godkendt eller afvist.

**Til gennemgang**
- Intet nyt.

## 20. oktober 2026

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 18. oktober er fortsat den nyeste på listen https://dghs.gov.bd/pages/press-releases) og dengue (dashboardet pr. 19. oktober), WHO SEARO's bulletin nummer 20 (næste udgave ventes 21. oktober), WHO WPRO's oversigt nummer 1066 (ingen nye humane tilfælde af fugleinfluenza 9. til 15. oktober), ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 19. oktober (svær influenza hos et barn og legionærsyge, intet til siden). WHO EMRO's nyhed om kolera i Yemen 13. oktober (indarbejdet). Søgninger efter Pakistans syvende poliotilfælde, nyt om Krim-Congo-blødningsfeber i Iran og nye tilfælde af ebola i Kenya. Fordi kørslerne 19. oktober kl. 17.20 og 20. oktober kl. 00.20 og 05.20 ikke blev gennemført, er DR Congos situationsrapporter gennem insp.cd's medieliste og ECDC's ebolaside også læst.

**Ændret**
- `ebola-drc`: 9.552 bekræftede tilfælde og 4.602 dødsfald, DR Congos sundhedsministerium pr. 18. oktober, situationsrapport 157: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_157_18_10_2026.pdf 97 nye tilfælde på et døgn, 48 i Nordkivu, 42 i Ituri og 7 i Haut-Uélé, og 41 nye dødsfald. Situationsrapport 156 pr. 17. oktober havde 9.455 og 4.561: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_156_17_10_2026.pdf ECDC's ebolaside har de samme tal pr. 17. oktober. To nye punkter i forløbet og i talserien, `cases` og `extra` opdateret, og situationsrapport 155 er erstattet af 157 i `src`. Punktet 17. oktober bærer selv adressen til 155. Tallene er læst som tekst og som billede af første side.
- `dengue-bd`: 114.251 indlagte og 352 dødsfald i 2026, DGHS pr. 19. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.851 nye indlagte og 4 nye dødsfald på et døgn, uge 42 har indtil videre 3.939 tilfælde og 10 dødsfald. Nyt punkt i forløbet og i talserien.
- `polio`: nyt punkt i forløbet 19. oktober. Pakistans nationale nødcenter for polioudryddelse, NEOC, har bekræftet landets syvende tilfælde i 2026, en seks måneder gammel dreng fra Jamali Colony i Karachi East, gengivet af The Express Tribune: https://tribune.com.pk/story/2635744/karachi-polio-case-takes-pakistans-tally-to-seven-this-year og Xinhua: https://english.news.cn/asiapacific/20261019/9eae95e8cdf14c83bad3e08767b6a852/c.html Ny stedknude for Karachi East, og The Express Tribune er sat i `src` med tilføjelsen `, medie`. `cases` er uændret med GPEI's 6 tilfælde pr. 14. oktober.

**Nye**
- Ingen.

**Urørt**
- 38 hændelser uden nyt i kilderne.
- `maesling-bd`: DGHS' meddelelse for 19. oktober var ikke på listen kl. 11.20. `dengue-asien`: Sri Lankas side kunne ikke hentes. `mers-sa`: Outbreak News Today 18. oktober gengiver WHO's 8 tilfælde, som står på siden. `kolera-ye`: intet nyt efter WHO EMRO 13. oktober. `h5n1-kh`: intet nyt tilfælde i WHO WPRO nummer 1066. `pest-irkutsk`: intet nyt efter DON 620. `ebola-ke`: fortsat 8 tilfælde og 1 dødsfald, ECDC pr. 18. oktober.
- `cchf-ir`: 30 dage siden seneste punkt (20. september). Søgninger på engelsk og persisk gav intet nyt fra de iranske myndigheder. `live` er ikke ændret, fordi kontrollen først advarer efter over 30 dage. Næste kørsel skal tage stilling.

**Usikkert**
- `polio`: typen af poliovirus i Pakistans syvende tilfælde er ikke oplyst i kilderne. Tallet er derfor kun skrevet i forløbet og ikke i `cases`, som er GPEI's tal for vild poliovirus type 1.
- `dengue-asien`: https://www.dengue.health.gov.lk/ kunne ikke hentes direkte (forbindelsen afbrudt). Hentningsværktøjet er tidligere afvist af sidens robots.txt og er ikke prøvet igen.
- Kørslerne 19. oktober kl. 17.20 og 20. oktober kl. 00.20 og 05.20 efterlod intet commit, så `DATA_TID` stod på 19. oktober kl. 11.23 i omkring 24 timer. Tjekket af par i mediesporet, som hører til kl. 05 og kl. 17, er derfor ikke gennemført siden 19. oktober kl. 05.20. Fem par står som afventer: `IL-SY`, `FR-IL`, `RU>UA`, `MP-US` og `CN-PH`. Denne kørsel har ikke afgjort dem, fordi rækken kl. 11 ikke omfatter tjekket.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit e72c6e5.

**Til gennemgang**
- Nyt i GENNEMGANG.md: tre kørsler i træk er ikke gennemført.

### Kl. 11.35, ejerens afgørelser i gennemgangen

Ejeren har afgjort 15 punkter fra GENNEMGANG.md på en beslutningsside 20. oktober. 14 fulgte forslaget, og botulismen blev taget med. Punkterne er fjernet fra GENNEMGANG.md, undtagen de 30 udenlandske datacentre, som efterprøves nu.

**Ændret i datasættet (gamle punkter, rettet efter ejerens afgørelse)**
- `ebola-nl`: står som aktiv og lukkes 21. november, 42 dage efter RIVM's melding 10. oktober om negativ test, hvis der ikke kommer sekundære tilfælde. Det er WHO's regel for, hvornår et ebolaudbrud er slut. `naeste` er rettet.
- `ebola-drc`: punktet 13. oktober efter AP er erstattet af punktet 11. oktober efter situationsrapport 150 med 9.065 bekræftede tilfælde og 4.381 dødsfald, som i rapportens oversigt og tabel: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_150_11_10_2026.pdf Talserien har fået punktet 11. oktober.
- `kolera`: WHO's dato for Zambia bliver stående. NaTHNaC's dato 28. juli og tallene 909 tilfælde og 25 dødsfald står under Usikkert, til Zambias egen myndighed er fundet.
- `mers-sa`: punktet 31. august om ingen nye tilfælde er erstattet af to punkter med symptomdebut 11. og 20. september efter WHO 15. oktober. `naeste` siger nu otte sporadiske tilfælde fra 1. januar til 5. oktober.
- `sfts-th`: punktet er dateret 17. september efter Thai PBS World og er ikke længere mærket omtrentligt.
- `h5n1-us`: handler igen om fjerkræ i Midtvesten med trinnet reservoir. Det humane tilfælde og malkekvæget i Washington står i den nye hændelse `h5n1-wa`.

**Nye**
- `h5n1-wa`: fugleinfluenza hos et menneske i Yakima County i Washington efter udsættelse for smittet malkekvæg, Yakima Health District 15. oktober: https://www.yakimacounty.us/DocumentCenter/View/46716
- `botulisme-dk`: seks indlagte med alvorlig forgiftning efter behandling med botulinumtoksin i Region Sjælland, Styrelsen for Patientsikkerhed 9. september: https://stps.dk/nyheder/2026/sep/seks-tilfaelde-af-alvorlig-forgiftning-efter-behandling-med-botulinumtoksin Det er en forgiftning og ikke smitte.

**Ændret i mediesporet**
- `IL-SY` er afvist efter reglen om direkte kampe mellem parternes styrker.

**Ændret i reglerne (OPDATERING.md)**
- Forgiftninger og lignende hændelser uden smitte tages med, når de har forbindelse til Danmark. Uden for Danmark afgøres de enkeltvis.
- Et importeret ebolatilfælde uden sekundære tilfælde lukkes 42 dage efter den negative test.
- Fejler kildescriptet mod Sri Lankas dengueside, læses den med hentningsværktøjet.
- DR Congos situationsrapporter findes gennem insp.cd's medieliste.

**Svar fra ejeren**
- De planlagte kørsler 19. oktober kl. 17.20 og 20. oktober kl. 00.20 og 05.20 kørte ikke, fordi kontoen var løbet tør for forbrug. Opgaverne er ikke fejlbehæftede, og punktet er fjernet fra GENNEMGANG.md. Mediesporets par tjekkes igen af den næste kørsel, der har det i vagtplanen.

### Kl. 11.45, datacentre: de sidste 30 udenlandske efterprøvet

Ingen gennemgang af kilder til smitteudbruddene og ingen ændrede tal i datasættet.

**Ændret i laget Datacentre (efter ejerens afgørelse om at efterprøve dem nu)**
- De 30 udenlandske anlæg, der ikke var efterprøvet 17. oktober, er tjekket felt for felt mod kilderne. 21 havde ingen fejl.
- Rettet: ejeren af VIRTUS i Wustermark og Elsham Tech Park er den, kilderne nævner, og VIRTUS' annoncering er dateret 6. september 2023. Ejer eller operatør uden kilde er fjernet for Project Jade i Cheyenne, Reliance og Meta i Jamnagar, SoftBank i Tomakomai og Khazna i Ajman. Effekten for Scala AI City står uden type, fordi kilden ikke siger, om det er IT-effekt.
- Ny status: BDx i Jatiluhur står som planlagt, fordi Vestjavas guvernør 30. september bad byggeriet standset. Digital Edge i Bekasi og CDC i Marsden Park er under opførelse efter rejsegilde i maj 2026 og første spadestik i oktober 2024. Fermi America i Amarillo er under opførelse efter lejeaftalen med TensorWave 10. august 2026. AirTrunk MEL2 ventes åbnet i 2027.
- Laget har 149 anlæg: 81 i drift, 36 under opførelse, 6 godkendt og 26 planlagt.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelserne 19. og 20. oktober, indarbejdet) og dengue (dashboardet pr. 20. oktober, indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1066, ECDC uge 42, UKHSA (ingen ny ugeoversigt), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte til siden). Sri Lankas side kunne ikke hentes af scriptet. WHO AFRO's side med udbrud og nødsituationer (intet nyt efter 9. oktober), Africa CDC's nyheder (seneste 17. oktober om Kenya, indarbejdet), PAHO's epidemiologiske alarmer (seneste 16. oktober om myiasis, står i GENNEMGANG.md), DR Congos situationsrapporter gennem insp.cd's medieliste (157 er fortsat den nyeste) og CIDRAP om Kenya (fortsat 8 tilfælde). US CDC's mæslingetal udkommer onsdag, og `maesling-us` står med tallet pr. 15. oktober.

**Ændret**
- `maesling-bd`: 215.768 mistænkte og 23.199 bekræftede tilfælde, 1.100 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 20. oktober: https://dghs.gov.bd/pages/press-releases/6ad751312e520f8fc88d1dfe Det seneste døgn 1.217 nye mistænkte tilfælde, 42 nye bekræftede og 3 dødsfald blandt mistænkte. Meddelelsen pr. 19. oktober havde 214.551 mistænkte og 23.157 bekræftede tilfælde og 1.097 dødsfald blandt mistænkte: https://dghs.gov.bd/pages/press-releases/6ad750a0734da992ba75b6d1 To nye punkter i forløbet og i talserien, hvor dødstallet er de to rækker lagt sammen efter reglen i OPDATERING.md. `cases`, `extra` (dødsfald, indlagte 191.761 og udskrevne 184.168) og kilden i `src` er opdateret. Tallene er læst som tekst og som billede af første side i begge PDF'er.
- `dengue-bd`: 115.617 indlagte og 357 dødsfald i 2026, DGHS pr. 20. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.366 nye indlagte og 5 nye dødsfald på et døgn, uge 42 har indtil videre 5.305 tilfælde og 15 dødsfald. Nyt punkt i forløbet og i talserien.

**Nye**
- Ingen.

**Urørt**
- 41 hændelser uden nyt i kilderne.
- `ebola-drc`: situationsrapport 158 findes endnu ikke i insp.cd's medieliste. `ebola-ke`: fortsat 8 bekræftede tilfælde og 1 dødsfald (CIDRAP 20. oktober, NaTHNaC 19. oktober). `dengue-fl`: Outbreak News Today melder 19. oktober to lokalt erhvervede tilfælde i Citrus County efter amtets sundhedsmyndighed. Floridas ugerapport kommer torsdag, så tallet er ikke ændret. `kolera`: NaTHNaC's tal for Zambia er de samme, som står under Usikkert. `chik-am`: 28 dage siden seneste punkt (22. september). ECDC's månedlige globale opgørelse pr. 30. august er den nyeste, så næste kørsler skal tage stilling til `live`, når der er gået over 30 dage. `cchf-ir`: 30 dage siden seneste punkt, hører til kl. 11-kørslen.

**Usikkert**
- `dengue-asien`: https://www.dengue.health.gov.lk/ kunne ikke hentes af scriptet (forbindelsen afbrudt). Hører til kl. 11-kørslen og er ikke prøvet med hentningsværktøjet.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 14a6bb2.

**Mediesporet**
- Fem par havde status afventer. Alle fem er afvist.
- `FR-IL`: bosætteres angreb på en fransk borgmester og en europæisk delegation på Vestbredden (Middle East Eye 17. oktober: https://www.middleeasteye.net/live-blog/live-blog-update/france-demands-israel-arrest-settlers-who-attacked-french-mayor-west og Al Jazeera 18. oktober: https://www.aljazeera.com/news/2026/10/18/a-timeline-of-west-bank-attacks-on-palestinians-and-foreign-officials), ikke kampe mellem landenes styrker.
- `CN-PH`: diplomatisk strid om den kinesiske ambassadørs udtalelse om brug af magt (Taipei Times 17. oktober: https://www.taipeitimes.com/News/world/archives/2026/10/17/2003866142 og Bloomberg via The Star 19. oktober: https://www.thestar.com.my/aseanplus/aseanplus-news/2026/10/19/philippine-secretary-lazaro-says-china-ambassador039s-statement-was-provocative-and-unacceptable), ingen sammenstød i perioden.
- `MP-US`: Nordmarianerne er ikke nævnt. Artiklerne handler om amerikansk indenrigspolitik og uroen i Frankrig (The Guardian 19. oktober: https://www.theguardian.com/us-news/2026/oct/19/trump-france-protests).
- `RU>UA`: artiklerne handler om krigen og et topmøde (Euronews 19. oktober: https://www.euronews.com/2026/10/19/putin-seeks-ukraine-summit-with-trump-and-xi-but-refuses-talks-with-zelenskyy), ikke om militær støtte fra Rusland til Ukraine.
- `GB>IL`: striden om konsulatet i Østjerusalem og regeringens afvisning af en undersøgelse af tidligere våbenleverancer (Middle East Eye 20. oktober: https://www.middleeasteye.net/news/burnham-rejects-jeremy-corbyns-call-public-inquiry-british-complicity-gaza-genocide), ikke leverancer i perioden beskrevet af to medier.
- Godkendt: ingen.

**Til gennemgang**
- Intet nyt.

### Kl. 20.05, ejerens afgørelser om de fire nye punkter

Ejeren har afgjort de fire punkter, kørslerne skrev 17. til 18. oktober, på en beslutningsside 20. oktober. Alle fulgte forslaget. Punkterne er fjernet fra GENNEMGANG.md, som nu ingen åbne punkter har.

**Ændret i datasættet (gamle punkter, rettet efter ejerens afgørelse)**
- `difteri-ng`: 10.476 bekræftede tilfælde, 12.977 mistænkte og 406 dødsfald stod uden kilde. `cases` og punktet 28. august siger nu det, kilden siger: over 10.000 bekræftede tilfælde i 2026, NCDC's generaldirektør 28. august, gengivet af The Guardian Nigeria: https://guardian.ng/?p=2907334
- `altnv-cn`: AABB er mærket som sekundær kilde, fordi den genfortæller undersøgelsen i New England Journal of Medicine.

**Nye**
- `myiasis-am`: myiasis med skruelarve i Mexico og Mellemamerika, 1.355 bekræftede tilfælde og 5 dødsfald i seks lande fra januar til september 2026 efter PAHO's epidemiologiske alarm 16. oktober: https://www.paho.org/en/documents/epidemiological-alert-myiasis-caused-cochliomyia-hominivorax-americas-region-16-october Det er en parasit og ikke smitte mellem mennesker.

**Ændret i reglerne (OPDATERING.md)**
- Uden for Danmark tages hændelser uden smitte med, når WHO eller en af WHO's regionale afdelinger udsender en alarm om tilfælde hos mennesker.

**Ændret i kildescriptet**
- `tools/hent-kilder.mjs`, delen `dghs`, viser nu alle DGHS' meddelelser nyere end den nyeste i `maesling-bd`, ældste først. Prøvet 20. oktober kl. 20.00 med en ældre meddelelse som udgangspunkt: scriptet viste meddelelserne for 19. og 20. oktober.

## 19. oktober 2026

### Kl. 00.20, Europa og Danmark: intet nyt
Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger og dengue (pr. 18. oktober, indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1066, ECDC's ugerapport uge 42 (indarbejdet, næste udgave fredag), UKHSA (ugeoversigten fra 15. oktober er fortsat den nyeste), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (et dødsfald af invasiv pneumokoksygdom, intet til siden). Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 7. oktober), DK-VET's nyheder (intet efter 7. oktober, fundet af fugleinfluenza i sæler 1. oktober står i `h5n1-dk`), RIVM's side om ebola (intet nyt efter 12. oktober), Robert Koch Instituts Epidemiologisches Bulletin (næste udgave 22. oktober). Søgning efter Rospotrebnadzors udmelding om mpox i Sankt Petersborg: ikke fundet, så hændelsen er fortsat ikke taget med. Kontrollen advarer kun om `difteri-ng`, som allerede står i GENNEMGANG.md. Set, men overladt til kl. 05-kørslen: Outbreak News Today melder 18. oktober et ottende tilfælde af ebola i Kenya (https://outbreaknewstoday.substack.com/p/kenya-8th-ebola-case-reported), ikke læst i myndighedens egen udmelding i denne kørsel. Sri Lankas side kunne ikke hentes af scriptet. Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen, og kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 8e5cd67.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger og dengue (pr. 18. oktober, indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1066, ECDC's ugerapport uge 42 (indarbejdet, næste udgave fredag), UKHSA (ugeoversigten fra 15. oktober er fortsat den nyeste), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapporter gennem insp.cd's medieliste (155 er fortsat den nyeste). Søgninger efter Kenyas ottende ebolatilfælde, nyt om gul feber i Ghana og nye udbrud meldt af sundhedsministerier. Statens Serum Institut, DK-VET, RIVM og Robert Koch Institut blev gennemgået af kørslen kl. 00.20 og er ikke slået op igen. WHO AFRO's bulletin, PAHO og Africa CDC er ikke slået op særskilt i denne kørsel, de blev gennemgået af kørslen 18. oktober kl. 17.20.

**Ændret**
- `ebola-ke`: 8 bekræftede tilfælde og 1 dødsfald, Kenyas sundhedsministerium pr. 18. oktober. Generaldirektøren for sundhed, Patrick Amoth, meldte i et interview på Citizen TV et ottende tilfælde, en 49-årig mand, der som pårørende ledsager passede det første tilfælde. Af 38 testede var én positiv. Gengivet af Associated Press: https://www.bozemandailychronicle.com/wire/international/kenya-s-ebola-cases-hit-8-with-no-community-transmission-yet/article_dab273f0-f846-594f-90ca-3c6aa86467f2.html og Eastleigh Voice: https://eastleighvoice.co.ke/headlines/413599/kenya-confirms-eighth-ebola-case-as-49-year-old-patient-attendant-tests-positive samt Outbreak News Today. Nyt punkt i forløbet, `cases`, `extra` og `gap` er opdateret, og AP og Eastleigh Voice er sat i `src` med tilføjelsen `, medie`. Trinnet er uændret `smitte`.

**Nye**
- Ingen. Set, men ikke taget med: Outbreak News Today 18. oktober om, at Manitoba har erklæret sit mæslingeudbrud afsluttet, og om 288 mæslingetilfælde i Wisconsin. Ingen af dem står som egen hændelse, og US CDC's næste ugetal ventes onsdag.

**Urørt**
- 40 hændelser uden nyt i kilderne.
- Rundtur: `cchf-ir` 29 dage siden seneste punkt, `chik-am` 27, `difteri-ng` 25, `anthrax-zm` 21, `altnv-cn` 21, `mpox-mo` 19, `h5n1-dk` 18, `salmonella-dk` 18, `cre-eu` 17, `maesling-am` 16, `cyclospora-us` 14, `kolera` 11, `h5n1-kh` 10, `salmonella-eu` 10 og `gul-feber-gh` 10: de samlede kilder nævner dem ikke med nyt. Kun `gul-feber-gh` og `h5n1-kh` er slået op enkeltvis i denne kørsel. De øvrige blev søgt af kørslen 18. oktober kl. 05.20 uden nyt og er ikke søgt igen. `gul-feber-gh`: seneste fundne udmelding er sundhedsministerens 9. oktober (450 mistænkte tilfælde i 16 regioner), som står på siden. `h5n1-kh`: WHO WPRO nummer 1066 har intet nyt tilfælde. `cchf-ir` når 30 dage i morgen, og `chik-am` om tre dage, så næste kørsler skal tage stilling til `live`.

**Usikkert**
- `ebola-ke`: det ottende tilfælde kendes kun gennem generaldirektørens interview, gengivet af medier. AP skriver, at patienten var i karantæne, da han blev testet. Eastleigh Voice skriver kun, at han er isoleret. Sundhedsministeriets egen pressemeddelelse er ikke fundet. Kontrollen fik 403 fra Eastleigh Voice, men siden er læst gennem hentningsværktøjet.
- Kontrollen advarer fortsat om `difteri-ng`, se GENNEMGANG.md.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 5467814.

**Mediesporet**
- To par har status afventer. `IL-SY` venter fortsat på ejerens afgørelse i GENNEMGANG.md og er ikke afgjort.
- Afvist: `IL-JO`. Artiklerne handler om narkotikasmugling over grænsen (Al Jazeera 18. oktober: https://www.aljazeera.com/news/2026/10/18/jordans-israel-border-becomes-a-new-hotspot-for-a-sophisticated-drug-trade), bosætteres angreb på olivenhøsten på Vestbredden (Los Angeles Times 16. oktober: https://www.latimes.com/world-nation/story/2026-10-16/israeli-settlers-torch-cars-trees-in-west-bank-villages-disrupting-palestinians-olive-harvest), en klage over olivental (The Jerusalem Post 18. oktober: https://www.jpost.com/israel-news/article-912092) og israelske trusler mod Libanon, ikke om kampe mellem Israels og Jordans styrker.
- Godkendt: ingen.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 18. oktober er indarbejdet, dagens er normalt ikke ude kl. 11) og dengue (dashboardet pr. 18. oktober er indarbejdet), WHO SEARO's bulletin nummer 20 (næste udgave ventes 21. oktober), WHO WPRO's oversigt nummer 1066 (ingen nye humane tilfælde af fugleinfluenza 9. til 15. oktober), ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 18. og 19. oktober (et dødsfald af invasiv pneumokoksygdom og legionærsyge, intet til siden). WHO EMRO's nyheder (intet nyt udbrud). Usikkert: Sri Lankas side https://www.dengue.health.gov.lk/ kunne ikke hentes ad nogen af de to veje (direkte opslag afbrudt af serveren, hentningsværktøjet afvist af sidens robots.txt), så `dengue-asien` er urørt. Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen, og kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 3740efe.

## 18. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger og dengue (pr. 17. oktober, indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1066, ECDC's ugerapport uge 42 (indarbejdet 17. oktober), UKHSA (ugeoversigten uge 41 fra 15. oktober er fortsat den nyeste og er indarbejdet), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 7. oktober) og siderne om Salmonella Enteritidis (1. oktober) og Salmonella Typhimurium ST19 (15. september): intet nyt. DK-VET's nyheder: intet nyt efter 7. oktober. RIVM's side om ebola: intet nyt efter 12. oktober. Robert Koch Instituts Epidemiologisches Bulletin: næste udgave 22. oktober.

**Ændret**
- `cchf-ir`: `cases` har fået kilde og dato: 31 bekræftede tilfælde i hele Iran i 2026, oplyst af lederen af sundhedsministeriets center for smitsomme sygdomme til ILNA, gengivet 16. september: https://www.aromastore.ir/news34737/ Tallet er læst i den persiske tekst og er uændret.
- `altnv-cn`: `cases` har fået kilde og dato: 10,4 procent af 3.163 undersøgte febersyge patienter med flåtbid var positive, undersøgelsen i New England Journal of Medicine gengivet af AABB 14. september: https://www.aabb.org/news-resources/news/article/2026/09/14/chinese-researchers-identify-new-tickborne-virus-in-febrile-patients Tallene er uændrede. New England Journal of Medicine afviste opslaget med 403.

**Nye**
- Ingen. Set, men ikke taget med: Outbreak News Today skriver 17. oktober efter russiske medier, at fire personer i Sankt Petersborg er indlagt med laboratoriebekræftet mpox: https://outbreaknewstoday.substack.com/p/russia-4-confirmed-mpox-cases-reported Ingen myndighed, og typen er ikke oplyst. Outbreak News Today skriver 16. oktober, at Sveriges mæslingeudbrud efter Urkult-festivalen (40 tilfælde) er erklæret afsluttet 14. oktober: https://outbreaknewstoday.substack.com/p/sweden-measles-outbreak-declared Udbruddet har ikke stået på siden.

**Urørt**
- 39 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Europa op. Resten hører til de andre kørsler i vagtplanen.
- `h5n1-dk` og `salmonella-dk` 17 dage siden seneste punkt: DK-VET og SSI uændrede. `ebola-nl`: intet nyt fra RIVM efter 10. oktober. `wnv-eu`, `dengue-eu` og `chik-fr`: ajour efter ECDC uge 42. `cre-eu`, `salmonella-eu`, `sindbis-de`, `malaria-de` og `cchf-es`: intet nyt.

**Usikkert**
- `difteri-ng`: tallet 10.476 bekræftede og 406 dødsfald er ikke fundet i kilderne i `src` eller ved søgning. ICIR og The Guardian Nigeria gengiver NCDC 28. august som "over 10.000 bekræftede tilfælde". Ingen ændring, og kontrollen advarer fortsat om hændelsen.
- `cchf-ir`: kilden er en nyhedsside, der gengiver Khabar Online og ILNA. Ministeriets egen udmelding er ikke fundet.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 9e41339.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `difteri-ng`, tallet i `cases` har ingen fundet kilde. `altnv-cn`, AABB står uden tilføjelsen `, sekundær`.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 17. oktober er indarbejdet) og dengue (dashboardet pr. 17. oktober er indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1066, ECDC's ugerapport uge 42 (indarbejdet), UKHSA (ugeoversigten uge 41 er fortsat den nyeste), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapporter gennem insp.cd's medieliste (154 er fortsat den nyeste). Kenyas sundhedsministerium hos APO Group (intet nyt efter 7. oktober). Søgninger efter nyt fra WHO om kolera, om miltbrand i Zambia, mpox i Mexico og cyclospora i USA: intet nyt fra myndighederne. Statens Serum Institut, DK-VET, RIVM og Robert Koch Institut blev gennemgået af kørslen kl. 00.20 og er ikke slået op igen.

**Ændret**
- `ebola-ke`: 7 bekræftede tilfælde og 1 dødsfald, Kenyas sundhedsministerium pr. 17. oktober. Pressemeddelelsen fra generaldirektøren for sundhed, Nairobi 17. oktober, og ministeriets oversigt samme dag er læst som billeder gengivet af Outbreak News Today: https://outbreaknewstoday.substack.com/p/kenya-reports-4-additional-ebola De fire nye tilfælde er en nær mandlig slægtning til det første tilfælde, i karantæne siden 6. oktober, og tre sundhedsarbejdere på 29, 35 og 32 år, som behandlede det første tilfælde 3. og 4. oktober og har været i karantæne siden 9. oktober. 128 af 130 kontakter er opsporet og i karantæne. Reuters gengiver de samme tal: https://www.sabcnews.com/sabcnews/kenya-confirms-four-new-ebola-cases-bringing-total-number-to-seven/ Nyt punkt i forløbet, `cases`, `extra` og `gap` er opdateret, og begge kilder er sat i `src` med tilføjelsen `, medie`. Trinnet er uændret `smitte`, fordi alle nye tilfælde var kontakter i karantæne.

**Nye**
- Ingen.

**Urørt**
- 40 hændelser uden nyt i kilderne.
- Rundtur: `cchf-ir` 28 dage siden seneste punkt, `chik-am` 26, `difteri-ng` 24, `anthrax-zm` 20, `altnv-cn` 20, `mpox-mo` 18, `h5n1-dk` 17, `salmonella-dk` 17, `cre-eu` 16, `maesling-am` 15, `cyclospora-us` 13 og `kolera` 10: søgt eller slået op, intet nyt fra myndighederne. `ebola-drc`: situationsrapport 155 findes endnu ikke i insp.cd's medieliste. `maesling-am`: næste PAHO-rapport 22. oktober.

**Usikkert**
- `ebola-ke`: Kenyas sundhedsministeriums udmelding 17. oktober er kun fundet som billeder hos Outbreak News Today og gengivet af Reuters, ikke på ministeriets egen side eller hos APO Group.
- Kontrollen advarer fortsat om `difteri-ng`, hvor tallet i `cases` ikke har kilde og dato, se GENNEMGANG.md.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit f8d796c.

**Mediesporet**
- Ét par har status afventer: `IL-SY`, som venter på ejerens afgørelse i GENNEMGANG.md. Ikke afgjort. Stregens nyeste artikel, Arab News 18. oktober, handler efter overskriften om flere israelske indtrængninger i det sydlige Syrien og fire tilbageholdte i Quneitra: https://www.arabnews.com/middle-east/israel-steps-up-incursions-into-southern-syria-detains-four-in-quneitra-3006937
- Godkendt: ingen. Afvist: ingen.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 17. oktober er indarbejdet, dagens er normalt ikke ude kl. 11) og dengue (dashboardet pr. 17. oktober er indarbejdet), WHO SEARO's bulletin nummer 20 (næste udgave ventes 21. oktober), WHO WPRO's oversigt nummer 1066 (ingen nye humane tilfælde af fugleinfluenza 9. til 15. oktober), ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 17. og 18. oktober (et dødsfald af invasiv pneumokoksygdom, intet til siden). WHO EMRO's nyheder (intet nyt efter 15. oktober). Søgninger efter nye udbrud i Asien og Mellemøsten og nyt om mpox i Hongkong og dengue i Sri Lanka: intet nyt fra myndighederne. Usikkert: Sri Lankas side https://www.dengue.health.gov.lk/ kunne ikke hentes ad nogen af de to veje (direkte opslag afbrudt af serveren, hentningsværktøjet fik ikke tilladelse), så `dengue-asien` er urørt. Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen, og kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 0a6c376.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 18. oktober, indarbejdet) og dengue (dashboardet pr. 18. oktober, indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1066, ECDC uge 42, UKHSA (ugeoversigten uge 41 er fortsat den nyeste), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapporter gennem insp.cd's medieliste (155 er ny). PAHO's epidemiologiske alarmer og opdateringer (ny alarm 16. oktober om myiasis, se Til gennemgang). Søgninger efter nyt fra Kenyas sundhedsministerium om ebola, Africa CDC, pest på Madagaskar og Floridas ugerapport om dengue uge 41: intet nyt at indarbejde.

**Ændret**
- `ebola-drc`: 9.415 bekræftede tilfælde og 4.536 dødsfald, DR Congos sundhedsministerium pr. 16. oktober, situationsrapport 155: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_155_16_10_2026.pdf Rapporten bekræfter officielt Nord-Ubangi som den ottende ramte provins med 2 bekræftede tilfælde og 1 dødsfald i sundhedszonen Wapinda. 67 nye tilfælde og 26 nye dødsfald på et døgn, 66 af 178 sundhedszoner. Nyt punkt i forløbet og i talserien, `cases` og `extra` er opdateret, situationsrapport 155 erstatter 154 i `src`, og `gap` om den ubekræftede provins er fjernet. Wapinda er sat på kortet med koordinaterne fra OpenStreetMap (3,6777 N, 22,8030 Ø), uden forbindelse, fordi rapporten ikke dokumenterer retningen. Tallene er læst i rapportens tekst og som billede af første side.
- `maesling-bd`: 213.244 mistænkte og 23.122 bekræftede tilfælde, 1.092 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 18. oktober: https://dghs.gov.bd/pages/press-releases/6ad49db294e4dab6748d9c8e Det seneste døgn 1.254 nye mistænkte, 65 nye bekræftede og 7 dødsfald blandt mistænkte, heraf 3 i Dhaka-divisionen. 189.484 indlagte og 181.756 udskrevne. Tallene er læst i PDF'en som tekst og som billede. Nyt punkt i forløbet og i talserien (dødstallet i grafen er de to rækker lagt sammen, 1.196, som reglen siger).
- `dengue-bd`: 112.400 indlagte og 348 dødsfald i 2026, efter 2.088 nye indlagte og 6 nye dødsfald på et døgn, DGHS' denguedashboard pr. 18. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php Nyt punkt i forløbet og i talserien. Hændelsen hører til kl. 11-kørslen, men dashboardet var opdateret efter den.

**Nye**
- Ingen. Set, men ikke taget med: pest på Madagaskar (Outbreak News Today 16. oktober, The Star 14. oktober: 4 bekræftede tilfælde), fordi det er den kendte sæson, og ingen myndighed kalder den usædvanlig. Hantavirus i Argentina (NaTHNaC: 59 bekræftede tilfælde i 2026 pr. 3. oktober) af samme grund. PAHO's alarm om myiasis med Cochliomyia hominivorax 16. oktober, se Til gennemgang.

**Urørt**
- 38 hændelser uden nyt i kilderne. `ebola-ke`: ingen nye tal efter 17. oktober. `maesling-us`: US CDC's næste ugetal ventes onsdag. `maesling-am`: næste PAHO-rapport 22. oktober. `dengue-fl`: ugerapporten for uge 41 findes ikke endnu. `kolera`, `gul-feber-gh`, `anthrax-zm` og `h5n1-us`: intet nyt fra myndighederne.

**Usikkert**
- `difteri-afro`: NaTHNaC skriver 16. oktober 161 bekræftede tilfælde og 11 dødsfald i Senegal pr. 5. oktober, mens punktet 16. oktober efter ECDC har Senegals sundhedsministerium med 248 bekræftede tilfælde og 11 dødsfald pr. 4. oktober. Ingen ændring.
- `ebola-drc`: situationsrapport 155 har 916 isolerede patienter, samme tal som 154. Rapportens første linje dateres "16 septembre", men skal efter sammenhængen være 16. oktober. Tallet for isolerede er sat ind, som rapporten skriver det.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 87a7b31.

**Mediesporet**
- To par har status afventer. `IL-SY` venter fortsat på ejerens afgørelse i GENNEMGANG.md og er ikke afgjort.
- Afvist: `FR-TF`. Artiklerne handler om demonstrationer, plyndringer og over 1.800 anholdelser i Frankrig og om et fransk krigsskib, der skød en drone ned ved Bab el-Mandeb, ikke om kampe mellem Frankrig og De Franske Sydterritorier: https://www.npr.org/2026/10/17/nx-s1-6006773/student-protests-france og https://www.aljazeera.com/gallery/2026/10/18/photos-protests-across-france-spiral-into-looting-blazes-and-clashes
- Godkendt: ingen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: PAHO's alarm om myiasis med Cochliomyia hominivorax 16. oktober. Skal den slags hændelser med på siden?

## 17. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (seneste meddelelse er fortsat 14. oktober) og dengue (dashboardet pr. 16. oktober er indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1065, ECDC's ugerapport uge 42, UKHSA (ugeoversigten uge 41 er indarbejdet, uge 42 er ikke udkommet), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. ECDC's ugerapport uge 42 i sin helhed og uge 41 til sammenligning. Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 7. oktober, intet nyt). DK-VET's nyheder. RIVM's side om ebola (intet nyt efter 12. oktober). Robert Koch Instituts Epidemiologisches Bulletin 42/2026 blev gennemgået af kørslen 16. oktober kl. 00.20, og næste udgave kommer 22. oktober. WHO WPRO's oversigt nummer 1065 og WHO's risikovurdering om influenza mellem dyr og mennesker 8. august til 6. september for tal og datoer til `cases`. Den nye stedknude for Slovenien er kontrolleret mod Kroatien og Ungarn i samme hændelse.

**Ændret**
- `wnv-eu`: 1.926 lokalt erhvervede tilfælde i 19 lande og 222 områder, ECDC pr. 14. oktober, ugerapport uge 42: https://www.ecdc.europa.eu/sites/default/files/documents/communicable-disease-threats-report-week-42-2026.pdf Italien 764, Grækenland 455, Frankrig 159, Spanien 141, Rumænien 121 og Nordmakedonien 70. Slovenien er kommet til med 3 tilfælde og har fået en stedknude. Månedsrapporten i samme ugerapport giver 130 dødsfald i EU og EØS og 11 i kandidatlandene pr. 7. oktober, så `gap` om det manglende dødstal er fjernet. Nyt punkt i forløbet og i talserien, `place`, `cases`, `extra` og `note` er opdateret. Uge 42 har erstattet uge 41 i `src`, fordi punktet 7. oktober selv bærer uge 41.
- `dengue-eu`: Italien 70 og Frankrig 6 lokalt erhvervede tilfælde, ECDC pr. 14. oktober, samme ugerapport. Ny klynge, den anden i Rom, så Italien har syv klynger, alle aktive. Nyt punkt i forløbet og i talserien, `cases` og `extra` er opdateret. Uge 42 har erstattet uge 41 i `src`.
- `chik-fr`: 163 lokalt erhvervede tilfælde i Frankrig og 1 i Italien, ECDC pr. 14. oktober, samme ugerapport. 17 nye på en uge, 21 klynger, hvoraf 17 er aktive, ny klynge i Sainte-Eulalie i Gironde, og klyngen i Rom er lukket. Nyt punkt i forløbet, `place`, `cases` og `extra` er opdateret. Uge 42 har erstattet uge 41 i `src`.
- `h5n1-kh`: `cases` har fået kilde og dato: WHO Vestlige Stillehav har 5 tilfælde og 1 dødsfald i Cambodja i 2026 pr. 6. september, før tilfældet fra Oddar Meanchey med symptomdebut 24. september: https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261009.pdf
- `h5n1-bd`: `cases` har fået kilde og dato: det fjerde laboratoriebekræftede humane tilfælde af A(H5) i Bangladesh i 2026, WHO pr. 6. september: https://cdn.who.int/media/docs/default-source/influenza/human-animal-interface-risk-assessments/influenza-at-the-human-animal-interface-summary-and-assessment--from-8-august-to-6-september-2026.pdf Sætningen om, at alle årets tilfælde har været hos børn, er flyttet uændret fra `cases` til `extra`, se Usikkert.
- `sfts-th`: `cases` har fået kilde og dato: 3 tilfælde og 2 dødsfald i 2026, Thailands Department of Disease Control gengivet af Thai PBS World pr. 16. september: https://www.thaipbsworld.com/around-thailand/558076 Tallene er uændrede.

**Nye**
- Ingen. DK-VET meldte 7. oktober nye fund af rævens dværgbændelorm hos ræve på Rømø og i Midtjylland, 18 positive af 820 undersøgte ræve siden 2022: https://dkvet.dk/nyheder/2026/dvaergbaendelorm-paa-roemoe-og-i-midtjylland/ Ikke taget med, fordi det er overvågning af en parasit hos dyr uden meldte tilfælde hos mennesker og ikke et udbrud.

**Urørt**
- 35 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Europa op. Resten hører til de andre kørsler i vagtplanen.
- `cchf-es`: ECDC melder ingen nye tilfælde, fortsat 4 pr. 14. oktober. `ebola-nl`: RIVM har intet nyt om patienten efter 10. oktober. `salmonella-dk` 16 dage siden seneste punkt og `h5n1-dk` 16 dage: SSI og DK-VET er uændrede. `salmonella-eu`, `cre-eu`, `sindbis-de` og `malaria-de`: ikke nævnt i ECDC's ugerapport uge 42.

**Usikkert**
- `wnv-eu`: ECDC skriver 222 områder i 19 lande, men listen over områder har 18 lande. Moldovas ene tilfælde har ukendt smittested. Siden skriver 19 lande, som ECDC gør.
- `wnv-eu`: NaTHNaC skriver 748 tilfælde i Italien pr. 15. oktober og 455 i Grækenland. ECDC har 764 for Italien pr. 14. oktober. Siden følger ECDC.
- `h5n1-bd`: WHO's risikovurdering skriver ikke, at alle årets tilfælde har været hos børn. Sætningen stod på siden før og er ikke slået op i denne kørsel.
- `difteri-afro`: NaTHNaC skriver 161 bekræftede tilfælde og 11 dødsfald i Senegal pr. 5. oktober, mens ECDC skriver 248 bekræftede pr. 4. oktober efter Senegals sundhedsministerium. Ingen ændring, siden følger ECDC.
- Kontrollen advarer nu om 3 hændelser, hvor `cases` har tal uden opgørelsesdato: `difteri-ng`, `cchf-ir` og `altnv-cn`.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 39edddb.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `sfts-th`, punktet 22. september er mærket omtrentligt, men Thai PBS World bragte tallene 17. september.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (seneste meddelelse er fortsat 14. oktober, som står på siden) og dengue (dashboardet pr. 16. oktober er indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1066 af 16. oktober (ingen nye humane tilfælde af fugleinfluenza 9. til 15. oktober), ECDC's ugerapport uge 42 (indarbejdet af kørslen kl. 00.20), UKHSA (ugeoversigten uge 41 er fortsat den nyeste), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapporter (153 er fortsat den nyeste, også i insp.cd's medieliste). Kenyas sundhedsministerium hos APO Group (intet nyt efter 7. oktober). Yakima Health Districts pressemeddelelser. US CDC om mæslinger. Nigerias NCDC (nyeste ugerapport er fortsat uge 31). Søgninger efter nyt fra PAHO, Africa CDC og WHO AFRO (ingen nye rapporter fundet), om pest på Madagaskar, Krim-Congo hæmoragisk feber i Iran og miltbrand i Zambia. Statens Serum Institut, DK-VET, RIVM og Robert Koch Institut blev gennemgået af kørslen kl. 00.20 og er ikke slået op igen.

**Ændret**
- `ebola-ke`: 3 bekræftede tilfælde og 1 dødsfald, Kenyas sundhedsministerium pr. 16. oktober. Pressemeddelelsen fra generaldirektøren for sundhed, Nairobi 16. oktober, er læst som billede gengivet af Outbreak News Today: https://outbreaknewstoday.substack.com/p/kenya-reports-3rd-ebola-case Det tredje tilfælde er en 65-årig kvinde, primær kontakt og nær slægtning til de to første tilfælde, i karantæne siden 6. oktober, positiv på National Virology Reference Laboratory og KEMRI. 127 af 130 kontakter er opsporet og i karantæne, og 685.027 rejsende er screenet pr. 15. oktober. Nyt punkt i forløbet, `cases`, `extra` og `gap` er opdateret, og kilden er sat i `src` med tilføjelsen `, medie`. Trinnet er uændret `smitte`.
- `h5n1-us`: trinnet er flyttet fra `reservoir` til `udbrud`. Yakima Health District melder 15. oktober i samarbejde med Washingtons sundhedsministerium et bekræftet tilfælde af fugleinfluenza hos en beboer i Yakima County, som var udsat for smittet malkekvæg: https://www.yakimacounty.us/DocumentCenter/View/46716 Patienten har ikke været alvorligt syg eller indlagt og er isoleret i hjemmet. Nyt punkt i forløbet med trinnet, `stage`, `disease`, `cases`, `extra` og `naeste` er opdateret, `gap` er tilføjet, og pressemeddelelsen er sat i `src`.

**Nye**
- Ingen. Pest på Madagaskar: Madagaskars sundhedsministerium melder efter Xinhua og Midi Madagasikara 4 bekræftede tilfælde i Ankazobe, Anjozorobe og Ambohimahasoa siden slutningen af juli og 5 mistænkte i Midongy Atsimo 10. oktober: https://www.thestar.com.my/news/world/2026/10/14/madagascar-reports-4-confirmed-plague-cases og https://midi-madagasikara.mg/peste-quatre-cas-confirmes-et-plusieurs-cas-suspects-sous-surveillance/ Ikke taget med, fordi pest er endemisk på Madagaskar med en årlig sæson fra september til april, og ingen myndighed kalder årets sæson usædvanlig. Se Usikkert om lungepest.

**Urørt**
- 39 hændelser uden nyt i kilderne.
- Rundtur: `cchf-ir` 27 dage siden seneste punkt, `chik-am` 25, `difteri-ng` 23, `anthrax-zm` 19, `altnv-cn` 19, `mpox-mo` 17, `h5n1-dk` 16, `salmonella-dk` 16, `cre-eu` 15, `maesling-am` 14 og `cyclospora-us` 12: søgt eller slået op, intet nyt fra myndighederne. `ebola-drc`: situationsrapport 154 findes endnu ikke. `h5n1-kh`: WHO WPRO's oversigt nummer 1066 har intet nyt tilfælde. `maesling-us`: se Usikkert.

**Usikkert**
- `maesling-us`: CIDRAP skriver, at US CDC melder 4.410 tilfælde: https://www.cidrap.umn.edu/measles/us-measles-cases-grow-8-1-week-total-4410-cases Hentningsværktøjet viser fortsat 4.080 pr. 8. oktober, opdateret 9. oktober, på https://www.cdc.gov/measles/data-research/index.html og et direkte opslag giver 403. Tallet er ikke sat ind.
- `ebola-ke`: Kenyas sundhedsministeriums pressemeddelelse om det tredje tilfælde er kun fundet som billede hos Outbreak News Today. Africanews' artikel kunne ikke hentes ad nogen af de to veje (direkte opslag uden tekst, hentningsværktøjet fik ikke tilladelse).
- `h5n1-us`: Yakima Health District nævner ikke undertypen hos patienten. Hændelsens sted står fortsat som Minnesota, Dakotaerne og Wisconsin, se Til gennemgang.
- Pest på Madagaskar: Outbreak News Today skriver 16. oktober efter sundhedsministeriet, at tre af tilfældene i Midongy Atsimo er lungepest, mens Xinhua og Midi Madagasikara skriver, at de fem tilfælde dér er mistænkte og venter på laboratoriesvar. Ministeriets egen udmelding er ikke fundet.
- Kontrollen advarer fortsat om 3 hændelser, hvor `cases` har tal uden opgørelsesdato: `difteri-ng`, `cchf-ir` og `altnv-cn`.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 68c338d.

**Mediesporet**
- Ét par har status afventer: `IL-SY`, som venter på ejerens afgørelse i GENNEMGANG.md. Ikke afgjort. Stregens nye artikler handler om diplomati og landbrug ved Golanhøjderne, ikke om kampe med syriske regeringsstyrker: The Jerusalem Post 17. oktober om Netanyahus telefonsamtale med al-Sharaa (https://www.jpost.com/middle-east/article-911941) og The National 16. oktober om syriske landmænd ved grænsen (https://www.thenationalnews.com/news/mena/2026/10/16/syria-israel-golan-sufa-53/).
- Godkendt: ingen. Afvist: ingen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `h5n1-us`, skal det humane tilfælde i Washington være en egen hændelse? Og `OPDATERING.md`, en hurtigere vej til DR Congos situationsrapporter.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (seneste meddelelse er fortsat 14. oktober, dagens er normalt ikke ude kl. 11) og dengue (dashboardet pr. 16. oktober er indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1066 (ingen nye humane tilfælde af fugleinfluenza 9. til 15. oktober), ECDC uge 42, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 16. og 17. oktober (et importeret denguetilfælde, to importerede chikungunyatilfælde og et sporadisk tilfælde af melioidose, intet til siden). WHO EMRO's nyheder (beredskab mod Bundibugyo-virus i regionen, ingen tilfælde). Søgninger efter nyt om Krim-Congo hæmoragisk feber i Iran (`cchf-ir`, 27 dage siden seneste punkt) og dengue i Sri Lanka: intet nyt fra myndighederne. Usikkert: Sri Lankas side https://www.dengue.health.gov.lk/ kunne ikke hentes ad nogen af de to veje (direkte opslag afbrudt af serveren, hentningsværktøjet afvist af robots.txt), så `dengue-asien` er urørt. Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi add_repo ikke findes i kørslen, og kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 5949e4b.

### Kl. 15.20, nyt lag: datacentre, ændret af ejeren

Ingen gennemgang af kilder og ingen ændrede tal i datasættet.

**Ændret på siden**
- Nyt lag, Datacentre, med en knap ved siden af rejsevejledningerne og en kontakt under Lag på mobilen. Laget er slået fra, når siden åbner. Det viser de største datacentre i verden i tre tilstande: i drift (fyldt prik), under opførelse (halvfyldt) og planlagt eller godkendt (stiplet). Prikkens areal følger IT-effekten.
- Et tryk på et datacenter viser status, effekt nu og planlagt, ejer og brugere, forbrug og energi, tidslinje og kilder efter en fast skabelon. Felter uden kilde står som "ikke oplyst". Skøn er mærket med kildens navn.
- Første udgave har Epoch AI's 94 anlæg fra Frontier Data Centers: https://epoch.ai/data/ai-data-centers (CC BY 4.0). Placeringen er slået op i OpenStreetMap (ODbL). Laget tæller ikke med i alvor, søljen eller beskeder.

**Ændret i driften**
- Udrulningen henter datacentrene ved hver kørsel med `tools/hent-datacentre.mjs`. Reglerne står i OPDATERING.md under Datacentre.

### Kl. 15.50, datacentre: danske og udenlandske anlæg

Ingen gennemgang af kilder til smitteudbruddene og ingen ændrede tal i datasættet.

**Ændret på siden**
- Laget Datacentre har fået 55 anlæg mere med kilder, i alt 149. 15 er danske: Apple i Viborg, Meta i Odense, Google i Fredericia, Microsofts anlæg i Høje-Taastrup, Køge og Roskilde, Microsofts planlagte anlæg i Tinghøj, Lunde og Bramming, Gefion i København, atNorth i Ølgod og Haslev, Prime Data Centers og Thylander i Esbjerg og GARBE på Falster. 40 er store campusser uden for USA og Epochs liste.
- De danske og 10 af de udenlandske er efterprøvet mod kilderne felt for felt. Rettet blandt andet: Gefions indvielse er 23. oktober 2024 og investeringen 600 mio. kr. fra Novo Nordisk Fonden, Faxe Byråds afstemning om atNorth i Haslev er 28. maj 2026, og Wonder Valley i Canada har ingen IT-effekt, fordi de 7,5 GW er kraftproduktion.
- Siger kilden ikke, om tallet er IT-effekt eller nettilslutning, står der effekt. Et felt uden kilde står som "ikke oplyst".

**Til gennemgang**
- Nyt i GENNEMGANG.md under Datacentre: de 30 udenlandske anlæg, der ikke er efterprøvet, Gefion under 50 MW og Microsofts anlæg i Roskilde.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (meddelelsen 17. oktober, og meddelelserne 15. og 16. oktober, som er lagt ud senere end de tidligere kørsler) og dengue (dashboardet pr. 17. oktober), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1066, ECDC's ugerapport uge 42, UKHSA (ugeoversigten uge 41 er fortsat den nyeste), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapport 154, fundet gennem insp.cd's medieliste. US CDC om mæslinger (opdateret 16. oktober). WHO AFRO's side med udbrud og nødsituationer (intet nyt efter 9. oktober). Søgninger efter nyt fra Africa CDC og PAHO (ingen nye rapporter fundet) og om ebola i Kenya (intet nyt efter det tredje tilfælde 16. oktober).

**Ændret**
- `ebola-drc`: 9.348 bekræftede tilfælde og 4.510 dødsfald, DR Congos sundhedsministerium pr. 15. oktober, situationsrapport 154 offentliggjort 16. oktober: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_154_15_10_2026.pdf 71 nye tilfælde på et døgn (Ituri 41, Nordkivu 22, Tshopo 7, Haut-Uélé 1) og 32 nye dødsfald (18 i lokalsamfundet, 14 på behandlingscentre). Tallene er læst i PDF'ens tekstlag og som billede af forsiden, og de stemmer med rapport 153 plus døgnets tal. Nyt punkt 16. oktober i forløbet og i talserien (15. oktober), `cases`, `extra` og `gap` er opdateret. Rapport 154 har erstattet 153 i `src`, fordi punktet 15. oktober selv bærer rapport 153.
- `maesling-bd`: 211.990 mistænkte og 23.057 bekræftede tilfælde, 1.085 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 17. oktober: https://dghs.gov.bd/pages/press-releases/6ad34109e0cf99482931056a Tre nye punkter i forløbet og i talserien for 15., 16. og 17. oktober efter meddelelserne https://dghs.gov.bd/pages/press-releases/6ad23de62e520f8fc88b7054 (209.876 mistænkte, 22.926 bekræftede, 1.077 dødsfald blandt mistænkte) og https://dghs.gov.bd/pages/press-releases/6ad23d92ffd11fcb4bdba153 (211.040 mistænkte, 22.972 bekræftede, 1.082 dødsfald blandt mistænkte). Tallene er læst i PDF'ernes tekstlag og som billede af siden, og hver dag stemmer med dagen før plus døgnets tal. Grafens dødstal er de to rækker lagt sammen, som `extra` forklarer. `cases`, `extra` og `src` er opdateret.
- `dengue-bd`: 110.312 indlagte og 342 dødsfald i 2026, DGHS pr. 17. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.872 nye indlagte og 7 nye dødsfald på et døgn, uge 41 indtil videre 13.230 tilfælde og 43 dødsfald. Tallene er læst i sidens rå tekst og stemmer med gårsdagens tal plus døgnets. Nyt punkt i forløbet og i talserien, `cases` er opdateret.
- `maesling-us`: 4.410 bekræftede tilfælde i 2026, heraf 4.392 meldt af 47 jurisdiktioner, US CDC pr. 15. oktober, opdateret 16. oktober: https://www.cdc.gov/measles/data-research/index.html 96 procent (4.228 af 4.410) hører til et udbrud, 42 udbrud. Læst to gange uafhængigt gennem hentningsværktøjet. Nyt punkt i forløbet og i talserien, `cases` og `extra` er opdateret.

**Nye**
- Ingen. NaTHNaC melder 16. oktober 59 bekræftede tilfælde af hantavirus i Argentina i 2026 pr. 3. oktober. Ikke taget med, fordi hantavirus er endemisk i Argentina, og ingen myndighed kalder året usædvanligt.

**Urørt**
- 37 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Afrika og Amerika op. Resten hører til de andre kørsler i vagtplanen.
- `ebola-ke`: intet nyt efter det tredje tilfælde 16. oktober. `maesling-am`: næste PAHO-rapport 22. oktober. `kolera`, `difteri-afro`, `difteri-ng`, `anthrax-zm`, `gul-feber-gh`, `chik-am`, `mpox-mo`, `cyclospora-us`, `dengue-fl` og `h5n1-us`: intet nyt fra myndighederne siden forrige gennemgang.

**Usikkert**
- `ebola-drc`: Nord-Ubangi er fortsat ikke bekræftet af DR Congos myndigheder. Situationsrapport 154 skriver syv provinser. CIDRAP skriver 16. oktober efter Reuters, at landet endnu ikke har meldt tilfældene officielt.
- `maesling-bd`: DGHS' liste har to meddelelser dateret 14. oktober. Den anden (https://dghs.gov.bd/pages/press-releases/6ad23e48fde009fa70fc5b09) har de samme tal som den, der står på siden. Meddelelserne for 15. og 16. oktober er lagt ud efter kørslen 16. oktober kl. 17.20.
- `kolera`: WHO's egen udmelding om over 51.400 tilfælde i DR Congo er fortsat ikke fundet.
- Kontrollen advarer fortsat om 3 hændelser, hvor `cases` har tal uden opgørelsesdato: `difteri-ng`, `cchf-ir` og `altnv-cn`.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 8d36def.

**Mediesporet**
- Ét par har status afventer: `IL-SY`, som venter på ejerens afgørelse i GENNEMGANG.md. Ikke afgjort. En ny artikel fra Al Jazeera 17. oktober handler efter overskriften om israelske razziaer og anholdelser i det sydlige Syrien: https://www.aljazeera.com/features/2026/10/17/israeli-raids-and-arrests-in-southern-syria-push-population-to-the-brink
- Godkendt: ingen. Afvist: ingen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `tools/hent-kilder.mjs`, delen `dghs` viser kun den nyeste meddelelse om mæslinger.

## 16. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON 620 fra 10. oktober), DGHS' mæslinger og dengue (allerede indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1065, ECDC's ugerapport uge 41 (næste udkommer fredag), UKHSA's udgivelser (ugeoversigten uge 41 er indarbejdet af kørslen kl. 17.20), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. ECDC's ugerapport uge 40 for tal og datoer til `cases`. Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 7. oktober, intet nyt). DK-VET's nyheder (intet nyt efter fundet i sæler). RIVM's side om ebola (seneste melding om patienten 10. oktober, ny oversigt 12. oktober om DR Congo og Kenya). Robert Koch Instituts Epidemiologisches Bulletin 42/2026 af 15. oktober (STIKO's anbefaling om vaccination mod zoonotisk influenza A(H5), ingen udbrud). Koordinaterne i alle hændelser og stedknuder er kontrolleret for ombyttet længde- og breddegrad. Ingen fejl fundet.

**Ændret**
- `mers-sa`: `cases` har fået kilde og dato: 2 tilfælde og 1 dødsfald i 2026, ECDC pr. 29. september: https://www.ecdc.europa.eu/sites/default/files/documents/communicable-disease-threats-report-week-40-2026.pdf Tallene er uændrede.
- `h9n2-cn`: `cases` har fået kilde og dato: WHO Vestlige Stillehav pr. 25. september. ECDC's ugerapport uge 40 skriver, at de to tilfælde blev meldt i WHO Vestlige Stillehavs ugeoversigt nummer 1063 offentliggjort 25. september: https://www.ecdc.europa.eu/sites/default/files/documents/communicable-disease-threats-report-week-40-2026.pdf Tallene er uændrede.
- `chik-am`: `cases` har fået kilde og dato: 250.051 tilfælde og 87 dødsfald i 26 lande uden EU og EØS, ECDC pr. 30. august, efter samme ugerapport. Tallene er uændrede.

**Nye**
- Ingen. CIDRAP omtaler 14. oktober en undersøgelse i CDC's tidsskrift Emerging Infectious Diseases, hvor fire isbjørne i Østgrønland i 2025 havde antistoffer mod H5N1: https://www.cidrap.umn.edu/avian-influenza-bird-flu/greenland-4-polar-bears-test-positive-h5n1-avian-flu-antibodies Ikke taget med, fordi det er antistoffer fra prøver taget i 2024 og 2025 i en forskningsundersøgelse og ikke et aktuelt udbrud meldt af en myndighed.

**Urørt**
- 38 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Europa op. Resten hører til de andre kørsler i vagtplanen.
- `ebola-nl`: RIVM har intet nyt om patienten efter 10. oktober. `wnv-eu`, `dengue-eu`, `chik-fr`, `cchf-es`, `salmonella-eu`, `cre-eu` og `sindbis-de`: ECDC's næste ugerapport kommer fredag. `salmonella-dk` 15 dage siden seneste punkt og `h5n1-dk` 15 dage: SSI og DK-VET er uændrede.

**Usikkert**
- `wnv-eu` og `chik-fr`: NaTHNaC melder 15. oktober 178 lokalt erhvervede tilfælde af vestnilfeber og 162 af chikungunya i Frankrig pr. 12. oktober, og Outbreak News Today skriver 443 tilfælde af vestnilfeber i Grækenland. Den oprindelige myndighed er ikke slået op i denne kørsel, og ECDC's ugerapport fredag ventes. Ikke sat ind.
- Kontrollen advarer nu om 6 hændelser, hvor `cases` har tal uden opgørelsesdato.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk. `main` var skrevet om siden klonen blev lavet (tvungen opdatering). Kørslen arbejder på det seneste commit 206ae9f.

**Til gennemgang**
- Intet nyt.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON 620 fra 10. oktober), DGHS' mæslinger (seneste meddelelse er fortsat 14. oktober, som står på siden) og dengue (dashboardet pr. 15. oktober er indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1065, ECDC's ugerapport uge 41 (uge 42 udkommer i dag, fredag, senere end denne kørsel), UKHSA (ugeoversigten uge 41 er indarbejdet), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser (intet om smitte). Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapport 152 (153 findes endnu ikke på den faste adresse). Floridas ugerapport uge 40. GPEI Polio This Week pr. 14. oktober. US CDC om mæslinger (uændret, 4.080 pr. 8. oktober, opdateret 9. oktober). FN's nyhedstjeneste om WHO's udtalelse om ebola i Kenya 15. oktober (intet nyt tal). Søgninger efter nyt fra WHO AFRO, Africa CDC og PAHO (ingen nye rapporter fundet) og om fugleinfluenza i Cambodja, Krim-Congo hæmoragisk feber i Iran og miltbrand i Zambia. Statens Serum Institut, DK-VET, RIVM og Robert Koch Institut blev gennemgået af kørslen kl. 00.20 og er ikke slået op igen.

**Ændret**
- `ebola-drc`: 9.212 bekræftede tilfælde og 4.441 dødsfald, DR Congos sundhedsministerium pr. 13. oktober, situationsrapport 152 offentliggjort 14. oktober: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_152_13_10_2026.pdf 68 nye tilfælde på et døgn (Ituri 41, Nordkivu 25, Haut-Uélé 2) og 31 nye dødsfald. Tallene er læst i PDF'ens tekstlag og som billede af forsiden, og de stemmer med rapport 151 plus døgnets tal. Nyt punkt 14. oktober i forløbet og i talserien (13. oktober), `cases` og `extra` er opdateret. Rapport 152 har erstattet 151 i `src`, fordi punktet 13. oktober selv bærer rapport 151.
- `dengue-fl`: 368 lokalt erhvervede tilfælde i 8 counties, Floridas sundhedsmyndighed pr. 10. oktober, ugerapport uge 40: https://www.floridahealth.gov/wp-content/uploads/2026/10/fl-arbovirus-report-w40-2026.pdf 72 nye på en uge, Hillsborough 310 og Pinellas 37. Nyt punkt i forløbet og i talserien, `cases` og `extra` er opdateret. Uge 40 har erstattet uge 39 i `src`, fordi punktet 3. oktober selv bærer uge 39.
- `polio`: Afghanistan 36 og Pakistan 6 tilfælde af vild poliovirus type 1 i 2026, GPEI pr. 14. oktober: https://polioeradication.org/about-polio/polio-this-week/ GPEI har nu samme tal for Pakistan som landets polioprogram, så den del af `gap` er fjernet. Vaccineafledt type 2: DR Congo 71, Mali 5. Vaccineafledt type 1: Sydsudan 16, Madagaskar 4. Vaccineafledt type 3: Nigeria 13. Nyt punkt i forløbet, `cases`, `extra` og `note` er opdateret.

**Nye**
- Ingen. CIDRAP skriver 15. oktober, at USDA har bekræftet H5N1 i to malkekvægsbesætninger i Yakima County i Washington, statens første: https://www.cidrap.umn.edu/avian-influenza-bird-flu/washington-state-confirms-first-h5n1-avian-flu-detection-dairy-cattle Ikke taget med, fordi `h5n1-us` handler om fjerkræ, og delstatens egen udmelding ikke er slået op.

**Urørt**
- 38 hændelser uden nyt i kilderne.
- Rundtur: `cchf-ir` 26 dage siden seneste punkt, `chik-am` 24, `difteri-ng` 22, `difteri-afro` 19, `anthrax-zm` 18, `h5n1-kh` 18, `altnv-cn` 18, `mpox-mo` 16, `h5n1-dk` 15, `salmonella-dk` 15, `cre-eu` 14, `maesling-am` 13 og `cyclospora-us` 11: søgt eller slået op, intet nyt fra myndighederne. Den nyeste ugerapport fra Nigerias NCDC, søgningen finder, er uge 31 (offentliggjort 24. august), som er ældre end tallene på siden.

**Usikkert**
- `kolera`: CIDRAP skriver 15. oktober efter WHO, at DR Congo har over 51.400 tilfælde og 1.487 dødsfald i 21 provinser i 2026: https://www.cidrap.umn.edu/west-nile/quick-takes-west-nile-deaths-us-cholera-dr-congo-yemen-avian-flu-uptick-us WHO's egen udmelding er ikke fundet, så tallet er ikke sat ind.
- `cchf-ir`: 26 dage uden nyt punkt. Kontrollen advarer efter 30 dage. Ingen iransk udmelding fundet.
- `ebola-drc`: rapport 152 skriver "Nord -Kivi" i overskriftsteksten. Tabellen og resten af rapporten har Nord-Kivu. Tallene er læst i tabellen.
- Kontrollen advarer fortsat om 6 hændelser, hvor `cases` har tal uden opgørelsesdato.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk. `main` var skrevet om siden klonen blev lavet (tvungen opdatering). Kørslen arbejder på det seneste commit 95ff7dd.

**Mediesporet**
- Ét par har status afventer: `IL-SY`, som venter på ejerens afgørelse i GENNEMGANG.md. Ikke afgjort. Stregens nye artikler (blandt andre Anadolu 15. oktober om israelske styrker, der satte ild til et hus og et foderlager i det sydlige Syrien: https://aa.com.tr/en/middle-east/israeli-forces-set-fire-to-house-animal-feed-warehouse-in-southern-syria/4089508) beskriver fortsat ikke kampe med syriske regeringsstyrker.
- Godkendt: ingen. Afvist: ingen.

**Til gennemgang**
- Intet nyt.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (ny DON om MERS i Saudi-Arabien 15. oktober), DGHS' mæslinger (seneste meddelelse er fortsat 14. oktober, som står på siden) og dengue (dashboardet pr. 15. oktober er indarbejdet), WHO SEARO's bulletin nummer 20 (næste ventes 21. oktober), WHO WPRO's oversigt nummer 1065 (udgaven 16. oktober findes endnu ikke på den faste adresse), ECDC's ugerapport uge 41, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser til og med 16. oktober. WHO EMRO's nyheder (seneste om Yemen 6. og 13. oktober, allerede indarbejdet i `kolera-ye`). Søgninger efter nyt om Krim-Congo hæmoragisk feber i Iran og fugleinfluenza i Cambodja (intet nyt fra myndighederne).

**Ændret**
- `mers-sa`: 8 laboratoriebekræftede tilfælde og 1 dødsfald i 2026, WHO pr. 5. oktober, efter WHO's Disease Outbreak News 15. oktober: https://www.who.int/emergencies/disease-outbreak-news/item/middle-east-respiratory-syndrome-coronavirus---kingdom-of-saudi-arabia Tilfældene er fordelt på Al Jouf (1), Arar (1), Hafr Al-Batin (1), Riyadh (2), Tabuk (1) og Taif (2), uden indbyrdes smitteforbindelse og uden sekundære tilfælde, og WHO's risikovurdering er uændret moderat. Tallene er læst i WHO's dataudtræk og på læserens side. Nyt punkt i forløbet, `place`, `cases`, `extra`, `note` og `gap` er opdateret, og DON'en er sat i `src`. ECDC's tal (2 tilfælde pr. 29. september) er forklaret i `extra`. Trinnet er uændret.
- `mpox-hk`: nyt punkt 16. oktober. Hongkongs sundhedsmyndighed CHP melder et importeret tilfælde hos en 36-årig mand, et fald på over 60 procent i bekræftede tilfælde i oktobers første 15 dage i forhold til samme periode i september, og at stedet Hutong i Mong Kok har lukket midlertidigt: https://www.info.gov.hk/gia/general/202610/16/P2026101600344.htm `extra` er opdateret med 116 tilfælde siden 2022 (91 lokale og 25 importerede), 23 tilfælde siden august og omkring 650 vaccinerede den seneste måned. `cases` er uændret, fordi CHP ikke skriver et nyt tal for 2026.
- `h5n1-kh`: nyt punkt 9. oktober. WHO WPRO's fugleinfluenzaoversigt nummer 1065 melder tilfældet fra Oddar Meanchey med symptomdebut 24. september og skriver, at patienten er rask igen, og at alle kendte kontakter overvåges: https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261009.pdf Oversigten er sat i `src`.

**Nye**
- Ingen.

**Urørt**
- 38 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Asien og Mellemøsten op. Resten hører til de andre kørsler i vagtplanen.
- `maesling-bd`: dagens meddelelse fra DGHS var ikke ude. `dengue-bd`: dashboardet er ikke opdateret efter 15. oktober. `dengue-asien`: Sri Lankas side kunne ikke hentes, se Usikkert. `kolera-ye`: intet nyt efter 13. oktober. `cchf-ir` 26 dage siden seneste punkt og `altnv-cn` 18 dage: intet nyt fra myndighederne. `pest-irkutsk` og `polio`: intet nyt siden seneste punkt.

**Usikkert**
- `mers-sa`: WHO's dataudtræk giver DON'en nummeret 2026-DON618, som også er nummeret på DON'en om ebola i DR Congo 25. september, og adressen med nummeret fører til ebola-DON'en. Kilden er derfor sat med DON'ens egen adresse. WHO skriver i oversigten, at fem af tilfældene var 70 år eller ældre, men gennemgangen af de otte tilfælde har fire på 70 år eller derover og en på 60 til 69 år. Aldersfordelingen er ikke skrevet på siden.
- `mers-sa`: hændelsen har ikke `live`. Ingen ændring, fordi WHO beskriver tilfældene som sporadiske, og det seneste blev bekræftet 21. september.
- `dengue-asien`: Sri Lankas National Dengue Control Unit kunne ikke hentes ad nogen af de to veje (curl: ingen forbindelse, hentningsværktøjet: afvist af robots.txt). Tallet står pr. 12. oktober.
- Kontrollen advarer fortsat om 6 hændelser, hvor `cases` har tal uden opgørelsesdato.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit abf767f.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `mers-sa`, punktet 31. august og `naeste` passer ikke med WHO's nye tal.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON'en om MERS 15. oktober), DGHS' mæslinger (seneste meddelelse er fortsat 14. oktober, også ved et nyt opslag kl. 17.26) og dengue (dashboardet pr. 16. oktober), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1065, ECDC's ugerapport uge 42 (udkom i dag), UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapport 153 (154 findes endnu ikke på den faste adresse). US CDC's side om ebola (opdateret 13. oktober) og om mæslinger (uændret, 4.080 pr. 8. oktober). PAHO's regionale situationsrapport 13 om mæslinger (allerede indarbejdet, næste 22. oktober). Kenyas sundhedsministerium hos APO Group (intet nyt efter 7. oktober). Søgninger efter nyt fra WHO AFRO, Africa CDC og WHO's samlede koleraopdatering (ingen nye rapporter fundet) og om gul feber i Ghana, miltbrand i Zambia og difteri i Nigeria (intet nyt fra myndighederne).

**Ændret**
- `ebola-drc`: 9.277 bekræftede tilfælde og 4.478 dødsfald, DR Congos sundhedsministerium pr. 14. oktober, situationsrapport 153 offentliggjort 15. oktober: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_153_14_10_2026.pdf 65 nye tilfælde på et døgn (Ituri 31, Nordkivu 28, Haut-Uélé 5, Tshopo 1) og 37 nye dødsfald. Tallene er læst i PDF'ens tekstlag og som billede af forsiden, de stemmer med rapport 152 plus døgnets tal, og ECDC's ugerapport uge 42 har de samme tal. Nyt punkt 15. oktober i forløbet og i talserien (14. oktober), `cases` og `extra` er opdateret. Rapport 153 har erstattet 152 i `src`, fordi punktet 14. oktober selv bærer rapport 152.
- `ebola-drc`: nyt punkt 16. oktober og nyt `gap`. ECDC skriver i ugerapporten uge 42 efter medier, der citerer myndighederne, at to tilfælde er bekræftet i Nord-Ubangi, som i så fald er den ottende ramte provins: https://www.ecdc.europa.eu/sites/default/files/documents/communicable-disease-threats-report-week-42-2026.pdf Reuters skriver 15. oktober efter to unavngivne sundhedsfolk, at tilfældene ikke er meldt officielt: https://wtaq.com/2026/10/15/congo-ebola-outbreak-spreads-to-new-province-bordering-central-african-republic/ Provinsen er ikke sat på kortet, og trinnet er uændret. Ugerapporten uge 42 er sat i `src` ved siden af uge 41.
- `ebola-ke`: `gap` er opdateret. ECDC skriver 16. oktober, at det andet tilfælde er på et behandlingscenter. Ugerapporten uge 42 er sat i `src`.
- `dengue-bd`: 108.440 indlagte og 335 dødsfald i 2026, DGHS pr. 16. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.181 nye indlagte og 4 nye dødsfald på et døgn, uge 41 indtil videre 11.358 tilfælde og 36 dødsfald. Tallene er læst i sidens rå tekst og stemmer med gårsdagens tal plus døgnets. Nyt punkt i forløbet og i talserien, `cases` er opdateret.
- `difteri-afro`: nyt punkt 16. oktober efter ECDC's samlede oversigt over difteri i Afrika i ugerapporten uge 42: Senegals sundhedsministerium opgør 248 bekræftede tilfælde og 11 dødsfald i 51 sundhedsdistrikter i 13 regioner pr. 4. oktober. Ugerapporten er sat i `src`.

**Nye**
- Ingen. Difteri i Marokko: ECDC skriver efter medier, der citerer Marokkos sundhedsministerium, om to familieklynger i Souss-Massa 28. september med 1 bekræftet og 8 mistænkte tilfælde, heraf 2 døde, og USA's ambassade har udsendt et sundhedsvarsel (Outbreak News Today 16. oktober: https://outbreaknewstoday.substack.com/p/morocco-health-alert-issued-due-to). Ikke taget med som egen hændelse, fordi ministeriets egen udmelding ikke er fundet. Nævnt i punktet i `difteri-afro`.

**Urørt**
- 37 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Afrika og Amerika op. Resten hører til de andre kørsler i vagtplanen.
- `maesling-bd`: dagens meddelelse fra DGHS var ikke ude. `maesling-us`: US CDC uændret. `maesling-am`: næste PAHO-rapport 22. oktober. `gul-feber-gh` 7 dage siden seneste punkt: intet nyt efter sundhedsministerens udmelding 9. oktober. `kolera` 8 dage, `difteri-ng` 22 dage, `anthrax-zm` 18 dage, `chik-am` 24 dage, `mpox-mo` 16 dage og `cyclospora-us` 11 dage: intet nyt fra myndighederne. ECDC's ugerapport uge 42 har nye tal for `wnv-eu` (1.926 tilfælde i 19 lande), `dengue-eu` (Italien 70) og `chik-fr` (163), som hører til kørslen kl. 00.20 og ikke er sat ind.

**Usikkert**
- `ebola-drc`: Nord-Ubangi er ikke bekræftet af DR Congos myndigheder. Situationsrapport 153 skriver fortsat syv provinser.
- `kolera`: WHO's egen udmelding om over 51.400 tilfælde i DR Congo, som CIDRAP gengav 15. oktober, er fortsat ikke fundet. Tallet er ikke sat ind.
- `dengue-asien`: Sri Lankas side kunne ikke hentes af scriptet. Ikke forsøgt ad anden vej i denne kørsel, fordi Asien hører til kørslen kl. 11.20.
- Hentningsværktøjet fik ikke lov at åbne Outbreak News Today's artikel om Marokko. Den er læst gennem Substacks API med curl.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk på det seneste commit 21888c2. GitHubs API svarer heller ikke for nicco-dk/globus-nicco-dk.

**Mediesporet**
- Ét par har status afventer: `IL-SY`, som venter på ejerens afgørelse i GENNEMGANG.md. Ikke afgjort. Stregens nye artikler (blandt andre Naharnet 16. oktober: https://www.naharnet.com/stories/en/323132-netanyahu-says-spoke-with-sharaa-during-sweida-massacres og Anadolu 16. oktober: https://aa.com.tr/en/middle-east/syria-says-it-rejects-politicizing-druze-community-for-israeli-elections/4090455) handler efter adresserne om diplomati og politik. Artiklerne er ikke læst i denne kørsel, fordi parret venter på ejeren.
- Godkendt: ingen. Afvist: ingen.

**Til gennemgang**
- Intet nyt.

## 15. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON 620 fra 10. oktober), ECDC's ugerapport uge 41 (allerede indarbejdet, næste udkommer fredag), UKHSA's udgivelser (ugeoversigten over udbrud kommer torsdag), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. ECDC's ugerapporter uge 38 til 40 for lufthavnsmalaria i Frankfurt. ECDC's månedsrapport om mpox i EU og EØS for september. Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 7. oktober) og nyheder (seneste 7. oktober). DK-VET's nyheder og siden om fugleinfluenza i sæler. RIVM's side om ebola (seneste melding om patienten 10. oktober). Robert Koch Instituts Epidemiologisches Bulletin 41/2026.

**Ændret**
- `mpox`: nyt punkt 13. oktober. ECDC's månedsrapport for september melder 342 klade I-tilfælde i 17 lande i EU og EØS i september, flest i Spanien (94), mod 354 i august og 317 i juli, og 1.939 klade I-tilfælde i 23 lande fra oktober 2025 til september 2026. Data pr. 13. oktober: https://mpox-monthly.ecdc.europa.eu/ Tallene er læst i sidens rå tekst. `extra` er udvidet med tallene, og rapporten er sat i `src`. `cases` har fået kilde og dato: WHO pr. 31. juli 2026 efter situationsrapport 69 (https://cdn.who.int/media/docs/default-source/_sage-2026/multi-country-outbreak-of-mpox--external-situation-report_69.pdf). Tallene er uændrede.
- `malaria-de`: `cases` har fået kilde og dato: 8 tilfælde og 3 dødsfald, ECDC pr. 18. september: https://www.ecdc.europa.eu/sites/default/files/documents/communicable-disease-threats-report-week-38-2026.pdf Rapporten er sat i `src`. Tallene er uændrede. ECDC's ugerapport uge 39 skriver, at hændelsen sidst er omtalt 18. september.
- `h5n1-dk`: `cases` har fået kilde og dato: DK-VET pr. 1. oktober, sidens offentliggørelse: https://dkvet.dk/nyheder/2026/hoejpatogen-fugleinfluenza/ Tallene er uændrede.

**Nye**
- Ingen. ECDC's ugerapport uge 38 omtaler seks alvorlige tilfælde af botulisme i Danmark efter kosmetisk behandling med botulinumtoksin. Ikke taget med, fordi det er en forgiftning og ikke en smitsom sygdom, se GENNEMGANG.md.

**Urørt**
- 38 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Europa op. Resten hører til de andre kørsler i vagtplanen.
- `ebola-nl`: RIVM har intet nyt efter 10. oktober. `sindbis-de`, `wnv-eu`, `dengue-eu`, `chik-fr`, `cchf-es`, `salmonella-eu` og `cre-eu`: ECDC's næste ugerapport kommer fredag. `salmonella-dk` 14 dage siden seneste punkt og `h5n1-dk` 14 dage: SSI og DK-VET er uændrede.

**Usikkert**
- `mpox`: ECDC's side har ingen dato for offentliggørelsen, kun at data er pr. 13. oktober. Punktet er dateret 13. oktober. Adressen viser altid den seneste månedsrapport.
- `malaria-de`: Hessenschau skrev 29. september efter Frankfurts sundhedsmyndighed, at der ikke er meldt nye tilfælde efter 16. september: https://www.hessenschau.de/panorama/airport-malaria-in-frankfurt-suche-nach-der-ursache-geht-weiter-v1,malaria-frankfurt-flughafen-100.html Ikke sat ind som punkt, fordi myndighedens egen udmelding ikke er fundet.
- Kontrollen advarer nu om 9 hændelser, hvor `cases` har tal uden opgørelsesdato.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk.
- Udrulningen til Cloudflare fejler fortsat ved godkendelsen i alle timekørsler fra kl. 18.23 til 23.23 dansk tid 14. oktober, se GENNEMGANG.md. Dagens data er derfor ikke live.

**Til gennemgang**
- Nyt i GENNEMGANG.md: botulisme efter kosmetisk behandling i Danmark.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON 620 fra 10. oktober), DGHS' mæslinger og dengue (allerede indarbejdet pr. 14. oktober), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1064, ECDC's ugerapport uge 41 (næste udkommer fredag), UKHSA's udgivelser (ugeoversigten over udbrud for uge 41 var endnu ikke udkommet), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Sri Lankas side kunne ikke hentes af scriptet. DR Congos situationsrapporter (151 er fortsat den nyeste på insp.cd). ECDC's ebolaside (9.144 og 4.410 pr. 12. oktober, som allerede står på siden). US CDC om mæslinger (uændret, 4.080 pr. 8. oktober, opdateret 9. oktober) og cyclospora (udbruddet erklæret slut 11. september). PAHO's epidemiologiske alarmer og opdateringer (seneste 26. august) og situationsrapporter om mæslinger (nummer 14 findes ikke endnu). Statens Serum Instituts liste over aktuelle sygdomsudbrud og DK-VET's nyheder (intet nyt). Søgninger efter nyt fra WHO AFRO, Africa CDC, om kolera i Zambia, ebola i Kenya, difteri i Nigeria, miltbrand i Zambia, Krim-Congo hæmoragisk feber i Iran, fugleinfluenza i Cambodja og klade I-mpox i USA.

**Ændret**
- Ingen hændelser. Kun `DATA_DATO` og `DATA_TID` er sat.

**Nye**
- Ingen. NaTHNaC melder vestnilfeber i USA (1.328 tilfælde pr. 13. oktober). Ikke taget med, fordi det er den almindelige sæson, og ingen myndighed kalder den usædvanlig.

**Urørt**
- Alle 41 hændelser. Ingen af de samlede kilder har nyt, der ikke allerede står på siden.
- Rundtur: `cchf-ir` 25 dage siden seneste punkt, `chik-am` 23, `difteri-ng` 21, `difteri-afro` 18, `anthrax-zm` 17, `h5n1-kh` 17, `altnv-cn` 17, `mpox-mo` 15, `h5n1-dk` 14, `salmonella-dk` 14, `cre-eu` 13, `maesling-am` 12 og `cyclospora-us` 10: søgt eller slået op, intet nyt fra myndighederne. Nigerias NCDC har ikke lagt ugerapporter ud efter uge 25 de steder, søgningen finder.

**Usikkert**
- `kolera`: NaTHNaC melder 14. oktober 909 tilfælde i Zambia, heraf 149 bekræftede, og 25 dødsfald siden udbruddet blev erklæret 28. juli: https://travelhealthpro.org.uk/outbreaks Punktet 8. oktober siger efter WHO, at Zambia erklærede et nyt udbrud 29. september. Datoerne passer ikke sammen, og Zambias egen myndighed er ikke fundet. Ikke sat ind.
- `cchf-ir`: 25 dage uden nyt punkt. Kontrollen advarer efter 30 dage. Ingen iransk udmelding fundet.
- Mediesporet: https://globus.nicco.dk/konflikter.json er fra 14. oktober kl. 08.24 dansk tid, fordi udrulningen fejler. Parrene er derfor tjekket ud fra den udgave.
- `TR>SA`: godkendt på tyrkiske embedsmænds oplysninger til Middle East Eye om luftforsvar og udstyr i Saudi-Arabien siden 2025 og Pakistans forsvarsministers udtalelse til Geo News gengivet af Al Jazeera. Tyrkiets udenrigsminister siger, at yderligere udstationering kræver parlamentets godkendelse.
- Udrulningen til Cloudflare fejler fortsat ved godkendelsen i alle timekørsler fra kl. 00.23 til 04.23 dansk tid 15. oktober, se GENNEMGANG.md. Data fra 14. oktober middag og frem er derfor ikke live.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk, og udrulningen følges gennem GitHubs MCP-værktøjer, fordi `gh api` afviser viderestillingen.

**Mediesporet**
- Otte par med status afventer er gennemgået, ud over `IL-SY`, som venter på ejeren. De øvrige par med status afventer i filen blev afgjort i kørslen 14. oktober kl. 17.20.
- Godkendt: `PK>SA` (militær støtte: Pakistan har styrker i Saudi-Arabien under Mekka-pagten, og militærets talsmand bekræfter, at de er i landet: https://www.aljazeera.com/news/2026/10/6/pakistan-turkiye-join-saudi-deterrence-against-houthis-what-that-means og https://www.uniindia.com/world/defence-pak-saudi-deployment/207608) og `TR>SA` (militær støtte: tyrkiske tekniske hold, luftforsvarssystemer og udstyr til elektronisk krigsførelse i Saudi-Arabien: https://www.middleeasteye.net/news/turkey-rules-out-launching-attacks-yemen-saudi-arabia og https://www.aljazeera.com/news/2026/10/6/pakistan-turkiye-join-saudi-deterrence-against-houthis-what-that-means).
- Afvist: `GB-US` (MI5's advarsler og en dødsulykke i en zoo: http://www.jpost.com/international/article-911583 og https://www.newsweek.com/man-killed-after-entering-uk-tiger-enclosure-similar-us-zoo-incidents-12551656), `JO-PS` (israelske angreb og razziaer i Gaza og på Vestbredden: https://www.middleeasteye.net/live-blog/live-blog-update/israel-kills-eight-gaza-families-forced-flee-homes og https://www.arabnews.com/middle-east/israeli-forces-detain-interrogate-95-palestinians-amid-west-bank-olive-harvest-rights-group-says-3005333), `SY-TR` (Houthi-angreb på Riyadh og israelske indtrængninger i Syrien: https://www.jpost.com/middle-east/article-911068 og https://www.thenationalnews.com/news/mena/2026/10/10/israel-holding-49-syrians-after-280-armed-incursions-in-september-says-un/), `QA-SA` (Qatars støtte til Saudi-Arabien og Houthi-angreb: https://www.middleeasteye.net/live-blog/live-blog-update/qatars-former-pm-urges-decisive-support-saudi-arabia-after-airport og https://www.al-monitor.com/originals/2026/10/booms-and-flight-disruptions-riyadh-saudi-houthi-war-escalates), `CN-IR` (Trump siger, at Kina og Rusland ikke hjælper Iran: https://www.arabnews.com/world/trump-says-he-does-not-believe-china-and-russia-are-helping-iran-at-all-3006030 og https://www.dailysabah.com/world/americas/china-russia-have-too-much-to-lose-by-enabling-tehran-trump) og `PL-RU` (Polens forsvarsproduktion og russiske angreb i Ukraine: https://www.euronews.com/2026/10/13/europe-must-switch-to-war-mode-defence-production-polish-defence-minister-says og https://www.theguardian.com/world/2026/oct/12/zelenskyy-vows-retaliate-russia-strikes-ukraine-power-grid).

**Til gennemgang**
- Nyt i GENNEMGANG.md: `kolera`, to forskellige datoer for udbruddet i Zambia.

### Kl. 11.20, Asien og Mellemøsten: intet nyt
Kildescriptet: WHO DON (ingen nye efter DON 620 fra 10. oktober), DGHS' mæslinger og dengue (meddelelsen og dashboardet pr. 14. oktober er allerede indarbejdet), WHO SEARO's bulletin nummer 20 (næste ventes 21. oktober), WHO WPRO's oversigt nummer 1064 (udgaven fra 9. oktober findes fortsat ikke på den faste adresse eller WPRO's oversigtsside), ECDC's ugerapport uge 41, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 14. og 15. oktober. WHO EMRO's nyheder (seneste om sundhedsbehovet i regionen 14. oktober, intet hændelsesspecifikt). GPEI Polio This Week (stadig udgaven pr. 7. oktober). Søgninger efter nyt om fugleinfluenza i Cambodja, Bangladesh og Kina, MERS i Saudi-Arabien, Krim-Congo hæmoragisk feber i Iran og mpox i Hongkong. Sri Lankas National Dengue Control Unit kunne ikke hentes ad nogen af de to veje (curl: forbindelsen nulstillet, hentningsværktøjet: afvist af robots.txt), så `dengue-asien` står urørt pr. 12. oktober. Udrulningen fejler fortsat ved Cloudflares godkendelse (kode 6111), se GENNEMGANG.md.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON 620 fra 10. oktober), DGHS' mæslinger (meddelelsen for 15. oktober var ikke ude kl. 17.30, seneste er 14. oktober, som allerede står på siden) og dengue (dashboardet er opdateret 15. oktober), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1065, ECDC's ugerapport uge 41, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. UKHSA's ugeoversigt over udbrud under overvågning uge 41 (udkommet i dag). US CDC om ebola (pr. 14. oktober) og mæslinger (uændret, 4.080 pr. 8. oktober, opdateret 9. oktober). ECDC's ebolaside (9.144 og 4.410 pr. 12. oktober, som allerede står på siden). DR Congos situationsrapport 152 findes endnu ikke på den faste adresse. PAHO's epidemiologiske alarmer og opdateringer (seneste 26. august) og siden om mæslinger i Amerika (situationsrapport 13 er fortsat den nyeste). Søgninger efter nyt fra WHO AFRO og Africa CDC (ingen ny ugebulletin fundet) og om ebola i Kenya.

**Ændret**
- `ebola-ke`: trinnet er flyttet fra udbrud til smitte. Sundhedsministeriet meldte 14. oktober Kenyas andet bekræftede tilfælde, et nært familiemedlem til det første tilfælde, som fik symptomer 13. oktober, mens han var i karantæne. I alt 2 bekræftede tilfælde og 1 dødsfald, og pr. 13. oktober 128 kontakter, heraf 113 opsporet og 108 i karantæne i Kenya, og 5 kontakter uden for Kenya, ifølge UKHSA's ugeoversigt uge 41: https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026/outbreaks-under-monitoring-week-41-week-ending-11-october-2026 US CDC har 2 bekræftede tilfælde i Kenya pr. 14. oktober: https://www.cdc.gov/ebola/situation-summary/index.html AP gengiver ministeriets udmelding: https://abcnews.com/International/wireStory/kenya-confirms-ebola-case-relative-patient-137261113 Nyt punkt i forløbet med trinnet smitte, `stage` er sat til smitte, og `cases`, `extra`, `gap` og `naeste` er opdateret. UKHSA og AP er sat i `src`.
- `dengue-bd`: 107.259 indlagte og 331 dødsfald i 2026, DGHS' denguedashboard pr. 15. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.943 nye indlagte og 10 dødsfald det seneste døgn, og uge 41 har indtil videre 10.177 tilfælde og 32 dødsfald. Tallene er læst i scriptets udtræk og i sidens rå tekst og stemmer med gårsdagens tal plus døgnets. Nyt punkt i forløbet og i talserien, og `cases` er opdateret.

**Nye**
- Ingen. UKHSA's ugeoversigt melder Krim-Congo hæmoragisk feber i Senegal (8 bekræftede tilfælde i 2026). Ikke taget med, fordi Senegal har sporadiske tilfælde hvert år. NaTHNaC melder difteri i Niger (949 mistænkte tilfælde og 36 dødsfald pr. 27. september). Niger indgår i `difteri-afro`, men tallet er ikke sat ind, fordi den oprindelige myndighed ikke er fundet.

**Urørt**
- 39 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Afrika og Amerika op. Resten hører til de andre kørsler i vagtplanen.
- `ebola-drc`: ingen nyere tal end situationsrapport 151 pr. 12. oktober. `maesling-us`: US CDC er ikke opdateret siden 9. oktober. `maesling-am`: PAHO's situationsrapport 13 er fortsat den nyeste. `dengue-fl`: Floridas ugerapport er ikke slået op i denne kørsel. `maesling-bd`: dagens meddelelse var ikke ude. Rundturen (`difteri-ng` 21 dage siden seneste punkt, `difteri-afro` 18, `anthrax-zm` 17, `chik-am` 23, `mpox-mo` 15, `maesling-am` 12 og `cyclospora-us` 10) er ikke gentaget, fordi kørslen kl. 05.20 slog dem op uden nyt.

**Usikkert**
- `ebola-ke`: sundhedsministeriets egen udmelding kunne ikke hentes ad nogen af de to veje (health.go.ke: ingen forbindelse med curl og afvist af robots.txt i hentningsværktøjet, og APO Group har ikke lagt den ud). Tallene bygger derfor på UKHSA og US CDC. US CDC's side har overskriften "as of Oct. 14", men datoen "Updated: October 13". The Kenya Times skriver, at patienten er flyttet til et behandlingscenter, uden at nævne hvor. Det er skrevet i `gap`.
- `ebola-drc`: UKHSA's ugeoversigt bruger også 9.066 bekræftede tilfælde pr. 11. oktober, mens situationsrapport 150 har 9.065 i tabellen. Se punktet i GENNEMGANG.md fra 14. oktober.
- Mediesporet: `AF-PK` er godkendt på to medier, der begge gengiver parternes egne udmeldinger (Pakistans militær og Talibans 203. korps). Begge parter bekræfter ildudvekslingen 10. oktober.
- Kontrollen advarer fortsat om 9 hændelser, hvor `cases` har tal uden opgørelsesdato.
- Repoet kunne fortsat ikke tilføjes som nicco-dk/globus-nicco-dk, fordi værktøjet add_repo ikke findes i kørslen. Kørslen arbejder gennem mikkelnicco/globus-nicco-dk.
- Udrulningen virker igen: timekørslerne fra kl. 13.23 til 17.23 dansk tid er gennemført, og konflikter.json på siden er fra kl. 17.23.

**Mediesporet**
- Seks par har status afventer. `IL-SY` venter på ejeren. De fem øvrige er gennemgået.
- Godkendt: `AF-PK` (pakistanske styrker og Talibans grænsestyrker udvekslede ild ved grænsen 10. oktober, i Kurram ifølge Pakistans militær og i Dand Patan i Paktia ifølge Talibans 203. korps: https://www.nation.com.pk/11-Oct-2026/12-khwarij-afghan-taliban-personnel-killed-pakistan-foils-border-infiltration-attempt-kurram og https://www.longwarjournal.org/archives/2026/10/taliban-pakistan-border-clashes-continue-after-moscow-talks-end-without-agreement.php).
- Afvist: `UA>RU` (krigen mellem landene, ikke militær støtte fra Ukraine til Rusland: https://www.rte.ie/news/ukraine/2026/1015/1595431-ukraine-russia/ og https://www.theguardian.com/world/2026/oct/13/allies-did-not-warn-kyiv-of-russian-ballistic-missile-strikes-says-zelenskyy), `IR>US` (henrettelsen af Fort Hood-skytten: https://www.cbc.ca/news/world/nidal-hasan-firing-squad-livestreamed-9.7374889 og https://www.latimes.com/world-nation/story/2026-10-08/pentagon-says-firing-squad-execution-of-fort-hood-shooter-nidal-malik-hasan-will-be-livestreamed), `IL-SA` (ofrene for Houthi-angrebene i Riyadh: https://www.arabnews.com/saudi-arabia/palestinian-father-of-six-killed-in-riyadh-airport-attack-was-returning-home-in-jeddah-3006280 og https://www.abc.net.au/news/2026-10-11/riyadh-airport-suspends-flights-houthi-attacks-middle-east/107253260) og `PL-UA` (russiske angreb på Ukraines elnet og ukrainske flygtninge i Polen: https://www.theguardian.com/world/2026/oct/12/zelenskyy-vows-retaliate-russia-strikes-ukraine-power-grid og https://www.dw.com/en/poland-lifeline-for-ukrainian-refugees-confronts-donor-fatigue-and-online-abuse-as-anti-ukrainian-sentiment-grows/a-79613292).

**Til gennemgang**
- Nyt i GENNEMGANG.md: udrulningen virker igen, så punktet om Cloudflares godkendelse kan lukkes.

## 14. oktober 2026

### Kl. 00.20, Europa og Danmark

**Gennemgået:** ECDC's ugerapport uge 41 (3. til 9. oktober, allerede indarbejdet, næste udkommer fredag) og ECDC's tilfældeliste for Krim-Congo hæmoragisk feber. Statens Serum Instituts liste over aktuelle sygdomsudbrud (senest redigeret 7. oktober) og siden om Salmonella Enteritidis. DK-VET's nyheder. RIVM's side om ebola på engelsk og nederlandsk. UKHSA's udgivelser (ugeoversigten over udbrud kommer torsdag). Kildescriptet: WHO DON (ingen nye efter DON 620), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. Søgninger efter nyt fra ECDC og Robert Koch Institut.

**Ændret**
- `ebola-nl`: nyt punkt 10. oktober. RIVM melder, at patienten i Leiden er rask og tester negativ for ebolavirus, at isolationen er ophævet, og at patienten forlod hospitalet dagen før: https://www.rivm.nl/en/ebola/current-information Meldingen er læst på engelsk og nederlandsk (https://www.rivm.nl/ebola/actuele-informatie). `extra` siger det samme i stedet for, at tilstanden ikke var offentliggjort. `cases` har fået kilde og dato: RIVM pr. 10. oktober.
- `cchf-es`: `cases` har fået kilde og dato: 4 lokalt erhvervede tilfælde og 1 dødsfald, ECDC pr. 7. oktober. Ugerapport uge 41 skriver fire tilfælde i Spanien pr. 7. oktober og ingen nye på en uge: https://www.ecdc.europa.eu/sites/default/files/documents/communicable-disease-threats-report-week-41-2026.pdf ECDC's tilfældeliste har ét dødsfald i Salamanca: https://cchf-weekly.ecdc.europa.eu/case_summary.csv Uge 41 er sat i `src`. Uge 40 står der stadig, fordi punktet 30. september ikke selv bærer en kilde.
- `salmonella-dk`: `cases` har fået kilde og dato: Statens Serum Institut pr. 1. oktober, sidens seneste redigering: https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud/2026_salmonella-enteritidis-i-danmark Tallene er uændrede.

**Nye**
- Ingen. Statens Serum Instituts udbrud af Salmonella Typhimurium ST19 står stadig på listen, men er fortsat ikke taget med, som besluttet tidligere.

**Urørt**
- 36 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Europa op. Resten hører til de andre kørsler i vagtplanen.
- Rundtur i Europa: `cchf-es` 14 dage siden seneste punkt, ECDC melder ingen nye tilfælde. `h5n1-dk` 13 dage, intet nyt hos DK-VET. `salmonella-dk` 13 dage, SSI's side er ikke ændret siden 1. oktober. `cre-eu` 12 dage, ikke nævnt i ECDC's ugerapport uge 41.

**Usikkert**
- `ebola-nl`: RIVM erklærer ikke hændelsen afsluttet og nævner ikke sekundære tilfælde. `live` står derfor som `true`, se GENNEMGANG.md.
- `cchf-es`: ugerapporten nævner ikke dødsfaldet. Dødstallet er læst i ECDC's tilfældeliste, som ikke har dato. Tallet er det samme som pr. 30. september.
- Kontrollen advarer nu om 12 hændelser, hvor `cases` har tal uden opgørelsesdato.
- `main` var skrevet om siden klonen blev lavet (tvungen opdatering). Kørslen arbejder på det seneste commit 7b96680.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `ebola-nl`, skal `live` sættes til `false`, nu da patienten er rask og udskrevet.

### Kl. 05.20, bred gennemgang

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON 620 fra 10. oktober), DGHS' mæslinger og dengue (allerede indarbejdet pr. 13. oktober), Sri Lankas dagstal (12. oktober, allerede indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1064, ECDC's ugerapport uge 41, UKHSA's udgivelser (ugeoversigten over udbrud kommer torsdag), NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. ECDC's ebolaside (uændret, 8.978 bekræftede og 4.336 dødsfald pr. 10. oktober). DR Congos situationsrapporter 150 til 152 (findes ikke på den faste adresse). Statens Serum Instituts liste over aktuelle sygdomsudbrud og DK-VET's nyheder (intet nyt). Søgninger efter nyt fra WHO AFRO, Africa CDC og PAHO (intet nyt fundet).

**Ændret**
- `ebola-drc`: 9.066 bekræftede tilfælde og 4.381 dødsfald efter sundhedsministeriets rapport offentliggjort 13. oktober. Rapporten har 88 nye tilfælde, og 65 sundhedszoner i syv provinser er ramt. Gengivet af AP (https://abcnews.com/Health/wireStory/congos-confirmed-ebola-cases-exceed-9000-containment-efforts-137233349) og Al Jazeera (https://www.aljazeera.com/news/2026/10/13/dr-congo-ebola-cases-pass-9000-as-efforts-to-curb-transmission-falter), som har de samme tal. Nyt punkt i forløbet, `cases` og `extra` er opdateret, og de to artikler er sat i `src` med tilføjelsen `, medie`. Talserien er ikke opdateret, se Usikkert.
- `h5n1-us`: nyt punkt 8. oktober. Washingtons landbrugsministerium WSDA melder delstatens første fund af H5N1 i malkekvæg på to bedrifter i Yakima County, bekræftet af USDA's laboratorium NVSL. Bedrifterne er i karantæne, og malkekvæg i 19 stater er smittet siden marts 2024: https://agr.wa.gov/about-wsda/news-and-media-relations/news-releases?article=47359 Fundet er set hos CIDRAP 13. oktober. Yakima County er ny stedknude, og WSDA er sat i `src`.

**Nye**
- Ingen. NaTHNaC melder 2.065 bekræftede tilfælde af chikungunya i Fransk Guyana i 2026 pr. 8. oktober. Det er ikke taget med, fordi den oprindelige myndighed ikke er fundet, og ingen myndighed kalder det usædvanligt. Dengue på Marshalløerne er fortsat ikke taget med af samme grund.

**Urørt**
- 37 hændelser uden nyt i kilderne.
- Rundtur: `mpox` 30 dage siden seneste punkt, WHO's situationsrapport nummer 70 findes ikke på den faste adresse. `chik-am` 22 dage, intet nyt fra PAHO. `cchf-ir` 24 dage, `difteri-ng` 20 dage, `h5n1-kh` 16 dage og `anthrax-zm` 16 dage: søgt, intet nyt fra myndighederne. `h5n1-dk` 13 dage og `salmonella-dk` 13 dage: DK-VET og SSI uændret. `difteri-afro` 17 dage, `mpox-mo` 14 dage og `cre-eu` 12 dage er ikke slået op igen, fordi kørslerne kl. 17.20 og 00.20 slog dem op uden nyt. `altnv-cn` 16 dage har ingen løbende kilde.

**Usikkert**
- `ebola-drc`: sundhedsministeriets rapport er ikke fundet selv. Situationsrapporterne efter nummer 149 ligger ikke på den faste adresse, og Reuters' artikel kunne ikke hentes. Tallene er derfor gengivet af to medier, og opgørelsesdatoen kendes ikke, kun at rapporten blev offentliggjort 13. oktober. 9.066 er 88 flere end tallet pr. 10. oktober, så rapporten dækker formentlig 11. oktober, men det er ikke bekræftet. Tallet er derfor ikke sat i talserien.
- `mpox`: kontrollen advarer om en aktiv hændelse uden nyt punkt fra i morgen. WHO kalder det fortsat en graderet nødsituation i rapport 69, så `live` står.
- Kontrollen advarer fortsat om 12 hændelser, hvor `cases` har tal uden opgørelsesdato.

**Mediesporet**
- De ti mest omtalte par med status afventer er gennemgået.
- Godkendt: ingen.
- Afvist: `US-YE` (amerikaner dræbt i Houthi-angrebet på Riyadh, og medierne drøfter et muligt amerikansk svar, men beskriver ingen angreb: https://www.cbsnews.com/news/iran-war-houthis-saudi-arabia-trump-faces-difficult-dilemma/ og https://www.wsj.com/opinion/saudi-arabia-houthi-attacks-iran-donald-trump-mohammed-bin-salman-856a0c23), `IR-RU` (britiske advarsler om trusler og en dieselaftale: https://www.nytimes.com/2026/10/13/world/europe/mi5-uk-threat-iran-russia.html og https://www.theguardian.com/us-news/2026/oct/11/trump-russia-diesel-deal-putin-little-impact-prices), `EG-IL` (nødhjælp til Gaza og israelske angreb i Gaza: https://www.thenationalnews.com/news/uae/2026/10/13/uae-food-aid-reaches-gaza-through-ahmed-bin-rashid-humanitarian-bridge/ og https://www.thehindu.com/news/international/israel-strikes-gaza-on-october-7-anniversary-three-dead-officials/article71556404.ece), `PS-US` (amerikansk indenrigspolitik og kort over Gaza: https://www.aljazeera.com/news/2026/10/12/maps-show-how-israels-yellow-line-keeps-squeezing-palestinians-in-gaza og https://www.hindustantimes.com/world-news/us-news/mamdani-under-fire-for-dining-at-palestinian-restaurant-in-nyc-on-october-7-anniversary-making-quite-a-statement-101791451686487.html), `JP-KP` (missilprøver i havet: https://www.euronews.com/2026/10/12/north-korea-fires-several-ballistic-missiles-into-sea-of-japan-seouls-military-says og https://www.france24.com/en/asia-pacific/20261012-north-korea-ballistic-missiles-sea-japan-seoul), `GB-PS` (sanktioner og strid om konsulatet: https://aa.com.tr/en/europe/interview-uk-sanctions-on-israeli-settlements-welcome-but-not-far-enough-says-labour-lawmaker-john-mcdonnell/4085836 og https://www.aljazeera.com/news/2026/10/8/has-israel-shut-the-uk-consulate-in-east-jerusalem-or-downgraded), `DE-RU` (retssagen om Nord Stream: https://www.bbc.co.uk/news/articles/cw99zpmnxzmjo og https://www.dw.com/en/nord-stream-pipeline-sabotage-suspect-on-trial-germany-hamburg/a-79647617), `JP-US` (drabssag på Okinawa: https://www.cbsnews.com/news/okinawa-us-troops-off-duty-behavior-rules-japan-review-womans-killing/ og https://www.channelnewsasia.com/east-asia/japan-okinawa-alleged-murder-woman-us-marine-6449876) og `EG-YE` (egyptisk kabineansat dræbt i Houthi-angrebet på Riyadh: https://www.aljazeera.com/video/newsfeed/2026/10/13/funeral-for-egyptian-flight-attendant-killed-in-houthi-attack-on-riyadh og https://www.nbcnews.com/world/middle-east/iran-backed-houthis-claim-new-attacks-saudi-arabia-yemens-aden-airport-rcna602020).
- Ikke afgjort: `IL-SY`. FN's menneskerettighedskontor har registreret 280 væbnede israelske indtrængninger i det sydlige Syrien i september med razziaer, tilbageholdelser og ødelæggelse af afgrøder, og Tyrkiet beder Israel standse angrebene i Syrien: https://www.thenationalnews.com/news/mena/2026/10/10/israel-holding-49-syrians-after-280-armed-incursions-in-september-says-un/ og https://aa.com.tr/en/turkiye/turkiye-urges-israel-to-stop-reckless-attacks-in-syria/4086708 Artiklerne beskriver ikke kampe med syriske regeringsstyrker. Parret står som afventer, se GENNEMGANG.md.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `IL-SY` i mediesporet.

### Kl. 07.45, siden og driften ændret af ejeren

Ingen gennemgang af kilder og ingen ændrede tal i datasættet.

**Ændret på siden**
- Den fælles fod for nicco.dk står nu nederst på forsiden, på fejlsiden og i ændringsloggen. Den viser, hvem der driver siden, kontaktadressen og et link til den fælles privatlivstekst på https://info.nicco.dk/privatliv/ Globus får ikke sin egen privatlivstekst, og udkastet er fjernet.

**Ændret i driften**
- Repoet er offentligt fra 14. oktober kl. 07.20.
- Kørslen hver time udruller kun, når varslerne eller konfliktstregerne er ændret. Vagten for smittekørslen er et trin i samme kørsel.

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON 620 fra 10. oktober), DGHS' mæslinger (meddelelsen for 14. oktober var ude) og dengue (dashboardet er opdateret 13. oktober og allerede indarbejdet), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1064, ECDC's ugerapport uge 41, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser 13. og 14. oktober. Sri Lankas National Dengue Control Unit (forsiden peger fortsat på opgørelsen pr. 12. oktober). WHO EMRO's nyheder. GPEI Polio This Week (stadig udgaven pr. 7. oktober). Søgninger efter nyt om fugleinfluenza i Cambodja, MERS i Saudi-Arabien og Nipah i Indien og Bangladesh.

**Ændret**
- `maesling-bd`: 208.570 mistænkte og 22.840 bekræftede tilfælde, 1.073 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 14. oktober: https://dghs.gov.bd/pages/press-releases/6acf487a582bde01e1ae2529 Det seneste døgn 1.199 nye mistænkte tilfælde, 128 nye bekræftede og 7 dødsfald blandt mistænkte, heraf 5 i Dhaka-divisionen. 185.390 er indlagt siden 15. marts, og 177.698 er udskrevet. Nyt punkt i forløbet og i talserien (dødstal 1.177, de to rækker lagt sammen efter reglen), `cases` og `extra` er opdateret, og meddelelsen er sat i `src` i stedet for den fra 13. oktober, som punktet 13. oktober selv bærer. Tallene er læst to gange i PDF'en, som tekst og som billede, og stemmer med gårsdagens tal plus døgnets.

**Nye**
- `kolera-ye`: kolera i Yemen. WHO EMRO melder 13. oktober, at mistænkte tilfælde er tredoblet på tre uger, fra 217 i uge 36 til 647 i uge 39, samtidig med at kampene siden 6. august har fordrevet over 200.000 mennesker. 8.034 mistænkte tilfælde og 27 dødsfald i 2026, og 92 procent af tilfældene i Abyan, Lahj, Al-Dhale'e, Taiz og Aden. Udmeldingen nævner også mæslinger i Yemen og akut vandig diarré blandt flygtninge i Obock i Djibouti, som står i `extra`: https://www.emro.who.int/media/news/cholera-cases-surge-as-conflict-in-yemen-displaces-over-200-000-people.html

**Urørt**
- 38 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Asien og Mellemøsten op. Resten hører til de andre kørsler i vagtplanen.
- `dengue-bd` og `mpox-hk` er allerede ajour pr. 13. oktober. `dengue-asien`: Sri Lankas seneste opgørelse er fortsat pr. 12. oktober. `polio`: GPEI's ugeside er ikke opdateret efter 7. oktober. `h5n1-kh` 16 dage siden seneste punkt, intet nyt tilfælde fundet. WHO WPRO's oversigt fra 9. oktober findes heller ikke i dag på den sædvanlige adresse. `cchf-ir` 24 dage, `mers-sa` og `altnv-cn`: intet nyt fundet.

**Usikkert**
- `kolera-ye`: trinnet er sat til `spredning`, fordi WHO beskriver en kraftig stigning i smitten og spredning til lejre i Hadramout. Tilfældene er mistænkte, og udmeldingen nævner ikke laboratoriebekræftelse. WHO siger ikke, om årets tal dækker hele landet, eller hvilken dag de er opgjort til. Det står i `gap`. Ingen talserie, fordi ugetallene ikke er dateret i kilden.
- Hongkongs sundhedsmyndighed melder 14. oktober stigende lokal forekomst af hånd-, fod- og mundsygdom: https://www.info.gov.hk/gia/general/202610/14/P2026101400516.htm Ikke taget med, fordi det er en almindelig sæsonsygdom, og myndigheden ikke kalder den usædvanlig.
- Sri Lankas side kunne ikke hentes af kildescriptet (curl fejlede), men kunne læses gennem hentningsværktøjet.
- Kontrollen advarer fortsat om 12 hændelser, hvor `cases` har tal uden opgørelsesdato. Ingen af dem er opdateret i denne kørsel.

**Til gennemgang**
- Nyt i GENNEMGANG.md: kildescriptets hentning af Sri Lankas side fejler.
- Nyt i GENNEMGANG.md: udrulningen til Cloudflare fejler ved godkendelsen, også før denne kørsels commit. Datakontrollen i workflowet bestod, men ændringerne er ikke live.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** Kildescriptet: WHO DON (ingen nye efter DON 620 fra 10. oktober), DGHS' mæslinger (meddelelsen for 14. oktober er allerede indarbejdet kl. 11.20) og dengue (dashboardet er opdateret 14. oktober), WHO SEARO's bulletin nummer 20, WHO WPRO's oversigt nummer 1064, ECDC's ugerapport uge 41, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. DR Congos situationsrapporter 150 og 151 (nu på den faste adresse, 152 findes endnu ikke). US CDC om ebola (8.978 og 4.336 pr. 10. oktober, opdateret 13. oktober) og mæslinger (4.080 pr. 8. oktober, endnu ikke opdateret i dag). WHO AFRO's ugebulletiner (seneste er uge 39). PAHO's regionale situationsrapporter om mæslinger nummer 12 og 13. Søgninger efter nyt fra Africa CDC, om ebola i Kenya og gul feber i Ghana.

**Ændret**
- `ebola-drc`: 9.144 bekræftede tilfælde og 4.410 dødsfald, DR Congos sundhedsministerium pr. 12. oktober, situationsrapport 151 offentliggjort 13. oktober: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_151_12_10_2026.pdf 79 nye tilfælde på et døgn, 40 i Ituri, 27 i Nordkivu, 8 i Haut-Uélé og 4 i Tshopo, og 2.418 erklæret raske. Tallene er læst som tekst og som billede af siderne 1 og 2, og provinstallene summer til 9.144 og 4.410. Nyt punkt i forløbet dateret 13. oktober (offentliggørelsen) og nyt punkt i talserien pr. 12. oktober. `cases` og `extra` er opdateret, så de bygger på situationsrapporterne i stedet for medierne. Situationsrapport 151 er sat i `src` i stedet for 149, som punktet 10. oktober selv bærer.
- `dengue-bd`: 105.316 indlagte og 321 dødsfald i 2026, DGHS' denguedashboard pr. 14. oktober: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php 1.920 nye indlagte og 5 dødsfald det seneste døgn, og uge 41 har indtil videre 8.234 tilfælde og 22 dødsfald. Tallene er læst i sidens rå tekst og stemmer med gårsdagens tal plus døgnets. Nyt punkt i forløbet og i talserien, og `cases` er opdateret.

**Nye**
- `maesling-am`: mæslinger i Amerika, hårdest ramt Guatemala og Mexico. PAHO opgør 55.792 bekræftede tilfælde og 77 dødsfald i 17 lande og territorier fra 4. januar til 3. oktober, 4,8 gange så mange som i samme periode i 2025. Guatemala 34.355 tilfælde og 50 dødsfald, Mexico 13.595 og 23: https://www.paho.org/sites/default/files/2026/10/pahomeaslessitrep13esp.pdf Talserien har også udgaven pr. 19. september (53.957 og 68): https://www.paho.org/sites/default/files/2026/09/pahomeaslessitrep12eng.pdf Tidligere kørsler har set Guatemalas tal uden at tage dem med. Reglen om, at alder ikke er en afvisningsgrund, og PAHO's egen betegnelse af udbruddet som et udbrud i flere lande gør, at det hører til på siden.

**Urørt**
- 38 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Afrika og Amerika op. Resten hører til de andre kørsler i vagtplanen.
- `ebola-ke`: sundhedsministeriets seneste udmelding er fortsat den fra 11. oktober (122 kontakter, 108 i karantæne), som allerede står på siden. The Standard skriver 14. oktober, at der ikke er kommet flere tilfælde: https://www.standardmedia.co.ke/health/health-science/article/2001560076/contact-tracing-helps-keep-ebola-at-bay-eight-days-after-imported-fatal-case `gul-feber-gh`: intet nyere end sundhedsministerens udmeldinger 8. og 9. oktober fundet. `maesling-us`: US CDC er endnu ikke opdateret i dag. `dengue-fl`: Floridas ugerapport kommer torsdag. Rundturen (`mpox`, `chik-am`, `difteri-ng`, `difteri-afro`, `anthrax-zm`, `mpox-mo`) er ikke gentaget, fordi kørslen kl. 05.20 slog dem op uden nyt.

**Usikkert**
- `ebola-drc`: situationsrapport 150 pr. 11. oktober har 9.065 bekræftede tilfælde i oversigten og tabellen, men 9.066 i teksten. AP og Al Jazeera gengav 9.066, som står i punktet 13. oktober. 9.065 plus 79 giver de 9.144 i rapport 151. Punktet er ikke rettet, se GENNEMGANG.md.
- `maesling-am`: PAHO's tal for USA (3.887 pr. 3. oktober) er lavere end US CDC's (4.080 pr. 8. oktober) på grund af opgørelsesdatoerne. Begge står i hver sin hændelse. Ingen alvor er sat, fordi WHO ikke har vurderet risikoen som høj for regionen i de læste rapporter.
- `mpox`: kontrollen advarer fra i morgen om en aktiv hændelse uden nyt punkt i over 30 dage. Ikke slået op i denne kørsel.
- Kontrollen advarer fortsat om 12 hændelser, hvor `cases` har tal uden opgørelsesdato. Ingen af dem er opdateret i denne kørsel.
- Repoet kunne ikke tilføjes under navnet nicco-dk/globus-nicco-dk i denne session. Kørslen har hentet, sendt og fulgt udrulningen gennem det gamle navn mikkelnicco/globus-nicco-dk, som GitHub viderestiller.
- Udrulningen til Cloudflare fejlede også i alle timekørsler fra kl. 12.23 til 16.23 dansk tid ved godkendelsen, se GENNEMGANG.md. Dagens data er derfor ikke live, og konflikter.json på siden er fra kl. 08.24.

**Mediesporet**
- De ti mest omtalte par med status afventer er gennemgået, ud over `IL-SY`, som venter på ejeren.
- Godkendt: `KP>RU` (militær støtte: Nordkorea har sendt anslået 14.000 til 15.000 soldater til Rusland siden 2024 ifølge ukrainske og sydkoreanske skøn, og Kim Jong-un lover fortsat støtte: https://www.dailymaverick.co.za/article/2026-10-07-north-korea-criticises-us-support-for-taiwan-pledges-backing-for-russia/ (Reuters) og https://www.vanguardngr.com/2026/10/north-koreas-kim-hails-good-friendship-with-putin-in-birthday-letter/ (AFP)).
- Afvist: `AU-MX` (dom i drabssagen om surferne: https://www.aljazeera.com/news/2026/10/10/mexican-judge-sentences-three-men-for-murders-of-australian-us-surfers og https://www.dw.com/en/mexico-court-finds-three-men-guilty-of-murder-of-australian-us-surfers/a-79624125), `BD-SA` (bangladeshisk mufti dræbt i Houthi-angrebet på Riyadh og økonomiske følger: https://gulfnews.com/world/gulf/saudi/wearing-ihram-bangladeshi-mufti-killed-in-riyadh-airport-attack-before-reaching-mecca-1.500708055 og https://www.thedailystar.net/news/bangladesh/news/saudi-conflict-risks-another-economic-blow-4297391), `GB-IL` (sanktioner og striden om konsulatet: https://www.dw.com/en/uk-scales-back-jerusalem-consulate-after-israel-dispute/a-79590790 og https://www.aljazeera.com/news/2026/10/8/king-david-hotel-bombing-to-consulate-row-a-timeline-of-uk-israel-tension), `DZ-SA` (Algeriet fordømmer Houthi-angrebene: https://www.arabnews.com/saudi-arabia/arab-gcc-leaders-condemn-deadly-houthi-attacks-on-saudi-airports-3005199 og https://www.straitstimes.com/world/middle-east/saudi-arabia-says-three-dead-at-airports-after-houthis-claim-attacks), `IT-US` (en ærkebiskops kritik af en henrettelse og Columbus Day: https://www.cbc.ca/news/world/us-archbishop-condemns-firing-squad-execution-livestream-9.7378152 og https://www.newsweek.com/map-shows-how-states-mark-columbus-day-as-trump-vows-to-protect-holiday-12552798), `GB-RU` (efterretningstjenestens advarsler: https://www.nytimes.com/2026/10/13/world/europe/mi5-uk-threat-iran-russia.html og https://www.wsj.com/world/europe/u-k-spy-agency-confronts-escalating-hybrid-war-with-russia-and-iran-4c54f9ab), `DE-UA` (retssagen om Nord Stream: https://www.bbc.co.uk/news/articles/cw99zpmnxzmjo og https://www.reuters.com/world/ukrainian-ex-officer-stands-trial-germany-over-nord-stream-bombing-2026-10-14/) og `IL-OM` (en planlagt flykapring og et afvist fragtfly: https://www.washingtonpost.com/world/2026/10/09/flydubai-co-pilot-planned-911-style-attack-israels-main-airport-uae-says/ og https://www.middleeasteye.net/news/israel-turns-back-ethiopian-airlines-cargo-flight-over-indonesian-pilots-nationality).
- Ikke afgjort: `TR>SA`. Euronews og Al Jazeera beskriver en aftale om at sende tyrkiske styrker til Saudi-Arabien, men ikke at de er sendt, og Tyrkiets parlament har ikke godkendt det: https://www.euronews.com/2026/10/06/turkey-and-pakistan-to-send-troops-to-saudi-arabia-under-defence-pact og https://www.aljazeera.com/news/2026/10/6/pakistan-turkiye-join-saudi-deterrence-against-houthis-what-that-means Kun Middle East Eye nævner tyrkiske luftforsvarssystemer i landet siden sidste år: https://www.middleeasteye.net/news/turkey-rules-out-launching-attacks-yemen-saudi-arabia Parret står som afventer og tjekkes igen i en senere kørsel.
- Godkendelsen og afvisningerne træder først i kraft på siden, når udrulningen virker igen.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `ebola-drc`, punktet 13. oktober bygger på situationsrapport 150 pr. 11. oktober, hvis tabel har 9.065.
- Nyt i GENNEMGANG.md: repoet kan ikke tilføjes til kørslens session under det nye navn.

## 13. oktober 2026

### Kl. 11.20, Asien og Mellemøsten

**Gennemgået:** WHO DON siden 12. oktober (ingen nye efter DON 620 fra 10. oktober). Bangladeshs sundhedsmyndighed DGHS: mæslingemeddelelsen for 12. oktober og denguedashboardet. Sri Lankas National Dengue Control Unit. WHO SEARO's epidemiologiske bulletin nummer 20 fra 7. oktober. WHO WPRO's ugentlige oversigt over fugleinfluenza nummer 1064 fra 2. oktober. WHO EMRO's nyheder. Hongkongs pressemeddelelser 11., 12. og 13. oktober. NaTHNaC's udbrudsliste, CIDRAP og Outbreak News Today. Søgninger efter nyt om polio i Pakistan, fugleinfluenza i Cambodja, Krim-Congo hæmoragisk feber i Iran, MERS i Saudi-Arabien og Nipah i Indien og Bangladesh.

**Ændret**
- `maesling-bd`: 206.297 mistænkte og 22.573 bekræftede tilfælde, 1.060 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 12. oktober: https://dghs.gov.bd/pages/press-releases/6accaf9ce0cf9948292ece3c Det seneste døgn 1.269 nye mistænkte tilfælde, 152 nye bekræftede og 2 dødsfald blandt mistænkte. 183.226 er indlagt siden 15. marts, og 175.655 er udskrevet. Nyt punkt i forløbet og i talserien, `cases` og `extra` er opdateret, og meddelelsen er sat i `src` i stedet for den fra 11. oktober, som punktet 11. oktober selv bærer. Tallene er læst to gange i meddelelsens PDF, først som tekst og derefter som billede.
- `dengue-asien`: Bangladesh har passeret 100.000 indlagte i 2026: 101.442 indlagte og 307 dødsfald pr. 12. oktober efter 2.167 nye indlagte og 4 dødsfald på et døgn, DGHS' dashboard: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php Sri Lanka 102.769 tilfælde og 79 dødsfald pr. 12. oktober, heraf 2.049 tilfælde i oktober og 21.700 i Gampaha, National Dengue Control Unit: https://www.dengue.health.gov.lk/wp-content/uploads/2026/10/Daily-Update-2026.-10.-12-1.pdf To nye punkter i forløbet og et i talserien for Sri Lanka. `cases` og tallet for Gampaha i `extra` er opdateret. I `src` er Sri Lankas opgørelse fra 6. oktober erstattet af den fra 12. oktober. Punktet 6. oktober bærer selv den gamle adresse.
- `pest-irkutsk`: nyt punkt 12. oktober. Hongkongs sundhedsmyndighed CHP indfører forebyggende tiltag i lufthavnen: temperaturmåling ved gaten for de relevante fly fra Rusland og opfordring til rejsende, der har været i Irkutsk oblast inden for 14 dage, om at oplyse det. Læger og hospitaler bedes indberette lungebetændelse af ukendt årsag hos patienter, der har været i området. CHP vurderer den umiddelbare betydning for folkesundheden i Hongkong som lav: https://www.info.gov.hk/gia/general/202610/12/P2026101200466.htm Hændelsen hører til Europa i vagtplanen, men meldingen kommer fra en myndighed i Asien. Tal, trin og øvrige felter er urørt.

**Nye**
- Ingen. WHO har ikke udgivet en ny DON efter DON 620. WHO SEARO's bulletin, WHO WPRO's oversigt, WHO EMRO's nyheder, NaTHNaC, CIDRAP og Outbreak News Today har ingen nye signaler i Asien og Mellemøsten, som ikke allerede er på siden.

**Urørt**
- 35 hændelser uden nyt i kilderne. Kørslen har slået hændelserne i Asien og Mellemøsten op. Resten hører til de andre kørsler i vagtplanen.

**Usikkert**
- `maesling-bd`: DGHS havde ikke lagt meddelelsen for 13. oktober ud, da kørslen sluttede kl. 11.19 dansk tid. Tallene er derfor pr. 12. oktober. DGHS opgør fortsat dødsfaldene i to rækker og skriver ikke selv et samlet tal, så det nye punkt i talserien har intet dødstal.
- `dengue-asien`: Sri Lankas opgørelse er mærket "As of 12.10.2026 midnight". Det fremgår ikke, om det er midnat ved døgnets begyndelse eller slutning. Punktet er dateret 12. oktober. DGHS' dashboard kalder Bangladeshs tal for tilfælde. Forløbet kalder dem fortsat indlagte, som de tidligere punkter gør. WHO SEARO's bulletin nummer 20 har 86.458 tilfælde og 262 dødsfald i Bangladesh pr. 5. oktober efter samme dashboard: https://cdn.who.int/media/docs/default-source/searo/whe/wherepib/2026_20_searo_epi_bulletin.pdf
- `mpox-hk`: Hongkongs pressemeddelelser 11., 12. og 13. oktober har intet om mpox.
- `polio`: intet nyt tilfælde i Pakistan fundet efter det sjette. GPEI's ugeside udkommer om onsdagen og er ikke slået op.
- `h5n1-kh`: intet nyt tilfælde fundet, 15 dage siden seneste punkt. WHO WPRO's oversigt nummer 1064 fra 2. oktober har endnu ikke det sjette tilfælde med og tæller fem tilfælde i Cambodja i 2026: https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/avian-influenza/ai_20261002.pdf Udgaven fra 9. oktober kunne ikke findes på den sædvanlige adresse.
- `cchf-ir`: intet nyt fundet, 23 dage siden seneste punkt. Kontrollen begynder at advare om en aktiv hændelse uden nyt fra 21. oktober.
- `altnv-cn`: ikke slået op. Hændelsen bygger på en tidsskriftsartikel og har ingen løbende kilde. 15 dage siden seneste punkt.
- WHO EMRO: nyhedssiden har intet om udbrud siden 8. oktober. Den ugentlige Weekly Epidemiological Monitor er ikke udkommet siden 2020.
- Kontrollen advarer fortsat om 17 hændelser, hvor `cases` har tal uden opgørelsesdato. Ingen af dem er opdateret i denne kørsel.

### Kl. 12.10, side, data og arbejdsgang ændret af ejeren

Ændringer efter en gennemgang af kørslen kl. 11.20.

**Ændret i datasættet**
- `dengue-bd`: ny hændelse. Bangladesh er flyttet ud af `dengue-asien`, så landet har sin egen kurve, sit eget forløb og kan følges som land. Talserien er indlagte i 2026 fra WHO SEARO's bulletin nummer 20 (86.458 tilfælde og 262 dødsfald pr. 5. oktober): https://cdn.who.int/media/docs/default-source/searo/whe/wherepib/2026_20_searo_epi_bulletin.pdf og DGHS' denguedashboard (101.442 indlagte og 307 dødsfald pr. 12. oktober): https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php De punkter fra `dengue-asien`, der havde kilde, er flyttet med. Tre punkter uden kilde er ikke, se GENNEMGANG.md.
- `dengue-asien`: omfatter nu Sri Lanka og Filippinerne. Bangladeshs punkter, stedknude og kilder er fjernet. Kontrollen advarer om de fjernede punkter. Det er tilsigtet.
- `maesling-bd`: DGHS' meddelelse for 13. oktober kom ud efter kørslen kl. 11.20 og er taget med: 207.371 mistænkte og 22.712 bekræftede tilfælde, 1.066 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 13. oktober: https://dghs.gov.bd/pages/press-releases/6acdf12fba7fabe195e182a6 Det seneste døgn 1.074 nye mistænkte tilfælde, 139 nye bekræftede og 6 dødsfald blandt mistænkte. Tallene er læst i PDF'en som tekst og som billede. Grafens dødstal er nu de to rækker lagt sammen, som DGHS selv gjorde til og med 9. oktober: 1.162 pr. 11. oktober, 1.164 pr. 12. oktober og 1.170 pr. 13. oktober.
- `pest-irkutsk`: `region` er Asien i stedet for Europa, fordi Irkutsk ligger i Asien.

**Ændret på siden og i arbejdsgangen**
- Overskriftslinjen advarer nu, når gennemgangen er over 9 timer gammel, regnet efter `DATA_TID`. Før var grænsen 2 dage, hvilket passede til én kørsel i døgnet.
- Hver kørsel sætter nu `DATA_DATO` og `DATA_TID` og skriver en linje i loggen, også når intet er nyt. Så kan både siden og vagten se, at kørslen er gennemført.
- Vagt i workflowet: hver time tjekkes `DATA_TID`. Er den over 9 timer gammel, åbnes et issue i repoet, som GitHub sender til ejeren. Det lukkes igen, når en kørsel har sat `DATA_TID`.
- `tools/hent-kilder.mjs` henter de faste kilder (WHO DON, DGHS' mæslinger og dengue, Sri Lanka, WHO SEARO og WPRO, ECDC, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkong) og skriver kildens egen tekst og tal ud med adressen. Scriptet bruger ingen AI og regner intet ud. Kørslen læser tallene dér og kontrollerer dem i kilden.
- Logsiden viser kørslernes underafsnit som overskrifter.
- Listen Til gennemgang står nu i GENNEMGANG.md i repoet i stedet for at blive gentaget i hver post. Dagens post nævner kun nye punkter.
- OPDATERING.md: trin 1 henter `main` på ny, før der ændres noget. Nye faste veje til kilderne, Bangladeshs dagstal læses kl. 17 (kl. 11 er de endnu ikke ude), en regel for DGHS' dødstal, og kl. 00-kørslen giver tre hændelser ad gangen opgørelsesdato i `cases`.

**Til gennemgang**
- Nye punkter i GENNEMGANG.md: de tre punkter uden kilde, der ikke kom med til `dengue-bd`, forskellen mellem SEARO og det fjernede punkt 6. oktober, ændringen af `region` for `pest-irkutsk`, summen af dødstal i `maesling-bd`, grenen `udrulning-fra-repo` og de manglende kørsler 13. oktober.
- Punkterne fra listen 12. oktober står i GENNEMGANG.md. Fire er løst og ikke ført med: dødstallene i `maesling-bd`, de to om OPDATERING.md og veje til kilderne, og logsidens underoverskrifter.

### Kl. 13.00, regel for alvor og siden ændret af ejeren

Ingen gennemgang af kilder og ingen ændrede tal i datasættet.

**Ændret i reglerne**
- En mistanke får ikke længere alvor 5 af sig selv. Uden feltet `alvor` er en mistanke nu 2 som et bekræftet udbrud. Alvor 5 (akut) gives kun til alvor 4 med en udvikling inden for tre dage. `pest-irkutsk` står derfor som alvor 2 i stedet for 5. OPDATERING.md og `lib/data.mjs` er rettet til samme regel.

**Ændret på siden**
- Alvor står først i kortet og i listen. Trinnet står på linjen under som forklaring.
- Overskriftslinjen skelner mellem smitteudbrud og automatiske varsler, og listen viser fx "325 af 404", når noget er skjult.
- Knappen Nyt på siden har et nyt ikon og en blå mærkat, så den ikke ligner varsler. Velkomsten siger, hvor mange hændelser i hvor mange lande, og for sig, hvor mange der er akut og kritisk.
- På mobilen har retningernes ikoner et kort navn, søljen viser det alvorligste og et tal for resten, og pauseknappen står over Nulstil nederst til højre. Søljen står stille på computeren, når alt kan ses.
- Kortet viser fortælling og nøgletal før kortudsnittet, også på computeren. Smittestof står på sin egen linje.
- Navne på kloden skriver ikke længere oven i hinanden: stednavne i et udbrud, hovedstæder og regioner deler plads.

### Kl. 13.30, mistanker har egen status

Ingen gennemgang af kilder og ingen ændrede tal i datasættet.

- En mistanke har nu sin egen status og intet alvorstal. Siden viser "Mistanke · ikke bekræftet", og filteret Mistanker alene bestemmer, om de vises. Alvorsfilteret skjuler dem ikke længere.
- En mistanke tæller ikke med, når landets eller retningens højeste alvor regnes ud. Bekræftes den, skifter trinnet og får alvor efter reglerne. Afkræftes den, sættes `live` til `false` med et punkt i forløbet. OPDATERING.md beskriver det.
- Delte links til en mistanke siger "Mistanke om smitteudbrud, ikke bekræftet" i stedet for et alvorstal.

### Kl. 17.00, siden ændret af ejeren

Ingen gennemgang af kilder og ingen ændrede tal i datasættet.

- Overskriftslinjen står på én linje på computeren: hvornår smitteudbruddene sidst blev gennemgået, og hvornår varslerne sidst blev hentet.
- På computeren springer søljen det over, som listen allerede viser under Akut lige nu.
- Pauseknappen står nederst til højre over zoomknapperne, også på computeren.
- På engelsk er guiden, dialogerne og Nyt på siden oversat på forhånd (`site/en.json`), og kortets mærkat står i ental.
- Push-beskeden om en ny mistanke siger, at den ikke er bekræftet, i stedet for "alvor 1". `/status` har fået et fjerde felt til det.

### Kl. 17.20, Afrika og Amerika

**Gennemgået:** WHO DON siden forrige kørsel (ingen nye efter DON 620 fra 10. oktober). DR Congos situationsrapporter om ebola (nummer 150 og frem findes endnu ikke på den faste adresse) og ECDC's ebolaside (8.978 bekræftede og 4.336 dødsfald pr. 10. oktober, som allerede står på siden). WHO AFRO, Africa CDC's pressemeddelelser (seneste 6. oktober), PAHO's epidemiologiske advarsler og opdateringer (seneste 26. august), US CDC's mæslingetal (næste opdatering onsdag), Floridas ugerapport om dengue (uge 40 er ikke ude), Pennsylvanias sundhedsmyndighed. Bangladeshs sundhedsmyndighed DGHS: mæslingemeddelelsen for 13. oktober og denguedashboardet. Kildescriptet: ECDC uge 41, UKHSA, NaTHNaC, Outbreak News Today, CIDRAP og Hongkongs pressemeddelelser. WHO's mpox-situationsrapport nummer 70 er søgt efter.

**Ændret**
- `ebola-ke`: nyt punkt 11. oktober. Sundhedsministeriet oplyser, at 122 kontakter er registreret og verificeret, og at 108 er i karantæne uden symptomer. Af 293 prøver fra 289 alarmer var kun det bekræftede tilfælde positivt, og 667.675 rejsende er screenet ved 26 grænseovergange. Gengivet af The Standard: https://www.standardmedia.co.ke/health-science/article/2001559920/kenya-puts-108-ebola-contacts-in-quarantine-as-surveillance-intensifies og Citizen Digital: https://citizen.digital/article/ebola-122-contacts-verified-108-in-quarantine-as-tracing-continues-n391840 De to medier har de samme tal. `extra` og `gap` er opdateret, og begge artikler er sat i `src`.
- `kolera`: nyt punkt 8. oktober. Borno State i Nigeria har 68.152 mistænkte tilfælde og 394 dødsfald pr. 7. oktober siden udbruddets start i maj, og alle 22 lokalområder har tilfælde, NaTHNaC: https://travelhealthpro.org.uk/outbreaks Punktet er dateret 8. oktober, NaTHNaC's udgivelsesdato, fordi forløbet allerede har et punkt 8. oktober.
- `difteri-afro`: nyt punkt 27. september. Niger har 949 mistænkte tilfælde og 36 dødsfald i 50 af 72 sundhedsdistrikter pr. 27. september, NaTHNaC: https://travelhealthpro.org.uk/outbreaks
- `maesling-us`: nyt punkt 12. oktober. Franklin County i Pennsylvania melder delstatens sjette mæslingeassocierede dødsfald, en uvaccineret kvinde på 39 år. Delstatens side har fortsat fem, og US CDC har to for hele landet. CIDRAP: https://www.cidrap.umn.edu/measles/pennsylvania-reports-its-6th-measles-death-franklin-county-resident `extra` nævner det sjette dødsfald.
- `dengue-bd`: 103.396 indlagte og 316 dødsfald i 2026 pr. 13. oktober efter 1.954 nye indlagte og 9 dødsfald på et døgn, DGHS' dashboard: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php Nyt punkt i forløbet og i talserien, og `cases` er opdateret. Tallene er læst to gange: i kildescriptets udtræk og i sidens rå tekst. Hændelsen hører til kl. 11-kørslen, men dagens tal var ude nu.
- `mpox-hk`: nyt punkt 13. oktober. CHP melder et nyt tilfælde hos en 39-årig mand og anbefaler, at stedet Hutong i Mong Kok lukkes midlertidigt. 31 tilfælde i år, heraf 24 lokale og 7 importerede, og 115 siden 2022: https://www.info.gov.hk/gia/general/202610/13/P2026101300621.htm `cases`, `extra` og `src` er opdateret. Hændelsen hører til kl. 11-kørslen, men meldingen kom i dag.

**Nye**
- Ingen. NaTHNaC melder dengue på Marshalløerne (112 bekræftede tilfælde pr. 25. september, ingen i 2025). Det er ikke taget med i denne kørsel, fordi den oprindelige myndighed ikke er fundet.

**Urørt**
- 33 hændelser uden nyt i kilderne, heraf `ebola-drc` (situationsrapport 150 er ikke ude), `dengue-fl`, `gul-feber-gh`, `h5n1-us`, `cyclospora-us` og `mpox-mo`.
- Rundtur: `mpox` 29 dage siden seneste punkt. WHO's situationsrapport nummer 70 er ikke fundet, og nummer 69 fra 14. september er stadig den seneste. `chik-am` 21 dage, `difteri-ng` 19 dage, `anthrax-zm` 13 dage og `mpox-mo` 13 dage: intet nyt fundet i denne kørsel.

**Usikkert**
- `mpox`: kontrollen begynder at advare om en aktiv hændelse uden nyt punkt fra 14. oktober. Udbruddet er ikke erklæret afsluttet, og WHO kalder det fortsat en graderet nødsituation i rapport 69, så `live` står.
- `ebola-ke`: kontakttallene kendes kun gennem medier, der gengiver sundhedsministeriet. Ministeriets egen udmelding er ikke fundet.
- `maesling-us`: det sjette dødsfald er meldt af Franklin County og gengivet af CIDRAP. Amtets egen meddelelse er ikke fundet, og delstaten har ikke selv bekræftet det.
- `kolera` og `difteri-afro`: NaTHNaC's tal er ikke slået op hos Nigerias og Nigers egne myndigheder.
- Kontrollen advarer fortsat om 17 hændelser, hvor `cases` har tal uden opgørelsesdato.

**Mediesporet**
- Ti par med status afventer er gennemgået, mest omtalte først. `IR-US` og `IL-IR` er ikke rørt, fordi de venter på ejerens afgørelse i GENNEMGANG.md.
- Godkendt: ingen.
- Afvist: `PK-SA` (Pakistan nævnt som mulig allieret og fordi en pakistaner blev dræbt i angrebet på Riyadhs lufthavn: https://www.geo.tv/latest/686103-pakistani-killed-11-others-injured-in-riyadh-airport-attack og https://tribune.com.pk/story/2634569/saudi-arabia-rejects-israeli-bid-to-join-fight-against-houthis-israeli-media), `KP-KR` (missilprøver: https://www.koreatimes.co.kr/southkorea/defense/20261013/n-korea-reports-test-firing-of-tactical-ballistic-missile-to-improve-weapons-systems og https://www.reuters.com/world/asia-pacific/north-korea-fires-unidentified-projectile-toward-sea-off-its-east-coast-seoul-2026-10-12/), `SA-SD` (Houthi-angreb på Riyadh: https://www.irishtimes.com/world/middle-east/2026/10/12/riyadh-airport-hit-again-after-deadly-houthi-missile-attack/ og https://www.al-monitor.com/originals/2026/10/riyadh-airport-hit-fresh-houthi-strike-day-after-deadly-attack), `DJ-SA` (krigen mod Houthi-bevægelsen og Rødehavet: https://www.aljazeera.com/news/2026/10/10/yemeni-governments-military-says-its-forces-advancing-against-houthis og https://www.premiumtimesng.com/news/top-news/915653-how-houthi-military-aggression-in-red-sea-threatens-africa.html), `US-VE` (anklager mod Maduro: https://www.channelnewsasia.com/world/maduro-wife-flores-venezuela-torture-charges-6444506 og https://www.thehindu.com/news/international/venezuelas-maduro-charged-in-us-with-ordering-torture-of-opponents-americans/article71561348.ece), `EG-SA` (egyptisk kabineansat dræbt i Riyadh: https://gulfnews.com/business/aviation/riyadh-airport-attack-egyptian-flight-attendant-28-among-12-killed-1.500706143 og https://www.npr.org/2026/10/10/g-s1-147682/attack-on-riyadh-airport-killed-12-people-and-wounded-over-300-more-saudi-authorities-say), `GB-IR` (efterretningstjenestens advarsler: https://www.nytimes.com/2026/10/13/world/europe/mi5-uk-threat-iran-russia.html og https://www.washingtonpost.com/world/2026/10/13/uk-intelligence-chief-warns-iran-is-shifting-plots-harder-targets/), `CN-US` (handelskrig og forhandlinger: https://www.cnn.com/2026/10/13/china/china-data-centers-ai-race-intl-hnk-dst og https://www.irishtimes.com/world/asia-pacific/2026/10/11/taiwan-fears-for-us-support-as-trump-and-xi-prepare-for-fresh-talks/) og `MX-US` (kriminalitet og drabssag: https://www.dw.com/en/mexico-court-finds-three-men-guilty-of-murder-of-australian-us-surfers/a-79624125 og https://www.latimes.com/world-nation/story/2026-10-11/mexican-cartels-are-building-luxury-fleets-by-stealing-u-s-rental-cars).
- Ikke afgjort: `EG-SD`. En menneskeretsgruppe anklager Egyptens luftvåben for luftangreb, der dræbte guldgravere på den sudanesiske side af grænsen, og Egyptens militær siger, at det har en operation mod ulovlig minedrift ved grænsen: https://www.hindustantimes.com/world-news/us-news/egypt-says-border-operation-targeted-illegal-mining-after-deadly-strike-101791830310525.html og https://www.aljazeera.com/news/2026/10/12/deadly-gold-mine-air-strikes-highlight-egypt-sudan-border-insecurity Angrebet ramte civile og ikke en sudanesisk styrke, og ophavet er ikke bekræftet. Parret står som afventer, se GENNEMGANG.md.

**Til gennemgang**
- Nyt i GENNEMGANG.md: `EG-SD` i mediesporet.

### Kl. 21.40, ejerens afgørelser i gennemgangen

Ejeren har afgjort alle punkter i GENNEMGANG.md i et svarark. Punkterne er fjernet derfra, undtagen de 15 hændelser, der mangler opgørelsesdato i `cases`.

**Ændret i datasættet (gamle punkter, rettet efter ejerens afgørelse)**
- `gul-feber-gh`: punktet 8. oktober siger nu, at nødvaccinationen forberedes og ventes i oktober ifølge sundhedsministeriets meddelelse 9. oktober.
- `maesling-bd`: punktet 8. oktober og talserien har 201.625 mistænkte tilfælde efter DGHS' egen meddelelse: https://dghs.gov.bd/pages/press-releases/6ac79bd5693754e6a6881711
- `polio`: Pakistans sjette tilfælde er dateret 5. oktober efter APP: https://www.app.com.pk/?p=1286643
- `cyclospora-us`: tallet er US CDC's pr. 15. september for sæsonen 1. maj til 31. august. "Lavere kvalitet" er fjernet fra `extra`: https://www.cdc.gov/cyclosporiasis/cases/index.html
- `anthrax-zm`: de 26 humane tilfælde er dateret 28. september efter Times of Zambia, i forløbet, talserien og `cases`: https://times.co.zm/8000-animals-get-anthrax-vaccine/
- `ebola-ke`: landrejsen via Beni til Kampala er dateret 2. oktober efter WHO AFRO, flyet til Nairobi står 3. oktober. Stedknuden Kampala og linjen dertil har 2. oktober. `extra` nævner, at WHO DON 619 har dødsfaldet 5. oktober og ministeriet hos APO Group 6. oktober. `naeste` har 122 kontakter.
- `ebola-drc`: punktet 27. august står med UKHSA's uge 35 som kilde. `note` nævner evakueringen af en britisk nødhjælpsarbejder til London 21. juli efter mulig smitte, uden symptomer, efter det spanske sundhedsministerium. Sydkivu er ny stedknude.
- `h5n1-dk`: DK-VET 1. oktober er sat i `src` og på punktet 1. oktober: https://dkvet.dk/nyheder/2026/hoejpatogen-fugleinfluenza/
- `dengue-bd`: nyt punkt 6. oktober med 90.356 indlagte og 281 dødsfald efter bdnews24: https://bdnews24.com/health/7d4zguh4hx Talserien bruger fortsat SEARO's tal. Punkterne 10. august og 17. september og sætningen om september tages ikke med, fordi kilden ikke kunne findes.
- Uændret efter afgørelsen: `pest-irkutsk` (navn, `naeste`, de 5.000 prøver, datoerne og region Asien), `maesling-us` 2025-tallet, `ebola-ke` og `ebola-nl` uden alvor 4, SEARO's tal i talserien for `dengue-bd` og grafens samlede dødstal i `maesling-bd`.

**Ændret i mediesporet**
- `IL-IR`, `IR-US`, `DJ-YE` og `EG-SD` er afvist. Kun direkte kampe eller angreb mellem parternes styrker tæller som bekræftet konflikt. En erklæret krig uden angreb, en blokade mod skibe fra tredje lande og et angreb på civile med ubekræftet ophav afvises.
- Et afvist par udløber efter 30 dage og tages op igen. Afvises det på ny, får det ny dato.

**Ændret på siden**
- Smithsonians ugentlige vulkanrapport er taget ud som kilde, fordi også dens RSS-adresse svarer 403 hver time. Vulkanlaget viser udbrud med GDACS-varsel, og guiden siger det.
- Læs mere: DR's alle nyheder, TV 2 og Politiken er lagt til overskrifterne med danske søgeord, og GDELT søges blandt dansksprogede medier med danske ord og landets danske navn.
- `/oversaet` oversætter kun tekster, hvis ord står i sidens egne filer. Ordlisten bygges ved hver udrulning.
- Udkast til privatlivstekst i `udkast/privatliv.md`. Ikke live, før ejeren har læst den, og kontaktadressen er valgt.

## 12. oktober 2026, sen eftermiddag

**Side og arbejdsgang ændret.** Ingen ændringer i data.

- Vagtplan: smitteudbruddene gennemgås nu fire gange i døgnet (kl. 00.20, 05.20, 11.20 og 17.20), hver gang med fokus på sin del af verden. Reglerne står i OPDATERING.md under Vagtplan: ingen overlap mellem kørsler, intet commit uden ændringer, og én logpost pr. døgn med et underafsnit pr. kørsel.
- `DATA_TID`: tidspunktet for seneste gennemgang, vist som "Gennemgået for 2 timer siden". Kontrollen afviser et tidspunkt i fremtiden eller på en anden dag end `DATA_DATO`.
- Engelsk: også Sådan virker siden, Nyt på siden, Data og kilder og listernes linjer maskinoversættes nu, først når de åbnes.
- Beskeder: prøvet hele vejen gennem Mozillas push-tjeneste (tilmelding, krypteret besked modtaget og læst). https://globus.nicco.dk/besked/tilstand viser antal abonnementer og den seneste timevise gennemgang, uden persondata.

## 12. oktober 2026, eftermiddag

**Side ændret.** Ingen ændringer i data.

- Velkomst ved første besøg: det vigtigste lige nu i tre linjer og en vej ind i Udforsk.
- Tilbage på telefonen (og swipe tilbage på iPhone) lukker søgningen og Lag i stedet for at forlade siden.
- Hvornår hver retning sidst blev opdateret, står under Lag, i Data og kilder og i forklaringen på hver retning.
- Delte links (/h/<id>) viser titel, tekst og billede for netop den hændelse, det sted eller det land. Sidens beskrivelse nævner nu alle retninger.
- Push-beskeder om de lande, man følger (klokken i landets kort og i listen over fulgte lande). Workeren `globus-besked` sender én besked pr. time højst, når noget er ændret.
- Engelsk: knappen EN oversætter brugerfladen. Datatekster i kortene maskinoversættes med Cloudflare Workers AI og er mærket som maskinoversat. Teksterne oversættes én sætning ad gangen, og har en oversat sætning andre tal end originalen, vises den danske sætning i stedet.
- Tilgængelighed: gennemgået med axe-core på computer og mobil, lys og mørk. Rettet: kontrast på tal og i søljen, navne på knapper, overskrifternes rækkefølge, sidens hovedområder, og forløbets rækker, der var knapper med links indeni (nu er datoen knappen).
- Rettet: et link direkte til en hændelse på mobilen stoppede sidens script, før bundbjælken og arkene var sat op. Links direkte til en landeside (fx #land-DK) virker nu, og et link zoomer ind på landet, når landegrænserne er hentet. Maskinmeldinger uden landekode (fx et jordskælv ud for kysten) zoomer ind på det land, punktet ligger i eller nærmest.
- OPDATERING.md: flere faste kilder (WHO AFRO, PAHO, WHO SEARO og WPRO, Africa CDC, SSI og DK-VET), en rundtur på levende udbrud uden nyt i 10 dage, reglen om at alder ikke er en afvisningsgrund, og nye veje til kilderne.

## 12. oktober 2026, mobilen

**Side ændret.** Ingen ændringer i data.

- Mobilen har en bundbjælke med Overblik, Udforsk, Søg, Følger og Lag. Søg står i midten og er størst. Følger har et tal, når et land, man følger, har noget nyt.
- Søg fylder hele skærmen. Før man skriver, foreslår den steder nær en (ud fra forbindelsens placering), lande man følger, de seneste søgninger, populære emner og det mest alvorlige lige nu. Søgningerne huskes kun i browseren.
- Lag er et ark over bjælken med rejsevejledninger som kontakt, alvor, mistanker, tidslinjen, område og trin, og knapperne for lys og mørk, Prototypedata og Hent app. Toppen har nu kun logoet, retningerne, Nyt på siden og Sådan virker siden.
- Trin for trin: overblikket starter i Verden med områderne som knapper. Et område zoomer kloden derhen og viser de tre vigtigste, retningerne i området og landene. Se alle folder hele listen ud. Kortet har en sti øverst, fx Verden › Afrika › DR Congo › Ebola, hvor hvert led kan trykkes på. Træk kortet nedad for at gå et trin op. På en landeside blader pilene og swipe mellem landene i samme område.
- I halv højde viser kortet først titel, kort fortalt og nøgletal. Billede, forløb og kilder kommer, når arket trækkes op.
- Bundbjælken er højere og hævet fra skærmens kant. Kortet og overblikket går i fuld højde op til Lige nu.
- Zoom til det valgte: et land, et område, et sted eller en hændelse fylder det synlige stykke kort med 5 procent luft på hver side. Hændelser vises med deres land, udbrud uden ét land med alle deres steder, og et sted med sit område på 50 × 50 km (højst 40 gange zoom). Fjerne dele af et land, fx Alaska, tæller ikke med.
- Rotationen: mens et kort er åbent, står kloden stille. Efter en handling venter den 2 minutter og bruger 10 sekunder på at nå fuld fart. Pauseknappen står for sig selv øverst til højre i klodens felt, rund og blå, på mobil og computer.

## 12. oktober 2026

**Gennemgået:** ECDC CDTR uge 41 fra 9. oktober, som fortsat er den seneste, WHO DON siden 11. oktober (ingen nye efter DON 620) og UKHSA's ugeoversigt over udbrud under overvågning, hvor uge 40 fortsat er den seneste. Enkeltkilder: DR Congos sundhedsministeriums situationsrapporter 147, 148 og 149, ECDC's ebolaside, Bangladeshs sundhedsmyndighed DGHS om mæslinger og dengue, Sri Lankas National Dengue Control Unit, GPEI, Floridas sundhedsmyndighed, Hongkongs pressemeddelelser, RIVM, Kenyas sundhedsministerium gennem APO Group, WHO AFRO, Africa CDC, ECDC's nyheder, Statens Serum Institut, CIDRAP og WHO's mpox-rapporter samt nyhedsmedier om Kenya, Ghana, Irkutsk og Bangladesh. Kørslen faldt natten til mandag, hvor de faste ugeudgivelser ikke er nye.

**Ændret**
- `ebola-drc`: tal opdateret til 8.978 bekræftede tilfælde og 4.336 dødsfald pr. 10. oktober efter sundhedsministeriets situationsrapport 149: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_149_10_10_2026.pdf 64 nye tilfælde på et døgn: 30 i Ituri, 25 i Nordkivu, 7 i Haut-Uélé og 2 i Tshopo. Dødelighed 48,3 procent. Situationsrapport 147 oplyser, at sundhedszonen Dakwa i Bas-Uélé kom til 8. oktober med et bekræftet tilfælde, så 65 af 167 sundhedszoner nu er ramt: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_147_08_10_2026.pdf To nye punkter i forløbet, 8. og 10. oktober, og to i talserien. Tallene pr. provins i `extra` er opdateret. I `src` er situationsrapport 146 erstattet af 149. Punktet 7. oktober bærer selv rapport 146 som kilde.
- `maesling-bd`: 205.028 mistænkte og 22.421 bekræftede tilfælde, 1.058 dødsfald blandt mistænkte og 104 blandt bekræftede tilfælde, DGHS pr. 11. oktober: https://dghs.gov.bd/pages/press-releases/6acb551cba7fabe195e07849 Det seneste døgn 1.180 nye mistænkte tilfælde, 93 nye bekræftede og 7 dødsfald blandt mistænkte. Nyt punkt i forløbet og i talserien, `cases` og `extra` er opdateret, og meddelelsen er sat i `src` i stedet for den fra 9. oktober, som punktet 9. oktober selv bærer. Se Usikkert om dødstallet.
- `dengue-asien`: Bangladesh 99.275 indlagte og 303 dødsfald pr. 11. oktober efter 2.193 nye indlagte og 4 dødsfald på et døgn, DGHS' dashboard: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php Nyt punkt i forløbet, og `cases` er opdateret. Sri Lanka er uændret.

**Nye**
- Ingen. WHO har ikke udgivet en ny DON efter DON 620, og hverken ECDC eller UKHSA har udgivet nyt siden forrige kørsel. WHO AFRO, Africa CDC, ECDC's nyheder, Statens Serum Institut og CIDRAP har ingen nye signaler, som ikke allerede er på siden.

**Urørt**
- 35 hændelser uden nyt i kilderne.

**Usikkert**
- `maesling-bd`: DGHS' meddelelse opgør dødsfaldene i to rækker, 1.058 blandt mistænkte og 104 blandt bekræftede tilfælde, og skriver ikke selv et samlet tal. Tidligere punkter har et samlet dødstal, som medierne også bruger, senest 1.147 pr. 9. oktober. Kørslen lægger ikke tal sammen, så `cases` viser nu de to rækker hver for sig, og det nye punkt i talserien har intet dødstal. DGHS har ikke lagt en meddelelse ud for 10. oktober. Tallene er læst i den PDF, som meddelelsen for 11. oktober viser.
- `ebola-drc`: US CDC's side kunne ikke læses i denne kørsel. Direkte opslag gav 403, og en søgning begrænset til cdc.gov gav ikke sidens adresse, så hentningsværktøjet kunne ikke bruges. ECDC's ebolaside er fortsat senest opdateret 8. oktober kl. 16.25. Tallene bygger derfor alene på sundhedsministeriets rapporter. Rapport 147 har stadig en linje om Alimbongo i Nordkivu som ny sundhedszone. Den stammer fra tidligere rapporter. Rapportens egen tekst og tabel viser, at det er Dakwa i Bas-Uélé, der er kommet til.
- `ebola-ke`: intet nyt. Sundhedsministeriet har ikke udsendt nyt om ebola gennem APO Group siden 7. oktober, og der er ikke fundet nye tal for kontakter eller karantæne.
- `ebola-nl`: intet nyt om patienten. RIVM's side er uændret siden 1. oktober.
- `pest-irkutsk`: intet nyt efter WHO DON 620. Søgningen gav kun artikler fra 7. og 8. oktober om meldingen om et muligt andet dødsfald, som forløbet allerede har med.
- `gul-feber-gh`: intet nyt efter 9. oktober. Graphic Online gengiver ministeren med 88 mistænkte tilfælde i Upper West Region på pressemødet 9. oktober, samme tal som MyJoyOnline samme dag, og med 187.000 ekstra vaccinedoser bestilt: https://www.graphic.com.gh/news/health/yellow-fever-situation-under-control-health-minister.html `gap` nævner fortsat både 74 og 88. Ikke rettet, fordi der ikke er nyt fra myndighederne.
- `dengue-asien`: Sri Lankas National Dengue Control Unit har ikke lagt et dagstal ud efter 6. oktober.
- `polio`: GPEI's ugeside står fortsat pr. 7. oktober.
- `dengue-fl`: ugerapporten for uge 40 er ikke udkommet.
- `mpox-hk`: Hongkongs pressemeddelelser 11. og 12. oktober har intet om mpox.
- `mpox`: WHO's situationsrapport nummer 70 er fortsat ikke udkommet. Seneste punkt i forløbet er 14. september, så kontrollen begynder at advare om en aktiv hændelse uden nyt fra 15. oktober.
- `maesling-us`: ikke slået op. US CDC opdaterer om onsdagen, og Pennsylvanias seneste opgørelse er fra fredag 9. oktober.
- Hentning: hentningsværktøjet afviste igen adresser, der ikke kom fra et søgeresultat i samme kørsel, også adresserne fra https://globus.nicco.dk/konflikter.json Næsten alt er derfor læst med direkte opslag. Financial Times, The New York Times, The Washington Post, France 24, Le Monde og Agenzia Nova kunne ikke læses ad nogen af de to veje.

**Mediesporet**

38 par stod som afventer i https://globus.nicco.dk/konflikter.json De ti mest omtalte er gennemgået. Ét er godkendt, syv er afvist, og to står fortsat som afventer.

- Godkendt: `IL-LB`, Israel og Libanon. Israelske luftangreb og artilleribeskydning i det sydlige Libanon 11. oktober trods rammeaftalen fra juni, og en mand dræbt af israelsk beskydning i Yater ifølge Libanons statslige nyhedsbureau. Kilder: Al Jazeera https://www.aljazeera.com/news/2026/10/11/two-killed-near-israeli-occupied-area-in-south-lebanon og Anadolu https://aa.com.tr/en/middle-east/israeli-army-renews-airstrikes-artillery-shelling-in-southern-lebanon-despite-us-deal/4085106 Arab News og Middle East Eye beskriver desuden et israelsk droneangreb i det nordøstlige Libanon 9. oktober. Angrebene er ensidige: ingen af artiklerne beskriver beskydning fra libanesisk side i vinduet.
- Afvist: `IR-SA`, Iran og Saudi-Arabien. Angrebene på Saudi-Arabien er udført af Houthi-bevægelsen i Yemen. Iran er kun nævnt som dens støtte, og landenes udenrigsministre talte sammen 11. oktober. Læst: BBC https://www.bbc.co.uk/news/articles/cr93znyk44e1o og Arab News https://www.arabnews.com/saudi-arabia/saudi-iranian-foreign-ministers-discuss-regional-tensions-after-airport-attack-3005810
- Afvist: `SA-US`, Saudi-Arabien og USA. Landene er partnere. Artiklerne handler om, at USA overvejer at gå med i Saudi-Arabiens angreb på Houthi-bevægelsen. Læst: Euronews https://www.euronews.com/2026/10/11/riyadh-airport-stays-shut-after-deadly-attack-as-trump-says-us-may-join-saudi-strikes-on-h og The Guardian https://www.theguardian.com/world/2026/oct/11/saudi-coalition-retaliation-houthi-attack-riyadh-airport
- Afvist: `IR-YE`, Iran og Yemen. Kampene står mellem Houthi-bevægelsen og Saudi-Arabien samt Yemens regering. Iran er kun nævnt som Houthi-bevægelsens støtte. Læst: BBC og The Guardian som ovenfor og CBC https://www.cbc.ca/news/world/un-displaced-yemen-fighting-9.7372204
- Afvist: `RU-US`, Rusland og USA. Artiklerne handler om en dieselaftale og forhandlinger om Ukraine. Læst: DR https://www.dr.dk/nyheder/udland/ukraine-kender-ikke-detaljer-i-mulig-energi-vaabenhvile og NBC News https://www.nbcnews.com/world/ukraine/russia-war-kushner-witkoff-discuss-new-peace-plan-rcna602463
- Afvist: `UA-US`, Ukraine og USA. Politisk strid mellem præsidenterne og forhandlinger om en fredsplan. Læst: DR og NBC News som ovenfor og Euronews https://www.euronews.com/2026/10/10/trump-says-ukraine-needs-new-president-after-zelenskyy-condemns-russia-fuel-deal
- Afvist: `IL-US`, Israel og USA. Landene er allierede. Artiklerne handler om forholdet mellem dem og om amerikansk indenrigspolitik. Læst: The Jerusalem Post https://www.jpost.com/israel-news/article-911368 og The Guardian https://www.theguardian.com/commentisfree/2026/oct/09/jewish-vote-israel
- Afvist: `DJ-YE`, Djibouti og Yemen. Djibouti er kun nævnt som modtager af flygtninge fra Yemen og som hjemsted for udenlandske flådebaser. Læst: CBC som ovenfor og Premium Times https://www.premiumtimesng.com/news/top-news/915653-how-houthi-military-aggression-in-red-sea-threatens-africa.html Tre af stregens seks artikler nævner slet ikke Djibouti.
- Ikke afgjort: `IR-US`, Iran og USA. Anadolu, Al Jazeera, The National og The Jerusalem Post beskriver, at et amerikansk kampfly 10. oktober ramte det Panama-flagede fragtskib Ocean Molica i Omanbugten for at håndhæve blokaden af Irans havne: https://aa.com.tr/en/americas/us-forces-strike-cargo-ship-attempting-to-breach-iran-blockade-in-gulf-of-oman/4084859 og https://www.aljazeera.com/news/2026/10/11/hormuz-attacks-intensify-as-efforts-to-end-war-on-iran-stall Målet var et handelsskib fra et tredje land, ikke iranske styrker, og der er ikke fundet kampe mellem amerikanske og iranske styrker i vinduet. Præsident Trump har ifølge Al Jazeera og CNN skrevet 8. oktober, at USA ikke angriber Iran før midtvejsvalget 3. november. Reglen er strengt læst ikke opfyldt, men krigen er ikke afsluttet, og blokaden håndhæves med våben. Parret er derfor hverken godkendt eller afvist. Se Til gennemgang.
- Ikke afgjort: `IL-IR`, Israel og Iran. Ingen af de læste artikler beskriver et angreb mellem de to lande i vinduet. Krigen, som USA og Israel indledte 28. februar, omtales som baggrund. Af samme grund som ved `IR-US` er parret hverken godkendt eller afvist.
- De øvrige 28 afventende par er ikke gennemgået, fordi kørslen højst tager ti.
- De fire par, der blev godkendt 11. oktober, står uændret. Ingen af dem er afsluttet ifølge to medier. Den energivåbenhvile mellem Rusland og Ukraine, som præsident Trump har annonceret, er ifølge DR ikke bekræftet af parterne.

**Til gennemgang**
- Mediesporet, `IR-US` og `IL-IR`: ejeren bør afgøre, om en erklæret krig uden rapporterede angreb mellem parternes styrker i vinduet, og håndhævelse af en blokade mod skibe fra tredje lande, skal tælle som bekræftet konflikt. Indtil da kommer de to par igen i hver kørsel.
- Mediesporet, afviste par: `tools/hent-medier.mjs` springer et afvist par over uden tidsgrænse. Et par, der er afvist i dag, vises derfor heller ikke, hvis landene senere kommer i kamp, før nogen fjerner det fra `afvist`. Ejeren kan overveje en udløbsdato eller en regel for at tage afviste par op igen.
- Mediesporet, `DJ-YE`: stregen ser ud til at stamme fra GDELT's stedfæstelse af kampe ved Bab el-Mandeb og ikke fra artiklernes indhold.
- `maesling-bd`: `cases` viser nu dødsfald blandt mistænkte og bekræftede hver for sig, fordi DGHS ikke selv skriver et samlet tal. Ejeren kan vælge at lægge de to rækker sammen som i de tidligere punkter. Det ville give 1.162 pr. 11. oktober.
- `OPDATERING.md`, Sådan hentes kilderne: DGHS' mæslingemeddelelser er en PDF, som siden viser i en ramme. Adressen til PDF'en står i sidens kildekode som en adresse hos objectstorage.ap-dcc-gazipur-1.oraclecloud15.com, og tallene kan læses dér med pdftotext. DR Congos situationsrapporter har fast adresseform: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_149_10_10_2026.pdf med rapportnummer og dato.
- `pest-irkutsk`: sygdomsnavn og smittestof blev ændret af kørslen 11. oktober, se posten fra den dag. Ret tilbage, hvis hændelsen fortsat skal hedde "Pest, lungeform mistænkt".
- `pest-irkutsk`: `naeste` siger, at hændelsen lukkes, hvis WHO får et svar, der udelukker pest. Rusland har svaret, at dødsfaldet ikke skyldtes pest, men WHO kan ikke selv bekræfte det. `naeste` rettes kun, når trinnet flytter sig, så teksten står.
- `pest-irkutsk`: punktet 7. oktober har omkring 5.000 negative prøver. WHO DON 620 skriver over 5.500. Ikke rettet. Det nye tal står i punktet 10. oktober og i `extra`.
- `pest-irkutsk`: forløbet daterer WHO's opfordring til Rusland til 8. oktober. Al Jazeera og PBS har onsdag 7. oktober. Ifølge DON 620 henvendte WHO sig 3., 5., 6. og 7. oktober og bad om yderligere oplysninger 7. og 8. oktober, så begge datoer har dækning. UKHSA's ugeoversigt skriver, at kvinden døde 1. oktober. ECDC uge 41 skriver natten mellem 1. og 2. oktober, og WHO DON 620 skriver 2. oktober, som forløbet.
- `gul-feber-gh`: punktet 8. oktober siger efter NaTHNaC, at en målrettet vaccinationskampagne er i gang. Ifølge sundhedsministeriets meddelelse 9. oktober forberedes den og ventes i oktober. Ikke rettet. `note` og `extra` følger meddelelsen.
- `maesling-bd`: punktet 8. oktober og talserien har 202.625 mistænkte tilfælde. DGHS' egen pressemeddelelse for 8. oktober har 201.625: https://dghs.gov.bd/pages/press-releases/6ac79bd5693754e6a6881711 The Business Standard skrev 2,02,625. Ikke rettet. Det rigtige tal står i punktet 9. oktober og i `extra`.
- `polio`: punktet 6. oktober siger, at Pakistan bekræfter sit sjette tilfælde. Ifølge nyhedsbureauet APP skete bekræftelsen mandag 5. oktober: https://www.app.com.pk/?p=1286643 Ikke rettet.
- `cyclospora-us`: punktet 5. oktober har 19.883 tilfælde som nationalt sæsontal. Ifølge US CDC er det tallet pr. 15. september for sæsonen 1. maj til 31. august, og siden opdateres ikke længere ugentligt: https://www.cdc.gov/cyclosporiasis/cases/index.html `extra` kalder kilden af lavere kvalitet, selv om tallet er CDC's eget. Ikke rettet.
- `anthrax-zm`: de 26 humane tilfælde gælder ifølge Times of Zambia pr. 28. september. Forløbet og talserien har 30. september, som er Lusaka Times' udgivelsesdato: https://times.co.zm/8000-animals-get-anthrax-vaccine/ Ikke rettet.
- `ebola-ke`: sundhedsministeriets pressemeddelelse hos APO Group skriver, at patienten døde 6. oktober. WHO DON 619 og forløbet har 5. oktober. Ikke rettet.
- `ebola-drc`: punktet 27. august siger, at WHO erklærede udbruddet i Uganda afsluttet den dag. ECDC's ebolaside skriver 25. august, mens ECDC uge 41 skriver 27. august i brødteksten og 25. august i resuméet. Ikke rettet.
- `h5n1-dk`: fundene i sæler stammer fra DK-VET 1. oktober, som ikke står blandt kilderne: https://dkvet.dk/nyheder/2026/hoejpatogen-fugleinfluenza/ Statens Serum Instituts side, der står som kilde, er senest redigeret 17. april og handler om andre pattedyr.
- `maesling-us`: kørslen 8. oktober rettede tallet for hele 2025 fra 2.255 til 2.289 efter US CDC, før reglen om gamle punkter blev ændret. Rettelsen står.
- `ebola-drc`: WHO, ECDC, UKHSA og sundhedsministeriet regner Sydkivu blandt de syv ramte provinser. Datasættet har ingen stedknude for Sydkivu, men en for Kinshasa.
- `ebola-drc`: `note` nævner ikke evakueringen til Storbritannien 21. juli, som ECDC's ebolaside har med.
- `ebola-ke`: `naeste` nævner 28 kontakter. Sundhedsministeriet har 57 pr. 7. oktober, og ministeren nævner 66 i karantæne 8. oktober. `naeste` rettes kun, når trinnet flytter sig, så teksten står.
- `ebola-ke`: forløbet har 3. oktober for både landrejsen til Kampala og ankomsten til Nairobi. WHO AFRO har 2. oktober for landrejsen.
- `OPDATERING.md`, To veje til en side: hentningsværktøjet tager i en kørsel uden tilsyn kun adresser, som en søgning har givet i samme kørsel. Adresser fra repoet eller gættede adresser afvises. For US CDC virker det at søge med begrænsning til cdc.gov og derefter hente den adresse, søgningen giver. Det bør stå i afsnittet.
- `OPDATERING.md`, Sådan hentes kilderne: veje, der virkede med direkte hentning i de seneste kørsler. DR Congos daglige situationsrapport ligger på https://insp.cd og udkommer en til to dage efter rapportdatoen. DGHS' mæslingetal står i pressemeddelelser på https://dghs.gov.bd/pages/press-releases og dengue på https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php Sri Lankas dagstal ligger som PDF på https://www.dengue.health.gov.lk og Floridas ugerapport som PDF på https://www.floridahealth.gov om torsdagen. Hongkongs pressemeddelelser ligger på https://www.info.gov.hk/gia/general/ med en side pr. dag. Kenyas sundhedsministeriums meddelelser hos APO Group står samlet på https://africa-newsroom.com/press/source/ministry-of-health-kenya
- Repoet har en gren, `udrulning-fra-repo`, ved siden af `main`. Kørslen har ikke rørt den.
- `ebola-ke` og `ebola-nl`: hører til samme ebolaudbrud, som WHO har erklæret international sundhedskrise, men har ikke fået alvor 4, fordi krisen gælder udbruddet i DR Congo. Ejeren kan tage stilling.

## 11. oktober 2026, aften

**Side ændret og nye kilder.** Ingen ændringer i smitteudbruddene.

- Siden viser nu alle otte retninger. De syv nye hentes automatisk hver time af workflowet fra navngivne kilder: Udenrigsministeriets rejsevejledninger, USGS, GDACS, Meteoalarm og Smithsonian GVP. Reglerne står i `OPDATERING.md` under Maskinmeldinger.
- Ved første hentning: 43 lande med mindst gul rejsevejledning, 14 jordskælv, 17 storme og vindvarsler, 12 oversvømmelser, 185 naturbrande, 3 hede-, kulde- og tørkevarsler og 1 vulkanudbrud.
- Smithsonian GVP svarede ikke (HTTP 403, siden var midlertidigt nede). Vulkaner kommer derfor kun fra GDACS, til GVP svarer igen.
- Smitteprikkerne er nu grønne som retningens farve. Trinnet står som tekst. Før brugte prikkerne trinfarver, som lignede de andre retninger.
- Siden åbner med alt fra alle retninger. Et klik på en retning slår den til eller fra. Et dobbeltklik viser kun den retning, og et nyt dobbeltklik fører tilbage.
- Lande med en rejsevejledning fra gul og op står en tone mørkere blå. Landegrænserne er Natural Earth 1:110m.
- Zoom op til 30 gange. Fra 20 gange vises landenes regioner med navn (Natural Earth 1:10m).
- Knap til lys og mørk tilstand. Siden starter som maskinens tilstand.
- Udenrigsministeriet har rejsevejledninger for under halvdelen af verdens lande. For 36 lande uden dansk vejledning, blandt andre Sudan, Syrien, Yemen, Afghanistan, Irak, Libyen, Somalia, Mali og DR Congo, bruges nu det britiske udenrigsministeriums niveau.
- Mediesporet: røde streger for konflikter og gule for militær støtte, talt op hver time i GDELT blandt ca. 240 medier på vores liste. Ved start: 140 streger i de sidste 7 dage, heraf 39 over tærsklen. Fire par er tjekket og godkendt med to kilder hver: Rusland–Ukraine (Al Jazeera, Euronews), Israel–Palæstina (Middle East Eye, Yeni Şafak), Saudi-Arabien–Yemen (Euronews, The Times of Israel) og Eritrea–Etiopien (Al Jazeera, South China Morning Post). De øvrige 35 venter på tjek i den daglige kørsel og vises stiplet.
- Rejsevejledninger har fået deres egen retning med et fly. Krig og konflikt viser nu kampe, borgerkrig, konflikter og demonstrationer ifølge medierne: et varmekort over, hvor der kæmpes, og en markør pr. land.
- Landeside: vælger man et land, samles alt om det, med samlet vurdering øverst. Man kan følge et land og abonnere på det som RSS.
- Regioner, som Udenrigsministeriets rejsevejledning nævner ved navn, farves, når man zoomer ind (fx Tigray, Amhara og Afar i Etiopien).
- Flygtninge fra UNHCR: prikkede streger til de lande, der huser flest flygtninge fra det valgte land.
- Konflikternes udvikling vises som en lille kurve over medier pr. dag.
- Kloden starter og nulstilles til 1,5 gange zoom.
- Hovedstæder står som fx "København, Danmark" med fed og kommer frem sammen med regionerne. Danske navne på hovedstæderne er fra Wikidata. Regionernes navne står altid i samme lille størrelse.
- Fra 2,5 gange bruges et finere kort (Natural Earth 1:50m), så små øer som Fyn, Bornholm og Færøerne kommer med.
- Kloden starter over det område, ens internetforbindelse ser ud til at komme fra, og Nulstil fører tilbage dertil. Placeringen slås op af Cloudflare i en lille funktion (functions/hvor.js) og gemmes ikke.
- Pauseknap under zoomknapperne: stopper klodens rotation, til man trykker igen eller genindlæser siden.
- Landenes regioner toner frem fra 2 gange og står lige så kraftigt som landegrænserne fra 20 gange og op til 30 gange. Navnene kommer med fra cirka 7 gange.
- Markører, der lå oven i hinanden (fx hede- og oversvømmelsesvarsel i Israel), lægges nu i en lille ring, så forklaringen ved musen passer til den markør, man peger på.
- Er noget valgt, vises kun det valgtes streger. Konfliktstregerne forsvinder, når man vælger et smitteudbrud eller en storm.
- Alle lande har en lysegrå prik på hovedstaden (Natural Earth), og navnet står ved, når man zoomer ind, eller når landet har en forbindelse til det valgte land. Krig og konflikt og alle streger går nu mellem hovedstæderne. Mistanker vises kun for det valgte land.
- Mediesporet læser også overskrifter direkte fra 17 store medier, som GDELT dækker dårligt: Reuters, AP, CNN, The New York Times, The Wall Street Journal, The Washington Post, Financial Times, BBC, The Guardian, Al Jazeera, NPR, CBS, NBC, France 24, Le Monde, Euronews og DR. De tæller kun til røde streger.
- Vælger man et land under krig og konflikt, viser grønne streger, hvem der i år har givet mindst 1 mio. USD i humanitær hjælp (OCHA FTS). Storme viser deres bane fra GDACS.
- Prikker, der ligger tæt, samles i én prik med antallet. Kanten viser retningernes farver. Zoomer man ind eller trykker på prikken, skilles de. Ligger de samme sted, vises de som en liste.
- Krig og konflikt har nu en prik pr. sted i stedet for én pr. land: kampe fra 8 omtaler (højst 8 steder pr. land) og demonstrationer fra 15 omtaler. Trykker man på en prik, ses kun det, der er omtalt netop dér: stedets navn fra GDELT, antal omtaler og medier, parterne, andre lande nævnt som part og op til fire artikler. Landesiden åbner, når man trykker på selve landet eller på "Se hele landet".
- Landesiden tegner kun bekræftede konflikter. Par, der venter på tjek, får deres streg, når man peger på eller trykker på rækken.
- Zoom op til 40 gange. Regionerne toner frem fra 15 gange og står fuldt fra 25 gange. Hovedstædernes navne kommer stadig frem fra 2 gange.
- Nyt alvorstrin 5, akut: alvor 4 med en udvikling inden for tre dage og smitteudbrud på mistanke. Det gives af en fast regel og står ikke i datasættet. Rejsevejledninger bliver aldrig akut. Søljen "Lige nu" i bunden viser alvor 5 og 4, akut først, i én ubrudt række, og et tryk fører hen til hændelsen. Under Alvor er "Kun 4" blevet til "Fra 4", og "Kun 5" er kommet til.
- Rejsevejledninger er en service: knappen står for sig til højre og er slået fra ved start og ved Vis alle.
- Siden kan hentes som app (webapp) på computer og telefon: manifest, ikoner og en service worker, der viser de sidst hentede data uden net. Knappen Hent app vises, når browseren tilbyder installation. På iPhone bruges Del, Føj til hjemmeskærm.
- Detaljerne er et kort med samme rækkefølge for alle typer: retning, titel, sted, alvor og dato med knapper til følg, del og sammenlign; billede; kort fortalt; nøgletal; forløb (de seneste tre punkter, resten foldet sammen); kilder og vurdering; læs mere; og foldet sammen: hvad ville flytte trinnet, udbredelse, detaljer og hvad der hører sammen. Pilene øverst blader i listen.
- Billedet er et frit billede fra Wikimedia Commons fra Wikipedia-artiklen om emnet (fx sygdommen eller byen), med fotograf og licens, og der står, at det ikke viser selve hændelsen. Findes der intet, vises et kortudsnit.
- Læs mere: tre artikler fundet i GDELT DOC af `tools/hent-laes.mjs` hver time, den første fra et dansk medie for brugere i Danmark. Til videre læsning, ikke kilde til tal eller alvor.
- Overblikket: søgning og filtre er foldet væk bag to knapper, det akutte står øverst, og resten er samlet pr. retning med antal. Udforsk giver en tur gennem de tolv alvorligste lige nu.
- Mobilen er bygget som en app: kortet står fast i hele skærmen, retningerne ligger i en bjælke øverst med søljen under, og overblik og detaljer er ark, der trækkes op fra bunden. Et swipe til siden skifter hændelse.
- Bred læsevisning på computeren: knappen med pilene i detaljekortet gør kortet op til 820 px bredt med indholdet i to spalter og hele forløbet som en vandret tidslinje. Kloden rykker til højre for kortet. Valget huskes i browseren.
- Afspil udbruddet: et tryk på et punkt i forløbet sætter tidsskyderen til datoen og flyver til stedet. Knappen Afspil udbruddet går punkt for punkt gennem forløbet.
- Nyt siden sidst: siden husker i browseren, hvad der stod på den, da man sidst forlod den. Ved næste besøg står det nye øverst i overblikket (ny, højere eller lavere alvor, ny udvikling), og prikkerne har en lille markering på kloden.
- Knappen Nyt på siden ved siden af Sådan virker siden samler nye funktioner med en kort forklaring og en Prøv det-knap. Et lille tal på knappen viser, hvor mange nyheder man ikke har set endnu. En nyhed forsvinder fra vinduet, når man har set den, og står samtidig under Det kan du på siden i Sådan virker siden. Et tryk på en nyhed fører hen til funktionen.
- På telefonen kommer et lille banner, der tilbyder at hente siden som app. På iPhone viser det, hvordan man føjer siden til hjemmeskærmen. Lukkes banneret, kommer det ikke igen i 30 dage.
- Prototypedata-mærket åbner Data og kilder: hvilke data siden henter, hvorfra og hvornår de sidst blev hentet, og de seneste opdateringer ti ad gangen med Vis mere.
- Toppen: undertitlen starter ved stregen efter logoet, tema og Nyt på siden står ved stregen til overblikket. Positionsteksten står øverst til højre over kloden, og klodens felt har bløde overgange i top og bund.
- Når kloden begynder at dreje af sig selv, bruger den den første halve omgang på at glide til ækvator og 1,5 gange zoom og drejer derefter rundt om ækvator, til man rører den.
- Efter et tryk på en prik står kloden stille i 10 sekunder, før den drejer igen. Tæt på drejer den langsommere.

## 11. oktober 2026, eftermiddag

**Side ændret.** Ingen gennemgang af kilder og ingen ændrede tal i denne post. Siden har fået et nyt udseende, som forbereder flere retninger end smitteudbrud.

- Overskriften er nu Nicco-mærket og domænet GLOBUS.NICCO.DK, og browserikonet er skiftet til Nicco-mærket.
- Øverst står en knap pr. retning med ikon og egen farve: krig og konflikt, smitteudbrud, hedebølger og klimaekstremer, jordskælv, oversvømmelser, storme, naturbrande og vulkaner. Kun smitteudbrud har data. De andre står stiplet som på vej.
- Prikkerne viser nu alvor på en skala fra 1 til 4 med størrelse og ringe. Under kloden kan man vælge, hvor alvorligt det mindst skal være, og hvornår mistanker vises. Som udgangspunkt vises mistanker først på kloden, når man zoomer ind, men de står altid i listen.
- Kun alvor 4 pulserer. Før pulserede alle aktive hændelser.
- Man kan zoome op til 14 gange, også med to fingre, og holder man musen over en prik eller en knap, kommer en kort forklaring.
- Om siden er afløst af Sådan virker siden, med retninger, alvor, status, eskaleringstrin og hvordan kortet bruges.
- Tre hændelser har fået feltet `alvor`, begrundet i punkter, der allerede står i forløbet med kilde:
  - `ebola-drc`: alvor 4. WHO erklærede international sundhedskrise 17. maj.
  - `polio`: alvor 4. WHO's nødkomité fastholdt den internationale sundhedskrise 25. august: https://www.who.int/news/item/25-08-2026-statement-of-the-forty-fifth-meeting-of-the-polio-ihr-emergency-committee
  - `kolera`: alvor 3. WHO vurderer risikoen for kolera i Afrika som høj: https://www.who.int/publications/m/item/who-rapid-risk-assessment-cholera--african-region-v.1
- Alle andre hændelser har alvor efter trinnet: 1 for mistanke og naturligt reservoir, 2 for resten. Reglen står i `OPDATERING.md` under Alvor, og kontrollen afviser en alvor uden for 1 til 4.

**Til gennemgang**
- `pest-irkutsk`: sygdomsnavn og smittestof er ændret af kørslen, se Ændret og Usikkert. Ret tilbage, hvis hændelsen fortsat skal hedde "Pest, lungeform mistænkt".
- `pest-irkutsk`: `naeste` siger, at hændelsen lukkes, hvis WHO får et svar, der udelukker pest. Rusland har svaret, at dødsfaldet ikke skyldtes pest, men WHO kan ikke selv bekræfte det. `naeste` rettes kun, når trinnet flytter sig, så teksten står.
- `pest-irkutsk`: punktet 7. oktober har omkring 5.000 negative prøver. WHO DON 620 skriver over 5.500. Ikke rettet. Det nye tal står i punktet 10. oktober og i `extra`.
- `pest-irkutsk`: forløbet daterer WHO's opfordring til Rusland til 8. oktober. Al Jazeera og PBS har onsdag 7. oktober. Ifølge DON 620 henvendte WHO sig 3., 5., 6. og 7. oktober og bad om yderligere oplysninger 7. og 8. oktober, så begge datoer har dækning. UKHSA's ugeoversigt skriver, at kvinden døde 1. oktober. ECDC uge 41 skriver natten mellem 1. og 2. oktober, og WHO DON 620 skriver 2. oktober, som forløbet.
- `gul-feber-gh`: punktet 8. oktober siger efter NaTHNaC, at en målrettet vaccinationskampagne er i gang. Ifølge sundhedsministeriets meddelelse 9. oktober forberedes den og ventes i oktober. Ikke rettet. `note` og `extra` følger meddelelsen.
- `maesling-bd`: punktet 8. oktober og talserien har 202.625 mistænkte tilfælde. DGHS' egen pressemeddelelse for 8. oktober har 201.625: https://dghs.gov.bd/pages/press-releases/6ac79bd5693754e6a6881711 The Business Standard skrev 2,02,625. Ikke rettet. Det rigtige tal står i punktet 9. oktober og i `extra`.
- `polio`: punktet 6. oktober siger, at Pakistan bekræfter sit sjette tilfælde. Ifølge nyhedsbureauet APP skete bekræftelsen mandag 5. oktober: https://www.app.com.pk/?p=1286643 Ikke rettet.
- `cyclospora-us`: punktet 5. oktober har 19.883 tilfælde som nationalt sæsontal. Ifølge US CDC er det tallet pr. 15. september for sæsonen 1. maj til 31. august, og siden opdateres ikke længere ugentligt: https://www.cdc.gov/cyclosporiasis/cases/index.html `extra` kalder kilden af lavere kvalitet, selv om tallet er CDC's eget. Ikke rettet.
- `anthrax-zm`: de 26 humane tilfælde gælder ifølge Times of Zambia pr. 28. september. Forløbet og talserien har 30. september, som er Lusaka Times' udgivelsesdato: https://times.co.zm/8000-animals-get-anthrax-vaccine/ Ikke rettet.
- `ebola-ke`: sundhedsministeriets pressemeddelelse hos APO Group skriver, at patienten døde 6. oktober. WHO DON 619 og forløbet har 5. oktober. Ikke rettet.
- `ebola-drc`: punktet 27. august siger, at WHO erklærede udbruddet i Uganda afsluttet den dag. ECDC's ebolaside skriver 25. august, mens ECDC uge 41 skriver 27. august i brødteksten og 25. august i resuméet. Ikke rettet.
- `h5n1-dk`: fundene i sæler stammer fra DK-VET 1. oktober, som ikke står blandt kilderne: https://dkvet.dk/nyheder/2026/hoejpatogen-fugleinfluenza/ Statens Serum Instituts side, der står som kilde, er senest redigeret 17. april og handler om andre pattedyr.
- `maesling-us`: kørslen 8. oktober rettede tallet for hele 2025 fra 2.255 til 2.289 efter US CDC, før reglen om gamle punkter blev ændret. Rettelsen står.
- `ebola-drc`: WHO, ECDC, UKHSA og sundhedsministeriet regner Sydkivu blandt de syv ramte provinser. Datasættet har ingen stedknude for Sydkivu, men en for Kinshasa.
- `ebola-drc`: `note` nævner ikke evakueringen til Storbritannien 21. juli, som ECDC's ebolaside har med.
- `ebola-ke`: `naeste` nævner 28 kontakter. Sundhedsministeriet har 57 pr. 7. oktober, og ministeren nævner 66 i karantæne 8. oktober. `naeste` rettes kun, når trinnet flytter sig, så teksten står.
- `ebola-ke`: forløbet har 3. oktober for både landrejsen til Kampala og ankomsten til Nairobi. WHO AFRO har 2. oktober for landrejsen.
- `OPDATERING.md`, To veje til en side: hentningsværktøjet tager i en kørsel uden tilsyn kun adresser, som en søgning har givet i samme kørsel. Adresser fra repoet eller gættede adresser afvises. For US CDC virker det at søge med begrænsning til cdc.gov og derefter hente den adresse, søgningen giver. Det bør stå i afsnittet.
- `OPDATERING.md`, Sådan hentes kilderne: veje, der virkede med direkte hentning i de seneste kørsler. DR Congos daglige situationsrapport ligger på https://insp.cd og udkommer en til to dage efter rapportdatoen. DGHS' mæslingetal står i pressemeddelelser på https://dghs.gov.bd/pages/press-releases og dengue på https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php Sri Lankas dagstal ligger som PDF på https://www.dengue.health.gov.lk og Floridas ugerapport som PDF på https://www.floridahealth.gov om torsdagen. Hongkongs pressemeddelelser ligger på https://www.info.gov.hk/gia/general/ med en side pr. dag. Kenyas sundhedsministeriums meddelelser hos APO Group står samlet på https://africa-newsroom.com/press/source/ministry-of-health-kenya
- Repoet har en gren, `udrulning-fra-repo`, ved siden af `main`. Kørslen har ikke rørt den.
- `ebola-ke` og `ebola-nl`: hører til samme ebolaudbrud, som WHO har erklæret international sundhedskrise, men har ikke fået alvor 4, fordi krisen gælder udbruddet i DR Congo. Ejeren kan tage stilling.

## 11. oktober 2026

**Gennemgået:** ECDC CDTR uge 41 fra 9. oktober, som fortsat er den seneste, WHO DON siden 10. oktober (DON 620 er ny) og UKHSA's ugeoversigt over udbrud under overvågning, hvor uge 40 fortsat er den seneste. Enkeltkilder: DR Congos sundhedsministeriums situationsrapporter, ECDC's ebolaside, US CDC om ebola og mæslinger, RIVM, GPEI, Bangladeshs sundhedsmyndighed DGHS, Sri Lankas National Dengue Control Unit, Floridas sundhedsmyndighed, Hongkongs sundhedsmyndighed CHP, Kenyas sundhedsministerium gennem APO Group, Ghanas sundhedsministerium, Statens Serum Institut, NaTHNaC, CIDRAP, WHO AFRO, Africa CDC og ECDC's nyheder samt nyhedsmedier om Kenya og Ghana. Kørslen faldt en søndag morgen, hvor de fleste faste udgivelser ikke er nye.

**Ændret**
- `pest-irkutsk`: WHO offentliggjorde 10. oktober hændelsen i DON 620 som lungebetændelse af ukendt årsag: https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON620 Rusland har oplyst til WHO, at dødsfaldet ikke skyldtes pest, at over 5.500 laboratorieundersøgelser var negative for højrisikopatogener, at alle kontakter forblev symptomfri gennem syv dages observation, og at to uafhængige undersøgelser ikke fandt noget laboratorieuheld. WHO ser ingen tegn på fortsat smitte og fraråder ikke rejser eller handel, men har ikke fået oplyst, hvilket smittestof der var årsagen, og kan derfor ikke helt udelukke smitte i laboratoriet. Nyt punkt i forløbet. `cases`, `extra`, `note` og `gap` er skrevet om efter DON 620, og kilden står forrest i `src`. Sygdomsnavnet er ændret fra "Pest, lungeform mistænkt" til "Lungebetændelse af ukendt årsag, pest mistænkt", og smittestoffet fra "Yersinia pestis, ikke bekræftet" til "Ikke fastslået. Dødsfaldet skyldtes ifølge Rusland ikke pest", så overskriften følger WHO's betegnelse. Trinnet er fortsat `mistanke`, og hændelsen står fortsat som aktiv, se Usikkert og Til gennemgang.
- `dengue-asien`: Bangladesh 97.082 indlagte og 299 dødsfald pr. 10. oktober efter 1.631 nye indlagte og 4 dødsfald på et døgn, DGHS' dashboard: https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php Nyt punkt i forløbet, og `cases` er opdateret. Sri Lanka er uændret.
- `gul-feber-gh`: sundhedsministeriets skriftlige meddelelse fra 9. oktober er fundet, gengivet enslydende af Graphic Online og GBC: https://www.graphic.com.gh/news/health/health-ministry-declares-yellow-fever-outbreak-in-upper-west-region.html Den oplyser, at de mistænkte tilfælde er set siden 9. september i distrikterne Sissala West og Wa West, at prøverne først blev undersøgt i Ghana og derefter bekræftet på et WHO-akkrediteret laboratorium i Dakar, at beredskabscentrene er aktiveret, og at en nødvaccination forberedes i blandt andre Wa West, Sissala West og Sissala East i oktober. To nye punkter i forløbet: et for 9. september med trinnet `mistanke`, sat ind før de eksisterende punkter, og et for 9. oktober. De 450 mistænkte tilfælde gælder ifølge ministeren hele Ghana fra juni til september, gengivet af MyJoyOnline: https://www.myjoyonline.com/450-suspected-yellow-fever-cases-recorded-across-ghana-since-june-health-minister/ `extra`, `note` og `gap` er rettet til, og begge kilder står i `src`. `cases` er uændret: 3 bekræftede tilfælde, alle døde.
- `ebola-ke`: nyt punkt 10. oktober. Statssekretær for folkesundhed Mary Muthoni oplyser, at Kenya ikke har et aktivt ebolaudbrud, men har håndteret et enkelt importeret tilfælde, People Daily: https://peopledaily.digital/news/ebola-in-kenya-ps-muthoni-clarifies-outbreak-status-amid-hotel-meeting-suspension Tal og øvrige felter er uændrede.

**Nye**
- Ingen. WHO's eneste nye DON handler om hændelsen i Irkutsk, som allerede er på siden, og hverken ECDC eller UKHSA har udgivet nyt siden forrige kørsel.
- Set, men ikke taget med: Channels Television skriver 9. oktober, at Nigerias smitteovervågning NCDC opgør 1.115 bekræftede tilfælde af Lassa-feber og 263 dødsfald fra januar til 20. september, mod 906 og 168 i samme periode i 2025: https://channelstv.com/2026/10/09/nigeria-records-263-lassa-fever-deaths-1115-confirmed-cases-ncdc Lassa-feber er endemisk i Nigeria med en årlig sæson, tallene er tre uger gamle, og NCDC's egen rapport er ikke læst. Ejeren kan overveje, om stigningen skal med som hændelse. NaTHNaC gengiver desuden WHO med 68.152 mistænkte koleratilfælde og 394 dødsfald i delstaten Borno i Nigeria pr. 7. oktober. Det hører under `kolera`, men er ikke ført ind, fordi WHO's egen opgørelse ikke er fundet.

**Urørt**
- 34 hændelser uden nyt i kilderne.

**Usikkert**
- `pest-irkutsk`: alle oplysninger om prøvesvar, vaccination og undersøgelser stammer fra de russiske myndigheder og er gengivet af WHO. WHO skriver selv, at tilliden til vurderingen er begrænset, så længe diagnosen mangler. Hændelsen er derfor ikke lukket, selv om `naeste` siger, at den lukkes, hvis WHO får et svar, der udelukker pest. DON 620 oplyser ikke antallet af kontakter, så de omkring 200 fra tidligere meldinger står kun i `gap`. DON 620 har tre tilfælde af rhinovirus blandt kontakterne, hvor `extra` før havde to.
- `pest-irkutsk`: ændringen af sygdomsnavn og smittestof er en redaktionel vurdering og ikke et tal. Den er foretaget, fordi WHO nu selv betegner hændelsen som lungebetændelse af ukendt årsag, og fordi Rusland oplyser negativ test for pest. Ejeren bør se den igennem.
- `gul-feber-gh`: meddelelsen er ikke fundet på sundhedsministeriets egen side https://www.moh.gov.gh og forsiden hos Ghana Health Service https://ghs.gov.gh nævner ikke gul feber. Kilden er derfor mærket som medie. MyJoyOnline gengiver ministeren med 74 mistænkte tilfælde i Upper West Region i en artikel 8. oktober og med 88 i en artikel 9. oktober, så tallet for regionen står kun i `gap`. MyJoyOnline skriver 9. oktober også, at de tre tilfælde er bekræftet på Noguchi Memorial Institute for Medical Research, hvor ministeriets meddelelse og GNA har Dakar. Meddelelsens version er brugt.
- `gul-feber-gh`: det nye punkt 9. september flytter hændelsens start på tidslinjen fra 8. oktober til 9. september. Datoen er ministeriets egen, men læst gennem medier.
- `ebola-ke`: statssekretærens udmelding er lagt på X og er læst hos People Daily og Eastleigh Voice, ikke hos ministeriet. Sundhedsministeriet har ikke udsendt nyt om ebola gennem APO Group siden 7. oktober, og der er ikke fundet nye tal for kontakter eller karantæne.
- `ebola-drc`: ingen opgørelse nyere end 7. oktober. Sundhedsministeriets seneste situationsrapport på https://insp.cd er fortsat nummer 146, ECDC's ebolaside er senest opdateret 8. oktober kl. 16.25, og US CDC's side er opdateret 9. oktober med tallene pr. 7. oktober: 8.787 bekræftede tilfælde og 4.242 dødsfald i DR Congo.
- `ebola-nl`: intet nyt om patienten. RIVM's side er uændret siden 1. oktober.
- `maesling-bd`: DGHS havde ved kørslen ikke lagt pressemeddelelsen for 10. oktober ud. Seneste er 9. oktober. Ingen ændring.
- `dengue-asien`: Sri Lankas National Dengue Control Unit har ikke lagt et dagstal ud efter 6. oktober.
- `maesling-us`: US CDC er uændret med 4.080 tilfælde pr. 8. oktober. Pennsylvanias seneste opgørelse er fra fredag 9. oktober, og delstatens mæslingeside kunne ikke læses maskinelt.
- `polio`: GPEI's ugeside står fortsat pr. 7. oktober.
- `dengue-fl`: ugerapporten for uge 40 er ikke udkommet.
- `mpox-hk`: CHP har ikke udsendt nyt om mpox efter meddelelsen 10. oktober.
- `mpox`: WHO's situationsrapport nummer 70 er fortsat ikke udkommet. Seneste punkt i forløbet er 14. september, så kontrollen begynder at advare om en aktiv hændelse uden nyt fra 15. oktober.
- Hentning: hentningsværktøjet afviste i denne kørsel alle adresser, der ikke kom fra et søgeresultat. US CDC, som afviser direkte opslag med 403, kunne først læses, efter at en søgning begrænset til cdc.gov havde givet adressen. Eastleigh Voice og Channels Television afviste direkte opslag og blev læst med hentningsværktøjet. Ghana Health Service's side https://ghs.gov.gh gav et tomt svar ved direkte opslag og blev læst med hentningsværktøjet. Kenyas sundhedsministeriums egen side og Rospotrebnadzor er ikke forsøgt hentet i denne kørsel.

**Til gennemgang**
- `pest-irkutsk`: sygdomsnavn og smittestof er ændret af kørslen, se Ændret og Usikkert. Ret tilbage, hvis hændelsen fortsat skal hedde "Pest, lungeform mistænkt".
- `pest-irkutsk`: `naeste` siger, at hændelsen lukkes, hvis WHO får et svar, der udelukker pest. Rusland har svaret, at dødsfaldet ikke skyldtes pest, men WHO kan ikke selv bekræfte det. `naeste` rettes kun, når trinnet flytter sig, så teksten står.
- `pest-irkutsk`: punktet 7. oktober har omkring 5.000 negative prøver. WHO DON 620 skriver over 5.500. Ikke rettet. Det nye tal står i punktet 10. oktober og i `extra`.
- `pest-irkutsk`: forløbet daterer WHO's opfordring til Rusland til 8. oktober. Al Jazeera og PBS har onsdag 7. oktober. Ifølge DON 620 henvendte WHO sig 3., 5., 6. og 7. oktober og bad om yderligere oplysninger 7. og 8. oktober, så begge datoer har dækning. UKHSA's ugeoversigt skriver, at kvinden døde 1. oktober. ECDC uge 41 skriver natten mellem 1. og 2. oktober, og WHO DON 620 skriver 2. oktober, som forløbet.
- `gul-feber-gh`: punktet 8. oktober siger efter NaTHNaC, at en målrettet vaccinationskampagne er i gang. Ifølge sundhedsministeriets meddelelse 9. oktober forberedes den og ventes i oktober. Ikke rettet. `note` og `extra` følger meddelelsen.
- `maesling-bd`: punktet 8. oktober og talserien har 202.625 mistænkte tilfælde. DGHS' egen pressemeddelelse for 8. oktober har 201.625: https://dghs.gov.bd/pages/press-releases/6ac79bd5693754e6a6881711 The Business Standard skrev 2,02,625. Ikke rettet. Det rigtige tal står i punktet 9. oktober og i `extra`.
- `polio`: punktet 6. oktober siger, at Pakistan bekræfter sit sjette tilfælde. Ifølge nyhedsbureauet APP skete bekræftelsen mandag 5. oktober: https://www.app.com.pk/?p=1286643 Ikke rettet.
- `cyclospora-us`: punktet 5. oktober har 19.883 tilfælde som nationalt sæsontal. Ifølge US CDC er det tallet pr. 15. september for sæsonen 1. maj til 31. august, og siden opdateres ikke længere ugentligt: https://www.cdc.gov/cyclosporiasis/cases/index.html `extra` kalder kilden af lavere kvalitet, selv om tallet er CDC's eget. Ikke rettet.
- `anthrax-zm`: de 26 humane tilfælde gælder ifølge Times of Zambia pr. 28. september. Forløbet og talserien har 30. september, som er Lusaka Times' udgivelsesdato: https://times.co.zm/8000-animals-get-anthrax-vaccine/ Ikke rettet.
- `ebola-ke`: sundhedsministeriets pressemeddelelse hos APO Group skriver, at patienten døde 6. oktober. WHO DON 619 og forløbet har 5. oktober. Ikke rettet.
- `ebola-drc`: punktet 27. august siger, at WHO erklærede udbruddet i Uganda afsluttet den dag. ECDC's ebolaside skriver 25. august, mens ECDC uge 41 skriver 27. august i brødteksten og 25. august i resuméet. Ikke rettet.
- `h5n1-dk`: fundene i sæler stammer fra DK-VET 1. oktober, som ikke står blandt kilderne: https://dkvet.dk/nyheder/2026/hoejpatogen-fugleinfluenza/ Statens Serum Instituts side, der står som kilde, er senest redigeret 17. april og handler om andre pattedyr.
- `maesling-us`: kørslen 8. oktober rettede tallet for hele 2025 fra 2.255 til 2.289 efter US CDC, før reglen om gamle punkter blev ændret. Rettelsen står.
- `ebola-drc`: WHO, ECDC, UKHSA og sundhedsministeriet regner Sydkivu blandt de syv ramte provinser. Datasættet har ingen stedknude for Sydkivu, men en for Kinshasa.
- `ebola-drc`: `note` nævner ikke evakueringen til Storbritannien 21. juli, som ECDC's ebolaside har med.
- `ebola-ke`: `naeste` nævner 28 kontakter. Sundhedsministeriet har 57 pr. 7. oktober, og ministeren nævner 66 i karantæne 8. oktober. `naeste` rettes kun, når trinnet flytter sig, så teksten står.
- `ebola-ke`: forløbet har 3. oktober for både landrejsen til Kampala og ankomsten til Nairobi. WHO AFRO har 2. oktober for landrejsen.
- `OPDATERING.md`, To veje til en side: hentningsværktøjet tager i en kørsel uden tilsyn kun adresser, som en søgning har givet i samme kørsel. Adresser fra repoet eller gættede adresser afvises. For US CDC virker det at søge med begrænsning til cdc.gov og derefter hente den adresse, søgningen giver. Det bør stå i afsnittet.
- `OPDATERING.md`, Sådan hentes kilderne: veje, der virkede med direkte hentning i de seneste kørsler. DR Congos daglige situationsrapport ligger på https://insp.cd og udkommer en til to dage efter rapportdatoen. DGHS' mæslingetal står i pressemeddelelser på https://dghs.gov.bd/pages/press-releases og dengue på https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php Sri Lankas dagstal ligger som PDF på https://www.dengue.health.gov.lk og Floridas ugerapport som PDF på https://www.floridahealth.gov om torsdagen. Hongkongs pressemeddelelser ligger på https://www.info.gov.hk/gia/general/ med en side pr. dag. Kenyas sundhedsministeriums meddelelser hos APO Group står samlet på https://africa-newsroom.com/press/source/ministry-of-health-kenya
- Repoet har en gren, `udrulning-fra-repo`, ved siden af `main`. Kørslen har ikke rørt den.

## 10. oktober 2026

**Gennemgået:** ECDC CDTR uge 41, udkommet 9. oktober, WHO DON siden 9. oktober (ingen nye efter DON 619) og UKHSA's ugeoversigt over udbrud under overvågning, hvor uge 40 fra 8. oktober fortsat er den seneste. Enkeltkilder: DR Congos sundhedsministeriums daglige situationsrapport, ECDC's ebolaside og ECDC's ugedata for West Nile, dengue og Krim-Congo hæmoragisk feber, US CDC om ebola, mæslinger, mpox og Cyclospora, WHO's risikovurdering for kolera i Afrika, WHO AFRO, GPEI, Bangladeshs sundhedsmyndighed DGHS, Sri Lankas National Dengue Control Unit, Floridas sundhedsmyndighed, New Yorks guvernør, Pennsylvanias sundhedsmyndighed, Hongkongs sundhedsmyndighed CHP, Israels sundhedsministerium, RIVM, Statens Serum Institut, NaTHNaC, CIDRAP samt nyhedsmedier om Kenya, Ghana, Pennsylvania, Irkutsk, Zambia og Nigeria.

**Ændret**
- `ebola-drc`: tal opdateret til 8.787 bekræftede tilfælde og 4.242 dødsfald pr. 7. oktober efter sundhedsministeriets situationsrapport 146: https://insp.cd/wp-content/uploads/2026/10/SitRep_MVEBDB_146_07_10_2026.pdf US CDC har samme tal for DR Congo pr. 7. oktober. Dødelighed 48,3 procent, fortsat 64 af 167 sundhedszoner, og tallene pr. provins står nu i `extra`. Nyt punkt i forløbet og i talserien. I `src` er ECDC uge 40 erstattet af uge 41, og punktet 29. september har fået uge 40 som sin kilde.
- `ebola-ke`: nyt punkt 9. oktober. Sundhedsminister Aden Duale oplyser, at patienten i Wajir er testet negativ for ebola og positiv for malaria, Capital FM: https://capitalfm.africa/wajir-patient-tests-negative-for-ebola-positive-for-malaria-duale-says/ `cases` har fået kilde og dato: 1 bekræftet tilfælde og 1 dødsfald, US CDC pr. 7. oktober. Tallet er uændret.
- `kolera`: nyt punkt 8. oktober om WHO's risikovurdering for kolera i Afrika, som sætter den regionale risiko til høj: 160.799 tilfælde og 2.466 dødsfald i 19 lande fra 1. januar til 20. september, heraf DR Congo 48.759 og 1.416 og Nigeria 70.543 og 452. Kilde: https://www.who.int/publications/m/item/who-rapid-risk-assessment-cholera--african-region-v.1 `cases` viser nu begge opgørelser med kilde og dato, og `extra` forklarer forskellen.
- `pest-irkutsk`: nyt punkt 9. oktober. ECDC skriver i uge 41, at oplysningerne ikke rækker til at vurdere risikoen for befolkningen i EU. Ingen nye fakta om dødsårsagen.
- `wnv-eu`: 1.855 tilfælde og 208 områder i 18 lande, ECDC pr. 7. oktober. Bulgarien og Moldova er nye lande. Landetallene i `extra` er læst på ECDC's ugeside: https://wnv-weekly.ecdc.europa.eu/ Nyt punkt i forløbet og i talserien, ny stedknude for Bulgarien.
- `dengue-eu`: Italien 68 og Frankrig 6 tilfælde, ECDC pr. 7. oktober. Ny klynge i Rom. ECDC har slået klyngerne i Livorno og Firenze sammen, så Italien nu har seks klynger. Nyt punkt i forløbet og i talserien, ny stedknude for Rom.
- `chik-fr`: 146 lokale tilfælde i Frankrig og 1 i Italien, ECDC pr. 7. oktober. 20 klynger, heraf 18 aktive, og en ny i Bellefont-La Rauze i Lot. Nyt punkt i forløbet.
- `wnv-eu`, `dengue-eu` og `chik-fr`: ECDC uge 40 er erstattet af uge 41 i `src`, og punkterne 30. september har fået uge 40 som deres kilde.
- `maesling-il`: 3.823 tilfælde, 1.262 indlæggelser og 17 dødsfald pr. 2. september ifølge Israels sundhedsministerium, gengivet af ECDC i uge 41. Nyt punkt i forløbet og i talserien, `gap` rettet til. `live` står fortsat på `false`, se Usikkert.
- `sindbis-de`: nyt punkt 9. oktober. ECDC omtaler tilfældet i uge 41, kalder symptomatiske tilfælde ikke uventede og foretager sig ikke yderligere.
- `maesling-bd`: 202.893 mistænkte og 22.197 bekræftede tilfælde, 1.147 dødsfald, DGHS pr. 9. oktober: https://dghs.gov.bd/pages/press-releases/6ac91a1e734da992ba70ebd9 Nyt punkt i forløbet og i talserien. Punktet 8. oktober har fået sin kilde, The Business Standard, sat på.
- `dengue-asien`: Sri Lanka 101.744 tilfælde og 78 dødsfald pr. 6. oktober, National Dengue Control Unit: https://www.dengue.health.gov.lk/wp-content/uploads/2026/10/Daily-Update-2026.-10.-06.pdf Bangladesh 95.451 indlagte og 295 dødsfald pr. 9. oktober, DGHS' dashboard og The Business Standard: https://www.tbsnews.net/bangladesh/health/one-dies-1300-hospitalised-dengue-24-hours-1567591 To nye punkter i forløbet og et i talserien.
- `polio`: GPEI pr. 7. oktober. Seks nye tilfælde af vaccineafledt type 2 i DR Congo, i alt 64 i 2026, og fem nye af vaccineafledt type 1 i Sydsudan, i alt 15. Afghanistan uændret på 35. `cases`, `extra` og `gap` er skrevet om, så det fremgår, at GPEI har fem tilfælde i Pakistan, hvor landets polioprogram har seks.
- `maesling-us`: 4.080 bekræftede tilfælde i 47 jurisdiktioner, US CDC pr. 8. oktober. Pennsylvania 1.136 tilfælde, 219 indlagte og 5 dødsfald pr. 9. oktober, delstatens sundhedsmyndighed gengivet af WFMZ: https://www.wfmz.com/news/area/pennsylvania/doh-reports-over-1-100-total-measles-cases-across-41-counties-in-pennsylvania/article_3fbe233a-edf7-4c1b-afb6-0ce68827987a.html New Yorks guvernør erklærede katastrofetilstand 5. oktober: https://governor.ny.gov/news/governor-hochul-declares-state-disaster-emergency-response-ongoing-measles-outbreak Tre nye punkter i forløbet og et i talserien.
- `dengue-fl`: 296 lokalt erhvervede tilfælde i 8 counties pr. 3. oktober, Floridas sundhedsmyndigheds ugerapport uge 39: https://www.floridahealth.gov/wp-content/uploads/2026/10/fl-arbovirus-report-w39-2026.pdf Broward County er kommet til. Nyt punkt i forløbet og i talserien.
- `h5n1-us`: nyt punkt 8. oktober efter CIDRAP's gengivelse af USDA: seks nye fund på en uge, blandt andet i Indiana, og 550.000 fugle i 12 kommercielle og 9 baggårdsflokke de seneste 30 dage. Kilde: https://www.cidrap.umn.edu/avian-influenza-bird-flu/usda-notes-more-h5n1-avian-flu-poultry-farms Ny stedknude for Jay County i Indiana.

**Nye**
- `salmonella-eu`: Salmonella Strathcona i ti lande i EU og EØS, heriblandt Danmark. ECDC melder i uge 41 over 160 nye tilfælde i 2026 og omkring 100 mere, der afventer sekventering. Tidligere udbrudsundersøgelser har udpeget små tomater fra Sicilien som kilde. Trin `udbrud`. Kilde: https://www.ecdc.europa.eu/sites/default/files/documents/communicable-disease-threats-report-week-41-2026.pdf
- `gul-feber-gh`: gul feber i Upper West Region i Ghana. Tre laboratoriebekræftede tilfælde, alle døde, og sundhedsministeriet har erklæret udbrud. Trin `udbrud`. Kilder: NaTHNaC https://travelhealthpro.org.uk/outbreaks og Ghana News Agency https://gna.org.gh/2026/10/health-minister-confirms-three-yellow-fever-cases-in-upper-west/
- `mpox-hk`: mpox i Hongkong. Sundhedsmyndigheden CHP melder 10. oktober om en markant stigning: 30 tilfælde i år, heraf 23 lokale, og 21 siden august. Trin `smitte`. Kilde: https://www.info.gov.hk/gia/general/202610/10/P2026101000238.htm
- Set, men ikke taget med: Statens Serum Instituts udbrud af Salmonella Typhimurium ST19 med 33 syge i august, hvor siden senest er redigeret 15. september: https://www.ssi.dk/sygdomme-beredskab-og-forskning/sygdomsudbrud/2026_salmonella_typhimurium_st19 ECDC's månedsoversigt over mæslinger nævner desuden Guatemala med 34.134 tilfælde, Mexico, Canada, Bulgarien, Kosovo og Sverige. Ingen af delene er nye signaler siden forrige kørsel.

**Urørt**
- 20 hændelser uden nyt i kilderne.

**Usikkert**
- `maesling-il`: ECDC kalder udbruddet igangværende 9. oktober, men det nyeste tal er fra 2. september, altså over en måned gammelt. `live` er derfor ikke sat tilbage til `true`. Sundhedsministeriets egne sider på gov.il kunne ikke hentes ad nogen af de to veje. Tallet er læst hos ECDC.
- `gul-feber-gh`: sundhedsministeriets egen meddelelse er ikke fundet på ministeriets eller Ghana Health Service's sider. Tallene er læst to steder, hos NaTHNaC og hos det statslige nyhedsbureau GNA, og de er enige om tre bekræftede tilfælde, alle døde. NaTHNaC er mærket som sekundær kilde, fordi tjenesten gengiver ministeriet. GNA skriver 450 mistænkte tilfælde uden at sige, om det er regionen eller hele landet. Tallet står i `extra` med det forbehold i `gap`.
- `mpox-hk`: CHP oplyser ikke kladen. Hændelsen er derfor ikke koblet til `mpox`, som handler om klade Ib.
- `salmonella-eu`: ECDC oplyser ingen tal pr. land, og der er ikke fundet danske tal for 2026 hos Statens Serum Institut. Hændelsen er placeret i Italien, fordi flere af de syge har boet eller rejst dér, og har stedknuder for alle ti lande. Trinnet er sat til `udbrud` og ikke `spredning`, fordi smitten sker gennem fødevarer.
- `ebola-drc`: ingen opgørelse nyere end 7. oktober. ECDC's ebolaside er senest opdateret 8. oktober kl. 16.25 og har tallene pr. 6. oktober.
- `ebola-ke`: Wajir-resultatet er kun læst i medier. Sundhedsministeriet har ikke udsendt nyt gennem APO Group siden 7. oktober, og ministeriets egen side kunne ikke hentes ad nogen af de to veje. The Star skriver 9. oktober fortsat 66 i karantæne. Nation kunne heller ikke hentes.
- `ebola-nl`: intet nyt om patienten. RIVM's side er senest opdateret 1. oktober.
- `maesling-us`: Pennsylvanias pressemeddelelse fra 9. oktober er ikke fundet på pa.gov. Tallene er læst hos WFMZ, som gengiver den, og Reuters og CIDRAP har de samme tal. US CDC's side kunne kun læses med hentningsværktøjet, ikke direkte. Reuters og CIDRAP er uenige om ugens stigning, 193 eller 194, så den er ikke skrevet.
- `maesling-bd`: ECDC uge 41 skriver 1.040 dødsfald for Bangladesh. Det er kun dødsfaldene blandt mistænkte tilfælde pr. 8. oktober. DGHS' samlede tal er brugt.
- `kolera`: WHO's tal for Afrika og ECDC's globale tal er to forskellige serier med hver sin dato. WHO har flere dødsfald i Afrika alene, end ECDC har globalt. Begge står i `cases` med kilde og dato.
- `polio`: tallene for Nigeria, Tchad og Somalia er fra 30. september, fordi GPEI's ugeside kun nævner lande med nye fund, og GPEI's tælletabeller ikke kunne læses.
- `dengue-fl`: ugerapporten nævner ikke dødsfald. Det ene dødsfald står med sin egen dato fra forløbet.
- `h5n1-us`: tallet for de seneste 30 dage gælder hele USA og er et rullende vindue. Talserien for Midtvesten er ikke ført videre.
- `pest-irkutsk`: intet nyt om patogen eller dødsårsag. Rospotrebnadzors sider kunne ikke hentes ad nogen af de to veje.
- `mpox`: WHO's situationsrapport nummer 70 er fortsat ikke udkommet. `mpox-mo`: US CDC's sider er opdateret 5. oktober med uændret tekst.
- `anthrax-zm`, `difteri-ng`, `cchf-ir`, `mers-sa`, `h5n1-kh`, `sfts-th`, `salmonella-dk` og `h5n1-dk`: søgt, intet nyt fundet.
- Sider, der ikke kunne hentes ad nogen af de to veje: Kenyas sundhedsministerium, Nation, Rospotrebnadzor, gov.il, Zambias sundhedsministerium, ZNBC, Filippinernes sundhedsministerium, Dhaka Tribune, Khmer Times og NU.nl.

**Til gennemgang**
- `maesling-bd`: punktet 8. oktober og talserien har 202.625 mistænkte tilfælde. DGHS' egen pressemeddelelse for 8. oktober har 201.625: https://dghs.gov.bd/pages/press-releases/6ac79bd5693754e6a6881711 The Business Standard skrev 2,02,625. Ikke rettet. Det rigtige tal står i det nye punkt 9. oktober og i `extra`.
- `polio`: punktet 6. oktober siger, at Pakistan bekræfter sit sjette tilfælde. Ifølge nyhedsbureauet APP skete bekræftelsen mandag 5. oktober: https://www.app.com.pk/?p=1286643 Ikke rettet.
- `cyclospora-us`: punktet 5. oktober har 19.883 tilfælde som nationalt sæsontal. Ifølge US CDC er det tallet pr. 15. september for sæsonen 1. maj til 31. august, og siden opdateres ikke længere ugentligt: https://www.cdc.gov/cyclosporiasis/cases/index.html `extra` kalder kilden af lavere kvalitet, selv om tallet er CDC's eget. Ikke rettet.
- `anthrax-zm`: de 26 humane tilfælde gælder ifølge Times of Zambia pr. 28. september. Forløbet og talserien har 30. september, som er Lusaka Times' udgivelsesdato: https://times.co.zm/8000-animals-get-anthrax-vaccine/ Ikke rettet.
- `ebola-ke`: sundhedsministeriets pressemeddelelse hos APO Group skriver, at patienten døde 6. oktober. WHO DON 619 og forløbet har 5. oktober. Ikke rettet.
- `ebola-drc`: punktet 27. august siger, at WHO erklærede udbruddet i Uganda afsluttet den dag. ECDC's ebolaside skriver 25. august, mens ECDC uge 41 skriver 27. august i brødteksten og 25. august i resuméet. Ikke rettet.
- `h5n1-dk`: fundene i sæler stammer fra DK-VET 1. oktober, som ikke står blandt kilderne: https://dkvet.dk/nyheder/2026/hoejpatogen-fugleinfluenza/ Statens Serum Instituts side, der står som kilde, er senest redigeret 17. april og handler om andre pattedyr.
- `maesling-us`: kørslen 8. oktober rettede tallet for hele 2025 fra 2.255 til 2.289 efter US CDC, før reglen om gamle punkter blev ændret. Rettelsen står.
- `ebola-drc`: WHO, ECDC, UKHSA og sundhedsministeriet regner Sydkivu blandt de syv ramte provinser. Datasættet har ingen stedknude for Sydkivu, men en for Kinshasa.
- `ebola-drc`: `note` nævner ikke evakueringen til Storbritannien 21. juli, som ECDC's ebolaside har med.
- `ebola-ke`: `naeste` nævner 28 kontakter. Sundhedsministeriet har 57 pr. 7. oktober, og ministeren nævner 66 i karantæne 8. oktober. `naeste` rettes kun, når trinnet flytter sig, så teksten står.
- `ebola-ke`: forløbet har 3. oktober for både landrejsen til Kampala og ankomsten til Nairobi. WHO AFRO har 2. oktober for landrejsen.
- `pest-irkutsk`: forløbet daterer WHO's opfordring til Rusland til 8. oktober. Al Jazeera og PBS har onsdag 7. oktober. UKHSA's ugeoversigt skriver, at kvinden døde 1. oktober. ECDC uge 41 skriver natten mellem 1. og 2. oktober, som forløbet.
- `OPDATERING.md`, Sådan hentes kilderne: nye veje, der virkede med direkte hentning i denne kørsel. DR Congos daglige situationsrapport ligger på https://insp.cd og udkommer en til to dage efter rapportdatoen. DGHS' mæslingetal står i pressemeddelelser på https://dghs.gov.bd/pages/press-releases og dengue på https://dashboard.dghs.gov.bd/pages/heoc_dengue_v1.php Sri Lankas dagstal ligger som PDF på https://www.dengue.health.gov.lk og Floridas ugerapport som PDF på https://www.floridahealth.gov om torsdagen. Hongkongs pressemeddelelser ligger på https://www.info.gov.hk/gia/general/ med en side pr. dag.
- `OPDATERING.md`, To veje til en side: hentningsværktøjet afviste i denne kørsel mange adresser, der ikke kom fra et søgeresultat. Direkte hentning var derfor hovedvejen, og US CDC og New Yorks guvernør var de eneste, der kun kunne læses med hentningsværktøjet.
- Repoet har en gren, `udrulning-fra-repo`, ved siden af `main`. Kørslen har ikke rørt den.

## 9. oktober 2026

**Regler ændret.** Ingen gennemgang af kilder og ingen ændrede tal i denne post. Ejeren har godkendt morgenkørslens to forslag til `OPDATERING.md`, og de er ført ind.

- UKHSA's ugeoversigt over udbrud under overvågning er nu den tredje samlede kilde sammen med ECDC's ugerapport og WHO DON. Det var den, der havde Sindbis-tilfældet i Tyskland.
- Afviser hentningsværktøjet en side, skal den forsøges hentet direkte, før kilden opgives eller erstattes af et medie. Det var før et råd og er nu et krav.
- Robert Koch Instituts Epidemiologisches Bulletin og APO Group som vej til Kenyas sundhedsministeriums pressemeddelelser står nu i afsnittet Sådan hentes kilderne.
- Den daglige kørsel starter fremover kl. 5.20 dansk tid, så siden er opdateret inden kl. 6.

**Til gennemgang**
- `maesling-us`: kørslen 8. oktober rettede tallet for hele 2025 fra 2.255 til 2.289 efter US CDC, før reglen om gamle punkter blev ændret. Rettelsen står.
- `ebola-drc`: WHO, ECDC og UKHSA regner Sydkivu blandt de syv ramte provinser. Datasættet har ingen stedknude for Sydkivu, men en for Kinshasa.
- `ebola-drc`: `note` nævner ikke evakueringen til Storbritannien 21. juli, som ECDC's ebolaside har med.
- `ebola-ke`: `naeste` nævner 28 kontakter. Sundhedsministeriet har 57 pr. 7. oktober, og ministeren nævner 66 i karantæne 8. oktober. `naeste` rettes kun, når trinnet flytter sig, så teksten står.
- `ebola-ke`: forløbet har 3. oktober for både landrejsen til Kampala og ankomsten til Nairobi. WHO AFRO har 2. oktober for landrejsen.
- `pest-irkutsk`: forløbet daterer WHO's opfordring til Rusland til 8. oktober. Al Jazeera og PBS har onsdag 7. oktober. UKHSA's ugeoversigt skriver desuden, at kvinden døde 1. oktober, hvor forløbet har natten til 2. oktober.

## 9. oktober 2026

**Gennemgået:** ECDC CDTR uge 40 (seneste udgave, uge 41 var ikke udkommet, da kørslen gik i gang kl. 5.45), WHO DON siden 8. oktober (ingen nye efter DON 619) og UKHSA's ugeoversigt over udbrud under overvågning, uge 40, opdateret 8. oktober. Enkeltkilder: ECDC's ebolaside og ECDC's ugedata for West Nile, dengue og Krim-Congo hæmoragisk feber, US CDC om ebola, mæslinger og mpox, GPEI, RIVM, Statens Serum Institut, Robert Koch Institut, WHO AFRO, PAHO og NaTHNaC samt nyhedsmedier om Kenya, Irkutsk, Israel, Bangladesh, Florida, Pennsylvania, Nigeria og Zambia.

**Ændret**
- `ebola-ke`: to nye punkter i forløbet om kontaktopsporingen. 7. oktober: sundhedsministeriet oplyser 57 identificerede kontakter, heraf ti i karantæne på National Police Service Hospital i Nairobi. Kilden er ministeriets pressemeddelelse, gengivet af APO Group: https://www.africa-newsroom.com/press/kenya-strengthens-ebola-preparedness-and-contact-tracing?lang=en 8. oktober: sundhedsminister Aden Duale oplyser, at 66 formodede kontakter er i karantæne, Citizen Digital: https://citizen.digital/article/health-cabinet-secretary-aden-duale-has-said-that-66-people-suspected-to-have-come-into-contact-with-n391689 `extra` er skrevet om, så de tre opgørelser står med kilde og dato, og WHO AFRO's 28 kontakter pr. 6. oktober er beholdt. `gap` er tilføjet, fordi det samlede antal kontakter er uklart. Begge kilder er tilføjet i `src`. Antallet af tilfælde er uændret: 1 bekræftet og 1 dødsfald.
- `maesling-il`: `live` er sat til `false`. Kontrollen advarede om, at hændelsen stod som aktiv uden nyt punkt i 191 dage. Søgninger på engelsk og hebraisk fandt ingen officielle tal efter 31. marts 2026 og ingen udmeldinger fra det israelske sundhedsministerium den seneste måned. Udbruddet er ikke erklæret afsluttet, og det står fortsat i `note` og `gap`. Ingen andre felter er ændret.

**Nye**
- `sindbis-de`: det første påviste symptomatiske, lokalt erhvervede tilfælde af Sindbis-virus hos et menneske i Tyskland. En 60-årig mand i Baden-Württemberg med symptomdebut 12. juli, laboratoriebekræftet i september og offentliggjort af Robert Koch Institut 1. oktober i Epidemiologisches Bulletin 40/2026: https://www.rki.de/DE/Aktuelles/Publikationen/Epidemiologisches-Bulletin/2026/40_26.pdf?__blob=publicationFile&v=2 UKHSA tog tilfældet med som nyt signal 8. oktober: https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026/outbreaks-under-monitoring-week-40-week-ending-4-october-2026 Trin `udbrud`, ikke markeret som aktiv, da der er tale om ét tilfælde fra juli.

**Urørt**
- 32 hændelser uden nyt i kilderne.

**Usikkert**
- `ebola-ke`: tallene for kontakter hænger ikke sammen. Citizen Digital gengiver ministeren 8. oktober med både 57 identificerede kontakter og 66, der er gjort rede for og i karantæne. Nation skriver også 66 i karantæne i sin overskrift, men artiklen kunne ikke hentes. Sundhedsministeriets egen side kunne ikke hentes, så pressemeddelelsen fra 7. oktober er læst hos APO Group, der udsender den på ministeriets vegne, og kilden er mærket som medie. Begge tal står i forløbet med hver sin kilde, og uklarheden står i `gap`.
- `maesling-il`: at kilderne er tavse, bygger på søgninger. En artikel i JAMA Health Forum om udbruddets alvor og de to artikler i CDC's tidsskrift EID kunne ikke hentes i denne kørsel, så deres datoer er ikke kontrolleret. Findes der nyere officielle tal, bør `live` sættes tilbage.
- `sindbis-de`: bopælen er ikke offentliggjort nærmere end et bydistrikt i Baden-Württemberg, så hændelsen er placeret midt i delstaten. Laboratoriebekræftelsen er kun dateret til september. Første punkt i forløbet har trinnet `mistanke`, fordi diagnosen ikke var stillet ved symptomdebut.
- `ebola-drc`: ingen opgørelse nyere end 6. oktober. ECDC's ebolaside, senest opdateret 8. oktober kl. 16.25, har fortsat 8.728 bekræftede og 4.205 døde. US CDC's side, opdateret 8. oktober, viser nu de samme tal pr. 6. oktober. `extra` nævner fortsat US CDC's tal pr. 5. oktober. UKHSA's ugeoversigt har 8.603 og 4.148 pr. 4. oktober, altså ældre. Ingen ændring.
- `pest-irkutsk`: intet nyt. Ingen dødsårsag og intet patogen er navngivet, og der er ikke fundet meldinger om, at Rusland har svaret WHO. Ingen ændring.
- `maesling-us`: US CDC står fortsat på 3.887 bekræftede tilfælde pr. 1. oktober, opdateret 2. oktober. Pennsylvania har ikke opgjort noget nyere end 7. oktober. Ingen ændring.
- `dengue-asien` og `maesling-bd`: ingen DGHS-tal nyere end 8. oktober var ude, da kørslen gik. Ingen ændring.
- `dengue-fl`: Fox 13 skrev 7. oktober, at delstatens ugeopgørelse for 27. september til 3. oktober var ventet samme dag. Ingen nye tal er fundet, og medierne skriver fortsat 252. Ingen ændring.
- `polio`: GPEI's side står fortsat pr. 30. september. Ingen ændring.
- `wnv-eu`, `dengue-eu`, `chik-fr` og `cchf-es`: ECDC's ugedata er uændrede siden uge 40. Afventer CDTR uge 41, som ventes senere i dag.
- `mpox`: WHO's situationsrapport nummer 70 er fortsat ikke fundet. `mpox-mo`: US CDC's side er opdateret 5. oktober med uændret tekst.
- `h5n1-us`: en CIDRAP-artikel om tre kalkunfarme i Minnesota bar ingen dato, og dens tal passer ikke med datasættets periode. Ikke brugt.

**Til gennemgang**
- `maesling-us`: kørslen 8. oktober rettede tallet for hele 2025 fra 2.255 til 2.289 efter US CDC, før reglen om gamle punkter blev ændret. Rettelsen står.
- `ebola-drc`: WHO, ECDC og UKHSA regner Sydkivu blandt de syv ramte provinser. Datasættet har ingen stedknude for Sydkivu, men en for Kinshasa.
- `ebola-drc`: `note` nævner ikke evakueringen til Storbritannien 21. juli, som ECDC's ebolaside har med.
- `ebola-ke`: `naeste` nævner 28 kontakter. Sundhedsministeriet har 57 pr. 7. oktober, og ministeren nævner 66 i karantæne 8. oktober. `naeste` rettes kun, når trinnet flytter sig, så teksten står.
- `ebola-ke`: forløbet har 3. oktober for både landrejsen til Kampala og ankomsten til Nairobi. WHO AFRO har 2. oktober for landrejsen.
- `pest-irkutsk`: forløbet daterer WHO's opfordring til Rusland til 8. oktober. Al Jazeera og PBS har onsdag 7. oktober. UKHSA's ugeoversigt skriver desuden, at kvinden døde 1. oktober, hvor forløbet har natten til 2. oktober.
- `OPDATERING.md`, Sådan hentes kilderne: UKHSA's ugeoversigt på https://www.gov.uk/government/publications/outbreaks-under-monitoring-in-2026 opdateres om torsdagen og kan hentes direkte. Den havde Sindbis-tilfældet i Tyskland, som hverken ECDC uge 40 eller WHO DON nævner, og kunne stå som tredje samlede kilde. Robert Koch Instituts Epidemiologisches Bulletin kan også hentes direkte.
- `OPDATERING.md`, To veje til en side: i denne kørsel er sider, som hentningsværktøjet afviste, ikke forsøgt hentet direkte. Det gjaldt Kenyas sundhedsministerium, CDC's tidsskrift EID, JAMA, Science, Nation, Daily Star og CIDRAP's nyhedsoversigt. Kenyas sundhedsministeriums pressemeddelelser kan læses hos APO Group på https://www.africa-newsroom.com

## 8. oktober 2026

**Regler og side ændret.** Ingen gennemgang af kilder og ingen ændrede tal i denne post.

- Hvert nyt punkt i et forløb bærer nu sin egen kilde, som vises under punktet på siden. Otte punkter har fået kilden sat på: de seks fra aftenens opdatering samt punkterne 23. september og 5. oktober i `ebola-drc`, som bygger på WHO DON 618 og US CDC.
- Automatiske kørsler retter ikke længere i gamle punkter. Det, kun ejeren må rette, står fremover under Til gennemgang.
- Overskriftslinjen advarer selv, hvis der går mere end to dage uden en gennemgang.
- Denne log er nu offentlig på https://globus.nicco.dk/log, og siden linker til den fra foden.
- Kontrollen afviser nye punkter uden kilde. Den advarer om tal uden opgørelsesdato, som 28 hændelser har, om `maesling-il`, der står som aktiv uden nyt siden 31. marts, og om kildeadresser, der ikke svarer.

**Til gennemgang**
- `maesling-us`: kørslen tidligere i aften rettede tallet for hele 2025 fra 2.255 til 2.289 efter US CDC, før reglen om gamle punkter blev ændret. Rettelsen står.
- `ebola-drc`: WHO og ECDC regner Sydkivu blandt de syv ramte provinser. Datasættet har ingen stedknude for Sydkivu, men en for Kinshasa.
- `ebola-drc`: `note` nævner ikke evakueringen til Storbritannien 21. juli, som ECDC's ebolaside har med.
- `ebola-ke`: `naeste` nævner 28 kontakter. Kenyanske medier gengiver ministeren med 57 i alt, heraf 10 i karantæne.
- `ebola-ke`: forløbet har 3. oktober for både landrejsen til Kampala og ankomsten til Nairobi. WHO AFRO har 2. oktober for landrejsen.
- `pest-irkutsk`: forløbet daterer WHO's opfordring til Rusland til 8. oktober. Al Jazeera og PBS har onsdag 7. oktober.

## 8. oktober 2026

**Gennemgået:** ECDC CDTR uge 40 (seneste udgave, uge 41 er ikke udkommet), WHO DON siden 8. oktober (DON 619). Enkeltkilder: ECDC's ebolaside, US CDC om ebola og mæslinger, WHO AFRO, RIVM, GPEI, ECDC's West Nile ugeside, ECDC om Irkutsk, Statens Serum Institut, Pennsylvanias sundhedsmyndighed, UKHSA, NaTHNaC, CIDRAP, Africa CDC og PAHO samt nyhedsmedier om Kenya, Irkutsk, Bangladesh og Florida. Første automatiske kørsel. `DATA_DATO` stod allerede på 8. oktober og er uændret.

**Ændret**
- `ebola-drc`: tal opdateret til 8.728 bekræftede og 4.205 døde, WHO DON 619 pr. 6. oktober. ECDC's ebolaside har samme tal. 64 sundhedszoner mod 63 før, dødelighed 48,2 procent. Nyt punkt i forløbet om Alimbongo i Nordkivu og nyt punkt i talserien. US CDC's tal pr. 5. oktober er flyttet til `extra`. I `src` er WHO DON 618 erstattet af DON 619, som reglen om samme rapportserie siger. Punktet 23. september bygger fortsat på DON 618: https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON618
- `ebola-ke`: to nye punkter i forløbet 8. oktober. Et mistænkt tilfælde i Wajir testede foreløbigt negativt, The Standard med amtets guvernør som kilde. WHO DON 619 omtaler tilfældet: formodet smitte under behandling for anden sygdom, sikker begravelse, fortsat kontaktopsporing og risikovurdering for Kenya på vej. Begge kilder tilføjet.
- `ebola-nl`: nyt punkt i forløbet 8. oktober. WHO DON 619 oplyser, at patienten fortsat er i behandling, og at tilfældet ikke tælles som lokalt. Kilden tilføjet.
- `maesling-us`: Pennsylvania opdateret til 1.078 tilfælde i 41 counties, 207 indlagte og 5 dødsfald, delstatens sundhedsmyndighed pr. 7. oktober. Nyt punkt i forløbet, kilden tilføjet.
- `maesling-us`: gammelt punkt rettet. Tallet for hele 2025 er ændret fra 2.255 til 2.289 i forløbets første punkt og i `extra`, fordi US CDC's side nu skriver 2.289 for hele 2025 og oplyser, at tallene er foreløbige og kan ændres. Kilden har altså rettet sig selv.
- `dengue-asien`: Bangladesh opdateret til 94.151 indlagte og 294 døde, DGHS pr. 8. oktober via The Business Standard. Nyt punkt i forløbet, kilden tilføjet. Daily Star er beholdt som kilde til de tidligere tal.

**Nye**
- Ingen. WHO har ikke meldt nye hændelser siden forrige kørsel, og ECDC har ikke udgivet en ny ugerapport. UKHSA's indlæg 8. oktober om covid-varianter beskriver en almindelig sæsonstigning med en kendt variant og er ikke taget med.

**Urørt**
- 29 hændelser uden nyt i kilderne.

**Usikkert**
- `ebola-ke`: antallet af kontakter er ikke ændret. WHO AFRO skrev 28 kontakter plus 23 passagerer og 4 besætningsmedlemmer 6. oktober. Kenyanske medier gengiver sundhedsministeren med 27 kontakter (Capital FM 7. oktober) og 57 kontakter i alt, heraf 10 i karantæne (Eastleigh Voice 8. oktober). Sundhedsministeriets egen side kunne ikke hentes, og det er uklart, om 57 er en ny optælling eller summen af de tre grupper. `naeste` nævner fortsat 28 kontakter.
- `ebola-ke`: WHO AFRO daterer landrejsen til Kampala til 2. oktober og ankomsten til Nairobi til 3. oktober. Forløbet og stedknuden for Kampala har 3. oktober for begge. Ikke rettet.
- `ebola-drc`: WHO og ECDC regner Sydkivu blandt de syv ramte provinser, ECDC med 3 tilfælde. Datasættet har ingen stedknude for Sydkivu, men en for Kinshasa. Kilderne oplyser ikke, hvornår Sydkivu kom til, så ingen knude er tilføjet.
- `ebola-drc`: ECDC's ebolaside nævner også en evakuering til Storbritannien 21. juli. `note` nævner Uganda, Tyskland, Frankrig, Nederlandene og Kenya. Ikke rettet.
- `ebola-drc`: DON 619 skriver både 379 og 372 dødsfald siden forrige DON. Ingen af de to tal er brugt.
- `maesling-us`: US CDC's seneste landstal er 3.887 bekræftede tilfælde pr. 1. oktober i 47 jurisdiktioner, opdateret 2. oktober. Datasættets "over 3.800" pr. 5. oktober kommer fra medier og er ladt stå, fordi CDC ikke har opgjort noget nyere. CDC's side kunne kun læses gennem hentningsværktøjet, ikke direkte, og tallet 2.289 er læst tre gange ad den vej.
- `pest-irkutsk`: intet nyt. WHO har ikke fået svar fra Rusland. Al Jazeera og PBS daterer WHO's opfordring til onsdag 7. oktober, mens forløbet har 8. oktober. Ikke rettet.
- `dengue-fl`: ingen ugeopgørelse efter uge 38 pr. 26. september er fundet. Ingen ændring.
- `polio`: GPEI's side står fortsat pr. 30. september. Ingen ændring.
- `wnv-eu`, `dengue-eu`, `chik-fr`: afventer ECDC CDTR uge 41.
- `mpox`: WHO's situationsrapport nummer 70 er fortsat ikke fundet.

## 8. oktober 2026

**Udgangspunkt.** Datasættet er sammenstillet manuelt: 34 hændelser med 219 daterede forløbspunkter og 115 stedknuder. Ingen automatisk kørsel har rørt det endnu.
