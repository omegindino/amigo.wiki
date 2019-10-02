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

Firebase er third-party bakendi og þjónusta sem sameinar NoSQL geymslu sem byggir á JSON, RESTful API og Server-Sent Events (SSE) prótókol. Það býður líka upp á plugin sem tengjast beint við ýmis MV* framework.

Firebase Authentication gerir manni kleift að leyfa notendum að skrá sig inn með ýmsum leiðum. Þar á meðal er hægt að nota Google account, netfang og lykilorð, Facebook, GitHub og Twitter.

Cloud Firestore er gagnagrunnur sem er Firebase býður upp á og munum við nota hann í stað þess að sjá um eigin gagnagrunn.