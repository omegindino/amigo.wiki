# Amigo

## Verkefnalýsing og virkni

Hugmyndin bakvið Amigo er sú að notendur eiga að geta kynnst vinum eða samstarfsaðilum í gegnum síðuna. Á aðalsíðunni er birt profile-spjöld hjá því fólki sem að hafa lík áhugamál og þú hefur valkost um að gera annaðhvort *like* eða *next* á manneskjuna sem var verið að sýna. *like* takkin myndi þá virka þannig að ef að notandinn sem að þú ýttir á *like* við ýtti líka á *like* við þínu profile-i mynduð þið getað sent hvor öðrum skilaboð og kynnst betur.

Ef þú varst að leita að einhverju fólki til að hjálpa þér með verkefni eða einhverskonar samstarfsaðila var hægt að fara inn á *board* síðuna og birta auglýsingu um það sem þú varst að
leita að. Aðrir notendur gætu þá séð hvað þú birtir og gátu þá sent beiðni um að vera með í verkefninu sem að þú gætir annaðhvort samþykkt eða ekki.

Það er hægt að stilla áhugamálin þín inni í stillingunum ef þú vildir bæta einhverju við eða fjarlægja. Það er líka hægt að breyta um notendamynd og allar upplýsingar um þig sem að munu birtast öðrum notendum. Hugmyndin var sú að hægt væri að forgangsraða áhugamálum þínum í stillingunum og það myndi hafa áhrif á það hvð Amigo myndi vera helst að leita að þegar það var að reyna að finna fólk sem að hefði lík áhugamál.

## Vefkerfi (stack)

Amigo er alfarið unnið í Angular 8, sem er skrifað í TypeScript og vinnur þess utan með HTML og SCSS. Öll forritun Amigo fór fram í TypeScript. Enginn bakendi er í kerfinu okkar heldur notum við Firebase-þjónustur Google fyrir auðkenningu, gagnavinnslu og -geymslu. Auðkenning fer alfarið fram í gegn um Google-reikninga og öll gögn eru geymd í Cloud Firestore. Auk þess notum við Cloud Functions til að sjá til þess að búnir séu til prófílar fyrir alla notendur og að þeim sé haldið við.

Ástæða þess að við völdum Angular fram yfir önnur kerfi var sú að við vorum í raun að gera app þar sem okkur fannst eðlilegast að stærsti hluti virkninnar yrði í framendanum. Þetta hafði þó þau áhrif að við vorum að læra á eitthvað sem við höfðum aldrei notað áður og stór hluti af þeim tíma sem tók að vinna verkefnið fór í að læra á grunnatriði Angular.

Til að vinna með Firestore í Angular notum við AngularFire 2 viðbótina. Þar að auki notum við Angular Material til að fá sem flesta tilbúna hluti fyrir viðmót vefsins. Þetta safn notuðum við í nær allar hliðar vefsins. Má nefna sem dæmi að allir takkar eru Material takkar og flestir eru þeir með táknum úr [Material](https://material.io/resources/icons/) safninu. Auk þess notum við tilbúnar útfærslur Angular Material á valmynd sem sýnir `Settings` og `Log out`-takka (&#8942;) og á hliðarvalmynd sem kemur inn frá vinstri hliðinni þegar smellt er á hamborgaratakkann (&#9776;) í vinstra horninu.

## Vinnuflæði, verkaskipting, verkþættir

## Sérvirkni

## Gagnagrunnur og gögn

Öll gögn sem við vinnum með í Amigo eru geymd í Cloud Firestore (Firebase). Þegar notandi skráir sig er búin til færsla fyrir hann í safni sem heitir `users`. Sú færsla hefur ID sem samsvarar UID (notendauðkenni) notandans og inniheldur UID, nafn og slóð að prófílmynd (allt strengir). Síðan er ætlast til að notendur bæti við þessi gögn aldri (tölu), lýsingu (streng), staðsetningu (streng) og áhugamálum (fylki strengja). Það er allt gert í gegn um `Settings`-síðuna en þar er einnig hægt að breyta nafni og prófílmynd. Áhugamál eru tekin inn sem strengur með kommu og bili (`, `) milli áhugamála og er þeim streng skipt upp í fylki strengja áður en þau eru send til Firebase.

## Stillingar og leiðbeiningar

### Stillingar

Í [src/environments/](https://github.com/omegindino/amigo/blob/master/src/environments) má finna stillingar sem notaðar eru þegar Amigo er `build`-að. [`environment.ts`](https://github.com/omegindino/amigo/blob/master/src/environments/environment.ts) lýsir þróunarumhverfi og [`environment.prod.ts`](https://github.com/omegindino/amigo/blob/master/src/environments/environment.prod.ts) `production` umhverfi. Eins og er er eini munurinn á þessum skrám Firebase stillingarnar. Hægt er að breyta þeim til að þær eigi við það Firebase project sem maður sjálfur er með (viðeigandi stillingar má finna í [Firebase Console](https://console.firebase.google.com)).

### Build

Fyrst þarf að setja upp alla nauðsynlega pakka með `npm install`.

Til að `build`-a Amigo er notuð skipunin `ng build` (`ng build --prod` fyrir `production` build). Nauðsynlegt er að nota Firebase Hosting og Cloud Firestore svo hægt sé að virkja Cloud Functions.

### Deploy

Til að setja það upp þarf að setja upp `firebase-tools` pakkann með `npm install -g firebase-tools`. Síðan þarf að færa `working directory` inn í `functions/` möppuna með `cd functions` og síðan keyra skipunina `firebase deploy`.

Í okkar `production`-umhverfi heimila öryggisreglur Cloud Firestore í `users`-safninu notendum aðeins að uppfæra skjöl sem eiga ID sem passar við UID (notendaauðkenni) þeirra. Þær eru eftirfarandi:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{user} {
      allow read;
      // Only allow user to write to their own document
      allow write: if request.auth.uid == user;
    }
  }
}
```

## Vefslóð

Hægt er að prófa Amigo á slóðinni <https://amigo-c73c8.firebaseapp.com>. Vefurinn krefst innskráningar með Google-reikningi og ber að nefna að það getur tekið nokkrar sekúndur fyrir prófíl að verða til hjá nýjum notendum.

## Skjáupptaka með virkni

## Heimildir

## Samantekt
