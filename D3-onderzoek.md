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
## Wat is SVG?

**SVG** staat voor *Scalable Vector Graphics*. Grafische formaten als jpg en gif werken met pixels, deze afbeeldingen bestaan dus uit punten. Als je deze plaatjes/afbeeldingen dan vergroot begin je deze pixels heel duidelijk te zien. Het plaatje wordt dan korrelig. 

SVG afbeeldingen worden op een andere manier samengesteld. De afbeeldingen worden niet als puntjes in het geheugen opgeslagen maar er wordt gekeken naar de lijnen waaruit de tekening is opgebouwd. Als je dan een afbeelding vergroot komen deze punten verder uit elkaar te liggen en wordt er gewoon een nieuwe lijn tussen de punten getrokken. Je hebt dan alsnog een hele scherpe foto.

### Voorbeelden:
Eerst maak je een div (mag ook wat anders zijn), dit element geef je een class
```js
<body>
  <div id="drawing"></div>
</body>
```
Vervolgens maak je in javascript een svg aan binnen dat zelfde element:
```js
var draw = SVG('drawing').size(300, 300)
var rect = draw.rect(100, 100).attr({ fill: '#f06' })
```
Hierna kun je aan de slag met je svg.

Je kunt je svg ook maken met alleen html:
```js
<svg  xmlns="http://www.w3.org/2000/svg"
      xmlns:xlink="http://www.w3.org/1999/xlink">
    <rect x="10" y="10" height="100" width="100"
          style="stroke:#ff0000; fill: #0000ff"/>
</svg>
```
Zo komt die er dan uit te zien:
![svg](images/svg.png)

### D3 Scales

Scale functions zijn javascript functies die een input nemen (number, date, category) en een waarde (color, lengte) terug geven
**Normale scale:**
```js
var myScale = d3.scaleLinear()
  .domain([0, 10])
  .range([0, 600]);
```
D3 maakt een functie myScale die input tussen 0 en 10 (domain) accepteert en deze toewijst aan output tussen 0 en 600 (het bereik).
Je kan myScale gebruiken om posities te berekenen op basis van je data

**scaleSqrt()**
De schaal scaleSqrt is een speciaal geval van de vermogensschaal (waarbij k = 0,5) en is handig voor het rangschikken van cirkels per gebied (in plaats van straal). Zo krijg je een duidelijk overzicht van je visualisatie in plaats van dat alle waardes te ver uit elkaar zitten en je deze niet kunt zien.

```js
ar sqrtScale = d3.scaleSqrt ()
   .domein ([0, 100])
   .bereik ([0, 30]);

sqrtScale (0); // geeft 0 terug
sqrtScale (50); // retourneert 21.21 ...
sqrtScale (100); // geeft 30 terug
```

**scaleLog()**
Logschalen interpoleren met behulp van een logfunctie (y = m * log (x) + b) en kunnen nuttig zijn wanneer de gegevens exponentieel van aard zijn.
```js
var logScale = d3.scaleLog ()
   .domein ([10, 100000])
   .bereik ([0, 600]);

logScale (10); // geeft 0 terug
logScale (100); // retourneert 150
logScale (1000); // geeft 300 terug
logScale (100,000); // retourneert 600
```
**Bron:** https://www.d3indepth.com/scales/
## Canvas en SVG
### Verschillen
**Svg:**
- Html elementen, kun je genereren met javascript api's
- Svg is xml based, elementen die kunnen genest zijn in andere elementen
- Volgorde bij svg maakt uit
- Svg voor schalen

**canvas:**
- Raster
- Canvas kun je maken met javascript
- Canvas voor simpelere dingen

## Bar chart opzet met d3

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

