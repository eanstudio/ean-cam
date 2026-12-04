# EAN Skeneris

EAN Skeneris ir mobilā svītrkodu skenera tīmekļa lietotne (PWA). Tā darbojas pārlūkā un var tikt instalēta tālrunī. Android APK izveidei repozitorijā ir GitHub Actions darbplūsma.

## Projekta statuss

- Skenera V2.55 laidienā atjaunināta lokālo PWA resursu bezsaistes kešatmiņa; saziņas protokols paliek saderīgs ar Admin V2.58.
- Publiskā lietotne ir skeneris (`index.html`) kopā ar manifestu, servisa darbinieku un ikonām.
- Admin panelis tiek uzturēts atsevišķā privātajā `ean-cam-admin` repozitorijā un nav šī publiskā repozitorija daļa. Admin faili (`admin.html`, `admin.css`, `admin.js`, `admin-*.js`) ir ignorēti ar `.gitignore`, un tiem šeit nav jāatrodas.
- Šī repozitorija `CHANGELOG.md` ir publiskās skenera/PWA lietotnes žurnāls. Admin paneļa izmaiņas dokumentē tikai privātajā `ean-cam-admin/CHANGELOG.md`.
- Admin panelis glabā profilus un iestatījumus pārlūka lokālajā krātuvē. Tie ir pieejami tikai tajā pašā pārlūkā un ierīcē.

> **Svarīgi:** repozitorijs ir publisks, un agrāk publicēta `admin.html` versija joprojām var būt apskatāma Git vēsturē. Faila izņemšana no pašreizējās vietnes neizdzēš tā iepriekšējos GitHub ierakstus. Panelī nav jāglabā paroles, API atslēgas vai cita slepena informācija.

## Darbinieka lietotnes lietošana

1. Atver publisko EAN Skeneris vietni HTTPS adresē un, ja vēlies, instalē to tālrunī.
2. Sāc darbinieka sesiju un izvēlies vajadzīgo skenēšanas režīmu.
3. Lai pārietu uz citu veikalu, nospied **Mainīt veikalu** un noskenē šī veikala QR kodu, kas izveidots admin panelī.
4. Ja ierīcei konkrētajā veikalā nepieciešams apstiprinājums, autorizē to admin panelī.
5. Kameru vari ieslēgt vai izslēgt, kā arī pārslēgties starp pieejamajiem objektīviem ar pogām augšējā joslā; objektīva pārslēgšanas poga ir neaktīva, ja ierīcei pieejama tikai viena kamera. Zibspuldze ir pieejama turpat, bet kameras nosaukumu vari apskatīt iestatījumos.
6. Inventūrā pēc preces skenēšanas norādi daudzumu; agrāk saglabātais ātrās +1 skenēšanas iestatījums vairs netiek izmantots.
7. Ja savienojums pēc zvana vai atgriešanās lietotnē neatjaunojas, augšējā joslā izvēlies **Atjaunot savienojumu**. Lietotne droši pabeidz iesāktās datu saglabāšanas un pārlādējas; nenosūtītās darbības paliek ierīcē. Nepabeigta ievade var tikt zaudēta. Bezsaistē ārējās bibliotēkas pēc pārlādes var nebūt pieejamas.
8. Augšējā joslā pie darbinieka vārda smilšu pulkstenis rāda nosūtīšanu gaidošo darbību skaitu. Savienojuma statuss norāda pieejamu sakaru kanālu, nevis garantē, ka admin panelis ir atvērts. Cenu pārbaudē vienu un to pašu nepārtraukti redzamu svītrkodu atkārtoti neapstiprina; lai to pārbaudītu vēlreiz, izņem kodu no kameras skata un tad noskenē no jauna.

Kamera pēc noklusējuma pieņem EAN-13, EAN-8, UPC-A un UPC-E ar derīgu kontrolciparu. Ja UPC-A katalogā nav atrodams, tiek meklēts arī 13 ciparu kods ar nulli priekšā; skenējumā saglabā nolasīto kodu. Lai vienreiz noskenētu 14 ciparu ITF (EAN-14) vai CODE-128, darbību rindā nospied **EAN / UPC**: poga rāda **VISI (1x)**. Katalogā atrastu EAN/UPC kodu pieņem pēc viena nolasījuma; nezināmam EAN/UPC vajadzīgi divi vienādi nolasījumi 350 ms laikā, bet ITF un CODE-128 — divi 400 ms laikā. Pēc skenējuma vai 20 sekundēm atkal tiek izmantots EAN / UPC filtrs. Filtrs atiestatās arī, apturot vai pauzējot kameru vai mainot skenera režīmu vai pārlūka cilni. Ar pogu **KODS** joprojām var ievadīt arī īsus preču kodus.

Preču skenēšana izmanto zaļā rāmja apgabalu; veikala QR režīmā native dekoders izmanto pilnu kadru. Rezerves dekoderā priekšskatījums tiek pielāgots rāmja izmēriem, tāpēc attēla proporcijas var atšķirties no kameras oriģināla.

Kataloga meklētājā kodu, ko nevar attēlot kā svītrkodu, nemainot tā vērtību, rāda kā tekstu ar brīdinājumu.

QR kodā ir veikala ID un attēlojamais nosaukums. Šī informācija nav šifrēta un nav piekļuves parole.

## Preču bāzes sinhronizācija

APP katram aktīvajam veikalam saglabā kataloga SHA-256 satura versiju un atsevišķu izmaiņas versiju un ziņo tās Admin panelim. Sakrītot versijām, produktus atkārtoti nesūta. Tikai jaunu/mainītu preču delta izmanto, ja tālruņa sākuma versijas atbilst, dzēšanu nav un izmaiņu ir mazāk par 50% kataloga; citādi sūta pilnu katalogu. Pilnu katalogu kopā ar abām versijām piemēro atomiski, saglabājot arī tukšus nosaukumus un noņemot vecos EAN. Nepabeigta vai nederīga pārraide veco katalogu nemaina; kataloga transakcija neaiztiek skenējumu vēsturi vai gaidošo sinhronizācijas rindu. Vecāks Admin var turpināt sūtīt esošajā formātā.

## Lokāla palaišana

Nepieciešams Python 3. Projekta tīmekļa daļai nav vajadzīgs kompilācijas solis vai `npm install`.

Atver `D:\Projekti\EAN Studio\EAN Studio.code-workspace`, lai vienā VS Code logā strādātu ar publisko PWA un privāto admin projektu. Faili paliek savos atsevišķajos repozitorijos; tie netiek kopēti vai sinhronizēti.

PowerShell terminālī palaid katru projektu no tā mapes atsevišķi:

```powershell
# Publiskais skeneris
Set-Location "D:\Projekti\EAN Studio\ean-cam"
python -m http.server 8000
```

```powershell
# Privātais admin panelis
Set-Location "D:\Projekti\EAN Studio\ean-cam-admin"
python -m http.server 8001
```

Pārlūkā atver skeneri <http://localhost:8000/> vai lokālo admin paneli <http://localhost:8001/admin.html>.

Kamerai un servisa darbiniekam vajadzīgs drošs konteksts — publiskajā vidē HTTPS, lokālā testēšanā `localhost`. Privātais admin panelis pēc atsevišķas repozitorija piekļuves klonējams savā mapē; tas netiek iegūts, klonējot publisko `ean-cam`.

Admin paneļa labās puses panelī cilne **Notikumi** rāda skenēšanas un administrēšanas vēsturi, bet **Paziņojumi** saglabā kļūdas un brīdinājumus atsevišķi katram veikalam šajā pārlūkā. Paziņojumu var atzīmēt kā izskatītu; tas paliek sarakstā, līdz tiek iztīrīti izskatītie ieraksti. Gaidītie tālruņu piekļuves pieprasījumi paliek redzami virs abām cilnēm.

## PWA instalēšana

- Android ierīcē atver vietni pārlūkā Chrome un pārlūka izvēlnē izvēlies **Install app**. Ja šī izvēle nav pieejama, izmanto **Add to Home screen**.
- iPhone/iPad ierīcē atver vietni Safari un izvēlies **Share → Add to Home Screen**.
- Pēc lietotnes atjaunināšanas atver to tiešsaistē vai pārlādē lapu, lai pārlūks saņemtu jauno versiju.

Servisa darbinieks instalēšanas laikā kešo sākuma lapu, manifestu, servisa darbinieku un visas lokālās ikonas. Pēc sekmīgas instalēšanas šie resursi ir pieejami bezsaistē. Tas nenozīmē, ka visas funkcijas ir pieejamas bez interneta: ārējās CDN bibliotēkas var nebūt pieejamas bezsaistē, un kataloga atjaunināšanai un sinhronizācijai vajadzīgs savienojums. Skenējumi un neizsūtītās darbības tiek glabātas ierīcē, līdz tās var sinhronizēt.

Ja sākuma lapas ielāde tīkla kļūdas vai lēna savienojuma dēļ nepabeidzas trīs sekundēs, lietotne mēģina atvērt iepriekš kešoto lapu. Atjauninājuma izmaiņu apraksts tiek rādīts pēc apstiprināšanas un sekmīgas pārlādes.

## Admin paneļa veikalu profili

Šī sadaļa attiecas uz privāto `ean-cam-admin` paneli, nevis publisko skenera vietni.

1. Izvēlies profilu vai izveido jaunu veikalu. Veikalu nosaukumi var atkārtoties, jo katram profilam ir savs nemainīgs ID.
2. Pārdēvēšana nemaina veikala ID. Admin panelī redzamais veikala QR kods satur ID un nosaukumu.
3. Profila dzēšana to arhivē, nevis neatgriezeniski izdzēš. Arhivētu profilu var atjaunot ar to pašu ID.
4. Pārslēdzoties starp profiliem, paneļa dati un saziņas kanāls tiek atlasīti attiecīgajam veikalam.

Profilu un iestatījumu glabāšana ir lokāla pārlūka `localStorage`; skenējumu dati tiek glabāti pārlūka `IndexedDB`. Šie dati netiek automātiski dublēti vai pārvietoti uz citu datoru. Pārlūka datu tīrīšana var tos neatgriezeniski izdzēst.

Kad admin panelī atkārtoti ielādē un izsūta pilnu `DataToScaner.txt` katalogu, tālrunis to saņem pa apstiprinātām daļām (gzip saspiestas pa 800 precēm, ja pārlūks to atbalsta, citādi 200 nesaspiestas) un aizvieto iepriekšējo katalogu tikai pēc visu daļu saņemšanas. Katalogs tiek sagatavots un saspiests vienu reizi visiem tālruņiem; vienam tālrunim admin sūta līdz četrām daļām paralēli, gaidot apstiprinājumu, un vienlaikus apkalpo ne vairāk kā divus tālruņus (pārējie gaida rindā). Nepilnas pārraides vai nederīga/tukša faila gadījumā iepriekšējais katalogs paliek. Skenerī redzams admin paneļa nosūtītais `DataToScaner.txt` faila datums un jauno, mainīto un noņemto preču skaits. Admin panelis automātiski nosūta pilnu katalogu ierīcei tās pirmajā autorizācijas pieprasījumā; ja ierīcei jau ir tāda paša `DataToScaner.txt` datuma katalogs, tas netiek sūtīts atkārtoti. Ja katalogs vēl nav ielādēts, pieprasījums tiek gaidīts līdz faila ielādei.

## Datu un drošības ierobežojumi

- Saziņai tiek izmantoti publiski MQTT brokeri. Veikala ID nodala tēmas, taču tas nav noslēpums un pats par sevi nenodrošina piekļuves kontroli vai šifrēšanu.
- QR kods nav šifrēts. Neizmanto to paroļu vai citu slepenu datu pārsūtīšanai.
- Ierīču apstiprināšana lietotnē nav pielīdzināma servera autentifikācijai. Neievieto sistēmā datus, kam nepieciešama garantēta konfidencialitāte.
- Admin paneļa lokālie dati ir piesaistīti pārlūka profilam un origin. Piekļuvei no cita datora vai pārlūka tie automātiski nepārceļas.

## Android APK izveide

`.github/workflows/build-apk.yml` sagatavo tīmekļa resursus, izveido Android projektu un būvē debug APK. Darbplūsmu var palaist manuāli GitHub Actions sadaļā (**workflow_dispatch**) vai ar izmaiņu publicēšanu `main`/`master` zarā. Gatavais APK tiek pievienots darbplūsmas palaidiena artefaktiem 14 dienas.

Admin panelis APK būvēšanas darbplūsmā nav iekļauts.

## Galvenie faili

| Fails | Nozīme |
| --- | --- |
| `index.html` | Skenera lietotne un tās lietotāja saskarne |
| `manifest.json` | PWA nosaukums, sākuma adrese un instalēšanas ikonas |
| `sw.js` | Lokālo PWA resursu kešošana un bezsaistes sākuma lapas atgriešana |
| `icons/` | PWA un iOS ikonas |
| `.github/workflows/build-apk.yml` | Android debug APK izveides darbplūsma |
| `CHANGELOG.md` | Lietotājam nozīmīgo izmaiņu vēsture |

## Versijas un izmaiņu žurnāls

`CHANGELOG.md` uztur īsu, hronoloģisku lietotājam redzamo izmaiņu sarakstu. Nepublicētas izmaiņas liek sadaļā **Unreleased**; laidiena sadaļai piešķir versiju un datumu tikai tad, kad versija tiešām ir publicēta.

Skenera (`index.html`) versija ir `V2.32`, admin panelim ir sava numerācija privātajā repo, bet `package.json` norāda `1.0.0`; projektā vēl nav viena automatizēta versijas avota. Tādēļ šie skaitļi nav uzskatāmi par savstarpēji saskaņotu laidiena versiju.
