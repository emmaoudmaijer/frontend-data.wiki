### Maandag - Verder met data updaten

In de tweede week van het project wilde ik me vooral focussen op het verder uitwerken van de interacties. Wat moet er nog gebeuren?
- Nog wat dingen bijwerken in de wiki (update, d3, data)
- update pattern goed maken
- tooltip stijlen
- Scale aanpassen bar chart
- Readme toevoegen

Morgen hebben we een peer review en krijg ik nog een beter beeld van wat ik allemaal nog moet doen wat me denk ik erg zal gaan helpen.

Verder heb ik vandaag dus gewerkt aan de interacties, ik ben verder gegaan met het updaten van de data wat nog niet helemaal soepel ging. Aangezien het data updaten nu lukt, maar je ziet nu de bar charts over elkaar heen wat natuurlijk niet de bedoeling is. Hier moet ik dus nog een oplossing op bedenken in deze dagen. 

### Dinsdag - tooltip stylen en peer revieuw

vandaag ben ik vooral bezig geweest met het opnieuw stijlen van de tooltip omdat ik deze niet goed vond, en hebben we een peer review gedaan. Ik heb feedback gekregen van Eyob en Mark wat ik erg fijn vond, omdat ik dan een beter idee kreeg wan wat ik nou echt allemaal nog moest doen. 

**De feedback die ik heb gekregen was vooral:**

- Readme ontbreekt nog. (foto, omschrijving, doelgroep, en data toevoegen aan de readme)
- Scale is nog niet goed, data verschilt te veel.
- In de wiki ontbreekt nog het aantal. (Data, upadate pattern, foto's, d3 onderzoek)
- Link naar live demo werkt nog niet
- Update was nog niet goed toegevoegd

Hier moest dus nog een hoop gebeuren. Gelukkig had ik nog even de tijd en kon ik de feedback nu goed gaan verwerken.

Na de peer review ben ik gelijk begonnen met het maken van een readme, dit vond ik wel even belangrijk dat ik deze alvast had, zodat ik het ook niet zou vergeten. Ook heb ik wat foto's toegevoegd in de wiki en readme. De rest van de dag ben ik verder gegaan met de tooltip.

### Woensdag - data update en feedback verwerken

Woensdag ben ik weer verder gegaan met het verwerken van de feedback uit de peer review. Ook heb ik het data update pattern zo goed mogelijk afgemaakt. Ik heb de link naar de live demo gemaakt, en een aantal dingen in de wiki toegevoegd. De issues die ik heb opgelost heb ik geclosed. Van Robbert heb ik uitleg gekregen over wat voor soorten scale ik kan gebruiken bij mijn visualisatie. Dit was een punt waar ik zeker over na moest denken aangezien ik heel veel verschillende waardes in mijn data had. 1 van 6000 en 1 van 1 bijvoorbeeld. Dit ziet er gek uit als je de visualisatie zo laat zien. Dan valt de waarde met 1, helemaal weg. Met de scale ga ik morgen aan de slag. Vandaag heb ik wel nog een sort functie gemaakt zodat de visualisaties de waardes van groot naar klein laat zien, dit is wat overzichtelijker.

```js
	results.sort(function(a, b) {
		return d3.descending(a.value, b.value)
	})
```

### Donderdag - Wiki bijwerken, laatste interacties afmaken en scale aangepast.

Op de laatste dag voor de deadline ben ik zelf gaan kijken welke schaal ik wilde gaan gebruiken voor mijn bar chart. Dit is wat ik vooral de hele dag heb gedaan, met natuurlijk het bijwerken van mijn wiki. Ik had eerst linear scale gebruikt en nu sqrtscsale. 

```js
let yScale = d3.scaleSqrt() //scale toegevoegd omdat de data te ver uit elkaar lag, om zo een beter overzicht te geven
		.exponent(0.5)
		.range([height, 0])
		.domain([0, d3.max(results.map((s) => s.value))]).nice()
```

Om meer te weten over waarom ik deze keuze heb gemaakt en hoe ik hierbij ben gekomen zie [D3 interactie](https://github.com/emmaoudmaijer/frontend-data/wiki/D3-toepassing-interactie)

### Vrijdag - Oplevering

Behaalde resultaat laten zien in het Tropenmuseum!