## Wat is D3 precies?

>D3 (Data-Driven Documents or D3.js) is a JavaScript library for visualizing data using web standards. D3 helps you bring data to life using SVG, Canvas and HTML. D3 combines powerful visualization and interaction techniques with a data-driven approach to DOM manipulation, giving you the full capabilities of modern browsers and the freedom to design the right visual interface for your data.

## Installeren en opzet:

Include d3 in html:
```js
<script src="https://d3js.org/d3.v5.min.js"></script>
```
Voor npm:
```js
npm install d3
```

## D3 voorbeelden interactie:

### Hover over een bar en zie een pop-up/tooltip
![voorbeeld](images/example.png)
```js
function Ruilmiddelperland() {
	fetch(url + "?query=" + encodeURIComponent(query) + "&format=json") //omzetten naar json en geschikt maken voor de het ophalen uit browser
		.then(data => data.json())
		.then(json => {
			const newResults = json.results.bindings
				.map(result => {
					return {
						category: result.catLabel.value,
						value: Number(result.choCount.value),
						foto: result.afbSample.value
					}
				})
				//console.log(foto)
			bouwViz(newResults)
		})
}
```
**Bron:** 
- https://wattenberger.com/blog/d3-interactive-charts

### Doorklikken op een bar en zie de subcategorie/andere data.

## Bar chart opzet

Opzet voor svg, selecteer uit de html de svg en stopt deze in een variabele
Vervolgens geef je de svg een hoogte en een breedte en een margin, als je dat wilt.
```js
	const svg = d3.select('svg');

	const margin = 80;
	const width = 1000 - 2 * margin;
	const height = 600 - 2 * margin;

```
Dan maak je een constante chart aan, die je toevoegd aan een groep, hier ga je de margin aanroepen.
Vervolgens bepaal roep je de width voor op de x-as voor het bereik en geef je aan wat hier moet komen te staan, in dit geval moet hier de naam van de catogorie van elke bar komen te staan uit de database. Voor de y-as doe je bijne hetzelfde en roep je de height aan en geef je een bereik mee.
```js
	const chart = svg.append('g')
		.attr('transform', `translate(${margin}, ${margin})`);

	const xScale = d3.scaleBand()
		.range([0, width])
		.domain(results.map((s) => s.category))
		.padding(0.4)

	const yScale = d3.scaleLinear()
		.range([height, 0])
		.domain([0, 240]);

	const makeYLines = () => d3.axisLeft()
		.scale(yScale)
```
Hier maak je weer een nieuwe groep aan, en geef ik grid mee aan de achtergrond van de grafiek, zodat je duidelijk kunt zien tot waar de bars precies komen. Ook geef ik de y-as en x-as een lijn mee aan de zijkant en onderkant.
```js
	chart.append('g')
		.attr('transform', `translate(0, ${height})`)
		.call(d3.axisBottom(xScale));

	chart.append('g')
		.call(d3.axisLeft(yScale));

	chart.append('g')
		.attr('class', 'grid')
		.call(makeYLines()
		.tickSize(-width, 0, 0)
		.tickFormat('')
		)
```
Nieue constante voor elke bar, selecteer de hele chart, en roep de data aan die je wilt gebruiken en maak een nieuwe groep. De bar wordt nu vierkant. Ook geef ik een hover mee aan elke bar. Als je hovert, wordt eerst de bar weggehaald en een nieuwe terug geplaatst met een doorzichtigheid. Anders bleef de oude bar staan, en zie je ze over elkaar heen. Als je de hover loslaat, komt de bar weer terug. Ook voeg ik een lijn toe aan de max van elke bar. 
```js
	const categroryBar = chart.selectAll()
		.data(results)
		.enter()
		.append('g')

	categroryBar
		.append('rect')
		.attr('class', 'bar')
		.attr('x', (g) => xScale(g.category))
		.attr('y', (g) => yScale(g.value))
		.attr('height', (g) => height - yScale(g.value))
		.attr('width', xScale.bandwidth())
		.on('mouseenter', function (actual, i) {
		d3.selectAll('.value')
			.attr('opacity', 0)

		d3.select(this)
			.transition()
			.duration(300)
			.attr('opacity', 0.6)
			.attr('x', (a) => xScale(a.category) - 5)
			.attr('width', xScale.bandwidth() + 10)

		const y = yScale(actual.value)

	// LIJN BOVEN DE BAR CHARTS VOOR EEN DUIDELIJK OVERZICHT
		line = chart.append('line')
			.attr('id', 'limit')
			.attr('x1', 0)
			.attr('y1', y)
			.attr('x2', width)
			.attr('y2', y)

		categroryBar.append('text')
			.attr('class', 'divergence')
			.attr('x', (a) => xScale(a.category) + xScale.bandwidth() / 2)
			//.attr('y', (a) => yScale(a.value) + 30)
			.attr('fill', 'white')
			.attr('text-anchor', 'middle')

		})
		.on('mouseleave', function () {
		d3.selectAll('.value')
			.attr('opacity', 1)

		d3.select(this)
			.transition()
			.duration(300)
			.attr('opacity', 1)
			.attr('x', (a) => xScale(a.category))
			.attr('width', xScale.bandwidth())

// Bovenste lijn voor de max weghalen als je de muis op een andere bar doet.
		chart.selectAll('#limit').remove()
		chart.selectAll('.divergence').remove()
		})
```
Als laatst zet je text op de x en y as en kun je de visualisatie een naam geven. Ook geef ik hier mee dat er een waarde in text vorm op de bar moet staan. 
```js
	categroryBar
		.append('text')
		.attr('class', 'value')
		.attr('x', (a) => xScale(a.category) + xScale.bandwidth() / 2)
		.attr('y', (a) => yScale(a.value) + 40)
		.attr('text-anchor', 'middle')
		.text((a) => `${a.value}`)

// Text naast de visualisatie op de y as 'Aantal ruilmiddelen'
	svg
		.append('text')
		.attr('class', 'label')
		.attr('x', -(height / 2) - margin)
		.attr('y', margin / 2.4)
		.attr('transform', 'rotate(-90)')
		.attr('text-anchor', 'middle')
		.text('Aantal ruilmiddelen')

// Text onder de visualisatie op de x as 'categorie'
	svg.append('text')
		.attr('class', 'label')
		.attr('x', width / 2 + margin)
		.attr('y', height + margin * 1.7)
		.attr('text-anchor', 'middle')
		.text('categorie')

// Text voor titel visualisatie 'Uit welke ruilmiddelen bestaat de collectie?'
	svg.append('text')
		.attr('class', 'title')
		.attr('x', width / 2 + margin)
		.attr('y', 40)
		.attr('text-anchor', 'middle')
		.text('Uit welke ruilmiddelen bestaat de collectie van het NMWC?')

}
```

