## D3 update pattern:

### Uitleg update pattern

Door de data() operator toe te passen op een selectie, voeg je eerst data items en DOM-elementen met elkaar samen:

```js 
var selection = d3.select("#de-chart")
  .selectAll(".bar").data(numbers);
```

```js
var numbers = [15, 8, 42, 4];
function update() {
  // Update selection: Resize and position existing 
  // DOM elements with data bound to them.
  var selection = d3.select("#de-chart")
    .selectAll(".bar").data(numbers)
    .style("height", function(d){ 
      return d + "px"; 
    })
    .style("margin-top", function(d){ 
      return (100 - d) + "px"; 
    });
};
update();
```
Als je de data() operator op een selectie toepast, wordt deze selectie (nu met bijgevoegde gegevens) geretourneerd, zodat je style() operators kan gebruiken voor het wijzigen van de grootte en positionering van de bars.

Wanneer je een gegevensset met een elementen selectie samenvoegt, bevat het resultaat  twee verwijzingen (enter() en exit()) naar speciale subselecties. Deze subselecties zijn waarschijnlijk het belangrijkste concept binnen D3: hiermee kan je wijzigingen in een dataset dynamisch verwerken.

### Enter selection

Hier is een vijfde item aan de data array toegevoegd, maar de chart bevat nog steeds maar vier balken om de gegevens weer te geven:

```js
var-nummers = [15, 8, 42, 4, 32];
```

Wanneer een dataset meer items bevat dan er beschikbare DOM-elementen zijn, worden de overtollige data-items opgeslagen in een subset van deze selectie, de enter() selectie.
De enter-selectie is een soort wachtruimte voor data items die net de kamer zijn binnengekomen maar nog niet gebruikt kunnen worden. Nieuwe .bar-DIV's maken en deze toevoegen aan de DOM, is de taak van de operators van D3.

Je hebt toegang tot de enter() selectie .enter() in onze huidige selectie:

```js
var enterSelection = selection.enter();
```

Met deze subselectie bij de hand kan je DOM-operators toepassen om nieuwe div-elementen te maken en deze aan de DOM te koppelen, ze de juiste klassenaam (".bar") toewijzen en hun hoogte en verticale positionering instellen op basis van de waarde van hun gekoppelde datum.

```js
selection.enter().append("div").attr("class", "bar")
  .style("height", function(d){ 
    return d + "px"; 
  })
  .style(“margin-top”, function(d){ 
    return (100 — d) + "px"; 
  });
```

Nu voert de update() functie twee verschillende sets acties uit op de elementen van de selectie. Voor data items die al worden weergegeven door een bar in de chart (de update-selectie), wordt de hoogte van deze bar bijgewerkt op basis van de waarde van het gekoppelde dataitem.
Voor data items die nog geen bar hebben (de enter-selectie), wordt het bar element gemaakt en aan de grafiek gekoppeld en de hoogte dienovereenkomstig bijgewerkt.

```js
var numbers = [15, 8, 42, 4, 32];
function update() {
  var selection = d3.select("#chart")
    .selectAll(".bar").data(numbers);
  // Enter selection: Create new DOM elements for added 
  // data items, resize and position them.
  selection.enter()
    .append("div").attr("class", "bar")
    .style("height", function(d){ 
      return d + "px"; 
    })
    .style("margin-top", function(d){ 
      return (100 - d) + "px"; 
    });
};
update();
```

### Exit()

Met enter voeg je dus dynamisch nieuwe items aan een dataset toe. Op dezelfde manier kan je items uit de dataset verwijderen en D3 de bijbehorende DOM-elementen laten verwijderen. Dit wordt geregeld door de .exit() selectie.

Net zoals de enter() selectie een wachtruimte is voor dataset items die net zijn aangekomen en moeten worden geplaatst, bevat de exit-selectie die data-items die op het punt staan de dataset te verlaten. We kunnen bijvoorbeeld een mouse event handler aan een enter() selectie koppelen zodat klikken op een balk het gekoppelde item uit de dataset verwijdert:

```js
selection.enter()
  .append(“div”).attr(“class”, “bar”)
  .style(“height”, function(d){ 
    return d + "px"; 
  })
  .style(“margin-top”, function(d){ 
    return (100 — d) + "px"; 
  })
  .on(“click”, function(e, i){
    numbers.splice(i, 1);
    update();
  });
```
De volgende keer dat je de updatefunctie aanroept, merkt D3 dat het datum gebonden aan het derde bar element is verwijderd en wordt dit DOM-element toegevoegd aan de exit():

Met operators die aan de exit() selectie zijn gekoppeld, kan je de DOM-elementen die ze achterlaten 'opschonen' zonder de rest van je grafiek te beïnvloeden:

```js
selection.exit().remove();
```

Hier boven pas je de operator remove() van D3 toe om elementen uit de DOM te verwijderen. Omdat het wordt toegepast op de eerder gedefinieerde exit-selectie, heeft het alleen invloed op die DOM-elementen waaraan geen datum meer is gebonden.
Het de bar chart is nu weer bijgewerkt tot vier bars die vier items in onze dataset vertegenwoordigen.

De updatefunctie voert nu drie verschillende soorten acties uit, afhankelijk van het type selectie waartoe de dataset items behoren: Enter(), Update() of Exit(). 

### Aanpassingen herkansing
Voor Frontend-data had ik het update pattern van d3 niet toegepast en hier ook geen uitleg over geschreven. Ik begreep het update pattern niet en had deze verkeerd toegepast. 

```js
categoryBar
		.on('click', function (actual, i, category) {
			termMaster = `
			<https://hdl.handle.net/20.500.11840/termmaster12596> skos:narrower ?cat .
		  `;
		  query = queryStart + termMaster + queryEnd;
		  d3.select('svg').remove();
		  var svg = d3.select("#container").append("svg").attr("width","960").attr("height", "600");
		  inner = svg.append("g");
		  Ruilmiddelperland()
		})
```

Zoals je kunt zien heb ik hier de hele SVG weggehaald, deze opnieuw getekend en vervolgens de functie die de visualisatie maakt, opnieuw uitvoerd. Dit werkte wel, maar kan veel netter zonder dat je de hele svg weghaald. De update staat random ergens in de visualisatie en ook niet netjes in een functie. 

### Hoe heb ik het nu zelf toegepast?

Voor mijn eigen bar chart heb ik het update pattern zo goed mogelijk toe proberen te passen. Dit vond ik nog best lastig omdat het steeds niet helemaal goed ging. Eerst heb ik een update functie gemaakt die ik aanroep met een button (op dit moment nog wel). Vervolgens vervang ik de link van de huidige termaster met de nieuwe termaster waar de nieuwe data in staat. Deze plak ik tussen de query zodat ik de nieuwe query kan gebruiken als de newData in de functie runSPARQL.

```js
function update(){
		termMaster = `
			<https://hdl.handle.net/20.500.11840/termmaster12596> skos:narrower ?cat .
			`;				
			query = queryStart + termMaster + queryEnd;
			newData = query 
			console.log(newData)
			
			d3.select("button").remove();
		
			d3.selectAll("g")
				.enter()
				.data(runSPARQL(newData))

			d3.selectAll("g").data(results)
				.exit().remove();
			d3.selectAll("text")
			.remove();
	}

	let button = d3.select("#container").append('button')
	button
		.text('Algemeen contact')
		.style('background-color', 'yellow')
		.style('color', 'black')
		.on('click', update)
}
```


### Bronnen:
- https://www.youtube.com/watch?v=IyIAR65G-GQ
- https://medium.com/@c_behrens/enter-update-exit-6cafc6014c36