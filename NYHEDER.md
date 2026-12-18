# Nyheder

Hvad der er lavet i hver version. Afsnittet for en version bliver automatisk til beskrivelsen
af udgivelsen i `palletodap/zs-exe`. Skriv et nyt afsnit øverst, hver gang versionsnummeret hæves.

## 0.51.7

Serverne skal ikke opdateres (stadig protokol 43); spillet opdaterer sig selv.

- Kirketårnets tag går ikke længere ud gennem de hvide kamtakkede gavle: trinene dækker nu
  tagets ende helt (med tagets tykkelse), det nederste trin går ud til murens yderside, og det
  øverste skjuler rygningen. Den hvide streg over tagfoden på tårnets langsider er også væk.

## 0.51.6

**Serverne skal opdateres** (stadig protokol 43; kirkevinduernes kollision er ændret). Spillet
opdaterer sig selv.

- Kirken:
  - Rigtige rundbuede vinduer i skib og kor: hullet går nu op i buen, og muren
    rundt om buen har samme kollision, som den ser ud. Før sad der en sort, hel cirkel midt
    over vinduets overkant, som dækkede den øverste del af det åbne vindue.
  - Ingen røde streger i tårnets hvide kamtakker: teglafdækningen lå hen over hele trinet og stak
    3 cm ud af næste trins sider. Nu ligger den kun på trinenes frie top.
  - Glat hvid kalk på murene i stedet for den plettede puds, der på afstand lignede snavset beton.

## 0.51.5

Serverne skal ikke opdateres (stadig protokol 43); spillet opdaterer sig selv.

- Skyggekanterne står stille: lyset fulgte solen hvert eneste billede, og selv den mindste
  drejning lagde alle skyggekanter om, så de flimrede ("kogte") langs kanten. Nu følger skyggerne
  solen i små trin (ca. hvert sekund, under 1 cm ad gangen tæt på).

## 0.51.4

Serverne skal ikke opdateres (stadig protokol 43); spillet opdaterer sig selv.

- Billigere skygger fra gadelygter og hække, uden at de ser anderledes ud:
  - Lygterne kaster skygge med en forenklet udgave (512 i stedet for 1248 trekanter; under 3 cm
    forskel), samlet i mindre felter, så de nære skyggekort kun får de nærmeste lygter med.
  - Hækkenes blade kaster skygge fra mindre felter (64 m i stedet for 256 m).
  - Skyggekasterne inden for 150 m i byen: 2,5 mio. -> 1,85 mio. trekanter. Udsigten over byen
    koster nu i alt ca. 14 % færre trekanter end før 0.51.2.

## 0.51.3

Serverne skal ikke opdateres (stadig protokol 43); spillet opdaterer sig selv.

- Hurtigere nætter: månelyset er svagt, og dets skygger er bløde, så om natten bruger
  skyggerne 2 afstandstrin i stedet for 4 (samme skyggeafstand, intet forsvinder). Udsigten over
  byen om natten koster ca. 9 % færre tegnekald og 20 % færre trekanter.
- Pænere måne: skiven har nu mørkere "have", fint kraterkorn og en let mørkere rand, og den har
  et blødt, blåligt skær omkring sig.
- Solen har et svagt, varmt skær omkring sig om dagen, og selve skiven lyser lidt kraftigere.

## 0.51.2

Serverne skal ikke opdateres (stadig protokol 43); spillet opdaterer sig selv.

- Hurtigere skygger i byerne: byens faste dele (mure, hegn, vrag, skure osv.) kastede før skygge
  med én flade pr. materiale – omkring 190 ekstra tegnekald i hvert af solens skyggekort, når man
  står i byen. Nu kaster de skygge med én samlet flade pr. felt. Skyggerne ser ens ud, men
  udsigten over byen koster ca. 12 % færre tegnekald.

## 0.51.1

Serverne skal ikke opdateres (stadig protokol 43); spillet opdaterer sig selv.

- Færre fps-fald ved solopgang og solnedgang: sollyset (og månelyset) holdes nu mindst ca. 27°
  over horisonten i stedet for 11°. Med lyset så lavt skulle skyggerne af alt helt ude mod
  horisonten tegnes, og det kostede op mod 800 tegnekald og 2-3 ms mere pr. billede end midt på
  dagen. Skyggerne om morgenen og aftenen er lidt kortere end før

## 0.51.0

**Serverne skal opdateres** (protokol 43), fordi skaden regnes på en ny måde på serveren. Opdatér
serverne fra adminpanelet eller med `zs-opdater`; spillet opdaterer sig selv derefter.

- Skaden følger nu kuglens fart: en kugle, der har mistet fart til luftmodstanden, gør mindre
  skade og falder samtidig mere. Skadefald og kuglefald kommer altså af det samme. Før var
  skadefaldet en fast kurve for sig
- Alle kugler flyver højst 1000 m, ens for alle våben. Før stoppede M4 og automatriflen midt i
  luften ved 200 m (og den lyddæmpede snigskytteriffel ved 400 m)
- Alle skydevåben er indskudt på 0 m: løbet peger lige ud ad sigtet, så kuglen aldrig går over
  sigtet. Tæt på rammer man, hvor man sigter (hovedet for at ramme hovedet), og jo længere væk,
  jo mere skal man holde over. Før var M4 og automatriflen indskudt på 100 m, så kuglen lå
  over sigtet de første 100 m
- Skade pr. skud (krop/hoved) på 25 / 100 / 200 / 400 m:
  - Pistol: 18/36, 7/14, 2/4, –
  - Lyddæmpet pistol: 14/28, 5/10, 1/2, –
  - M4 semi: 24/48, 20/40, 16/32, 9/18
  - Automatriffel: 19/38, 13/26, 8/16, 3/6
  - Snigskytteriffel: 89/222, 87/218, 84/210, 79/198
  - Lyddæmpet snigskytteriffel: 59/130, 56/123, 53/117, 47/103
- M4 holder nu sin skade bedst af riflerne; automatriflen vinder tæt på med sin skudtakt
- Pistolerne gør mere skade på 25-50 m end før (før 7 skade allerede ved 50 m)
- Et hovedskud dræber en almindelig zombie med det samme, så længe kuglen har mindst halvdelen
  af sin energi: pistolen ca. 60 m, automatriflen ca. 130 m, M4 ca. 270 m, snigskytterifferne
  hele vejen ud
- Med kikkertvåben fremme ser man stadig zombier ud til 600 m

## 0.50.11

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Med kikkert skifter træer og læhegn til deres forenklede udgave tilsvarende længere ude (op
  til 3 gange, dvs. 390 m), ligesom husene. Før skete skiftet altid 130 m ude, og i kikkerten
  så træerne midt i overgangen halvt gennemsigtige og prikkede ud (også deres skygge)
- Skraldeposer, spande og andre småting foran husene forsvinder ikke længere på afstand uden
  kikkert (før væk ca. 76 m ude). De står med huset og er med i husets forenklede udgave
- Fejlsøgningens kuglebane (F9) har ikke længere et knæk de første meter: stregen startede
  6 cm under øjet og hoppede op til banen ca. 7 m ude. Selve kuglerne er uændrede

## 0.50.10

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Det væltede træ på vejen forsvinder ikke længere på afstand (før toner det ud fra ca. 130 m
  og var helt væk 160 m ude)
- Småting ved de store bygninger (fx kirkens rosetvindue) ses så langt, de kan ses (før væk
  ca. 125 m ude)
- Husenes forenklede udgave har nu vinduer: ruderne blev før lagt ind i muren, så husene stod
  glatte på afstand, og vinduerne "dukkede op", når man zoomede ind. Skraldespande og
  postkasser foran husene er også med (før væk, når den forenklede udgave tog over)
- Om natten får gadelygternes skær på afstand overfladens egen farve (asfalt, græs, mure,
  blade) i stedet for samme lysegrå over det hele

## 0.50.9

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Buskene i krattet, på engene og ved vandet ses nu hele vejen ud (før væk 90-180 m ude
  efter "Natur på afstand"). Langt ude er de simple billeder, der står samme sted som buskene

## 0.50.8

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Byerne på afstand: containere, lastbiler, stationen, kiosker, læskure, bænke, sandsække og
  det andet, der står ude i byen, ses nu også, når byen skifter til sin forenklede udgave
  (før forsvandt det hele ca. 180-400 m ude). Langt ude er de simple kasser i tingens farve
- Det, man kan gemme sig bag ved de store bygninger (fx bilen under halvtaget og tønderne ved
  brandstationen og tankstationen), forsvinder ikke længere ca. 195 m ude
- Havens buske og de store modeller ved husene er med i husenes forenklede udgave (før væk
  195 m ude)

## 0.50.7

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Ny regel for hele kortet: alt, der kan ses, bliver tegnet. Langt ude må det godt være
  simplere, men det forsvinder ikke (kun bag huse og lignende må det mangle)
- Skovene ses hele vejen ud til horisonten (1,5 km): før stoppede træerne 660-1000 m ude, så
  bakkerne langt væk stod nøgne. Uden for den nære rækkevidde tegnes træer og læhegn nu som
  simple billeder, der toner blødt over
- De store sten ses hele vejen (før væk 900 m ude)
- Vejskiltenes plader ses lige så langt som stolperne (700 m, før 340 m), og jernbanens
  sveller lige så langt som skinnerne (før 240 m)
- Tønder, el-skabe, generatorer og andre mellemstore ting, man kan gemme sig bag, ses så
  langt, de kan ses (før væk 110 m ude)

## 0.50.6

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Det, man kan gemme sig bag, forsvinder ikke længere på afstand: de væltede træstammer i
  skoven og på vejene ses nu lige så langt som træerne (før væk 260 m ude), lygtepælene ud
  til 1 km (før 420 m) og småting langs vejene ud til 700 m (før 380 m)

## 0.50.5

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Husene blinker ikke længere, når man zoomer ind med et våben: husenes afstandsudgave holdt
  op med at tegne med det samme, mens det nære hus først kom med over de næste billeder
- Træerne skifter blødt mellem den nære og den fjerne udgave (toner over 14 m) i stedet for
  at hvert træ og dets skygge skifter på én gang, når man kommer tættere på
- Ingen hvide prikker i græsset (dag og nat): græsset ude mod kanten forsvinder nu tot for tot
  i stedet for at skrumpe til små lyse spidser
- Om natten beholder de enkle huse deres farver (svagt) i stedet for at blive ensfarvet grå

## 0.50.4

Serverne behøver ikke opdateres (stadig protokol 42), men bør, så vandtårnets nye kollision
også gælder dér; spillet opdaterer sig selv.

- Klar udsigt om dagen: disen var så tæt, at byen blev mælkehvid 150-200 m ude. Nu er det
  klart tæt på, og det fjerne land glider jævnt over i himlen
- Man kan se længere: bakker, skov og horisonten ses ud til 1,5 km (før 620 m). Bakker lige
  bag den gamle grænse blev skåret over og stod som grå, snoede bånd på himlen, der skiftede
  form, når man drejede. Andre spillere ses som før højst 620 m væk, ens for alle
- Vandtårnet har fået sin runde beholder: før var det to hvide kasser (et "T" på himlen,
  som lyste op i måneskinnet)
- Zombierne bevæger sig jævnere på afstand og gennem kikkertsigtet (før hakkede de i få
  billeder i sekundet, allerede fra 45 m)

## 0.50.3

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Ingen store hak (op til 110 ms) i det første halve minut efter, at det bliver dag eller nat:
  loot-stederne trækkes om, og de nye ting på jorden vises nu over flere billeder, de
  nærmeste først, og hver slags ting bygges kun én gang
- Husene blinker ikke længere, når man zoomer ind med et våben eller en kikkert

## 0.50.2

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Ingen store hak (op til 100 ms) når mange zombier dukker op på én gang, fx efter en
  teleport, ind i en by eller med kikkertsigte: de nye zombier vises nu over flere billeder,
  de nærmeste først, i stedet for alle i samme billede
- Zombiens figur indlæses under indlæsningen, så den første zombie ikke giver et hak
- Ydelsesvisningen (F3): "fysik" omfatter også beskederne fra serveren

## 0.50.1

Serverne skal ikke opdateres (stadig protokol 42); spillet opdaterer sig selv.

- Om natten: lygternes skær på afstand gav firkantede klumper i kanterne og lyste trækroner
  og tage op som flade grå silhuetter, så man ikke kunne se noget i det fjerne. Nu lyser det
  kun gader, mure og det, der står under lygterne, og kanterne er glatte
- Ingen lyse kasser på himlen ved lygterne

## 0.50.0

**Serverne skal opdateres** (protokol 42); spillet opdaterer sig selv.

- Teleport for admins og ejeren: `/tp spiller1 spiller2` flytter spiller1 hen til spiller2,
  og Tab i chatten udfylder navne på spillere, der er online (flere tryk skifter mellem dem,
  der passer). På kortet (M): højreklik → "Teleport hertil"
- Gadelys og lys ved husene tænder og slukker ikke længere alt efter, hvor man står:
  de nærmeste lamper er rigtige lys, og alle andre vises som et enklere skær på jorden
- Man kan igen trække en ting ud af rygsækken og slippe den uden for vinduet for at smide den
- Vragene er nu faste præcis dér, hvor de er tegnet: man kan stå tæt ind til motorhjelmen,
  under kanten og ved åbne døre, og kugler går gennem knuste ruder
- Gravstenene og digets top ved kirken er faste dér, hvor de er tegnet
- Testturen: filen til udvikleren deles i dele på højst 25 MB
  (send_til_udvikler_…_del1af4.zip osv.), så de kan sendes i chatten én ad gangen;
  del 1 har rapporten og oversigten. Kameraet havner ikke længere inde i vrag og huse,
  og et hak, når vinduet skifter fokus, regnes ikke som fejl

## 0.49.2

Serverne skal ikke opdateres (stadig protokol 41); spillet opdaterer sig selv.

- Intet hak lige efter genstart, første opstigning eller når serveren retter ens position
  (fysikken tjekkede før hele strækningen fra det gamle sted til det nye)
- Shaderne varmes op under indlæsningen, så det ikke hakker første gang man ser fx ruinen,
  træstammer eller sandsække
- Kanten langs gangene inde på grundene kan ikke længere ses igennem bagfra
- Testturen: pakken til udvikleren er nu én lille fil (send_til_udvikler_….zip, ca. 150-200 MB
  for en hel tur) med små billeder af alle stop og store billeder kun af de værste fejl
- Testturen melder ikke længere kendte falske fejl (hvide flader, flader man ser igennem ved
  silhuetkanter), og "/tur fejl" springer dem over

## 0.49.1

Serverne skal ikke opdateres (stadig protokol 41); spillet opdaterer sig selv.

- Mindre flimmer: flader, der lå oven i hinanden på gavle, vindueskanter, butiksfacader,
  gesimser, springvandet og ved kirken, er skilt ad
- Gavle og tagflader på de almindelige huse har fået tagmateriale i stedet for mursten og puds
- Den udbrændte ruin ved Lille Torv 7 er lavet om: kun selve huset er brændt (før svævede en
  gavl og en tagplade ude over haven), murene er sodede, og på afstand ses en udbrændt kasse
- Kirken, brandstationen og torvet har ikke længere flader, man kan se igennem
- Husene tegnes i færre dele, uden at de ser anderledes ud
- Bilvrag har fået en enkel udgave med samme omrids længere ude end 150 m

## 0.49.0

Spillet skal opdateres (protokol 41), fordi hækkenes kollision er ændret på serveren.
Opdatér serverne fra adminpanelet eller med `zs-opdater`; spillet opdaterer sig selv derefter.

- Inden for 150 m skifter intet udseende længere: huse, havemure, stakitter, hække og bilvrag
  vises i fuld udgave ud til mindst 150 m på alle grafikniveauer (før skiftede husene allerede
  ved 57 m på Lav og 76 m på Mellem). Grafikniveauet ændrer ikke længere, hvor langt man ser dem
- Havemure, stakitter, hække og bilvrag forsvinder ikke længere på afstand: længere ude vises en
  enkel udgave med samme højde og omrids, så det, man kan gemme sig bag, også kan ses
- Indretningen i husene forsvinder ikke længere, når man står tæt på huset
- Hækkenes kollision går nu helt ud i enderne, så man ikke kan gå eller skyde igennem det
  sidste stykke af en hæk
- Testturen forventer nu 150 m-reglen og melder fejl, hvis den brydes. Den måler også, hvor
  meget af tiden vinduet var aktivt, og gemmer ikke længere tomme billeder

## 0.48.4

Serverne skal ikke opdateres (stadig protokol 40); spillet opdaterer sig selv.

- Rettet: testturen åbnede mange vinduer på én gang på Windows, fordi vagten troede, turen var
  gået ned, og startede den igen. Nu genstartes den kun efter et rigtigt nedbrud, og der kan
  kun køre én tur ad gangen

## 0.48.3

Serverne skal ikke opdateres (stadig protokol 40); spillet opdaterer sig selv.

- Testturen (`/tur`) åbner altid i et almindeligt vindue på 1600x900, også når spillet står
  til fuld skærm, så den kan køre på en anden skærm imens. Bliver vinduet minimeret, holder
  turen pause, til det vises igen

## 0.48.2

Serverne skal ikke opdateres (stadig protokol 40); spillet opdaterer sig selv.

- Ny testtur til udviklingen: ejeren eller en admin skriver `/tur` i chatten, og spillet kører
  en tur rundt på startkortet uden server. Den tager billeder og måler fps, hak, afstandsskift,
  flimmer, materialer, svævende ting og om det, man ser, passer med det, man kan gemme sig bag.
  Resultatet gemmes under Billeder/ZombieSurvival/testtur og kan sendes til den centrale
  tjeneste. Kan afgrænses, fx `/tur K10`. Se `docs/TESTTUR.md`
- Adminpanelet har fået en fane med indsendte testture

## 0.48.1

Spillet skal opdateres (protokol 40), fordi væltede stammer nu har kollision på serveren.
Opdatér serverne fra adminpanelet eller med `zs-opdater`; spillet opdaterer sig selv derefter.

- Læhegnene ude i naturen er nu løse buske (tjørn, slåen, hyld, hassel og rose) med huller
  imellem, som man kan gå igennem, i stedet for en lukket grøn skal, der var hul indeni
- Hækkene i byerne er tætte og klippede med blade på alle sider og ovenpå. Enderne er lukket
  (før var der et hul ind i hækken), og man kan stadig ikke gå eller skyde igennem dem
- Væltede stammer i skoven har fået mos, grenstumper og rigtige endeflader. De er solide for
  spillere, zombier og kugler, og nogle er store nok til at give dækning liggende eller på hug.
  Zombier spawner ikke længere inde i dem
- Skyggerne på Lav er skarpere og flimrer ikke, når man bevæger sig. Lav er stadig billigst
- Mindre hak, når man løber hurtigt: skov, græs og huse bygges nu i mindre bidder og delvis på
  en anden processorkerne. F3-vinduet viser, hvad der gav det største hak
- Skærmbilleder gemmes i baggrunden, så spillet ikke hakker
- Rettet: mørke pletter på en gavl, plakater der flimrede i kioskvinduet, lys der slap ind
  under lofter, kirkens tag og våbenhus, gravsten, hvide papirer på hylder, bussens ruder og
  rust, en synlig grå kasse ved et væltet træ, et hul i et hækhjørne og flade gule blade

## 0.48.0

Spillet skal opdateres (protokol 39), fordi kortets data er ændret. Opdatér serverne fra
adminpanelet eller med `zs-opdater`; spillet opdaterer sig selv derefter.

- Nye grafikindstillinger under Indstillinger › Grafik: Grafikniveau (Lav, Mellem, Høj, Ultra
  og Brugerdefineret), kantudjævning (FXAA, SMAA, TAA, MSAA), opskalering (FSR 1 og FSR 2 med
  skarphed), skygger og skyggeafstand, global belysning, efterbehandling, tåge-kvalitet,
  teksturer, detaljer og natur på afstand samt effekter. Næsten alt slår igennem med det samme.
  Lav giver flest fps med et skarpt, klart billede; modeller og teksturer er i fuld kvalitet
- Benchmark: en fast tur gennem Feberholm på ca. 30 sekunder, der viser gennemsnitlig fps, 1 %
  low og frame time, så man kan sammenligne indstillinger
- Fair for alle: ingen indstilling ændrer, hvor langt man ser spillere, zombier, huse og dækning.
  Tågen er ens for alle, græs og krat i kampafstand er ens, og røg dækker lige meget
- Husene skifter ikke længere til en tydeligt simplere udgave: på afstand bruges samme form med
  enklere materialer, også gennem kikkerter og snigskyttens sigte ud til 600 m. Færre draw calls
- Tagenes rygning og grater er nu ubrudte (ikke længere takkede trin), tagvinduer har ramme og
  glas, og supermarkedet har fået murstensfacade, facadebånd og baldakin over indgangen
- Hvide huse bliver ikke længere mørke på afstand, havernes buske forsvinder ikke ved skiftet,
  og et vejskilt midt på kørebanen er fjernet
- Spillets ikon på proceslinjen bliver det samme efter opdateringer, så et fastgjort ikon ikke
  giver en ekstra knap. Fastgør spillet én gang igen efter denne opdatering (højreklik på
  spillets knap, mens det kører, og vælg "Fastgør til proceslinjen")
- Kortvisning: et værktøj i Godot-editoren, der viser kortet i 3D med koordinater som i spillet
  (se `docs/KORTVISNING.md`)

## 0.47.2

Samme protokol som 0.47.0: spillet opdaterer sig selv, når serverne er opdateret.

- Discord viser, at man spiller Zombie Survival, med spillets ikon: "I menuen", "Forbinder til
  <server>" eller kort og server, om man er alene eller i gruppe, og hvor længe man har spillet.
  Kun på Windows, og kun når Discord kører. Kan slås fra under Indstillinger ("Vis spillet i
  Discord")

## 0.47.1

Samme protokol som 0.47.0: spillet opdaterer sig selv, når serverne er opdateret.

- Højlandet: huse er ikke længere halvt usynlige på afstand og forsvinder ikke, når man kommer
  tæt på. Overgangen mellem fuld detalje og den enkle udgave dækker nu hele huset, og den enkle
  udgave har tag, vinduer og facade og den rigtige højde
- Tagudhæng er ikke længere gennemsigtige nedefra
- Væltede træstammer vender rigtigt (man så ind i dem)
- Ny gåtur-test (`tests/visual_walk.sh`), der tegner husene i alle byer fra mange afstande og
  finder huller og forkerte sider før en udgivelse

## 0.47.0

Spillet skal opdateres (protokol 38). Opdatér centralen først (den får en ny tabel, som oprettes
af sig selv), derefter serverne, fra adminpanelet eller med `zs-opdater`. Spillere på 0.46.0
opdaterer denne ene gang med knappen i menuen; derefter sker det af sig selv.

- Spillet opdaterer sig selv: ved start viser et lille vindue "Søger efter opdatering", og er
  der en ny version, hentes den, kontrolleres mod den signerede kontrolsum, installeres, og
  spillet starter igen. En version bliver krævet, når den første server kører den.
  Adminpanelet viser den krævede version, og ejeren kan sætte den eller rulle den tilbage
- Højlandet: alle prøvegadens huse står nu i fuld detalje, ude og inde, med møbler. Fuld
  detalje vises inden for ca. 90 m og toner blødt over i den enkle udgave længere væk, uden
  hak når man går gennem byerne
- Kirken: dørene var spærret (lydhul og vindue), nu kan man gå ind ad begge
- Rækkehusene: sofaen spærrede døren til stuen; loot ved sengen kan nu nås
- Zombier finder gennem smalle døre og skærer ikke hjørner

## 0.46.0

Spillet skal opdateres (protokol 37: Højlandets kollision er ændret, så klient og server skal
have samme kort); serverne opdateres med `zs-opdater` eller fra adminpanelet.

Højlandet:

- Byerne bruger nu kun husene fra prøvegaden (parcelhuse, villaer, rækkehuse, bondehuse, lukkede
  attraphuse og tankstation, supermarked, politi, brandstation, lægehus). De gamle kassehuse
  (småhuse, byhuse, butikker, boligblokke, værksteder, haller, skole, rådhus, børnehave) er
  væk; værksteder og haller er blevet til gårdspladser med containere og værkstedsloot, og
  boligblokkene til parkeringspladser
- Husene har deres rigtige farver på afstand (mursten var blevet hvide)
- Tankstation og supermarked i alle byer er prøvegadens, også indvendigt (ikke længere
  "tildækkede biler" inde i supermarkedet)
- Vejene ligger på jorden: zombier synker ikke længere ned i vejen, og fortovsklodserne i
  kryds er væk. Glentevej i Gravå løber ikke længere ud i åen
- Bakken i baggrunden hopper ikke længere op, når man bevæger sig
- Første gang starter man et tilfældigt sted ude på kortet uden for byerne; dør man, starter
  man ved det nærmeste startsted uden for byen (det næste, hvis man døde lige ved et), og dør
  man i en lejr, starter man i lejren
- Nye læhegn, træstammer med bark og årringe, et rigtigt væltet egetræ over vejen, pænere
  skiltebagsider, blomster der toner ud på afstand
- Lys om natten koster ikke længere ekstra (lamperne tændes og slukkes ikke, de skrues op og ned)

## 0.45.1

Spillet og serverne opdateres med `zs-opdater` eller fra adminpanelet (samme protokol som 0.45.0).

- Karabinen hedder nu M4 semi
- Halvautomatiske våben (M4 semi og pistolerne) hober ikke længere rekyl op, når man trykker
  hurtigt: sigtet falder til ro mellem skuddene. Før kunne det tiende hurtige skud med karabinen
  lande over 5 m ved siden af på 50 m; nu holder serien sig inden for ca. 10 cm, når man sigter
- M4 semi har mindre rekyl og spredning i en serie, og sigtekornet viser mere af rekylen, så man
  kan se, hvor skuddene går

## 0.45.0

Spillet behøver ikke opdateres (netværket er uændret, protokol 36); centralen og serverne
opdateres med `zs-opdater` (den sidste gang på den gamle måde, se nedenfor).

- Adminpanelet på zsadmin.1hp.dk: oversigt (servere, versioner, backup, hvad der kræver
  opmærksomhed), opdatering med ét klik med live fremgang, spillere (søg, filtrér på server,
  spark, udeluk, roller) og loggen. Login med adgangskode, engangskode fra en app og
  Cloudflare Turnstile; farlige handlinger kræver en ny engangskode
- Alle udgivelser signeres nu (Ed25519). Centralen, root-hjælperen og opdateringsagenten på
  hver spilserver tjekker selv signaturen, før noget installeres, og ingen af dem går tilbage
  til en ældre version af sig selv
- Sikrere drift: centralens tjenestebruger kan kun læse sin indstillingsfil og kun skrive i sin
  egen mappe; backup og opdatering arbejder kun i mapper, som root ejer
- Første gang: opdatér med `zs-opdater` som før; opret derefter din admin-bruger og
  Turnstile-nøglerne som beskrevet i docs/CENTRAL_INSTALL.md (afsnit 9)

## 0.44.1

Kun spillet og serveren skal opdateres (samme protokol som 0.44.0).

- Rettet: en server sat til Højlandet startede med Storbyen, og spillet kunne ikke hente
  Højlandet. Det virkede kun, når spillet kørte fra kildekoden

## 0.44.0

Både spillet og serveren skal opdateres (ændret netværk, protokol 36). Centralen opdateres først
(`zs-opdater` gør det hele).

- Nyt kort: Højlandet, 5 × 5 km med bakker, skove, søer, åer, marker, veje, motorvej, jernbane
  og fire lejre. Det spilles kun på servere, der er sat til kortet; de andre spiller Storbyen
  som før
- Feberholm er den første færdige by: sygehuset i midten, torvet med butikker, en hvidkalket
  kirke med kirkegård, politi, supermarked, tankstation, lægehus, brandstation og hundredvis af
  huse, man kan gå ind i (med møbler, døre og ruder)
- Hver gade har sit eget præg: hovedgade, villavej, rækkehuskvarter, gammelt kvarter og
  industri. Der er legeplads, børnehave, vandtårn og stadion, og scener som busbarrikader,
  væltede lastbiler, udbrændte huse, en militær vejspærring og et evakueringssted
- Det bedste loot ligger i midten (sygehuset, politiet og omkring torvet); i udkanten er det
  mest mad, vand og bandager
- Gadelygterne tænder om natten, og fortovene har kantsten
- De andre byer og landsbyerne er enklere indtil videre
- Serveren bestemmer kortet: spillet henter det rigtige kort, når man går ind på en server

## 0.43.3

Både spillet og serveren skal opdateres (ændret netværk, protokol 35). Centralen opdateres først
(`zs-opdater` gør det hele).

- Vaulten i lejren ser ud som vaulten i hovedmenuen: din figur, gear, våben og lommer, tasken og
  vægten til venstre og vaulten med filtre og Sortér til højre. Træk og slip, Ctrl+klik,
  dobbeltklik og Shift+klik virker ens begge steder, og vinduet passer også med den største taske
- Højreklik på en ting i tasken eller vaulten giver en menu: tag magasinet ud, tag på, læg i
  vault/tasken, flyt et antal (og i spillet: brug og smid). Det virker også i hovedmenuen
- Magasiner samles automatisk: når magasiner kommer i rygsækken eller vaulten, hældes skuddene
  sammen i fulde magasiner (højst ét halvt tilbage; tomme smides væk). Den manuelle knap er væk.
  Magasinet i våbnet røres ikke
- Træk en ting ud af rygsæk- eller vaultvinduet for at smide den på jorden (Shift: vælg antal)
- Snigskytteriflen er meget sjælden: ca. 1 ud af 100 våbenkasser, kun lidt mere om natten
- Kikkerten stilles ikke længere med Page Up/Page Down. Snigskytteriflen og den lyddæmpede
  snigskytteriffel er indskudt fast på 10 m, og stregerne under midten passer til afstanden: en
  lang streg for hver 100 m og en kort for hver 50 m. Står målet 200 m væk, sættes 200 m-stregen
  (den anden lange) på det
- Den lyddæmpede snigskytteriffel larmer mindre (5 m i stedet for 12 m for zombierne)
- Trekanten over dem i din gruppe kan nu ses gennem alle bygninger
- F9 (fejlsøgning) tegner kuglens rigtige bue og viser, hvor meget den faldt

## 0.43.2

Spillet skal opdateres; serveren kan (netværket er uændret, protokol 34).

- Solens skygger glider igen jævnt hen over dagen i stedet for at hoppe et lille stykke ad gangen
- Træf vises med det samme: sigtekornets kryds og lyden kommer, i samme øjeblik som blodet, i
  stedet for at vente på serverens svar. Et skud i hovedet på en almindelig zombie (ikke Brute
  eller Slagter) dræber med det samme, så den falder straks om. Serveren afgør stadig skaden;
  godkender den ikke træffet, dukker zombien op igen

## 0.43.1

Spillet, serveren og centralen kan opdateres; netværket er uændret (protokol 34).

- Spillet tilbyder nu en ny version i menuen, så snart en server kører den, også når den taler
  en ny "protokol" med serverne. Før så man den først, når man prøvede at joine
- Rettet: slettede man en karakter i menuen i præcis samme øjeblik, som en server hentede den,
  kunne begge dele lykkes
- Til serverejeren: én kommando opdaterer det hele, `zs-opdater` på centralen (finder selv den
  nyeste version, opdaterer centralen og de servere, der mangler den, og følger med til de er
  færdige)

## 0.43.0

Både spillet og serveren skal opdateres (ændret netværk). Centralen opdateres først.

- Vaultkassen i lejren er tilbage: gå hen til pengeskabet i lejren og tryk E, så kan du flytte
  ting mellem din rygsæk og vaulten uden at logge ud. Det er den samme vault som i
  hovedmenuen (60 felter, fælles for dine karakterer). Træk, dobbeltklik eller Ctrl+klik for at
  flytte, Shift+klik for at dele en stak. Kan vaulten ikke nås, siger kassen det, og intet
  flyttes
- Vault i hovedmenuen: træk og slip virker nu (før skete der ingenting). Shift+klik spørger, hvor
  mange af en stak der skal flyttes (som i spillet), og Ctrl+klik eller dobbeltklik flytter en ting
  over på den anden side
- Tasken kan skiftes fra vault i hovedmenuen: træk en taske til Taske-feltet (eller dobbeltklik
  på den) for at tage den på, og træk tasken til vault for at tage den af. Er der ikke plads til
  tingene i en mindre taske, eller bliver den for tung, siger menuen det
- Ny vaultside i hovedmenuen: karakteren til venstre med figur, udstyr (Taske nu; Hjelm og Vest
  kommer senere), genvejsbjælke, taske og vægt; vaulten til højre med større felter, filtre
  (Våben, Ammo, Mad og medicin, Udstyr, Andet) og en Sortér-knap, der lægger ens ting sammen og
  sorterer efter slags, sjældenhed og navn
- "Afslut" i hovedmenuen spørger først: "Luk spillet?"
- "Slet karakter" virker igen: vinduet passer på skærmen, og "Slet for altid" bliver rød og
  kan trykkes, når navnet er skrevet
- Nye regler for vault i hovedmenuen: en karakters taske kan kun bruges med vault, når
  karakteren loggede ud i en lejr, er død og klar til at genopstå, eller aldrig har spillet.
  Loggede den ud ude i verden, er tasken låst ("Ravn loggede ud ude i verden. Log ud i en lejr
  for at bruge vaulten med Ravn."); er den død og venter, står der, hvornår den er klar. Vaulten
  kan stadig ses, og dine andre karakterer kan bruge den
- Karakterer, der fandtes før denne version, kan bruges med vaulten med det samme
- Højere FPS i byen: bygninger og ting tegnes samlet (60-80 % færre tegnekald, samme udseende),
  zombier langt væk eller bag dig animeres sjældnere, og himlen regnes kun om, når solen flytter
  sig. Lys inde i husene og blod- og sodpletter tegnes ikke på lang afstand
- F3 viser nu, hvor tiden går: fysik, script, tegning og hovedtråd i alt
- Ny indstilling under Skærm: "Tegnetråd (forsøg)" tegner i en tråd for sig (spillet genstarter
  én gang, når den er slået til). Slået fra som standard
- De blinkende lysrør blinker igen

## 0.42.0

Både spillet og serveren skal opdateres (ændret netværk). Centralen opdateres først.

- Ny hovedmenu: dine karakterer står på forsiden med figur i 3D, status ("Klar", "Online på EU 1",
  "Død · klar om 0:42" eller "Logget ud på EU 1 · felt M14") og drab. Du kan have tre. Navn og
  figur vælges i et vindue med alle figurerne i 3D, og figuren kan skiftes senere med "Figur"
- Den store SPIL-knap øverst åbner et vindue med de officielle servere (kort, spillere og
  svartid), og man joiner med den valgte karakter. Egne servere og "Tilføj server" er fjernet
- Vault er tilbage, nu i hovedmenuen: 60 felter, fælles for dine karakterer. Træk ting mellem
  vault og karakterens taske, mens ingen af dine karakterer er online. Lejrens kasse er lukket
- Ny lyddæmpet snigskytteriffel (VSS): stille skud uden sporlys, 10 skud i magasinet og hurtigere
  skud end den store riffel, men langsomme kugler, der falder meget: allerede ca. 1 m på 150 m og
  9 m på 300 m. Kikkert med to zoomtrin og indskydning 100-400 m. Episk og sjælden
- Kuglerne falder mere på lang afstand (cirka dobbelt så meget som før), så det kan mærkes allerede
  omkring 150 m; afstandsstregerne i kikkerten følger med
- Lyddæmpede skud høres kun på nært hold (ca. 110 m)

## 0.41.0

Spillet skal opdateres; serveren opdateres af centralen.

- Ny indlæsningsskærm, når man tilslutter en server: man kan se, hvor langt den er (forbinder,
  bygger verden, klargør grafikken), og grafikken klargøres bag skærmen, så de første hak
  ikke ses
- Man bliver ikke længere smidt af serveren, hvis spillet hakker et par sekunder (fx lige efter
  en ny version)
- Færre grafikfejl i byen (plads til flere spejlinger i husene)
- F3 viser ydelsen: FPS, hvor lang tid grafikkortet og processoren bruger, og hvad der holder
  FPS nede
- Spawnbeskyttelse får man kun på kortets startsteder (ny karakter, fra en anden server eller
  efter døden), ikke når man logger ind, hvor man loggede ud
- Nedtællingen ved log ud er gjort enklere
- Opdateringer af spillet hentes hurtigere og giver ikke op, bare fordi de tager lang tid

## 0.40.0

Spillet skal opdateres; serveren opdateres automatisk af centralen.

- Natten er en anelse lysere i skyggerne: huse, hegn og træer kan anes som silhuetter, men
  detaljer, loot og alt indendørs kræver stadig lommelygte
- EU 1 er flyttet over på den nye central: konti, karakterer, roller og bans ligger nu ét sted
  for alle servere. Alle starter forfra, og lejrens kasse er lukket, indtil vault kommer i
  hovedmenuen
- Bag kulisserne: serverne opdateres nu automatisk og samtidig via centralen

## 0.39.0

Både spillet og serveren skal opdateres (ændret netværk).

- Kuglefysik: kuglerne falder og er om at nå frem. På kort afstand mærkes det næsten ikke, men
  på lang afstand skal man sigte over og foran
- Snigskytteriflen rækker 600 m og kan indskydes på 100-600 m med Page Up / Page Down
- Ny kikkert på snigskytteriflen: tykke stolper og tynde streger ind mod midten, afstandsstreger
  under midten (uden tal) og et kraftigere andet zoomtrin
- Ny ting: Afstandsmåler. Højre museknap for at kigge, venstre for at måle afstanden (op til
  1000 m). Findes sjældent hos politiet, i våbenkasser og på værksteder
- Zombier langt væk kan ses og rammes gennem kikkerten
- Serveren tjekker hvert træf ud fra kuglens bane og hvor målet stod, så det er svært at snyde
- Hop som i Counter-Strike: i luften flyver man videre i den retning, man hoppede. W gør intet,
  A og D skubber en smule til siden, og S bremser
- EU 1 har fået den nye adresse zseu1.1hp.dk (den gamle virker stadig et stykke tid)
- Bag kulisserne: den nye central (konti, karakterer, roller og bans på tværs af servere),
  automatisk opdatering af serverne og natlig backup er bygget, men endnu ikke taget i brug

## 0.38.0

Både spillet og serveren skal opdateres (ændret netværk).

- Forlad serveren: 30 sekunders nedtælling, hvor figuren står forsvarsløs og ikke kan gøre noget.
  Man kan ikke fortryde. I lejren går det med det samme
- Lukker man spillet eller mister forbindelsen, bliver figuren stående i 30 sekunder og kan
  dræbes og plyndres; kommer man ind igen imens, skal man vente
- "I kamp" er fjernet; nedtællingen ovenfor afløser den
- Er man død og logger ud og ind igen, er man stadig død og skal vente resten af tiden
- Dødsskærmen viser ikke længere, hvor man starter igen, og der er nu 1 minut til genoplivning
- Loot kommer langsommere igen (18-45 min alt efter sted), uanset hvor spillerne står
- Døde zombier kommer igen efter 3-6 minutter, spredt, og aldrig tættere end 20 m på en spiller
- Sulten og tørsten kommer langsommere (40 og 30 min), dagen er 45 min og natten 15 min
- Plads til 24 spillere
- Mere jævnt om natten: andre spilleres lommelygter og slukkede lys koster mindre
- Tredjeperson: lommelygten lyser ikke længere ens eget baghoved op, katanaen rammer ikke ens
  eget hoved, og energidrik og -bar ser rigtige ud i hånden
- Villaens trappe har et rigtigt gelænder og lukker til væggen; reolerne i skure og lagre
  stikker ikke længere op gennem loftet; kioskens reoler er åbne hylder med varer på
- Papiret i butiksruderne flimrer ikke længere
- Det står nu i esc-menuen på en officiel server, hvilken server man er på (ikke IP)

## 0.37.0

Både spillet og serveren skal opdateres.

- Nyt installationsprogram: hent ZombieSurvival-Setup.exe, så får spillet genveje i Start-menuen
  og på skrivebordet og kan afinstalleres under Apps i Windows
- Mere jævnt spil: skærmen i spillet, kompasset og opsamling bruger langt mindre tid pr. billede
- Faldskade: over 4 m gør det ondt, fra 8 m kan benet brække, og over ca. 13 m dør man
- Skud fra hoften spreder sig; sigter man, rammer man præcist
- Efter døden starter man kun med kniv og lidt mad (men mæt og frisk)
- Man synker ikke længere ned i jorden, når man går dukket
- Tredjeperson (admin): skuddene rammer, hvor sigtekornet peger
- Forsiden: "Spil" og "Karakter" (navn og figur samme sted), EU 1 som fast officiel server,
  "+ Tilføj server" og kortets navn ved hver server
- Kortet (M) viser ikke længere startsteder
- Stjernerne kommer først frem, når det er mørkt, og kun mellem skyerne
- Købmanden: skiltet kan ses fra gaden, ingen tekst i ruderne

## 0.36.0

Både spillet og serveren skal opdateres (nye bevægelser, pings og ændret netværk).

- Læg dig ned med Z: kravl langsomt, kom ind under lave ting, skyd mere præcist; andre ser dig ligge
- Pænere animationer: geværet i skulderen når man sigter, økse og katana med to hænder, ny død,
  hop og kast; andre kan nu se når man lader, spiser, drikker og lægger forbinding
- Kompas øverst på skærmen med grader og retning (kan slås fra eller gøres minimalt)
- Ping med musens midterste knap (hold for et hjul: Fjende her, Zombier, Loot, Pas på, Gå hertil,
  Hjælp); kun din gruppe ser dine pings, også på kortet
- Kortet (M) er mørkere, har gitter med bogstaver og tal, og man kan zoome og trække i det
- Gruppemedlemmer har nu en blå trekant over hovedet
- Første gang man kommer ind, starter man et tilfældigt sted på kortet
- Højhuset er bygget om: en lang, gul murstensblok med brandtrappe, åbne etager og en klatrerute
  op på taget
- Prototype-gaden: et katalog med 131 nye ting (biler, skilte, affald, planter, militær) står
  udstillet for enden af gaden efter broen
- Man fortsætter nu også, hvor man loggede ud, hvis det var oppe på et højt tag

## 0.35.0

Både spillet og serveren skal opdateres (nyt spawn-system og ændret netværk).

- Ny brugerflade i stilen "Smittezone": mørke, gennemsigtige paneler med én giftgrøn farve,
  mindre knapper og tekster tilpasset pc-skærme, og samme stil i alle menuer
- Ny forside: din figur vises i 3D med knappen "Ret figur" under, og menuen står i siden
- Knap-forklaringer i højre side af skærmen (kan slås fra i indstillingerne)
- Staminabaren har et ekstra stykke på en tredjedel til boostet fra energibar og -drik
- Startsteder: efter døden starter man ved det nærmeste faste startsted mindst 60 m væk, i
  skoven uden for byerne (aldrig ved en fjende). Man venter 30 sekunder før man kan genoplive
- Spawnbeskyttelse i 15 sekunder (slår fra, når man selv skyder, slår eller kaster); andre ser en
  lyseblå skal om figuren
- Man tager fart over et halvt sekund, når man begynder at gå
- Bløde støvskyer ved skud og en rød sky med dråber, når man rammer zombier
- Prototype-gaden: et højhus i syv etager med åbne etager og en kasserute fra balkonen op på
  taget, fem attrap-huse man ikke kan gå ind i, og en sammenstyrtet motorvejsbro for enden
- Pænere trapper, badeværelser, borde med ben, køleskabe og gardiner; mange småfejl i villaen,
  brandstationen, bondehuset og laden er rettet, og man kan klatre op på ladens tag
- Hurtigere spil: komprimerede teksturer (mindre grafikhukommelse og mindre flimmer), billigere
  solskygger, og der sendes oftere og hurtigere over netværket (lavere ping)
- Admins kan skifte til tredjeperson med F5 (F6 skifter skulder, F7 fryser figuren)

## 0.34.4

Både spillet og serveren skal opdateres (vinduer og gemmesteder ændrer husene).

- Gavlene på husene er nu hvide og pudsede i begge ender (før var de mørke og stribede)
- Færre vinduer: nogle rum har ingen vinduer, så man ikke kan ses udefra
- Gemmesteder: klædeskabe i parcelhusene og villaerne, redskabsskure i haverne og en hule af
  halmballer i laden (dukket kan man gemme sig derinde)

## 0.34.3

Kun spillet skal opdateres.

- Gruppen på kortet (M): medlemmerne vises som grønne pile med navn, og et rødt kryds, hvis de er døde
- Ingen sol om natten: himlen har ikke længere en indmalet sol; om natten er den mørk med stjerner

## 0.34.2

Både spillet og serveren skal opdateres (sandsække og bondehusets mure er ændret).

- Mere realistisk lys: delvist skyet himmel, en kraftigere og varmere sol med tydelige skygger,
  og solstråler gennem en let dis mellem træerne og ind ad vinduerne
- Matte vægge, træ og gulve: ingen glimt, der glider hen over fladerne, når man drejer hovedet
- Sandsækkene er nu en scannet model (Megascans) i ét stykke
- Bondehuset er højere, og gavlene er lukket på alle huse
- Kioskens gulv er rettet (asfalten lå ind under det)

## 0.34.1

Både spillet og serveren skal opdateres (nye bygninger og tage, man kan gå på).

- Rækkehuse: tre boliger i en længe, hver med køkken, stue, soveværelse og have; der er slået hul
  mellem to af dem
- Gammelt bondehus: hvidkalket stuehus med bindingsværk og stråtag, lave lofter med bjælker, og en
  åben lade med halmballer og høstvogn ved gårdspladsen
- Prototype-gaden har bygninger på begge sider af vejen, så man ikke skal gå så langt
- Tagene på husene står rigtigt og kan betrædes; fra en affaldscontainer ved bagmuren kan man
  klatre op på parcelhusenes og rækkehusets tag
- Større vinduer, som man kan springe igennem; springet virker også, når man står helt op ad muren
- Villaens bad er lukket mod trappen, fliserne dækker ikke længere døre og vinduer, og teksterne på
  husene er fjernet

## 0.34.0

Både spillet og serveren skal opdateres (nye bygninger og ændrede indgange på prototype-gaden).

- Huse på prototype-gaden: to parcelhuse og to murermestervillaer med to etager og trappe. Hvert hus
  har køkken, stue, soveværelser og flisebelagt bad, have med stakit, indkørsel og bil, og sin egen
  historie (et lig under et lagen, et blodspor, en besked på væggen)
- Husene ser forladte og uhyggelige ud: revnede og afskallede vægge, skimmel i loftet, vandskjolder,
  murbrokker, kradsemærker, graffiti, huller i taget, iturevne gardiner og haver, der er groet til.
  De er dunkle indenfor om dagen og mørke om natten
- Spring gennem vinduer: gå mod et åbent vindue og tryk hop for at springe igennem (begge veje)
- Alle vinduer er helt åbne: ingen hele ruder og ingen midterpost, kun skår i karmen
- Tankstationens kiosk har fået en rigtig dør; supermarkedets dør og lagerport er ikke længere spærret
- Lægehuset er hvidpudset med sadeltag og grønne rammer; politistationen er i grå beton med blåt
  bånd og flagstang, så de ikke ligner hinanden
- Brandstationen: brandbilens flimrende klods er væk, mindre "BRANDVÆSEN", en rigtig rød slange
  på gulvet, og knager og reol står ikke længere i vejen
- Mørkere indenfor generelt: øjnene vænner sig mindre til mørke

## 0.33.3

Både spillet og serveren skal opdateres (en ny bygning på prototype-gaden).

- Tankstationen står nu på prototype-gaden: halvtag over to pumpeøer (en bil er kørt ind i en
  stander, og ved den anden har det brændt), en kiosk med smadret glasfacade, kasse, pølsevogn,
  køleskabe og lager, en vaskehal, en prispylon ved vejen, et bur med gasflasker og en automat
- Rigtige teksturer på inventaret i bygningerne: slidt maling på reoler, diske, skabe og standere,
  træ på skrivebordene, slidt metal på bjælker og tremmer, stof på sandsække og senge, rigtige
  rulleskodder på brandstationens porte og glatte loftplader
- Nye modeller: metaldunk, gasflaske, affaldssæk og plastkasse

## 0.33.2

Både spillet og serveren skal opdateres (en ny bygning og en ny loot-kilde).

- Brandstationen står nu på prototype-gaden: en høj vognhal med tre porte (én hænger halvt nede, så
  man skal under den), en brandbil med åbne materielrum, en tom plads, hvor en slange er revet med
  ud ad porten, knager med udrykningstøj og hjelme, vagtstue med radio, opholdsstue med køkken og
  et 12 meter højt slangetårn bagved
- Ny loot-kilde "Brandstation" med mad, vand, forbindinger, førstehjælpskasser, tasker og
  vækkeure; øksen kan også findes der
- Falsk dagslys indenfor: om dagen er rummene jævnt oplyst, så der ikke er helt sorte hjørner; om
  aftenen bliver det mørkt igen

## 0.33.1

Både spillet og serveren skal opdateres (bygningerne på prototype-gaden er ændret).

- Politistationen står nu på prototype-gaden: skranke bag skudt glas, kontor med væltede skriveborde,
  arrest med tre tremmeceller, våbenrum med våbenkasse, omklædningsrum med skabe og en garage med
  en bil under presenning. Sandsække, tomme hylstre, skudhuller og blod fra den sidste kamp
- Vinduerne i bygningerne er smadret, så man kan se og skyde igennem dem: der sidder kun skår i
  karmene, og glasset ligger på gulvet. Persiennerne er trukket op, og supermarkedets butiksruder
  kan man nu skyde og kravle igennem
- Udhængene over indgangene er fjernet
- Automatiske tests bygger kun lejren, så de kører hurtigt

## 0.33.0

Både spillet og serveren skal opdateres (ny protokol). Serveren kører nu altid Storbyen.

- Landsbyerne er slettet; Storbyen er det eneste kort. Figurer, der var gemt på Landsbyerne,
  starter i lejren (de beholder deres ting). En `MAP=`-linje i serverens indstillinger bruges ikke
  mere
- Prototype-gaden: tryk E ved busstoppestedet i lejren for at tage bussen ud til en lukket gade
  med de nye bygninger, der er under udvikling. Bussen tilbage holder for enden af gaden. Gaden er
  en sikker zone uden zombier, og loot-stederne viser attrapper, man ikke kan samle op
- Nye bygninger på prototype-gaden:
  - Supermarkedet: tomme reoler med lidt mad og drikke, kasser, køleskabe, lager og kontor,
    ovenlysvinduer, skilte over gangene og lysstofrør, der blinker og summer
  - Lægehuset: venteværelse brugt som nødlazaret med feltsenge og dropstativer, blod og kanyler,
    konsultationsrum, medicinrum og laboratorium
- Automat med sodavand og slik: slå på den, og måske falder der noget ud (det larmer)
- Nye lygtepæle: almindelige danske vejlamper i stedet for de gamle lanterner
- Mere naturligt lys indenfor (dagslys gennem vinduerne) og øjne, der vænner sig til mørke og lys
- Listen over spillere i øverste venstre hjørne er fjernet (se dem med TAB)

## 0.32.1

Kun spillet skal opdateres.

- Ny eksplosionslyd til håndgranaten: et skarpt knald, raslende stykker og en lang, dyb hale
- Vækkeurets ringen er rettet (forkert lydformat)
- F9 (fejlsøgning) står kun i tastoversigten for ejer og admins
- Rollen som ejer eller admin gælder kun på den server, man er på

## 0.32.0

Både spillet og serveren skal opdateres (ny protokol).

- Serveren kan få en ejer: første gang skriver serveren en kode i sin log; skriv `/claim KODEN` i
  chatten for at blive ejer. Ejeren kan gøre andre til admin med `/admin navn` (og `/fjernadmin navn`)
- Ejer og admins kan smide spillere ud (`/kick navn`), udelukke dem (`/ban navn`, `/unban navn`) og
  se `/admins`
- Snydekoder og fejlsøgningen på F9 virker kun for ejer og admins
- Granateksplosionen er voldsommere: kraftigt blink, ildkugle, gnister, jord der flyver, røg og et
  sort brændemærke, og billedet ryster mere
- Zombier, der overlever en granat, går hen til braget i stedet for efter den, der kastede
- Pistolerne kan skyde så hurtigt, man klikker, men skuddene spreder sig meget, når man skyder hurtigt

## 0.31.2

Både spillet og serveren skal opdateres (zombiernes opførsel ligger på serveren).

- Vækkeuret lokker nu zombier ordentligt: så længe det ringer, går zombier i nærheden hen til uret og
  lægger kun mærke til spillere helt tæt på (inden for 4 m), også dem, der jagede en
- Hånden ser normal ud, mens man holder en granat eller et ur tilbage før kastet
- Urets metal er lyst både i ikonet og i spillet

## 0.31.1

Både spillet og serveren skal opdateres (kastet regnes ud på serveren).

- Kast: hold venstre klik nede, så trækkes armen tilbage; slip for at kaste. Slipper man tidligt,
  bliver kastet svagere
- Granater og vækkeure flyver i en bue, hopper af vægge og jord og triller videre efter farten;
  vækkeuret begynder først at ringe, når det ligger stille
- Røggranaten er fjernet
- Hugmærker er svage efter ét hug og bliver tydeligere, jo flere gange man hugger samme sted; de
  går nu den rigtige vej og stikker ikke længere ud over hjørner og kanter
- Vækkeuret vender skiven fremad

## 0.31.0

Både spillet og serveren skal opdateres (ny protokol: grupper og kastede ting).

- Håndgranater, røggranater og vækkeure: kastes med venstre klik (hold højre klik for et kort,
  blødt kast). Granaten dræber zombier tæt på og skader spillere, men ikke bag vægge; røgen
  skjuler en for zombierne; vækkeuret ringer og lokker zombier hen
- Grupper: hold TAB nede, højreklik på en spiller og vælg "Inviter til gruppe"; svar på en
  invitation med flueben eller kryds ud for navnet. Man kan ikke skade sin egen gruppe
- Navnene over andre spillere er væk; dem i ens gruppe har en lille grøn trekant
- Spilleroversigten (TAB) er lavet om: musen kan bruges, mens TAB holdes nede, og den viser drab i
  det nuværende liv og ping
- En tændt lommelygte ses langt væk i mørket, og zombier, man lyser på, opdager en
- Bedre loot om natten
- Rigtige skudhuller og mærker efter hug med kniv, økse, machete og sværd
- Energibaren er lavet om: tykkere pakke i rigtig størrelse og en chokoladebar med karamel
- Man lander på strakte ben efter et hop, så man ikke synker ned og rejser sig igen
- Øksen kan nu også findes i boliger

## 0.30.0

Både spillet og serveren skal opdateres (serveren skal sende videre, om en spiller sigter).

- Andre spillere, der dukker sig, bruger en optaget dukket stilling: overkroppen er bøjet frem,
  og våbnet holdes foran brystet
- Går de dukket, bruges en optaget gang dukket (fra Quaternius, omregnet til figurerne), så
  benene skifter rigtigt
- Man kan se, om andre spillere sigter: ellers holdes skydevåbnet lidt nede; sigter de, kommer
  det op i skudstilling, og hovedet bøjes ned mod kolben
- En sigtende pistol holdes højere oppe med strakte arme
- Ens egen figur står med det ene ben lidt frem og det andet tilbage, når man dukker sig stille

## 0.29.1

Både spillet og serveren skal opdateres (rettelsen af zombierne ligger på serveren).

- Rettet: zombier blinkede væk i nogle sekunder, når mange var tæt på; deres positioner sendes nu
  i små bundter, og spillet venter længere, før det fjerner en zombie
- Bind: venstre arm holdes vandret foran brystet, og højre hånd fører rullen rundt om hånden
- Førstehjælpskassen bæres foran brystet, låget åbnes lidt, og højre hånd roder i den
- Flasken har en hals i klar plast, når låget er skruet af
- Hånden er mere åben om dåser og flasker, og tommelfingeren spredt ud
- Energibaren er klart orange med hvid kant om teksten, og den åbne bar er afrundet
- Energidrikken har fået et enkelt rødt lyn som mærke

## 0.29.0

Både spillet og serveren skal opdateres (serveren regner udholdenheden ud).

- Mæt og utørstig (over 80 i både mad og vand) koster løb ingen udholdenhed; under det bliver man
  hurtigere træt, jo mindre mad og vand man har, og helt uden kan man ikke løbe
- Hop koster ingen udholdenhed, går højere og varer længere, og benene trækkes op, så man kan
  hoppe op på højere ting; en almindelig landing bremser næsten ikke
- Man går langsommere, når man dukker sig
- Skud mister skade over afstand efter kaliber: 9 mm mest, .338 Lapua mindst
- Boksen er nu et pengeskab i grønlakeret stål med sin egen lyd, når den åbnes
- Ting i hånden: sidder i håndfladen, tommelfingeren om siden, og hånden løfter mad og drikke op til
  munden; flasken har intet låg, og energibaren er revet op, mens man spiser og drikker
- Energibaren har fået nyt orange papir, og energidrikken nyt tryk
- AK'en sigter lige på sigtekornet
- Musehjulet: op vælger feltet til venstre, ned feltet til højre

## 0.28.2

Både spillet og serveren bør opdateres (serveren regner bonusudholdenheden ud).

- Sodavanden er blevet en energidrik i en smal dåse; bonusudholdenheden holder 4 gange så længe
- Ting i hånden sidder midt i grebet, og hånden lukker sig om dem
- Tyggelyde, mens man spiser, og synkelyde, mens man drikker
- Riflen sænkes ned foran maven, mens man løber
- Rettet: rifler sad for langt til venstre, når man sigtede, og kom op i ansigtet, når man dukkede sig
- Rettet: lyddæmperen blinkede (to rør oven i hinanden)
- Rettet: katana og økse røg ud af hånden, når man gik
- Rettet: dåser, vandflasken og træstammerne vendte vrangen ud
- Knappen i menuen hedder nu "Tilslut server"

## 0.28.1

Både spillet og serveren bør opdateres (serveren regner bonusudholdenheden ud).

- Bonusudholdenhed fra sodavand og energibarer holder 2,5 gange så længe
- Våbnet bliver i hånden, når armen er strakt helt ud: kniven skyder ikke længere ud af hånden ved stik,
  hug med økse og katana holder fast, og venstre hånd slipper ikke skydevåbnet, når man sigter højt op
- Gælder også, når man ser andre spillere

## 0.28.0

Både spillet og serveren skal opdateres (ny netværksversion).

- Ny, detaljeret Glock med en overflade af stål og plast, slidte kanter og ru greb; også med lyddæmper,
  som nu sidder i højde med løbet og helt op til mundingen
- Andre spillere holder våbnene rigtigt: rifler med kolben mod skulderen, pistolen med begge hænder,
  og skuldrene trækkes ikke længere ned
- Man kan se andre spillere hugge og stikke med nærkampsvåben
- Nærkampsvåben slår igen og igen, så længe knappen holdes nede, og kan bruges i løb
- Hug bruger mere armen og mindre håndleddet
- Snigskytteriflen: rekylen falder til ro, før næste patron er ladt, så skud nummer to ikke går over
- Udholdenhed afhænger af mad og vand: mæt og utørstig holder den dobbelt så længe (men løb bruger mere
  mad og vand), og jo mindre mad og vand, jo hurtigere slipper den op
- Sodavand og energibarer giver ekstra bonusudholdenhed (den guldfarvede bjælke), som bruges først
- Hop koster mindre udholdenhed
- Nye, realistiske modeller af dåsemad, vandflaske, sodavand, energibar, bind og førstehjælpskasse
- Boksen i lejren er nu en gammel militærkiste
- Nye lyde: at lægge ting i tasken, spise, drikke og tænde og slukke lommelygten

## 0.27.0

Både spillet og serveren skal opdateres (ny netværksversion).

- Nye, detaljerede modeller til alle våben: Glock-pistol (også med rigtig lyddæmper), AK-automatriffel,
  KSR-29-snigskytteriffel med indbygget kikkert, M9-kniv, machete, brandøkse og katana
- Jagtriflen er fjernet; der er nu kun én sjælden snigskytteriffel. Jagtrifler og deres magasiner,
  som spillere havde gemt, bliver automatisk til karabiner og karabinmagasiner
- Realistiske kalibre med fire slags magasiner: 9×19 mm (17 skud) til pistolerne, 5,56 mm (30 skud)
  til karabinen, 7,62×39 mm (30 skud) til automatriflen og .338 Lapua (5 skud) til snigskytteriflen
- Automatriflen rammer hårdere (kraftigere patron), karabinen er mere præcis
- Magasinerne på jorden og i rygsækken er de rigtige magasiner fra våbenmodellerne
- Pistolen holdes med et tohåndsgreb; højre tommelfinger holder om grebet på alle skydevåben
- Øksen og katanaen holdes lavere, så hele våbnet kan ses
- Nye ikoner til våben og magasiner

## 0.26.3

Kun spillet; serveren skal ikke opdateres.

- Pistolen er rykket 1 cm længere tilbage i hånden

## 0.26.2

Kun spillet; serveren skal ikke opdateres.

- Pistolen er rykket 5 cm frem i hånden igen (i alt 5 cm længere tilbage end i 0.26.0)

## 0.26.1

Kun spillet; serveren skal ikke opdateres.

- Pistolen sidder 10 cm længere tilbage i hånden, så grebet ligger i håndfladen

## 0.26.0

Både serveren og spillet skal opdateres (byens huse er flyttet en smule).

- Gyder i Storbyen: husene i karréerne står nu med to meter imellem, så man kan gå ind i gårdene, og
  zombierne kan følge efter. Før var fem af gårdene helt lukkede for zombier, så de var et sikkert gemmested
- En spiller, der dør, falder om og bliver liggende i otte sekunder i stedet for at forsvinde med det samme
- De sidste kunstige lyde er skiftet ud med optagelser: klikket ved tom pistol, lyden når man samler op og
  bruger ting, zombiens sving og lyden ved et drab

## 0.25.2

Kun spillet; serveren skal ikke opdateres.

- Den svage skrattelyd, når man blev ramt, er væk. Det var en kort kunstig lyd; nu høres et rigtigt, dumpt slag
- Zombier snerrer, idet de slår ud

## 0.25.1

Kun spillet; serveren skal ikke opdateres.

- Ens egen hånd og våben kaster ikke længere skygge i lommelygtens lys. De kaster stadig skygge fra solen
  og månen

## 0.25.0

Både serveren og spillet skal opdateres.

- To nye slags zombier: **natjægeren**, som kun findes om natten, er hurtigere, end man kan løbe, hyler,
  når den får færten, og har røde øjne, der lyser i mørket; og **slagteren**, som er stor, tåler flere
  hovedskud, slår hårdt og brøler
- Rigtige lyde til zombierne: skrigeren har fået et rigtigt skrig, kolossen og slagteren brøler og knurrer
  dybt, og almindelige zombier og løbere snerrer, når de får øje på én. Skrig, brøl og hyl kan høres langt væk
- En zombie, der bliver ramt uden at dø, giver lyd fra sig

## 0.24.1

Både serveren og spillet skal opdateres.

- `/god` gør nu også, at skud, mad, drikke og forbindinger ikke bliver brugt op. Et lilla mærke øverst på
  skærmen viser, at koden er slået til

## 0.24.0

Kun spillet; serveren skal ikke opdateres (den skal blot være på 0.23.3 for de ekstra zombier om natten).

- Solen og månen kan ses på himlen. Solen står op i den ene side, går hen over himlen i løbet af dagen
  og går ned i den anden; om natten gør månen det samme
- Skyggerne følger solen og flytter sig i løbet af dagen
- Solopgang og solnedgang: mens solen står lavt, bliver lyset varmt og stærkere, disen får farve, og der
  er et skær om solen. Solen går ned, lige før mørket falder på
- Skudlyden er højere, og lyden af et træf (også hovedskud) er sat ned, så den ligger lidt under skuddet

## 0.23.3

Serveren skal opdateres; spillet behøver det ikke.

- Flere zombier om natten: hver zone har ekstra steder, som kun er i brug, når det er mørkt (50 % flere
  end om dagen som udgangspunkt). Ved daggry forsvinder de igen, medmindre de er i gang med at jage nogen
- Kan ændres med `night_zombie_extra` i serverens `survival.json` (0 slår det fra, 1 fordobler)

## 0.23.2

Serveren skal opdateres; spillet behøver det ikke.

- Ny snydekode: `/god` gør, at man ikke tager skade af noget (zombier, spillere, blødning, sult og tørst).
  Skriv den igen for at slå det fra; det holder også op, når man forlader serveren

## 0.23.1

Serveren skal opdateres; spillet behøver det ikke.

- Serveren gemmer klokken og fortsætter døgnet, hvor det slap, efter en genstart. Før startede hver
  genstart forfra kl. 06:00, så en server, der blev opdateret ofte, aldrig nåede til natten
- Nye snydekoder: `/nat` stiller klokken til mørkets frembrud, og `/dag` til daggry

## 0.23.0

Serveren skal opdateres sammen med spillet.

- Slag rækker nu det, våbnet er sat til (kniv 1,6 m, machete og økse 1,9 m, sværd 2,1 m). Før blev alle
  rækkevidder tvunget op på mindst 5 meter, når tallene blev læst ind, så alle nærkampsvåben ramte på 5 meter
- Hitboksene følger nu figurens krop: hovedets kugle sidder på hovedet, og kroppens kapsel går fra
  fødderne op til halsen og læner sig med. Før stod hitboksen lodret, så man skød forbi en zombie, der
  løb foroverbøjet, selvom sigtekornet var på den. Gælder også spillere, der dukker sig
- Shift+klik på en stak spørger, hvor mange man vil flytte. Med boksen åben flyttes de over på den anden
  side; ellers lægges de i et tomt felt, så stakken bliver delt
- En taske fra jorden tages nu direkte på, når man ingen har, eller når den er større end den, man har på
  (den gamle lægges på jorden). Før blev den afvist som for tung, fordi man uden taske ikke kan bære den
- Snydekoderne skrives nu med skråstreg: `/ammo` og `/heal`

## 0.22.2

Kun spillet; serveren skal ikke opdateres.

- Ctrl+klik flytter en ting direkte uden at trække: fra jorden til rygsækken, og med boksen åben mellem
  rygsæk og boks. Tingen lægges i en stak af samme slags, hvis der er en, ellers i første ledige felt

## 0.22.1

Serveren skal opdateres; spillet behøver det ikke.

- Den sikre zone (lejren) beskytter nu også mod andre spillere: man kan ikke skade en, der står i zonen,
  og man kan ikke skade nogen, mens man selv står i den
- I den sikre zone mister man ikke liv af sult og tørst. Blødning kan man stadig dø af
- Kan slås fra med `"safe_zone": 0` i serverens `survival.json`

## 0.22.0

Serveren skal opdateres sammen med spillet.

- Snydekoder til afprøvning, skrevet i chatten: `!ammo` (nu `/ammo`) giver 5 magasiner til det våben, man har fremme,
  og `!heal` fylder liv, mad og vand. De virker kun, når serveren har `"cheats": 1` i sin `survival.json`,
  og de andre spillere ser ikke kommandoen
- Fejlsøgningen (F9) viser nu også skaden for hvert godkendt træf, hvor meget liv målet har tilbage, og
  afstanden hos serveren, så man kan se skaden falde med afstanden
- En grøn ramme om skærmen og teksten "SIKKER ZONE", når man står i lejren

## 0.21.5

Kun spillet; serveren skal ikke opdateres.

- Pausemenuen er ryddet op: et kort midt på skærmen med Fortsæt, Indstillinger, Sigtekorn, Taster og
  Forlad serveren. Sigtekorn og tasteoversigt ligger nu på hver sin side i stedet for at fylde forsiden
- Esc lukker altid det, der er åbent, eller går ét skridt tilbage: chat, kort, rygsæk, boks og
  undersiderne i pausemenuen. Er intet åbent, kommer pausemenuen frem

## 0.21.4

Både serveren og spillet bør opdateres (det meste ligger i serveren).

- Zombier rammer ikke længere på afstand: før fik man skaden i samme øjeblik, zombien kom inden for
  rækkevidde, før slaget var begyndt på skærmen. Nu standser zombien og slår ud, og skaden falder først
  efter et lille halvt sekund, og kun hvis man stadig står inden for to meter. Man kan altså træde
  tilbage eller løbe fra et slag
- Zombiernes plads på skærmen følger serveren tættere (flere opdateringer i sekundet og mindre udjævning),
  så de ikke længere er omkring en meter bagud, når de løber
- Zombier svæver ikke længere over jorden, når de står stille, løber eller slår: animationerne var lavet
  i forskellig højde (op til 17 cm over jorden), og modellen sænkes nu tilsvarende
- Spilleres slag kan ikke længere ramme på flere meters afstand: serveren kræver nu, at et slag sidder tæt på målet
  (0,7 m fra slagets retning mod 1,5 m før), og at målet står inden for våbnets rækkevidde plus lidt slør
- Kortere rækkevidde på nærkampsvåben: kniv 1,6 m, machete og økse 1,9 m, sværd 2,1 m

## 0.21.3

Kun spillet; serveren skal ikke opdateres.

- Fejlsøgning af skud og slag: tryk F9 inde i spillet. Så vises hitboksene på andre spillere og zombier
  (krop blå, hoved rød), en streg for hvert skud og slag hen til det sted, det ramte, og en liste over,
  hvad hvert skud ramte, og om serveren godkendte det (grøn) eller ej (orange)

## 0.21.2

Serveren skal opdateres for at få zombie-ændringen. Spillet kan opdateres uafhængigt af det.

- Zombierne i byerne står ikke længere fanget i de lukkede gårde: omkring 70 % står ude på gaderne, og
  resten står inde i huse, man kan gå ind i. Serveren tjekker for hvert sted, at zombien kan gå derfra og
  ud til vejene
- Fps-tælleren viser igen kun fps (tallene for tegnekald og trekanter var til fejlsøgning)
- Zombierne i Den Røde Zone står nu inde bag muren og ikke også på gaderne udenfor

## 0.21.1

Kun spillet; serveren skal ikke opdateres.

- Bedre ydelse, især i Storbyen og inde i etageejendommene: vægge, gulve, trapper, kasser og andre
  enkle dele lægges sammen pr. område, så de tegnes med langt færre kald. I målingerne faldt antallet
  af tegnekald i byen til omkring en tredjedel, uden at noget ser anderledes ud
- Fps-tælleren (slås til under Indstillinger) viser nu også antal tegnekald og trekanter
- Rygsækken hopper ikke længere, når man peger på ting under "På jorden": tekstfeltet har nu en fast
  størrelse, uanset hvor lang teksten er

## 0.21.0

Kun spillet; serveren skal ikke opdateres.

- Figurernes bevægelser er gennemgået og lavet om, så fødderne passer til farten: langsom gang (når man
  sigter eller er dukket), let løb (spillets almindelige gang), og spurt har hver sin animation, og
  afspilningen følger den fart, man faktisk har
- Figurerne bliver nu på stedet i animationen; før gled de en meter frem og sprang tilbage for hvert skridt
- Baglæns: benene går baglæns. Sidelæns og skråt: benene drejer i den retning, man bevæger sig, mens
  overkroppen og våbnet bliver ved med at pege frem
- Hop: benene bøjes i luften
- Dukket gang: små skridt med fødderne på jorden

## 0.20.4

Kun spillet; serveren skal ikke opdateres.

- Den orange streg i enden af det valgte menupunkt på forsiden er fjernet

## 0.20.3

Kun spillet; serveren skal ikke opdateres.

- Dukkestillingen på de nye figurer er rettet: de svævede over jorden i en alt for dyb hugstilling. Nu
  står fødderne på jorden, det ene ben er sat lidt frem, og overkroppen læner sig frem

## 0.20.2

Kun spillet; serveren skal ikke opdateres.

- Forsiden har fået nyt udseende: baggrundsbillede fra Storbyen, afrundede flader, en tydelig
  accentfarve, menupunkter med markering af den valgte side, og serverne vist som kort med navn,
  adresse og svar
- Ny knap "Genindlæs serverliste" under listen, som spørger alle servere igen med det samme

## 0.20.1

Kun spillet; serveren skal ikke opdateres.

- Siden "Figur" viser nu alle 12 figurer på én gang uden at skære noget af

## 0.20.0

Serveren skal opdateres sammen med spillet.

- Nye spillerfigurer: 12 almindelige mennesker i arbejdstøj og uniform (betjent, vagt, redder, brandmand,
  soldat, byggearbejder, tømrer, skovarbejder, gartner og fodboldspiller) i stedet for den ene soldat
- Ny side på forsiden, "Figur", hvor man vælger, hvem man vil spille, før man joiner. De andre spillere
  ser den figur, man har valgt
- Figurerne har nye stå-, gå- og løbeanimationer. Hænder på våben og dukkestilling er flyttet over på det nye skelet

## 0.19.2

Kun spillet; serveren skal ikke opdateres.

- Ting forsvinder ikke længere på afstand. Træer langt væk tegnes som en enkel udgave med samme omrids,
  så skoven skjuler det samme, uanset hvor langt væk man kigger fra
- Alt, man kan gemme sig bag (kasser, biler, containere, sandsække, mure, buske), tegnes altid. Kun
  det helt små pynt (papir, dåser, striber) udelades på afstand
- Det, der står bag en lukket bygning, bliver ikke tegnet, så længe bygningen dækker for det

## 0.19.1

Kun spillet; serveren skal ikke opdateres.

- Bedre ydelse i Storbyen: træer, pynt og småting tegnes kun inden for en vis afstand, og små ting
  kaster ikke længere skygge. Skoven tegnes i felter i stedet for det hele på én gang
- De lukkede bygninger ser mere ægte ud: vinduer med karme og sålbænke, tilbrættede vinduer, gesims
  øverst, hjørnebånd og tagflade
- Vedbenden på murene er fjernet (den lignede klodser), og lapperne i asfalten er færre og mindre

## 0.19.0

Serveren skal opdateres sammen med spillet.

- Storbyen har fået et helt nyt vejnet, så den ikke længere er ét stort gitter: fire kvarterer ligger
  drejet i hver sin vinkel i hjørnerne, og fire pladser (torvet, stadion, parken og tankstationen)
  ligger tættere på lejren. Imellem dem løber skæve landeveje gennem skoven, og en ringvej går rundt om lejren
- Skoven vokser nu ind mellem bydelene, og kortet er blevet større, så skoven rundt om byen er tykkere
- Nye startsteder ude på vejene mellem bydelene
- Kontrolposten ligger på vejen nord for lejren

## 0.18.0

Serveren skal opdateres sammen med spillet.

- Nyt kort: **Storbyen**. En forladt by i et gadenet med butikker og etageejendomme, man kan gå ind i
  (op til fire etager med trapper), lukkede højhuse, en tilgroet park, gårde bag husene og lejren i midten
- Fire kvarterer med hvert sit præg, så man kan finde rundt: Havnekvarteret (pakhuse af blik),
  Banegårdskvarteret (centrum med højhuse), Gamle By (lave huse i røde mursten) og Fabrikskvarteret
- Særlige steder, man kan navigere efter på lang afstand: kirken med tårn og kirkegård, byggepladsen
  med et råhus i fem etager og en tårnkran, containerhavnen med portalkran, fabrikken med to skorstene,
  torvet med statue og boder, tankstationen med parkeringsplads og sportspladsen med tribune og skole
- Gaderne er fulde af detaljer: bilvrag, busser, barrikader af sandsække, busskure, telefonbokse,
  containere, lyskurve, skilte, fodgængerfelter, affald, udsmidte møbler, vedbend op ad murene og
  planter gennem asfalten
- **Den Røde Zone** i byens sydvestlige hjørne: et afspærret militærområde med langt flere zombier,
  fire kolosser og militærkasser med det bedste loot (flere ting pr. kasse og større chance for sjældne ting)
- Man kan klatre: hold hop nede og gå ind mod en kant i op til cirka 1,75 meters højde (kasser, biler,
  containere, busser, lave tage fra en stabel). Det koster lidt udholdenhed
- Veje op på tagene: brandtrapper i gårdene, kassestabler ved de lave huse, trapper helt op på taget i
  nogle ejendomme, og man kan springe fra tag til tag
- Rundt om byen ligger en tæt skov med spredte zombier, og banens kant er en stejl klippevæg med
  lag, fremspring og bevoksning og træer på toppen. Man kan ikke komme op ad den
- Zombier dukker først op, når en spiller er i nærheden af deres område, og forsvinder igen, når
  området er tomt, så serveren ikke arbejder på steder uden spillere (gælder begge kort)
- Jordbunden er blevet græsgrøn i stedet for sandfarvet (begge kort)
- Serveren vælger kortet: `MAP=city` i `/etc/zombie-survival.env` (opdateringen tilføjer selv linjen
  som `MAP=village`). Kortet over verden (M) følger med
- Venstre håndled er rettet lidt ud på rifler

## 0.17.4

- Spillet ser efter opdateringer hvert halve minut, mens man står på forsiden, og beder om et friskt
  svar, så en ny version bliver tilbudt uden genstart og uden forsinkelse

## 0.17.3

- I hugget drejer håndleddet ikke længere klingen over mod højre: sværdet holder sin vinkel, og armen
  fører det skråt ned fra øverst til venstre til nederst til højre

## 0.17.2

- Sværd, økse og machete skærer nu i et rigtigt snit: klingen fejer fra øverst til venstre, hen over
  billedet og ned mod højre, uden at lægge sig ned eller stikke fremad

## 0.17.1

- Sværdhugget skærer fra øverst til venstre til nederst til højre: klingen drejer helt igennem i stedet for at lægge sig ned
- Hovedskudslyden er halveret i styrke
- Træf i kroppen har ingen lyd længere

## 0.17.0

Kræver, at serveren også er 0.17.0 eller nyere.

- Med rygsækken åben vises det, der ligger på jorden i nærheden, i et vindue til højre: træk ting op i
  rygsækken (eller dobbeltklik) for at samle op, og træk ting derud for at smide dem
- Man kan se skud i våben og magasiner, før man samler dem op

## 0.16.6

- Kniven holdes lavere gennem stikket

## 0.16.5

- Nyt hug med sværd, økse og machete: op til venstre, skråt ned mod højre og tilbage
- Kniven stikker lige frem
- Slaget rammer midt i hugget i stedet for i det øjeblik, man klikker
- I luften kan man trække til siden og dreje sin bane (A/D midt i et hop), uden at miste farten fremad
- Hovedskud giver en våd, tung lyd i stedet for et pling
- Højre hånd sidder lidt længere mod venstre på pistolens greb

## 0.16.4

- Overkroppen holdes i ro, når man går og løber, så skulder og arme ikke vrider sig foran kameraet

## 0.16.3

- Lyddæmperen sidder på pistolens løb i stedet for at svæve ved siden af
- Pistolens mundingsglimt kommer fra mundingen

## 0.16.2

- På hug følger kameraet hovedet ned, så man ikke længere kigger ud gennem sin egen mave
- Underarmene ser ikke længere vredne ud: håndens drejning fordeles ud på underarmen

## 0.16.1

- Kort på M: byerne med huse, lejren, startstederne, din boks og en pil for dig selv
- Rigtig dukke-stilling: figuren bøjer knæene i stedet for at blive trykket sammen
- Andre kan se lyset fra din lommelygte (kræver opdateret server)

## 0.16.0

Zombier og skade (virker, når serveren er opdateret):

- Skaden falder med afstanden for alle skydevåben, mod både spillere og zombier
- Et hovedskud dræber stadig en almindelig zombie med det samme, men kun inden for våbnets rækkevidde
  (pistol ca. 60 m); slag i hovedet giver bare ekstra skade
- Almindelige zombier tåler mere, men slår kun 10 liv pr. slag
- Kolossen findes kun ét fast sted i hver by, har rigtig meget liv og slår 25 liv pr. slag

Også:

- Andre spilleres bevægelser vises hurtigere (kortere forsinkelse)

## 0.15.6

- Venstre hånd griber om riflens forskæfte: forskæftet ligger skråt over håndfladen, og fingrene lukker om det

## 0.15.5

- Hænderne sidder nu på våbnene, tjekket fra siden: begge hænder om pistolens greb, højre hånd på
  riflens greb og venstre under forskæftet; jagtriflen har sine egne grebspunkter

## 0.15.4

- Hænderne griber om våbnene: højre på grebet, venstre fremme på forskæftet
- Rifler holdes lidt tættere på kroppen, pistolen fremme i strakte arme

## 0.15.3

- Lysere inde i husene: skyggerne er ikke længere helt sorte (om natten er der stadig mørkt)

## 0.15.2

- Pistolen ligger rigtigt i hånden
- Egne lyde til nærkamp: kniven stikker, og sværd, økse og machete svinges
- Hovedet vipper ganske let, når man går og løber (kan slås fra under Indstillinger)
- Andre spilleres hug lyder ikke længere som skud
- Chat og beskeder ligger ikke længere oven i bjælkerne nederst til venstre

## 0.15.1

- Rigtige optagelser som skudlyd, én for hvert skydevåben
- Tallene på bjælken nederst følger hvert skud

## 0.15.0

Kræver, at serveren også er 0.15.0 eller nyere.

- Personlig boks i lejren (E ved stålskabet): 6 x 4 felter, som overlever døden
- Chat på Y
- Mere realistisk bevægelse: lavere fart, kortere hop, træghed, ingen kaninhop
- Den gule streg ved skud er væk
- Højrekliksmenuen i rygsækken følger med til den næste ting
- Rygsækken skaleres, så den altid passer på skærmen

## 0.14.2

- Musefølsomhed ligger under Indstillinger, også inde i spillet
- Stakke i rygsækken har intet loft; vægten sætter grænsen

## 0.14.1

- Kniv og sværd står op af hånden
- Riflens sigte dækker ikke længere sigtekornet; jagtriflen har kikkert
- Højreklik i rygsækken: Brug og Tag på

## 0.14.0

- Serverlisten viser hver servers version, antal spillere og svartid
- Passer versionen ikke, bliver Join til "Hent serverens version"

## 0.13.7

- Serverpakken ligger i samme udgivelse som spillet; serveren opdateres med én kommando

## 0.13.6

- Zombier taber loot (25 %); kolossen taber bedre ting
- Spillet tilbyder kun opdateringer, der passer til serverne

## 0.13.5

- Q lægger alt væk; med bare hænder går og løber man lidt hurtigere

## 0.13.4

- Jævnt kamera (ingen sløring, når man går og drejer)
- Sigtet står roligt ved rekyl; skuddene følger stadig mønstret
- Skudlydene indeholdt flere skud; nu ét skud pr. lyd
- Skudhul i stedet for en gul firkant
- Ur øverst til højre med tid til mørke og lys
- Tælleren passer efter genladning

## 0.13.3

- Tydelige advarsler for tørst, sult, blødning og brækket ben
- Rygsækken hopper ikke længere, når musen er over tingene
