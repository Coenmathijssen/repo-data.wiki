Eerst render ik de map. Dit doe ik met de code van Laurens en hier heb ik zelf dus niks aan gedaan.
```javascript
function setupMap () {
  svgSecond
    .append('path')
    .attr('class', 'rectangle')
    .attr('d', pathGenerator({ type: 'Sphere' }))
}

function drawMap () {
  d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json').then(data => {
    const countries = feature(data, data.objects.countries)
    svgSecond
      .selectAll('path')
      .data(countries.features)
      .enter()
      .append('path')
      .attr('class', 'country')
      .attr('d', pathGenerator)
  })
}
```

Vervolgens begint mijn eigen werk. Ik run de function plotLocations() om de data op te halen met de fetch. Deze maakt gebruik van een SPARQL query die ik bovenaan mijn code heb geschreven. Vervolgens clean ik deze data met een functie die ik als module heb geschreven. De opgeschoonde data geef ik vervolgens mee aan de render functie, waarmee alle data-points worden gerendered volgens de enter, update, exit methode. Bekijk [enter, update, exit](#) voor meer informatie hierover. 
```javascript
function plotLocations () {
  fetch(endpoint + '?query=' + encodeURIComponent(query) + '&format=json')
    .then(res => res.json())
    .then(json => {
      let fetchedData = json.results.bindings

      fetchedData.forEach(item => {
        item.imageLink.value = item.imageLink.value.replace('http', 'https')
      })
      return fetchedData
    })
    .then(fetchedData => {
      let newData = cleanDataYear(fetchedData)
      transformedData = transformData(newData)

      console.log('transformed data: ', transformedData)

      // Define the div for the tooltip
      let div = d3.select('body').append('div')
        .attr('class', 'tooltip')
        .style('opacity', 0)

      // Run the render() function to render the data points
      render(svgSecond, newData, div)
    })
}
```

Als parameters geef ik de selectie (=svg), de data (=opgeschoonde data) en de div (= voor tooltip) mee. Deze vuurt meteen de functie af waarmee ik de container creëer die verschijnt bij het aanklikken van een data-point. Alle functies binnen deze functie zal ik na de toelichting op de render() uitwerken.
```javascript 
function render (selection, newData, div) {
   // Run function to append the item container to the svg
  createItemContainer()
```

Vervolgens begin ik met het selecteren van de dan nog niet bestaande data-points. Voor elk object van de data wordt een .data-point class aangemaakt. Dit is de basis van waar alles in komt.
```javscript
  // ENTER
  let rects = selection
    .selectAll('.data-point')
    .data(newData)
    console.log('data: ', newData)
```

Dan begin ik met een enter(), omdat nu alle te verwachten elemtenten worden aangemaakt. Ik begin met een groep te appenden, hier komen alle elementen in. Deze groep plot ik op de kaart door de geolocatie per object door te geven aan de groep. Ook run ik de [tooltip]() functie bij een mouseover en mouseout op de elementen. Dit doe ik hier al, omdat dit niet geüpdatet hoeft te worden. 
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
```

Vervolgens begin ik met de code die de hele tijd geüpdatet gaat worden als de functie wordt gerunt met nieuwe data. Hierbij maak ik pak ik alle net aangemaakte groups en hier koppel ik opnieuw de data aan. Deze data gaat dus telkens veranderen naar aanleiding van de draai aan de wheel of fortune. Hier append ik de rectangle aan wat het data-punt is op de map. Hier geef ik dan dus ook de geolocatie aan mee zodat deze geplot kan worden. Vervolgens zet ik hier weer de tooltip functie op bij de mouseover en mouseout. Dit omdat de data binnen de tooltip ook moet veranderen wanneer de data wordt geüpdatet. Ook geef ik een transition waarbij de data-points veranderen van een width en height van 0, naar een width en height van 10. Hier geef ik een vertraging op met de delay(). Deze heeft een arrow functie waarbij de delay telkens 10 toeneemt per index. Zo krijgt de gebruiker goed mee waar en hoeveel data-points er verschijnen.
```javascript
  // UPDATE
  let groups = d3.selectAll('.group')
  .data(newData)

  // Append rectangles to group and run tooltip functions
  groups.append('rect')
    .attr('class', 'data-point')
    .attr('rx', '8')
    .attr('width', '0')
    .attr('height', '0')
    .attr('x', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[0]
    })
    .attr('y', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[1]
    })
    .on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })
    .transition()
      .delay((d, i) => { return i * 10 })
      .duration(1500)
      .attr('width', '10')
      .attr('height', '10')
```

Daarna append ik een titel op de groep met een foreignObject. Dit dus (zoals hierboven uitgelegd) omdat je op een foreignObject een html functie kan gooien. Met de html functie weet de titel wanneer deze buiten de rectangle valt en dus moet afbreken. Ook heeft deze een title-active false, omdat deze nog niet moet verschijnen wanneer een data-point nog niet is aangeklikt.
```javascript
  // Append title to group
  groups.append('foreignObject')
    .attr('class', 'title')
    .classed('title-active', false)
    .html(function (d) {
      return d.title
    })
```

Als laatste append ik aan de groep een image. Hierbij geef ik de link mee met de `.attr('xlink:href'`. Deze geeft weer voor elk object de image property terug, zodat de image wordt ingeladen. Ook hier weer geef ik een class image-active mee, omdat deze nog niet moet verschijnen wanneer een data-point nog niet is aangeklikt.
```javascript
  // Append image to group
  groups.append('image')
    .attr('xlink:href', function (d) { return d.image })
    .attr('class', 'img')
    .classed('img-active', false)
```

Daarna run ik een functie waarbij de data van het specifiek aangeklikte element en de bijbehorende gekoppelde data wordt meegegeven. Deze functie leg ik net als de andere functies binnen deze functie hierna uit. Het was wel belangrijk om een anonymous functie te gebruiken om de functie vervolgens daarin af te vuren. Dit komt omdat anders de data niet goed wordt doorgegeven. Hier was ik behoorlijk lang mee bezig voordat ik hier achter kwam.
```javascript 
    // Run function to transform the data point on click
  groups.on('click', (selection, data) => { tranformDataPoint(selection, data) })
```

Als laatste run ik de exit() en remove() functies op het basis-element (waar alle geappende elementen in zitten) aan. Dit omdat ik regelmatig heb dat ik na een spin aan het wheel of fortune minder data mee geef. Hierdoor zijn er elementen over die weer verwijderd moeten worden met de remove() functie.
```javascript
  // EXIT
  rects
    .exit()
    .remove()
```

Ook run ik nog een createCloseButton() functie, waarmee er een button wordt aangemaakt die de geselecteerde groep weer terugbrengt naar zijn default staat. Deze zal ik hieronder toelichten.
```javascript
  // Run function to append a close button to the svg
  createCloseButton()
}
```