# MV* og routing í Angular

## MVVM

Sú útfærsla MV* sem Angular notar kallast MVVM eða Model-View-ViewModel.

### Model

Model er sá hluti sem sér um gögn og samskipti milli annarra hluta forritsins. Í tilfelli Angular kallast modelið `service` og er búið til með skipuninni `ng generate service [Service-name]`. Services halda t.d. utan um klasa og aðferðir sem hafa þann megintilgang að sækja, skrifa og vinna með gögn.

### View

View er sá hluti sem snýr að notanda, þ.e. viðmót og útlit. View tekur við inntaki frá notanda og kemur því áfram til modelsins. Í Angular er view útfært í `.html` og `.css` skránum innan `component`-a. Það segir til um það sem snýr að notandanum og getur talað við `services`.