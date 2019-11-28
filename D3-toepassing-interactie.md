## D3 voorbeelden interactie:
Ik heb een aantal interacties/animaties verwerkt in mijn datavisualisatie. 

- Ik heb een tooltip gemaakt waarin je een foto krijgt te zien van een object van de categorie waar je op dat moment met de muis overheen gaat. Zo krijg je als bezoeker een idee van wat voor objecten er allemaal in ruilmiddelen zitten. 
- Ik heb een Hover en een lijn gemaakt die de visualisatie nog duidelijker maken
- Ik heb de bar chart gesorteerd van grootste value naar kleinste
- 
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

### Scale 
```js
let yScale = d3.scaleLinear()
		.range([height,0])
		.domain([0, d3.max(results.map((s) => s.value))])
```
![linearscale](images/linear.png)
```js
let yScale = d3.scaleSqrt() //scale toegevoegd omdat de data te ver uit elkaar lag, om zo een beter overzicht te geven
		.exponent(0.5)
		.range([height, 0])
		.domain([0, d3.max(results.map((s) => s.value))]).nice()
```
![sqrtscale](images/uitwerking1.png)

### Sorteren op values bar chart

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
```
line#limit {
	stroke: White;
	stroke-width: 3;
	stroke-dasharray: 3 6;
  }
```
Bron: 
- https://www.d3indepth.com/scales/
- http://www.cagrimmett.com/til/2016/04/26/responsive-d3-bar-chart.html
- https://bl.ocks.org/EmbraceLife/677054c8f535c77ddd95485523d97fcd