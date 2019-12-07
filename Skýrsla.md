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

Amigo var unnið í samræmi við *Gitflow* vinnuflæðið. Skýringarmynd af því má finna í [verkefni 2](https://github.com/omegindino/amigo/wiki/Verkefni-2). Í stuttu máli gengur það út á að tvær greinar eru alltaf til staðar, `master` og `develop`. Báðar eiga alltaf að vera í lagi. Ef vinna á að nýjum eiginleika er búin til sérstök grein með forskeytinu `feature/`, bugfix fá forskeytið `bugfix/` o.s.frv. Þessar greinar sameinast að lokum `develop` greininni þegar þær eru tilbúnar og þegar tími er kominn á að gefa nýja útgáfu út er búin til `release/`-grein sem er síðan sameinuð við `master` greinina, en þar á alltaf að vera nýjasta stabíla útgáfa vefsins hverju sinni.

Verkaskiptingin hjá okkur var ekkert sérstaklega ströng. Hver og einn tók að sér verkefni eftir þörfum, vann í því á `feature/`-grein og sameinaði það síðan `develop`-greininni þegar vinnunni var lokið. Ef einhver átti í vandræðum með eitthvað og vildi hjálp við það kom fyrir að aðrir færu inn á þá grein og ynnu að sameiginlegri lausn, þó svo að yfirleitt hafi hver og einn haft forræði yfir sínum verkefnum þó viðkomandi kunni að hafa borið ákveðin atriði undir samstarfsfélagana.

## Sérvirkni

Sérvirkni er *mjög* víðtækt hugtak og getur í raun átt við flestallt sem við gerðum. Sem dæmi mætti þó til dæmis nefna [vinalistann](https://github.com/omegindino/amigo/blob/master/src/app/app.component.ts) í hliðarvalmyndinni (sem var ekki fullkláraður sökum tímaskorts) og alla [vinnslu með prófíla](https://github.com/omegindino/amigo/blob/master/src/app/home/home.component.ts). Prófílar eru sóttir í Cloud Firestore gagnagrunninn. Síðan er farið í gegn um alla prófílana og þeir sem innihalda einhver sameiginleg áhugamál með prófíl notandans sjálfs eru settir í fylki. Þeir eru síðan settir fram á forsíðunni með `Like` og `Next` tökkum.

Hægt er að skoða hvern prófíl fyrir sig á [prófílssíðum](https://github.com/omegindino/amigo/blob/master/src/app/profile/profile.component.ts) og sé enginn prófíll valinn er hægt að nota hana til að skoða eigin prófíl.

Til að þetta virki er til staðar [auðkenningarþjónusta](https://github.com/omegindino/amigo/blob/master/src/app/auth.service.ts) sem notar Firebase og heldur utan um UID þess notanda sem skráður er inn. Auk þess er að sjálfsögðu [gagnagrunnsþjónustan](https://github.com/omegindino/amigo/blob/master/src/app/database.service.ts) sem sér um að sækja prófíla og önnur gögn í gagnagrunninn, auk þess sem hún sér um uppfærslu gagna þegar notandi breytir stillingunum sínum.

Svo má að sjálfsögðu ekki gleyma [stillingasíðunni](https://github.com/omegindino/amigo/blob/master/src/app/settings/settings.component.ts) en þangað setjum við inn prófílgögn notandans úr gagnagrunninum og gerum honum kleift að breyta þeim og senda aftur í gagnagrunninn. Helsta sérvirknin þar felst líklega í að breyta áhugamálastreng í áhugamálafylki, auk þess að láta formið virka.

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
