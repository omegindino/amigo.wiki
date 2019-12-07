# Amigo

## Verkefnalýsing og virkni

Hugmyndin bakvið Amigo er sú að notendur eiga að geta kynnst vinum eða samstarfsaðilum í gegnum síðuna. Á aðalsíðunni er birt profile-spjöld hjá því fólki sem að hafa lík áhugamál og þú hefur valkost um að gera annaðhvort *like* eða *next* á manneskjuna sem var verið að sýna. 

## Vefkerfi (stack)

Amigo er alfarið unnið í Angular 8, sem er skrifað í TypeScript og vinnur þess utan með HTML og SCSS. Öll forritun fór fram í TypeScript. Enginn bakendi er í kerfinu heldur er notast við Firebase-þjónustur Google fyrir auðkenningu og gagnavinnslu og -geymslu. Auðkenning fer fram í gegn um Google reikninga og öll gögn eru geymd í Cloud Firestore. Auk þess notum við Cloud Functions til að sjá til þess að búnir séu til prófílar fyrir alla notendur og að þeim sé haldið við.

Ástæða þess að við völdum Angular fram yfir önnur kerfi var sú að við vorum í raun að gera app þar sem okkur fannst eðlilegast að stærsti hluti virkninnar yrði í framendanum. Þetta hafði þó þau áhrif að við vorum að læra á eitthvað sem við höfðum aldrei notað áður og stór hluti af þeim tíma sem tók að vinna verkefnið fór í að læra á grunnatriði Angular.

Til að vinna með Firestore í Angular notum við AngularFire 2 viðbótina. Þar að auki notum við Angular Material til að fá sem flesta tilbúna hluti fyrir viðmót vefsins. Þetta safn notuðum við í nær allar hliðar vefsins. Má nefna sem dæmi að allir takkar eru Material takkar og flestir eru þeir með táknum úr [Material](https://material.io/resources/icons/) safninu. Auk þess notum við tilbúnar útfærslur Angular Material á valmynd sem sýnir `Settings` og `Log out`-takka (&#8942;) og á hliðarvalmynd sem kemur inn frá vinstri hliðinni þegar smellt er á hamborgaratakkann (&#9776;) í vinstra horninu.

## Vinnuflæði, verkaskipting

## Sérvirkni

## Gagnagrunnur og gögn

## Stillingar og leiðbeiningar

## Vefslóð

Hægt er að prófa Amigo á slóðinni <https://amigo-c73c8.firebaseapp.com>. Vefurinn krefst innskráningar með Google-reikningi og ber að nefna að það getur tekið nokkrar sekúndur fyrir prófíl að verða til hjá nýjum notendum.

## Skjáupptaka með virkni

## Heimildir

## Samantekt
