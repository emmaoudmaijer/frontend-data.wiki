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

Voor mijn eigen bar chart heb ik het update pattern zo goed mogelijk toe proberen te passen. Dit vond ik nog best lastig omdat het steeds niet helemaal goed ging. Eerst heb ik een update functie gemaakt die ik aanroep met een button. Vervolgens vervang ik de link van de huidige termaster met de nieuwe termaster waar de nieuwe data in staat. Deze plak ik tussen de query zodat ik de nieuwe query kan gebruiken als de newData in de functie runSPARQL.

```js
function update(){
		termMaster = `
			<https://hdl.handle.net/20.500.11840/termmaster12596> skos:narrower ?cat .
			`;				
			query = queryStart + termMaster + queryEnd;
			newData = query 
			console.log(newData)
			
      //nadat de query in de newData zit, kan ik deze data toevoegen aan de g (de bars) in de runSPARQL functie.
			d3.selectAll("g")
				.enter()
				.data(runSPARQL(newData))

      //Vervolgens verwijder ik de oude data die nog onder de nieuwe bars te zien zijn en verwijder ik de overbodige text.
			d3.selectAll("g").data(results)
				.exit().remove();
			d3.selectAll("text")
			.remove();
      d3.select("button").remove();
	}

  //Ik maak een nieuwe button aan met een onclick die de update fuctie aanroept
	let button2 = d3.select("#container").append('button')
	button2
		.text('Munten')
		.on('click', update)
    
}
```
De update functie vervangt nu de oude data met de nieuwe data. Vanaf hier moet je alleen natuurlijk ook nog terug kunnen naar alle ruilmiddelen, waar ik ook een functie voor heb geschreven.

```js
 //Ik maak een nieuwe button aan met een onclick die een nieuwe functie maakt waarmee je terug kan gaan naar alle ruilmiddelen.
let button = d3.select("#container").append('button')
	button
		.text('Alle ruilmiddelen')
		.on('click', function(){
			termMaster = `
			<https://hdl.handle.net/20.500.11840/termmaster12591> skos:narrower/skos:narrower ?cat .
			 `;
			query = queryStart + termMaster + queryEnd;
			d3.selectAll("button").remove();
	
			d3.selectAll("g")
				.enter()
				.data(runSPARQL(query))

			d3.selectAll("g").data(newData)
				.remove();
			d3.selectAll("text")
			.remove();
		})
}
```
In deze functie doe ik hetzelfde als in de update functie. Ik vervang nu alleen de newData met de oude query waardoor je als je op de 'alle ruilmiddelen' button klikt, je terug gaat naar het beginscherm.

Ik heb voor deze manier van updaten gekozen omdat mijn query eigenlijk al clean was toen ik ermee wilde gaan werken. De query kwam al terug als json array met een category en een value, ik hoefde deze bijvoorbeeld niet nog met rollup en nest aan te passen. Het enige wat ik moest doen is de termaster aanpassen als er nieuwe data moest komen na het klikken op een button.

In de runSPARQL functie heb ik de juiste data uit de query gehaald en deze meegestuurd naar de functie die de visualisatie maakt, zodat ik bij de juiste data(results) zou komen. In de update functie hoef ik dan alleen maar de termaster uit de query te vervangen en deze meegeven aan de .data(runSPARQL(newResults)), zo voert die automatisch de nieuwe functie uit. Dit vind ik een makkelijk en snelle manier om de update uit te voeren. 

### Bronnen:
- https://www.youtube.com/watch?v=IyIAR65G-GQ
- https://medium.com/@c_behrens/enter-update-exit-6cafc6014c36