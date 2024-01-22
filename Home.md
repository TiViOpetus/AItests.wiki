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

### Brain.js html-sivulla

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
    <h1>Deep Learning with brain.js</h1>
<div id="demo"></div>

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

// What is the expected output of [1,0]?
let result = network.run([1,0]);

// Display the probability for "zero" and "one"
document.getElementById("demo").innerHTML =
"one: " + result["one"] + "<br>" + "zero: " + result["zero"];
</script>
</body>
</html>
```



