# MV* og routing í Angular

## MVVM

Sú útfærsla MV* sem Angular notar kallast MVVM eða Model-View-ViewModel.

### Model

Model er sá hluti sem sér um gögn og samskipti milli annarra hluta forritsins. Í tilfelli Angular kallast modelið `service` og er búið til með skipuninni `ng generate service [Service-name]`. Services halda t.d. utan um klasa og aðferðir sem hafa þann megintilgang að sækja, skrifa og vinna með gögn.

### View

View er sá hluti sem snýr að notanda, þ.e. viðmót og útlit. View tekur við inntaki frá notanda og kemur því áfram til modelsins. Í Angular er view útfært í `.html` og `.css` skránum innan `component`-a. Það segir til um það sem snýr að notandanum og getur talað við `services`.

### ViewModel

ViewModel kemur í staðinn fyrir `controller` í MVC. ViewModel heldur utan um klasa, eigindi og aðferðir sem tengjast sínu `view`-i. ViewModel þekkir ekki til `view`-sins en er þó tengt því og virkar svipað `model`-i. Hægt er að nálgast eigindi og aðferðir þess á beinan hátt úr `view`-inu. ViewModel getur því m.a. virkað sem eins konar brú milli `model`-s og `view`-s. Í Angular er ViewModel útfært í `.ts` skrám innan `component`-a.

## Routing

Routing gerir notanda kleift að flakka milli `view`-a. Angular er með eigið client-side routing sem líkir eftir hefðbundnu routing og `navigation` í vöfrum (sem er yfirleitt server-side). Angular `Router` sér um að sýna rétt `view` miðað við þá slóð sem er slegin inn í vafrann, að sjá um að bakk- og áfram-takkarnir virki sem skyldi og uppfæra slóðina í vafranum.

## Firebase

Firebase er third-party bakendi og er þjónusta sem að sameinar JSON-byggt NoSQL geymslu, RESTful API og Server-Sent Events (SSE) reglu innsetningu. Það býður líka upp á plugins sem að tengjast beint í mörg MV* framework.
Það þarf að búa til ```repository``` sem að mun sjá um firebase database ```event responses``` Til þess að tengjast ```view model``` frá gagnagrunninum getur maður bætt við ```listener``` sem að hlustar á ```firebase database reference```. Svo í ```view model``` verðum við að reference-a repository-ið. Síðast inni í ```view``` verðum við að bæta við ```observer``` sem að halda öllu updated.

Með Firebase Authentication getur maður leift notendum að skrá sig inn með fleiri en einni leið, meðalannars gmail og password, facebook, github eða Twitter login.
Til að geyma gögn notar Firebase cloud firestore svo að maður þarf ekki að búa til gagnagrunn alveg frá grunni. 