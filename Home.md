# Neuroverkkojen testausta

Näillä sivuilla tarkastellaan JavaScript-pohjaisten neuroverkkokirjastojen toimintaa. Tutkittavana on lähinnä kaksi eri kirjastoa:
* Brain.js
* Synaptic.js

Kolmantena vaihtoehtona voisi käyttää laajaa TensorFlow-kirjastoa, mutta se vaatisi perusteellisempaa syventymistä tekoälysovellusten taustalla olevaan matematiikkaan.

Kaksi ensimmäistä kirjastoa ovat melko vanhoja ja niitä ei ole enää kehitetty aktiivisesti. Ne ovat kuitenkin rakenteeltaan ja käytöltään suhteellisen suoraviivaisia. **Brain.js** ei toimi repositorion ohjeiden mukaisella tavalla **Node.js**-sovelluksessa. Osa sen käyttämistä komponenteista on vanhentunut ja kirjaston asentaminen generoi runsaasti virheilmoituksia. **Html**-sivulle upotettu JavaScript-koodi sen sijaan toimii ilmoitetulla tavalla. **Synaptic.js**:n repositorion ohjeet ovat nekin osin virheellisiä, mutta kirjaston koodi toimii, kun neuroverkko luodaan kirjaston **Architect**-luokan avulla. Perusesimerkeissä kirjaston käytöstä on joitakin virheitä, jotka vaikeuttavat sen käyttöönottoa. 

# Terminologiasta
Tekoäly (Artificial Intelligence, AI) tarkoittaa kaikkea tietokoneella tapahtuvaa ihmisen logiikkaa ja ajattelua matkivaa laskentaa. Koneoppiminen (Machine Learning) on sen osa-alue, jossa tietokoneohjelma mallintaa jotain ilmiötä. Neuroverkot ovat olennainen osa koneoppimiseen kehitetyistä malleista ja ohjelmointitekniikoista. Ne eivät kuitenkaan ole modernin koneoppimisen ainoa tekniikka. Usein parempiin ja nopeampiin malleihin päästään käyttämällä muita tekniikoita. Muiden mallien käytössä ongelmaksi saattaa muodostua se, ettei tutkittavaa ilmiötä ymmärretä riittävästi oikean tekniikan tai työvälineen valitsemiseksi. Näissä tilanteissa ja erityisesti internetistä kerättyjen valtavien tietomassojen (big data) käsittelyssä neuroverkot ovat käytetyin menetelmä.

## Perinteinen mallinnus
Aikaisemmin pyrittiin rakentamaan malli tai algoritmi kuvaamaan sitä, miten tunnetuista lähtötiedoista saadaan mahdollisimman hyvin todellisuutta kuvaavat lopputulokset. Esimerkiksi maan vetovoiman aiheuttama voima kappaleeseen saadaan laskettua sen massasta kaavalla `F = ma`, jossa m on kappaleen massa (kg), ja a maan vetovoiman aiheuttama kiihtyvyys, josta käytetään myös nimitystä normaaliputoamiskiihtyvyys (g = 9,8 m/s²). Mallin avulla, kun massa tiedetään, pystytään laskemaan kappaleen aiheuttama voima. Esim. 10 kg paino aiheuttaa 98 N voiman. 1 N (Newton) = 9,8 kgm/s². Tuloksen saamiseksi pitää siis olla sekä lähtötiedot että laskentaan sopiva algoritmi `F = ma`.

Tietokoneiden aikakauden alkuvaiheilla käytettiin paljon ns. käyrän sovitusta, jossa rakennettiin monimutkaisia polynomifunktioita mallintamaan todellisuutta. Se sopii tilanteisiin, jossa muuttujia on suhteellisen vähän. Nykyisessä big datassa, jossa on esim. ostoskäyttäytymistä kuvaavia muuttujia voi olla tuhansia, jolloin tarkkaa matemaattista mallia ei ole enää järkevää hakea. Usein ei ole tarvetta edes ymmärtää ilmiöitä kokonaisuudessaan: lopputulos kiinnostaa, eikä vastausta kysymykseen miksi edes haeta. Tällaisessa ongelmanratkaisussa erilaiset neuroverkot ja ja niihin liittyvät algoritmit ovat toimiva ratkaisu.

## Tekoälymallinnus
Suurten tietomassojen käsittelyssä yhdistellään lähtötietoja haluttuihin lopputietoihin ja tavoitteena on saadaan niistä aikaiseksi malli, johon voidaan syöttää uusia lähtötietoja ja saada luotettava(hko) ennuste meitä kiinnostavista lopputiedoista. Perinteisessä mallinnuksessa saatiin yleensä tarkka matemaattinen vastaus, tekoälymallinnuksessa yleensä todennäköisyys lopputulokselle. 

### Neuroverkko
Neuroverkkojen idea on saatu ihmisaivojen toiminnasta 1950-luvulla.  Kaikesta hypestä huolimatta neuroverkot  ovat esikuvaansa huomattavasti yksikertaisempia. Niiden tärkein ominaisuus on mahdollistaa uuden tiedon ja yhteyksien löytäminen valtavista tietomassoista, kuten ostokäyttäytymiseen liittyvistä tietokannoista. Neuroverkkoja käytettäessä on syytä tuntea perustermit, jolloin koodin kirjoittaminen ei muodostu ylivoimaisen vaikeaksi. 

![Neuroverkko drawio](https://github.com/TiViOpetus/AItests/assets/24242044/5284e8ce-4a83-48e3-b0e9-1c7ee5c9e163)

Neuroverkot koostuvat **neuroneista** (neuron). **Perceptroni** (perceptron) on yksinkertaisin neuroni, jolle voidaan antaa binäärisiä syöttötietoja (1 tai 0) ja kunkin syöttötiedon merkitystä kuvaavia painoarvoja (weight). Näistä lasketaan summa sekä määritellään raja-arvo, jonka ylittyessä neuronin arvoksi annetaan 1. Perceptronit ovat neuroverkkojen perusrakenneosia. Nykyaikaiset neuroverkot koostuvat monesta kerroksesta (layer), joita kutsutaan myös tasoiksi. Syöttötietoja varten tarvitaan **syöttötasoja** (input layer) ja tulosta varten **tulostaso** (output layer). Syöttö- ja tulostasojen välissä on yksi tai useampia **kätkettyjä tasoja** (hidden layer), jotka tekevät varsinaisen laskennan. Neuroni lähettää tuloksensa aina kaikille seuraavan tason neuroneille. Kuvassa keltaiset neuronit lähettävät tuloksen ensimmäisen kätketyn tason neuroneille (ensimmäinen sininen sarake). Nämä puolestaan lähettävät tiedot seuraavan kätketyn tason neuroneille. Viimeisen kätketyn tason neuronit lähettävät tuloksen tulostason neuronille, joka laskee lopullisen tuloksen.


![Perceptroni drawio](https://github.com/TiViOpetus/AItests/assets/24242044/6e90537a-9bec-41af-bd21-9fbfc05ca46d)

Tekoälyä käyttävän ohjelmoijan kannalta olennaista on syöttötason neuronien määrä. Niitä tarvitaan yhtä monta kuin syöttötiedoissa on muuttujia. Jos esim. ajattelemme sähkön hinnan jollain tapaa riippuvan seuraavista seikoista:

1. Viikonpäivä
2. Kellonaika
3. Lämpötila
4. Tuulen nopeus

Tarvitsemme syöttötasolle 4 neuronia. Tulostasolla on vähintään yksi neuroni, joka ilmoittaa joko hinnan tai luokittelee sähkön kalliiksi. Lopputulokseen pääsemiseksi käytetään vähintään yhtä kätkettyä tasoa. Kätkettyjen tasojen neuronimäärä voi vaihdella.

Monet valmiit kirjastot edellyttävät syöttö- ja tulostietojen normalisointia välille 0 - 1. Esim. sähkön hinnasta haetaan aineiston tai otoksen suurin ja pienin arvo ja ne skaalataan siten, että väliksi tulee 0 - 1. Esim. jos syksyn kallein sähkön hinta oli 2,00€ ja halvin - 0,50€, luodaan ns. normalisoidut arvot seuraavasti `normalisoituHinta = (hinta + 0.50)/2.50`

> :bulb: Syksyn 2023 hinnoissa oli kaksi erittäin poikkeuksellista päivää: viidenkymmenen sentin negatiivisia hintoja (sähkön myyjän virhe) ja yli kahden euron hintoja (useampi vikaantunut voimala pakkaspäivänä). Nämä pitäisi oikeasti määritellä virheellisiksi aineistoiksi ja poistaa mallin opettamiseen käytettävästä aineistosta. Orange-sovelluksesta löytyy työkaluja tällaisten arvojen (outliers) hakemiseen. 

## Esimerkkikoodit
Seuraavissa esimerkeissä käytetään XOR-funktiota mallin (neuroverkon) opettamiseen. Funktiota käytetään useimmissa kirjojen ja internetin tekoälyesimerkeissä. Tämän loogisen funktion totuusarvotaulukko on seuraava:

| Input A | Input B | Output |
|---|---|---|
0 | 0 | 0
1 | 0 | 1
0 | 1 | 1
1 | 1 | 0

Boolen logiikan mukaiset termit ovat 0 epätosi (false) ja 1 tosi (true). Totuusarvojen sijaan on perinteisesti käytetty binäärilukuja 1 ja 0.

Seuraavassa kuvassa funktiota on testattu **Orange**-sovelluksen työkaluilla.

![image](https://github.com/TiViOpetus/AItests/assets/24242044/3f0fe3dd-c0ae-469f-bc65-2f9cd4aef26f)

Sovelluksen avulla voi testata helposti erilaisia AI-kirjastojen asetuksia ja sisäisiä algoritmeja parhaan ennustustarkkuuden hakemiseksi. Sähkön hintaan liittyy epävarmuustekijöitä, joita ei ole tarkoitus huomioida, joten ylimalkainen tarkkuus ja luotettavuus riittää. Malleja ei kannata yliopettaa eikä pyrkiä liiallisiin tarkkuuksiin.

### Brain.js html-sivulla

Seuraavassa esimerkissä XOR-funktio on mallinnettu siten, että lopputulos (output) on määritelty sanallisesti (one tai zero) ja sanalliselle arvolle on määritelty todennäköisyys. 1 tarkoittaa 100% todennäköisyyttä ja 0 0%:a. Mallin opetusaineisto on annettu vektorina (listana), jonka alkioina ovat lähtöarvoista (input) ja tuloksesta (output) muodostettu avain-arvo-pari. Malli ennustaa lopputuloksen todennäköisyyden.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script src="//unpkg.com/brain.js"></script>
</head>
<body>
    <h1>Brain.js-neurovekko</h1>
<div id="data"></div>

<script>
// Create a Neural Network
const network = new brain.NeuralNetwork();

// Train the Network with 4 input objects
network.train([
  {input:[0,0], output:{zero:1}},
  {input:[0,1], output:{one:1}},
  {input:[1,0], output:{one:1}},
  {input:[1,1], output:{zero:1}},
]);

// Test with true and false ie. [1,0]
let result = network.run([1,0]);

// Display the probability for false (zero) and true (one)
document.getElementById("data").innerHTML =
"one: " + result["one"] + "<br>" + "zero: " + result["zero"];
</script>
</body>
</html>
```
Kirjasto mahdollistaa erilaisten algoritmien valinnan neuroverkon muodostamiseksi. Kirjaston hyvänä puolena voi pitää sitä, että verkon sisäistä rakennetta, kuten verkon eri tasojen (input, hidden ja output) ei tarvitse määritellä. Mallin rakentaminen ja ennusteen laskeminen tapahtuu tässä ratkaisussa selaimessa, jolloin palvelimen kuormitus pienenee.

Kirjasto ladataan CDN-linkin avulla sivun otsaketietoihin `<script src="//unpkg.com/brain.js"></script>`.
Lisätietoja https://github.com/BrainJS/brain.js#brainjs

### Synaptic.js Node.js-koodissa

Kirjasto ennustaa lähtötietojoen perusteella normalisoidun lopputuloksen. Käyttämällä sopivaa pyöristystä saadaan vastaukseksi joko 0 tai 1. 

```javascript
// SYNAPTIC TEST
// ==============


// LIBRARIES AND MODULES
// ---------------------
const synaptic = require('synaptic')

// Create objects to build a neural network
const Trainer = synaptic.Trainer;
const Architect = synaptic.Architect;

// Define training data, in this example exclusive or function with 2 inputs
// 0,0 -> 0, 0,1 -> 1, 1,0 -> 1, 1,1 -> 0
const trainData = [
    {
        input: [0,0],
        output: [0]
    },
    {
        input: [0,1],
        output: [1]
    },
    
    {
        input: [1,0],
        output: [1]
    },
    {
        input: [1,1],
        output: [0]
    }

]

// Create a perceptron using Architect class
// with 2 neurons for input, 3 for hidden layers
// and 1 for output. You can test network by varying amt of hidden layers
const ptron = new Architect.Perceptron(2,3,1);

// Create a trainer using perceptron
const trainer = new Trainer(ptron);

// Train the model
trainer.train(trainData)

// Predict result using the model, result should be 1 
let prediction =  ptron.activate([1,0])
console.log('Actual value is 1, predicted value', prediction)

```
Mallin tarkkuuteen ja nopeuteen voi vaikuttaa muuntelemalla kätkettyjen tasojen (hidden layers) määrää. Tasojen lisääminen ei välttämättä paranna mallin luotettavuutta ja nopeus heikkenee tasojen määrän kasvaessa. Kirjastoa käytettäessä on itse määriteltävä myös tarvittavien syöttötasojen (input layer) määrä. Tässä ratkaisussa malli ja ennusteet tuotetaan palvelimessa. Se lisää palvelimen kuormitusta, mutta mahdollistaisi mallinnetun datan tallentamisen tietokantaan.

Kirjasto asennetaan Node.js-sovellukseen komennolla `npm install synaptic --save` ja otetaan käyttöön `require('synaptic')`-komennolla

Lisätietoja https://github.com/cazala/synaptic/wiki/Architect

### TensorFlow
Kirjastoista monipuolisin on ehdottomasti TensorFlow ja se sisältää neuroverkkojen lisäksi kattavan kokoelman muitakin tekoälytyökaluja. Kirjaston käyttäminen edellyttää kuitenkin suhteellisen hyviä perustietoja tekoälystä ja siihen liittyvästä matematiikasta. Lisätietoja https://www.tensorflow.org/js/tutorials/setup

Omassa projektissamme yksinkertaiset neuroverkkokirjastot Synaptic.js ja Brain.js ovat todennäköisesti helpoin ratkaisu.


## Normalisointi
Useimmat neuroverkkosovellukset käyttävät ns. normalisoituja syöttö- ja tulostietoja. Normalisoinnissa arvot skaalataan välille 0 - 1. Esim. jos haluaisimme käyttää syöttötietona lämpötilaa, normalisointi voitaisiin tehdä esim. seuraavasti, kun pienin lämpötila on -40°C ja suurin +40°C:  (lämpötila + 40)/80. Tällöin -40°C -> 0 ja +40°C -> 1.

## Vinkkejä Brain.js-ratkaisuun
**Node-Express**-sovelluksen lähettämää dataa on helppo hyödyntää, koska olemme rakentaneet `app.js`:n siten että se lähettää dataa vektorimuodossa. Skriptin `input` voidaan lukea suoraan sivulle lähetettävästä handlebar-datasta esim. seuraavasti:
```html
<script>
  // Read learning Data
  const weatherData = {{weatherAndTimeData}}
  const priceData = {{actualPriceData}}

  // read data for predictions
  const weatherForecast = {{weatherForecastAndTime}}
</script>
```
Halutun lopputuloksen ei myöskään tarvitse olla totuusarvo, kuten useimmissa netistä löytyvissä esimerkeissä. Seuraavassa skriptissä on lopputulos on normalisoitu luku väliltä 0 - 1. Huomaa, että mallin tulokset syötetään vektorimuodossa!

```html
<script>
// Create a Neural Network
const network = new brain.NeuralNetwork();

// Train the Network with 4 input objects
network.train([
  {input:[0,0], output:[0]},
  {input:[0,1], output:[0.2]},
  {input:[1,0], output:[0.5]},
  {input:[1,1], output:[1]},
]);

// Test with [1,0]
let result = network.run([1,0]);

// Display the probability 
document.getElementById("data").innerHTML = result[0];
</script>
```
Sovelluksessa toki voi tarvittaessa käyttää pelkästään termejä kallis ja halpa, jolloin päästään käyttämään totuusarvoja.

## Vinkkejä Synaptic-ratkaisuun

Jos sovelluksen halutaan suorittavan laskentaa palvelimessa ja mahdollisesti tallentavan ennustettuja hintoja, se kannattaa rakentaa Node.js:n kanssa toimivan kirjaston varaan. Kirjaston voisi myös luoda itse, mutta näyttöä ajatellen se ei ole tarpeellista. Synaptic-kirjastoa voi käyttää ennusteiden laadintaan ja tekemällä testejä erilaisilla tasomäärillä päästään riittävän hyvään lopputulokseen.

```javascript
// SYNAPTIC TEST 2
// ==============


// LIBRARIES AND MODULES
// ---------------------
const synaptic = require('synaptic')

// Create objects to build a neural network
const Trainer = synaptic.Trainer;
const Architect = synaptic.Architect;

// The training data 
const trainData = [
    {input: [0,0,0], output: [0]},
    {input: [0,0,1], output: [0.14]},
    {input: [0,1,0], output: [0.28]},
    {input: [0,1,1], output: [0.42]},
    {input: [1,0,0], output: [0.56]},
    {input: [1,0,1], output: [0.71]},
    {input: [1,1,0], output: [0.86]},
    {input: [1,1,1], output: [1]}
]

// Create a perceptron using Architect class
// with 3 neurons for input, 3 for hidden layers
// and 1 for output. You can test network by varying amt of hidden layers
const ptron = new Architect.Perceptron(3,3,1);

// Create a trainer using perceptron
const trainer = new Trainer(ptron);

// Train the model
trainer.train(trainData)

// Predict result using the model, result should be near 0.71
let prediction =  ptron.activate([1,0,1])
console.log('predicted value', prediction)

```
Yllä olevan koodin avulla ennusteeksi saatiin `predicted value [ 0.7389717451478024 ]`, joka on varsin lähellä todellista arvoa `0.71`.
Muuntelemalla neuronien määrää voidaan tarkastella niiden vaikutusta ennusteeseen. Esimerkin aineistolla ennuste vaihteli välillä 0.7356026327710892 - 0.7405353897015248, kun kätkettyjä tasoja oli yksi ja sen neuronimäärä vaihteli välillä 2 - 5. Myös kätkettyjä tasoja voi olla enemmän kuin 1. Esim. `const ptron = new Architect.Perceptron(3,4,4,4,1);` määrittelee 3 kätkettyä tasoa, joissa kussakin on 4 neuronia. Malli antaa ennusteeksi `predicted value [ 0.6866347305790426 ]`. Kannattaa pitää mielessä se, että neuronien määrän kasvattaminen hidastaa huomattavasti ennusteen nopeutta. 