## D3 voorbeelden interactie:
Ik heb een aantal interacties/animaties verwerkt in mijn datavisualisatie. 

- Ik heb een tooltip gemaakt waarin je een foto krijgt te zien van een object van de categorie waar je op dat moment met de muis overheen gaat. Zo krijg je als bezoeker een idee van wat voor objecten er allemaal in ruilmiddelen zitten. 
- Ik heb een Hover en een lijn gemaakt die de visualisatie nog duidelijker maken
- Ik heb de bar chart gesorteerd van grootste value naar kleinste

### Tooltip opzet
![voorbeeld](images/example.png)

**Deze bron heb ik gebruikt bij het maken van de tooltip:** 
- https://wattenberger.com/blog/d3-interactive-charts

Eerst begin je met het aanmaken van een div met een id "tooltip" Als je deze hebt aangemaakt kun je die selecteren in javascript en kun je ermee gaan werken.
```js
const tooltip = d3.select("#tooltip")
	tooltip
		.style("opacity", 1)
		.select("#range")
		.html([ 
			"Categorie: " + (actual.category + "<br>" + "<img src=" + actual.foto + " width= 100px; height= 100px />") 
			+ "<p>Items in de collectie:</p>" + (actual.value) + " Items"
		].join(" ")) //waardes meegeven aan de tooltip
```
Dit heb ik gezet in de mouseenter functie, zodat de tooltip alleen verschijnt als je met de muis op een bar komt. In de tooltip geef ik als html mee dat je de category, value en foto moet laten zien.

Als je de tooltip weer wilt laten verdwijnen als je met je muis van de bar af gaat, zet je dit regeltje code in je mouseleave functie:
```js
const tooltip = d3.select("#tooltip")
	tooltip
		.style("opacity", 0) //hover loslaten , geen opacity
```
En als je de tooltip dan een beetje style mee geeft krijg je dit:
![uitwerking](images/uitwerking2-kopie.png)
### Scale 

De schaal in mijn visualisatie is een belangrijk punt. Je hebt verschillende soorten scales die je kan gebruiken bij een visualisatie. Dit was een punt waar ik zeker over na moest denken aangezien ik heel veel verschillende waardes in mijn data heb. 1 waarde van meer dan 6000 en 1 waarde van 1 bijvoorbeeld. Dit ziet er gek uit als je de visualisatie zo laat zien. Dan valt de waarde met 1, helemaal weg. Om de visualisatie overzichtelijker te maken heb ik scaleLinear vervangen door scaleSqrt, waardoor je dus nu in de visualisatie veel duidelijker ziet hoeveel ruilmiddelen er nou per categorie in de collectie zitten.

```js
let yScale = d3.scaleLinear()
		.range([height,0])
		.domain([0, d3.max(results.map((s) => s.value))])
```
![linearscale](images/linear.png)
```js
let yScale = d3.scaleSqrt() //scaleSqrt toegevoegd omdat de data te ver uit elkaar lag, om zo een beter overzicht te geven.
		.exponent(0.5)
		.range([height, 0])
		.domain([0, d3.max(results.map((s) => s.value))]).nice()
```
![sqrtscale](images/uitwerking1.png)

Bij de scalesqrt verhoog je de waarde naar de exponent van de schaal (d ^ exponent).

**Bron:** https://www.d3indepth.com/scales/

#### Scale aanpassing
Als je op de category munten klikt dan wordt de data geupdate. De schaal veranderd dan automatisch mee naar de op dat moment hoogste waarde. Op het eerste scherm is dat bijna 7000 maar op dit scherm zoals je kunt zien is dat maar 240.
![scaleaanpassing](images/uitwerking-kopie.png)

Om te zorgen dat de schaal altijd goed mee gaat met de hoogste value heb ik dit regeltje in mijn code gezet:
```js
let yScale = d3.scaleSqrt() 
	.domain([0, d3.max(results.map((s) => s.value))]).nice()
```
Nu wordt automatisch de schaal aangepast naar de hoogste waarde.

### Sorteren op values bar chart

Ik wilde graag mijn bar chart sorteren van hoogste waarde naar laagste, omdat je zo een beter overzicht krijgt in je bar chart en je deze makkelijk kunt aflezen. Ik sorteer dus de data die in mijn results zitten en gebruik vervolgens de functie van d3 'descending' om de waardes op volgorde te zetten.
```js
results.sort(function(a, b) {
		return d3.descending(a.value, b.value)
	})
```

### Lijn boven bar chart maken
```js
line = chart.append('line')
		.attr('id', 'limit')
		.attr('x1', 0)
		.attr('y1', y)
		.attr('x2', width)
		.attr('y2', y)
```
**Css:**
Style van de lijn met stippels boven elke bar
```
line#limit {
	stroke: White;
	stroke-width: 3;
	stroke-dasharray: 3 6;
  }
```
Bronnen: 
- https://www.d3indepth.com/scales/
- http://www.cagrimmett.com/til/2016/04/26/responsive-d3-bar-chart.html
- https://bl.ocks.org/EmbraceLife/677054c8f535c77ddd95485523d97fcd