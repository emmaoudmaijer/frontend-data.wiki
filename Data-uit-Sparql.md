## Wat voor data heb ik nodig

Nadat ik mijn concept voor de datavisualisatie had bepaald, begon ik met nadenken over welke data ik nodig heb voor het concept en hoe ik dit kon gaan ophalen uit sparql. Ik had in ieder geval nodig:
* Alle ruilmiddelen
* Alle categorieën binnen de ruilmiddelen.

Vervolgens moest ik gaan kijken hoe ik de data kon gaan ophalen. Omdat ik natuurlijk een clickable bar chart wil gaan maken waarmee je een categorie verder kan klikken als je op 1 bar klikt, heb ik 2 queries nodig:
* De subcategorieën van de ruilmiddelen
* De subcategorieën daar weer van. (Nog een stapje lager)

#### Hoe ga ik deze data ophalen?
![data uit sparql](images/sparql-kopie.png)
##### Query 1
Door middel van deze query heb ik de eerste data opgehaald uit SPARQL. 

```js
`
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cat ?catLabel (COUNT(?cho) AS ?choCount) (SAMPLE(?afb) AS ?afbSample)
WHERE {
<https://hdl.handle.net/20.500.11840/termmaster12591> skos:narrower/skos:narrower ?cat .

  ?cat skos:prefLabel ?catLabel .

  # geef de subcategorieen van ruilmiddelen
  ?cat skos:narrower* ?type .

  # geef objecten bij de onderliggende types
  ?cho edm:object ?type . 
  
    ?cho edm:isShownBy ?afb .
  
} GROUP BY ?cat ?catLabel
`
```
Ik haal hier de subcategorie op bij de ruilmiddelen die vallen onder geld. Zo heb ik 7 categorieën overgehouden met daarbinnen de ruilmiddelen. Deze query ga ik omzetten naar json in een functie zodat ik de waardes en categorieën kan gebruiken. Ik heb de query zo geschreven dat er geen lege waardes in de data voor komen en de console geeft dan ook precies terug wat ik zou willen, namelijk een foto, elke category van ruilmiddelen uit de eerste rang en de waarde van hoeveel ruilmiddelen er binnen die categorie in de collectie aanwezig zijn.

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
      console.log(newResults)
			bouwViz(newResults)
		})
}
```

Als je nu in de console kijkt, krijg dit uit de query terug.
![console](images/console1.png)

##### Query 2
Met deze query haal ik de subcategorieën van de query hierboven op. Ik ga dus nog een stapje lager door een andere termmaster te gebruiken.
```js
`
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cat ?catLabel (COUNT(?cho) AS ?choCount) (SAMPLE(?afb) AS ?afbSample)
WHERE {
<https://hdl.handle.net/20.500.11840/termmaster12596> skos:narrower ?cat .

  ?cat skos:prefLabel ?catLabel .

  # geef de subcategorieen van ruilmiddelen
  ?cat skos:narrower* ?type .

  # geef objecten bij de onderliggende types
  ?cho edm:object ?type . 
  
    ?cho edm:isShownBy ?afb .
  
} GROUP BY ?cat ?catLabel
`
```
**De console geeft dit terug bij deze query.** Alle waarders van elke subcategorie weer.
![console](images/console2.png)

Nu heb ik dus twee queries. Deze kloppen beide, maar in mijn script is het netter als je deze kunt samenvoegen in 1 query, aangezien de queries bijna hetzelfde zijn behalve de termmaster en de categorieën. Om dit te realiseren heb ik de query uit elkaar gehaald zodat je drie variabelen hebt die de query maken, en zodat het middelste deel van de query kan aanpassen zodat ik de regel kan vervangen die anders is. 

```js
const url = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-09/sparql"
const queryStart = `
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cat ?catLabel (COUNT(?cho) AS ?choCount) (SAMPLE(?afb) AS ?afbSample)
WHERE {
`;

//geef subtypes van ruilmiddelen
let termMaster = `
  <https://hdl.handle.net/20.500.11840/termmaster12591> skos:narrower/skos:narrower ?cat .
`;

const queryEnd = `
  ?cat skos:prefLabel ?catLabel .

  # geef de subcategorieen van ruilmiddelen
  ?cat skos:narrower* ?type .

  # geef objecten bij de onderliggende types
  ?cho edm:object ?type . 
  
    ?cho edm:isShownBy ?afb .
  
} GROUP BY ?cat ?catLabel
`;

let query = queryStart + termMaster + queryEnd;
```
Voor nu is dit de query waar de visualisatie mee begint, want dit zijn de subcategoriën van de ruilmiddelen. Om de bar chart te updaten als je er op klikt, moet ik het linkje bij de termmaster vervangen door het linkje van de andere query. Dat doe ik in een nieuwe functie 'click' binnenin de functie buildViz (het bouwen van de hele visualisatie)

```js
    categoryBar
		  .on('click', function (actual, i, category) {

			termMaster = `
			<https://hdl.handle.net/20.500.11840/termmaster12596> skos:narrower ?cat .
		  `;
		  		  
		  query = queryStart + termMaster + queryEnd;
		  console.log(query);
		  d3.select('svg').remove();
		  var svg = d3.select("#container").append("svg").attr("width","960").attr("height", "600");
		  inner = svg.append("g");

		  Ruilmiddelperland()
		})
```
Hier remove ik de hele svg, en zet ik de nieuwe bars terug met de nieuwe data. Dit gebeurt als je op een bar klikt door de onclick functie.

#### Enter en remove
Je kan dit ook met enter, update en remove doen in d3.

```js
var circles = svg.selectAll("circle")
    .data(data)
  .enter().append("circle");
```
Data verwijderen doe je met remove

```js
d3.selection.data(...).exit().remove()
```
Het onderste stukje code selecteert hier alle paragraph elementen en bindt er 5 gegevens uit de data aan vast. Wanneer je de enter-selectie selecteert, krijg je het place holder element voor het data-element nummer 5.

```js
d3.select("body").selectAll("p")
    .data([1, 2, 3, 4])
  .enter().append("p")
    .attr("id", function(d) { return "p_"+d; });

var dataSelection = d3.select("body")
    .selectAll("p")
    .data([1, 2, 3, 4, 5]);

dataSelection.enter();
```
Bron: https://www.dashingd3js.com/lessons/d3-basic-general-update-pattern