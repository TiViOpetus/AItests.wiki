# Tietokannan näkymä
Ennusteen tekemistä varten kannattaa luoda tietokantaan näkymä, josta selviää:

1. Ennusteen viikonpäivä 
2. Ennusteen kellonaika
3. Ennusteen lämpötila
4. Ennusteen tuulen nopeus

Näiden tietojen perusteella laaditaan ennuste sähkön hinnasta

Neuroverkkon perceptronit käyttävät normalisoituja arvoja väliltä 0-1.

Ne kannattaa normalisoida jo tietokannan näkymässä:

Viikonpäivä 1-7 -> (viikonpäivä - 1) / 6
Kellonaika 00 - 23 -> kellonaika/23
lämpötila -40 - +40 (lämpötila + 40) / 80
tuulen nopeus 0 - 40 tuulen nopeus / 40

Niitä varten kannattaa luoda näkymä säähavaintodatasta ja  sähkön hintahistoriasta tyyliin:

| week_day | time | temperature | wind_speed| price |
|---|---|---|---|---|
1 | 0 | 0.45 | 0.1 | 0.23 |

Tämän näkymän tietojen perusteella opetetaan malli.  Input aika sekä säätiedot, output sähkön hinta.

Tästä taulukosta saadaan sitten tiedot mallin opettamiseen jolloin Synaptic-koodi voisi näyttää seuraavalta

```javascript
const trainData = [
    {
        input: [1, 0 ,0.45, 0.1],
        output: [0.23]
    },
...
    {
        input: [1, 0.04, 0,42, 0,1],
        output: [0.22]
    }]
```

Tämän jälkeen, kun mallille syötetään ennustenäkymän säätietorivi, saadaan ennustettua sähkön hinta. 

Synaptic-koodissa se näyttäisi esim. seuraavalta:

```javascript
// Predict result using the model wed 12.00 temp 0, wind 0
let prediction =  ptron.activate([0.5, 0.5, 0,5, 0])
```