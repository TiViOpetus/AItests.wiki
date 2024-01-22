# Neuroverkkojen testausta

Näillä sivuilla tarkastellaan JavaScript-pohjaisten neuroverkkokirjastojen toimintaa. Tutkittavana on kolme eri kirjastoa:
* Brain.js
* Synaptic.js
* TensorFlow

Kaksi ensimmäistä kirjastoa ovat melko vanhoja ja niitä ei ole enää kehitetty aktiivisesti. **Brain.js** ei toimi repositorion ohjeiden mukaisella tavalla **Node.js**-sovelluksessa. Osa sen käyttämistä komponenteista on vanhentunut ja kirjaston asentaminen generoi runsaasti virheilmoituksia. **Html**-sivulle upotettu JavaScript-koodi sen sijaan toimii ilmoitetulla tavalla. **Synaptic.js**:n repositorion ohjeet ovat nekin osin virheellisiä, mutta kirjaston koodi toimii kuitenkin, kun neuroverkko luodaan kirjaston **Architect**-luokan avulla.

## Esimerkkikoodit
Seuraavissa esimerkeissä käytetään XOR-funktiota mallin (neuroverkon) opettamiseen. Funktiota  käytetään useimmissa tekoälyesimerkeissä. Tämän loogisen funktion totuusarvotaulukko on seuraava:

| Input A | Input B | Output |
|---|---|---|
0 | 0 | 0
1 | 0 | 1
0 | 1 | 1
1 | 1 | 0





