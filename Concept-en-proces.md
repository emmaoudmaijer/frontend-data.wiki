Tijdens het project bij functional programming ben ik bezig geweest met maken van een datavisualisatie voor het nationaal museum van wereldculturen [NMWC](https://www.afrikamuseum.nl/nl/themas/onze-collectie-1?gclid=Cj0KCQjw6eTtBRDdARIsANZWjYaDdzuJw6gfUXT65gssgV_yT2V9FASpszgdB04drYlTOWh2ZV4CmXQaAhKsEALw_wcB). 

Eerst begon ik om te gaan kijken wat een interessant onderwerp was om een datavisualisatie over te gaan maken. 
verschillende ideeen die in me op kwamen:
* Vervoersmiddelen uit de collectie
* Genezingstradities wereldwijd
* Ruilmiddelen

Eigenlijk leek mij de ruilmiddelen het meest interessantst om iets mee te gaan doen. De collectie van de ruilmiddelen bevat bijna 7000 objecten en is best wel belangrijk in de geschiedenis van handel. In traditionele samenlevingen was 'geld' niet het algemeen geldige waardemiddel, dat het in de moderne economie is. Men gebruikte voor verschillende doeleinden verschillende ruilmiddelen. Het lijkt me interessant om door middel van een datavisualisatie te laten zien waar de ruilmiddelen het meest voor kwamen.

Vervolgens heb ik een onderwerp gekozen welke mij het meest interessants lijkt om uit te werken. Hiervan ben ik verschillende versies van gaan schetsen. 
![schets concept](images/schetsen.png)
![schets concept](images/schets.png)

### Het concept:
De datavisualisatie laat zien hoeveel ruilmiddelen er zijn binnen de collectie van het NMWC binnen de catagorie Geld. Onder geld zitten weer verschillende soorten geld en met deze visualisatie kun je zien wat voor soort geld er is en hoeveel objecten er zijn binnen de verschillende categorieën.

### Features
- Je kunt met de muis over een categorie gaan en dan zie je een duidelijke lijn van hoeveel objecten er onder die categorie vallen.
- Uiteindelijk is de bedoeling dat je op elke categorie door kan klikken om zo bij de subcategorieën te komen en weer een nieuwe bar chart krijgt met meer inhoud.

### Welke data heb ik daar voor nodig om mijn idee uit te gaan werken?

Nadat ik mijn concept voor de datavisualisatie had bepaald, begon ik met nadenken over welke data ik nodig heb voor het concept en hoe ik dit kon gaan ophalen uit sparql. Ik had in ieder geval nodig:
* Alle ruilmiddelen
* Alle categorieën binnen de ruilmiddelen.

Vervolgens moest ik gaan kijken hoe ik de data kon gaan ophalen.

#### Hoe ga ik deze data ophalen?
![data uit sparql](images/sparql.png)
Door middel van deze query heb ik data opgehaald uit SPARQL. 
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cat ?catLabel (COUNT(?cho) AS ?choCount) 
WHERE {
  # geef subtypes van ruilmiddelen
  <https://hdl.handle.net/20.500.11840/termmaster12591> skos:narrower/skos:narrower ?cat .
  ?cat skos:prefLabel ?catLabel .

  # geef de subcategorieen van ruilmiddelen
  ?cat skos:narrower* ?type .

  # geef objecten bij de onderliggende types
  ?cho edm:object ?type . 
  
} GROUP BY ?cat ?catLabel
```

Ik haal hier de subcategorie op bij de ruilmiddelen die vallen onder geld. Zo heb ik 7 categorieën overgehouden met daarbinnen de ruilmiddelen.

### Uitwerking

 ![datavisualisatie](images/datavisualisatie.png)
De datavisualisatie

 ![datavisualisatie](images/datavisualisatiehover.png)

 Om meer te weten over wat ik per dag heb gedaan zie: 
 * [Week 1](https://github.com/emmaoudmaijer/functional-programming/wiki/Week1-Functional-programming)
 * [Week 2](https://github.com/emmaoudmaijer/functional-programming/wiki/Week2-Functional-programming)