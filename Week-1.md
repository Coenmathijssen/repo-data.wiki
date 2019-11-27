## Maandag - 18-11
Vandaag weer een nieuwe dag, een nieuwe opdracht. We kregen te horen dat we twee opties hadden: of je ging verder met je bestaande concept, of je ging met iets nieuws beginnen. De enige vereisten voor deze opdracht zijn: het creëeren van een zinvolle visualisatie (dus de gebruiker is op enige manier getrokken, geïnspireerd of geïnformeerd geraakt door de visualisatie met betrekking tot het museum). Na een kleine brainstorm sessie kwam ik erachter dat ik toch graag door wil met mijn huidige visualisatie. Ik ben ontevreden met hoever ik nu ben gekomen en ben gemotiveerd om dit uit te werken tot een rond concept. Zo heb ik het concept als volgt uitgewerkt:

Bij het rad van fortuin is een schijf aanwezig met eeuwen (tussen bijv. jaartal 1900 en 1999). Daarnaast zijn er een aantal knoppen aanwezig waarmee een categorie gekozen kan worden. Met een spin gaat de schijf draaien en stopt deze op een willekeurige waarde. Vervolgens worden hier de bijpassende objecten voor opgehaald en geplaatst op de wereldkaart via GEO coördinaten. Om te voorkomen dat er alleen maar objecten op dezelfde plek wordt weergegeven, worden er maar 3 tot 5 items weeergegeven per continent. Ook is er een toggle aanwezig. Deze toggled om óf alle objecten te laten zien, óf alle objecten die al ooit tentoon zijn gesteld. Zo kan de gebruiker kiezen of hij objecten wil zien waar het museum trots op is of om te bekijken wat de enorme collectie allemaal te bieden heeft. De objecten kunnen vervolgens aangeklikt worden, om uitvergroot te worden tot een gerond vierkant met hierin informatie zoals de titel, een foto, het jaartal, de categorie en een mogelijke beschrijving van het object.

Verder hebben we nog een kleine uitleg gekregen over het animeren van data. Wat nuttig is voor het vervolg van deze opdracht. 

## Dinsdag 19-11
### Inspiratie 
Om nog tot extra inspiratie te komen, heb ik besloten om een rondje door het museum te maken. Het zou toch gek zijn om zo veel bezig te zijn met de collectie van het museum, zonder deze überhaupt in het echt meegemaakt te hebben. Ik moet zeggen dat het een erg mooi museum is. Ik heb mij zeker geamuseerd. Ik heb inspiratie gekregen om een aantal leuke categorieën te kiezen die ik kan gebruiken als thema's voor mijn visualisatie. 

### Tooltip
Ook heb ik vandaag genomen om een tooltip te maken. Opzich was dit niet heel moeilijk om te doen. Ik roep de volgende functies aan bij een mouseover en mouseout om de tooltip te laten verschijnen en te laten verdwijnen. Hiermee geef ik ook de data mee, zodat deze in de tooltip kan verschijnen:

```javascript
.on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })
```

Vervolgens schrijf ik twee functies om de tooltip te laten verschijnen. Deze berekent de locatie van de muis en telt / trekt hier een aantal pixels van op / af om het midden van de muis te vinden. Zo blijft de tooltip altijd op de juiste plek. Zie [tooltip](#) voor meer informatie hierover.
```javascript
function tooltipIn (result, div) {
  div.html(result.title)
    .style('left', (d3.event.pageX + 25) + 'px')
    .style('top', (d3.event.pageY - 20) + 'px')
  div.transition()
    .duration(200)
    .style('opacity', 0.9)
}

// Bring opacity back to 0
function tooltipOut (div) {
  div.transition()
    .duration(500)
    .style('opacity', 0)
}
```

http://bl.ocks.org/d3noob/a22c42db65eb00d4e369

## Woensdag
### Functionaliteit opsplitsen in verschillende stukken en data juist doorgeven.
Ik heb alle functionaliteiten nu in één functie staan, maar dit is natuurlijk absoluut niet netjes. Zo heb ik alle functies apart gezet en deze aangeroepen in mijn main functie waarin ik de svg's creëer en elementen append met de .enter() en .apend() functies. Vervolgens was het wel zaak om deze data goed door te geven. Hier kwam ik een tijd niet uit, maar toen kwam ik erachter dat je de data ook nog moet doorgeven met een anonymous arrow function om het vervolgens weer door te geven in de functie die je oproept. Robbert heeft mij hierbij op weg kunnen helpen. Dit gaat als volgt:
```javascript
g.on('click', (selection, data) => { tranformDataPoint(selection, data) })
```

Wanneer je het schrijft zoals ik eerder had, ziet het er als volgt uit. Hiermee wordt de selection en data niet juist doorgegeven naar de functie:
```javscript
g.on('click', tranformDataPoint(selection, data))
```
- Alle functies apart zetten, code overzichtelijk maken, moeite met data doorgeven via this. Maar robbert geholpen

### Alleen het element targetten met de functie waar op geklikt wordt. 
Dut was ook niet geheel makkelijk om te doen. Ik had moeite met het targetten van het element waarop geklikt wordt in een functie die ergens anders wordt uitgevoerd. Hierbij was de anonymous functie dus ook van belang. Na lang Googlen en een vraagsessie bij Robbert kwam ik erachter dat hier een selector voor is binnen d3. Namelijk met de volgende selector:
```javscript
d3.select(d3.event.currentTarget)
```
Hierbij kwam ik er ook achter dat je niet gewoon `d3.select(d3.event.target)` moet gebruiken. Dit omdat als bijvoorbeeld de situatie ontstaat dat je op een element wil klikken waar een onzichtbare div overheen ligt, de div wordt gepakt met de target. Met currentTarget zorg je er dus voor dat ook echt alleen het element wordt gepakt waar op wordt geklikt. Dit zorgde namelijk voor een hoop frustatie.

Vervolgens kan ik vrij eenvoudig deze properties gaan aanpassen nu het juiste element is getarget met:
```javscript
  selection
    .select('rect')
    .classed('square-active', true)
    .transition()
    .duration(500)
    .attr('x', '400')
    .attr('y', '280')
```

## Donderdag
- Cirkel veranderen in vierkant on click, andere stijling veranderen on click
- Zorgen dat de position de hele tijd consistent is van de vierkanten. Met transitions duidelijk aangeven waar het bolletje vandaan komt en waar het weer heen gaat.
- Wiki bijwerken

## Vrijdag 
- Titel laten verschijnen in vierkant bij on click. Appenden van rectangle en titel op een group. Titel op het juiste moment laten afbreken zodat deze in het vierkant past. Eerst berekent met Javascript, daarna omgezet naar HTML. Titel goed timen zodat deze pas verschijnt nadat het vierkant helemaal is getransformeerd
- Een foto laten verschijnen in het vierkant. Berekenen of de titel twee regels inneemt en de afbeelding afhankelijk hiervan positioneren.

TODO: 
- Close button toevoegen
- Jaartallen afronden
- Categorie en jaartal toevoegen in tekst
- Functie schrijven waarbij query wordt aangepast met een mathRandom (op categorie en jaartal)
- Wheel of Fortune bouwen
- WIKIIII

## Dilemma 
- Erachter gekomen dat je geen after kan toevoegen in een d3 gegenereerd element.
- close button is toegevoegd, maar om hem de hele tijd opnieuw te laten animeren moet ik hem voor elk element appenden. Probleem is dat ik op deze hele groep (het element) al een event listener heb gegeven. Deze overschrijft dus de event listener op de close button, want deze zit in de groep. 

WOEP WOEP
http://bl.ocks.org/jrue/a2aaf36b3c096925ccbf

## Maandag
- Wheel of Fortune omschrijven naar v4 ipv d3. 
- Close button opnieuw laten animeren en goed laten werken 
- Rectangles laten animeren zodat je het verschil ziet bij een nieuwe query.

## Dinsdag
- Wiki
- Wheel of Fortune en de map samen laten werken in mijn code --> transfer van VizHub naar de code editor.

## Woensdag
- Afronden naar eeuw. 
- Het aanmaken van de slices goed laten verlopen door de innerRadius te definen.
- Kleuren bepalen door te kijken of de index even or odd is.
- CSS stijling