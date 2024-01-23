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

Boolen logiikan mukaiset termit ovat 0 on epätosi (false) ja 1 tosi (true). Totuusarvojen sijaan perinteisesti on käytetty binäärilukuja 1 ja 0.

Seuraavassa kuvassa funktiota on testattu **Orange**-sovelluksen työkaluilla.

![image](https://github.com/TiViOpetus/AItests/assets/24242044/3f0fe3dd-c0ae-469f-bc65-2f9cd4aef26f)

### Brain.js html-sivulla

Seuraavassa esimerkissä XOR-funktio on mallinnettu siten, että lopputulos (output) on määritelty sanallisesti (one tai zero) ja sanalliselle arvolle on määritelty todennäköisyys. 1 tarkoittaa 100% todennäköisyyttä ja 0 0%:a. Mallin opetusaineisto on annettu vektorina (listana), jonka alkioina ovat lähtöarvoisa (input) tuloksesta (output) muodostettu avain-arvo-pari. Malli ennustaa lopputuloksen todennäköisyyden.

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
Mallin tarkkuuteen ja nopeuteen voi muuttaa muuntelemalla kätkettyjen tasojen (hidden layers) määrää. Tasojen lisääminen ei välttämättä paranna mallin luotettavuutta ja nopeus heikkenee tasojen määrän kasvaessa. Kirjastoa käytettäessä on itse määriteltävä myös tarvittavien syöttötasojen (input layer) määrä. Tässä ratkaisussa malli ja ennusteet tuotetaan palvelimessa. Se lisää palvelimen kuormitusta, mutta mahdollistaisi mallinnetun datan tallentamisen tietokantaan.

Kirjasto asennetaan Node.js-sovellukseen komennolla `npm install synaptic --save` ja otetaan käyttöön `require('synaptic')`-komennolla

Lisätietoja https://github.com/cazala/synaptic/wiki/Architect

### TensorFlow
Kirjastoista monipuolisin on ehdottomasti TensorFlow ja se sisältää neuroverkkojen lisäksi kattavan kokoelman muitakin tekoälytyökaluja. Kirjaston käyttäminen edellyttää kuitenkin suhteellisen hyviä perustietoja tekoälystä ja siihen liittyvästä matematiikasta. Lisätietoja https://www.tensorflow.org/js/tutorials/setup

Omassa projektissamme yksinkertaiset neuroverkkokirjastot Synaptic.js ja Brain.js ovat todennäköisesti helpoin ratkaisu.


## Normalisointi
Useimmat neuroverkkosovellukset käyttävät ns. normalisoituja syöttö- ja tulostietoja. Normalisoinnissa arvot skaalataan välille 0 - 1. Esim. jos haluaisimme käyttää syöttötietona lämpötilaa, normalisointi voitaisiin tehdä esim. seuraavasti, kun pienin lämpötila on -40°C ja suurin +40°C:  (lämpötila + 40)/80. Tällöin -40°C -> 0 ja +40°C -> 1.

## Handlebars-datan hyödyntäminen Brain.js-ratkaisussa
**Node-Express**-sovelluksen lähettämää dataa on helppo hyödyntää, koska olemme rakentaneet `app.js`:n siten että se lähettää dataa vektorimuodossa. Skriptin `input` voidaan lukea suoraan sivulle lähetettävästä datasta esim. seuraavasti:
```html
<script>
  // Read learning Data
  const weatherData = {{weatherAndTimeData}}
  const priceData = {{actualPriceData}}

  // read data for predictions
  const weatherForecast = {{weatherForecastAndTime}}
</script>
```

