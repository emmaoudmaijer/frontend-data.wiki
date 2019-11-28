## D3 voorbeelden interactie:

### Hover over een bar en zie een pop-up/tooltip
![voorbeeld](images/example.png)
```js

```
**Bron:** 
- https://wattenberger.com/blog/d3-interactive-charts

### Doorklikken op een bar en zie de subcategorie/andere data.

## Tooltip opzet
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

## Scale 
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

## Sorteren op values bar chart

```js
results.sort(function(a, b) {
		return d3.descending(a.value, b.value)
	})

```

