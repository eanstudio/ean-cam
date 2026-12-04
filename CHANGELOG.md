# Izmaiņu žurnāls

Šeit hronoloģiski fiksē lietotājam nozīmīgas izmaiņas. Jaunākās izmaiņas ir augšā. **Unreleased** sadaļā ir tikai vēl nepublicētas izmaiņas. Publicētu izmaiņu sadaļām piešķir laidiena versiju un datumu, kad ir saskaņota un atjaunināta lietotnes versija.

## [2.55.14] — 2026-12-04

### Mainīts

- Bāzes informācija pārvietota uz veikala joslu; skenējumiem, kuru vairs nav bāzē, pievienota brīdinājuma atzīme.
- Atjaunināta PWA kešatmiņas versija un saskaņota kataloga sinhronizācija ar Admin paneli.

## [2.55.13] — 2026-12-04

### Mainīts

- Svītrkodu filtra poga pārvietota darbību rindā; kameras apturēšanas laikā tā paliek redzama, bet nav aktīva.
- Noņemta rezervētā kameras josla un atbrīvota vieta skenēto preču sarakstam.
- Ātrā +1 inventūras skenēšana ir atspējota; pēc skenēšanas norāda daudzumu.
- Atjaunināta PWA kešatmiņas versija.

## [2.55.12] — 2026-12-04

### Mainīts

- Palielināts kameras skenēšanas rāmis; preču kodu dekodēšana ierobežota ar redzamo rāmja apgabalu.
- Rezerves dekodera zona tiek saskaņota ar rāmi arī pēc priekšskatījuma izmēra maiņas; veikala QR režīmā native dekoders izmanto pilnu kadru.
- Atjaunināta PWA kešatmiņas versija.

## [2.55.11] — 2026-12-04

### Mainīts

- Katalogā zināmas EAN/UPC preces apstiprina uzreiz, nezināmas — pēc diviem nolasījumiem 350 ms laikā; ITF un CODE-128 vajadzīgi divi nolasījumi 400 ms laikā.
- Native dekoders apstrādā visu kameras kadru, bet rezerves dekodera skenēšanas zona ir paplašināta.
- Skenēšanas līnija un tās spīdums ir ierobežoti kameras rāmī; atjaunināta PWA kešatmiņas versija.

## [2.55.10] — 2026-12-04

### Mainīts

- Kameras skenējumu apstiprina pēc diviem vai trim vienādiem nolasījumiem atkarībā no tā, vai prece ir katalogā; paplašināta skenēšanas josla.
- Vāja tīkla gadījumā sākuma lapu pēc trīs sekundēm mēģina atvērt no PWA kešatmiņas.
- Atjauninājuma izmaiņu aprakstu rāda pēc jaunās versijas pārlādes; atjaunināta PWA kešatmiņas versija.

## [2.55.9] — 2026-12-04

### Mainīts

- Kamera pēc noklusējuma atpazīst EAN-13, EAN-8, UPC-A un UPC-E ar derīgu kontrolciparu. ITF un CODE-128 pieejami ar vienreizējo režīmu un divu nolasījumu pārbaudi.
- UPC-A preces meklēšanai katalogā papildus pārbauda kodu ar nulli priekšā, saglabājot nolasīto UPC-A kodu.
- Atjaunināta PWA bezsaistes kešatmiņas versija.

## [2.55.8] — 2026-12-04

### Mainīts

- Kamera pēc noklusējuma pieņem tikai EAN-13 ar derīgu kontrolciparu; priekšskatījuma poga vienam skenējumam ļauj nolasīt arī citus atbalstītos formātus.
- Citiem formātiem, izņemot EAN-13, nepieciešami divi vienādi nolasījumi 500 ms laikā; manuālā koda ievade un veikala QR skenēšana saglabāta.
- Atjaunināta PWA bezsaistes kešatmiņas versija un uzlabota svītrkodu droša attēlošana.

## [2.55.7] — 2026-12-03

### Labots

- Modālie logi un atjauninājuma paziņojums pielāgoti redzamajai ekrāna zonai un klaviatūras izmaiņām; teksta ievades laukiem nodrošināts vismaz 16 px fonts.
- Ierobežoti nejauši pietuvināšanas žesti un uzlabota modāļu pogu skārienzona.
- Atjaunināta PWA bezsaistes kešatmiņas versija.

## [2.55.6] — 2026-12-03

### Mainīts

- Galvenē palielināts gaidošo darbību rādītājs un pielāgots pārējo ikonu stilam.

## [2.55.5] — 2026-12-03

### Mainīts

- Galvenē saīsināts savienojuma statuss un gaidošo darbību skaitītājs pārvietots blakus darbinieka vārdam.
- Cenu pārbaudē nepārtraukti redzamu svītrkodu atkārtoti neapstiprina; atkārtoti autorizācijas apstiprinājumi nerada lieku vibrāciju.

## [2.55.4] — 2026-12-03

### Mainīts

- Atgriežoties lietotnē, MQTT brokeru un WebRTC savienojumus pārbauda un nepieciešamības gadījumā atjauno; WebRTC pārbaudei paredzēts Admin V2.60.4.
- Augšējā joslā pievienota drošas pārlādes poga, kas saglabā lokālās darbības un brīdina par nepabeigtu ievadi un bezsaistes ierobežojumiem.
- Skenējumu un nosūtāmo darbību saglabāšana ir atomiska; pārlādes laikā tiek gaidīti iesāktie rakstījumi un apstrādāti saņemtie apstiprinājumi.

## [2.55.3] — 2026-11-16

### Mainīts

- Pēc ierīces aizmiršanas atkārtota pievienošana notiek, skenera lietotnē no jauna noskenējot veikala QR kodu.
- Ierīces pieeju piešķir Admin; skenējumu vēsture un bezsaistes rinda pēc sesijas atsaukšanas saglabājas.

## [2.55.2] — 2026-11-12

### Labots

- iOS Safari un PWA galvenei nodrošināta vismaz 28 px augšējā atkāpe, ņemot vērā ierīces drošo zonu; augšējās rindas pogas ir vismaz 44 × 44 px.
- Atjaunināta PWA kešatmiņas versija.

## [2.55.1] — 2026-11-12

### Labots

- Galvenes pogas novietotas zem iPhone drošās zonas, un to pieskāriena laukums ir vismaz 40 × 40 px.
- Atjaunināta PWA kešatmiņas versija.

## [2.55] — 2026-11-12

### Mainīts

- Atjaunināta lokālo PWA failu bezsaistes kešatmiņa: sākuma lapa, manifests, servisa darbinieks un visas ikonas.
- Saglabāta saderība ar Admin V2.58, nemainot saziņas protokolu.
- Ārējās CDN bibliotēkas un sinhronizācija joprojām var būt atkarīgas no tīkla.

## [2.54] — 2026-10-28

### Mainīts

- Izslēgtai kamerai pievienota kompakta aktivizēšanas kartīte; pēc ieslēgšanas atjaunojas pilna priekšskatījuma vieta.
- Veikala un bāzes informācija saspiesta; skenējumu rindās statusa tekstu aizstāj krāsains indikators, bet daudzums un cena rādīti kopā.
- Atjaunināta PWA kešatmiņas versija.

## [2.53] — 2026-10-28

### Mainīts

- Gaidošo sinhronizācijas darbību indikators pielāgots pārējo galvenes ikonu izmēram.
- Veikala kartītes darbība “Mainīt” novietota vertikāli centrā un vizuāli izcelta.
- Atjaunināta PWA kešatmiņas versija.

## [2.52] — 2026-10-28

### Mainīts

- Darbinieka vārds galvenē ir izteiktāks, un kameras, zibspuldzes, objektīva un iestatījumu pogas ir redzamas vienā rindā; īsais savienojuma statuss nepārklājas šauros ekrānos.
- Veikala kartītei izcelts nosaukums un pievienota norāde “Pieskarieties, lai mainītu veikalu”.
- Atjaunināta PWA kešatmiņas versija.

## [2.51] — 2026-10-28

### Mainīts

- Galvene pārveidota kompaktā premium izkārtojumā: darbinieka statuss, sinhronizācijas skaits un kameras/zibspuldzes pogas ir augšējā joslā, bet veikala nosaukums — atsevišķā pilna platuma, tekstu nepārklājošā joslā.
- Kameras objektīva maiņa un iestatījumi pārvietoti uz pieejamu papildu darbību izvēlni; tā aizveras ar Escape vai ārpusklikšķi un korekti atjauno fokusu.
- Atjaunināta PWA kešatmiņas versija.

## [2.50] — 2026-10-28

### Mainīts

- Galvenes darbību ikonas izvietotas atsevišķā 44 px joslā; darbinieka/savienojuma statuss un veikala nosaukums atrodas zem tās, lai tekstu neaizsegtu pogas.
- Atjaunināta PWA kešatmiņas versija.

## [2.49] — 2026-10-28

### Labots

- Darbinieka, veikala un savienojuma teksts galvenē tiek ierobežots pieejamajam platumam, lai nepārklātos ar darbību ikonām.
- Mobilajos ekrānos galvenes ikonu pogas samazinātas līdz 40 px, vienādi visām pogām, lai atbrīvotu vietu nosaukumam.
- Atjaunināta PWA kešatmiņas versija.

## [2.48] — 2026-10-28

### Mainīts

- Gaidošo sinhronizācijas darbību indikators galvenē noformēts kā pārējās ikonas; smilšu pulkstenis un skaits vairs nepārklājas, bet skaits virs 99 tiek rādīts kā `99+`.
- Atjaunināta PWA kešatmiņas versija.

## [2.47] — 2026-10-27

### Mainīts

- Cenu zīmju režīmā pirms katalogā neatrasta EAN saglabāšanas parādīts apstiprinājums ar pilnu nolasīto kodu; atcelšana neko nesaglabā.
- Ja preču bāze nav sinhronizēta šim veikalam, APP skaidri ziņo par bāzes nepieejamību un neveido cenu zīmi.
- Atjaunināta PWA kešatmiņas versija.

## [2.46] — 2026-10-27

### Labots

- Natīvais `BarcodeDetector` un `html5-qrcode` tagad skenē tikai redzamā kameras rāmī; natīvais detektors ņem vērā arī video attēla apgriešanu.
- Atjaunināta PWA kešatmiņas versija.

## [2.45] — 2026-10-14

### Labots

- Veikala QR saites vairs netiek uztvertas kā preces; pēc derīga QR koda nolasīšanas kamera tiek apturēta un pievienots cooldown, lai novērstu tūlītēju atkārtotu nolasīšanu.
- “Jau esi veikalā” paziņojums redzams 2,5 sekundes un pavada brīdinājuma signāls; aizverot QR režīmu, parastajai skenēšanai ir 2 sekunžu cooldown.
- Atjaunināta PWA kešatmiņas versija.

## [2.44] — 2026-10-14

### Mainīts

- iPhone Safari/PWA svītrkodu skenēšanai pievienots ZXing-C++ `BarcodeDetector` polifils, 720p/30 kadru plūsma, iespējamais nepārtrauktais fokuss un 1,5× tuvinājums.
- Paātrināts natīvās un `html5-qrcode` noteikšanas cikls; veikala QR maiņai labota iPhone kameras izvēle un skenēšanas plūsma.
- Atjaunināta PWA kešatmiņas versija.

## [2.43] — 2026-10-12

### Mainīts

- Skeneris izmanto pārlūka `BarcodeDetector`, ja pieejami visi vajadzīgie svītrkodu formāti; citādi automātiski izmanto `html5-qrcode`.
- Atjaunināta PWA kešatmiņas versija.

## [Unreleased]

### Mainīts

- APP V2.42: ierīces pieejas derīguma termiņu nosaka administrators (8 h, 24 h vai 7 dienas) un to saņem kopā ar apstiprinājumu; ja termiņš nav norādīts, paliek 24 h.
- APP V2.41: katalogam pievienota satura versija un atomiska delta sinhronizācija; telefons ziņo veikala bāzes versiju, lai Admin var izlaist nemainītu katalogu vai sūtīt tikai jaunas/mainītas preces.
- APP V2.40: veikala QR skenēšana vairs neizmanto Android WebView eksperimentālo `BarcodeDetector`; pāriet uz HTML5-Qrcode JavaScript dekoderu un lielāku QR nolasīšanas apgabalu, nemainot EAN skenēšanas iestatījumus.
- APP V2.39: noliktavas atlikuma redzamību visos skenera režīmos kontrolē Admin veikala iestatījums; cenu pārbaudes rezultāta kartīte paliek redzama līdz nākamajam skenējumam.
- Skenēšanas rezultātos, ja režīmam Admin atļāvis atlikuma rādīšanu, atlikums tiek attēlots arī kā nulle vai skaidri norādīts kā trūkstošs/nederīgs.
- Cenu zīmju dublikāta noraidījums no admin tagad tālrunī parāda brīdinājumu un izņem tikai noraidīto lokālo mēģinājumu; tas vairs netiek kļūdaini attēlots kā sinhronizēts.
- iPad/iPhone skenēšanai palielināts kameras attēla un QR/EAN nolasīšanas laukums, samazināts dekodēšanas biežums, lai ierīce spētu apstrādāt augstākas izšķirtspējas attēlu bez pārslogojuma.
- iPad/iPhone kamera tagad tiek palaista Full HD izšķirtspējā ar nepārtrauktu fokusu (iepriekš ~640x480), lai varētu nolasīt veikala QR un svītrkodus.
- Uzlabota veikala QR skenēšana iPad/iPhone: kameras atļauja tiek pieprasīta pirms skenēšanas, pievienots vienkāršāks kameras palaišanas mēģinājums un rādīts kameras kļūdas iemesls.
- Pievienota lietotnes instalēšanas josla: Android ierīcēs poga "Instalēt", iPhone/iPad — instrukcija (Kopīgot → Add to Home Screen). Josla neparādās instalētā lietotnē un to var aizvērt.
- Labota iPhone/iPad problēma: pēc "Add to Home Screen" instalētā lietotne zaudēja veikala QR saiti un klusi pieslēdzās noklusējuma veikalam, tāpēc administrators neredzēja pieprasījumu. Tagad, ja veikals nav izvēlēts, lietotne pirms vārda ievades piedāvā noskenēt veikala QR vai ielīmēt saiti; PWA manifests arī iekļauj izvēlēto veikalu sākuma adresē.
- Preču bāzes izsūtīšana vairākiem tālruņiem optimizēta: katalogs tiek sagatavots un saspiests (gzip) vienu reizi, daļas ir lielākas, vienlaikus tiek apkalpoti ne vairāk kā 2 tālruņi, un tālrunis ar jau aktuālu bāzi to automātiski nesaņem atkārtoti. Vecākas lietotnes versijas turpina saņemt nesaspiestu bāzi.
- Skeneris V2.32 (nepieciešams kopā ar admin V2.35), atjaunināta PWA kešatmiņas versija.
- Skenera galvenais ekrāns ir fiksēts tālruņa redzamajā augstumā; ritinās tikai skenēto preču saraksts.
- Sarakstā katrā režīmā saglabā un rāda pēdējās 50 preces. Inventūras rindai pieskaroties, daudzumu var labot uzreiz, un korekcija tiek sinhronizēta ar admin paneli.
- Pievienota vecāku šī veikala inventūras skenējumu meklēšana pēc nosaukuma vai svītrkoda visā tālruņa lokālajā vēsturē, lai arī ārpus pēdējām 50 rindām varētu izlabot daudzumu bez admin paneļa.
- Cenu zīmju un pārcenošanas daudzums arī labošanas laikā paliek fiksēts uz 1.
- Atjaunināta PWA kešatmiņas versija.

### Lokāli testēts, nav publicēts

- Admin paneļa veikalu profilu pārslēgšana, izveide, pārdēvēšana un arhivēšana/atjaunošana.
- Admin paneļa rīkjoslas un preču bāzes statusa attēlojuma uzlabojumi.
- Veikala izveides dialogam pievienota atcelšana un aizvēršana ar Escape.
- Admin panelī kļūdas un brīdinājumi redzami atsevišķā, katram veikalam lokāli saglabātā paziņojumu cilnē; piekļuves pieprasījumi paliek redzami virs cilnēm.

## [2.30] — 2026-10-07

### Mainīts

- PWA atjauninājumam tiek piedāvāts īss laidiena apraksts ar izvēli atjaunināt tagad vai atlikt; lietotne nepārlādējas bez lietotāja apstiprinājuma.
- Atvērta un redzama lietotne pārbauda jaunu versiju aptuveni reizi minūtē un, atgriežoties priekšplānā, lai aktīva sesija varētu saņemt atjauninājuma piedāvājumu bez manuālas pārlādes.
- Pēc apstiprinātas atjaunināšanas lapa pārlādējas, bet atjauninājums nemaina lokāli saglabāto skenējumu rindu.
- Atjaunināta PWA kešatmiņas versija.

## [2.29] — 2026-10-06

### Mainīts

- Kameras objektīva pārslēgšanas poga atgriezta augšējā joslā; tā kļūst aktīva, ja ierīcei ir pieejamas vairākas kameras.
- Ātrā +1 režīma pogas tekstam rezervēts nemainīgs platums un noņemta nospiešanas mērogošanas animācija, lai pārslēgšana vizuāli neraustītos.
- Atjaunināta PWA kešatmiņas versija.

## [2.28] — 2026-10-06

### Mainīts

- Samazināta augšējās joslas pārblīvētība; kameras izvēle pieejama iestatījumos, un savienojuma statuss ir nolasāms arī tekstā.
- Izkārtojums pielāgots šauriem un ainavas ekrāniem; mazā augstumā lapa ritinās, nevis nogriež vadīklas un skenējumu sarakstu.
- Ātrās skenēšanas slēdzim ir saprotamāks nosaukums un ieslēgšanas stāvoklis; sinhronizācijas statusu un katra skenējuma nosūtīšanas stāvokli var izlasīt arī bez paļaušanās uz krāsu.
- Dialogiem pievienoti pieejami nosaukumi, tastatūras Escape aizvēršana, fokusa pārvaldība un lielāki aizvēršanas mērķi; kustību samazina sistēmas “reduced motion” iestatījums, un pārlūkā ir atļauta pietuvināšana.
- Atjaunināta PWA kešatmiņas versija.

## [2.27] — 2026-10-06

### Mainīts

- Kameras ieslēgšanas un izslēgšanas poga pārvietota uz augšējo vadības joslu un noformēta tāpat kā pārējās darbību pogas, lai neaizsegtu skenēšanas zonu.
- Atjaunināta PWA kešatmiņas versija, lai instalētā lietotne saņemtu jauno izkārtojumu.

## [2.26] — 2026-10-06

### Pievienots

- Skenerī pievienota manuāla kameras ieslēgšanas un izslēgšanas poga; izvēle tiek saglabāta šajā ierīcē.

### Mainīts

- Kataloga saņemšana apstrādā daļu skaitu, neatverot visu iepriekš saņemto daļu saturu katrā solī.
- Lokālais admin sūta līdz četrām kataloga daļām paralēli, joprojām gaidot katras daļas apstiprinājumu un saglabājot atkārtotus mēģinājumus.
- Iestatījumu loga vadīklas vizuāli saskaņotas ar pārējo lietotnes saskarni.
- Atjaunināta PWA kešatmiņas versija.

## [2.25] — 2026-10-06

### Pievienots

- Jaunai ierīcei, pirmo reizi pieprasot autorizāciju lokālajā admin panelī, automātiski tiek nosūtīts pilns preču katalogs. Ja katalogs vēl nav ielādēts, nosūtīšana gaida tā ielādi.
- Skenerī redzams admin paneļa nosūtītais `DataToScaner.txt` faila datums un saņemtā kataloga izmaiņu kopsavilkums.

### Mainīts

- Kataloga daļas tiek nosūtītas ar saņēmēja apstiprinājumu un atkārtoti mēģinājumi tiek veikti, ja apstiprinājums nepienāk. Tālrunis aizvieto katalogu tikai pēc pilnas, pārbaudītas pārraides.
- Skenera augšējā joslā pārkārtota darbinieka un veikala informācija un pārvietota veikala maiņas poga.
- Palielināti biežāk lietoto skenera vadības elementu skārienmērķi.
- Atjaunināta servisa darbinieka kešatmiņas versija, lai uzstādītās PWA varētu pārņemt jaunāko lietotnes sākuma lapu.

## [2.24] — 2026-10-06

### Pievienots

- Skenera lietotnē pievienota veikala maiņa, noskenējot admin panelī izveidotu veikala QR kodu.
- Skenējumi un bezsaistes nosūtīšanas darbības tiek piesaistītas veikala ID, lai tās netiktu nosūtītas citam veikalam pēc pārslēgšanas.

### Mainīts

- Admin panelis izņemts no pašreizējās GitHub Pages publikācijas. `admin.html` paliek lokālai testēšanai un ir izslēgts no turpmākiem Git papildinājumiem.

## [2.23] — 2026-10-06

### Pievienots

- Skenerim ātrais inventūras režīms, režīmu krāsu kodēšana, skenēšanas vizuālais signāls, svītrkodu skatītājs un akumulatora diagnostika.
- Admin panelim inventūras progresa josla, tabulas blīvuma pārslēgs, dublikātu apvienošana, atlikumu starpību audits, cenu zīmju druka un automātiska sesijas rezerves kopēšana.
- Admin panelim pievienots skeneru akumulatora līmeņa attēlojums.

## [2.22] — 2026-10-06

### Mainīts

- Uzlaboti tabulu rindu, filtru, cilņu, apakšējās rīkjoslas un modālo logu hover stāvokļi gaišajā un tumšajā tēmā.
