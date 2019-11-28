# Enter
## Wat is het?
Bij enter bereid je D3 als het ware voor om te berekenen hoeveel elementen er aangemaakt moeten worden. Je kunt het als een soort dinertafel zien. Hierbij is de data de hoeveelheid gasten die er komen dineren. De volgorde bij enter is dus vrijwel altijd:
```javascript
.enter()
.data(aantal gasten)
```
Nu D3 weet hoeveel gasten er komen, kan het gaan berekenen hoeveel stoelen (elementen) er moeten komen. De exacte details van deze stoelen kan je doorgeven met de .attribute() functie. Zo kan je bijvoorbeeld width en height meegeven. Zo kan D3 dezelfde hoeveelheid stoelen maken voor hoeveel gasten er in de wachtruimte staan. Wanneer dit minder of meer wordt, kan D3 ze weer aanmaken / weghalen. Enter() is niks meer dan het **binden van je data aan de elementen die je aan wil maken** [bron](https://medium.com/@c_behrens/enter-update-exit-6cafc6014c36). Met enter maak je alle elementen aan die je nodig gaat hebben binnen je visualisatie. De hoeveelheid maakt dus niet uit, want dat wordt (her)berekend naar aanleiding van de data.

## Enter binnen mijn concept
Eerst koppel ik mijn selection aan een (nog niet bestaande class) .data-points. Mijn selection is in dit geval de svg die al in de html staat en waar de visualisatie in gaat komen. Hier koppel ik vervolgens mijn opgeschoonde data aan, zodat D3 weet hoeveel data-points het voor nu moet aanmaken. Dit is de basis, hier wordt namelijk alle data in genest. Dit ga ik telkens gebruiken om dingen aan te appenden met de .enter()
```javascript
  // ENTER
  let rects = selection
    .selectAll('.data-point')
    .data(newData)
    console.log('data: ', newData)
```

Vervolgens append ik aan deze classes met enter ook echt een groepelement, zodat er echt wat wordt aangemaakt met de enter. Aan deze group koppel ik de geolocatie van elk data-punt, zodat deze geplot worden op de kaart. Ook de tooltip verwerk ik al hierin, omdat deze onveranderd gaat blijven door mijn visualisatie heen.
```javascript
  rects.enter()
  .append('g')
  .attr('class', 'group')
  .attr('x', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[0]
    })
    .attr('y', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[1]
    })
    .on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })

let groups = d3.selectAll('.group')
  .data(newData)
```


