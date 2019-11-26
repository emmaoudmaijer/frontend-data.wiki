## Week 1

### Maandag - Repo opzetten en concept bedenken.
Vandaag ben ik bezig geweest met het bedenken van een concept voor het nieuwe project frontend-data. Ik heb besloten om verder te gaan vanuit de datavisualisatie voor het vak functional programming, waar ik dan een interactie aan toe ga voegen. De interactie die ik wil gaan toevoegen is een tooltip en een update aan de bar chart. De tooltip lijkt me goed om toe te voegen omdat je als bezoeker van het museum niet echt een idee hebt van wat er allemaal in ruilmiddelen zit. In de tooltip krijg je bij elke categorie nu een afbeelding te zien van een voorwerp uit de categorie. Zo krijg je een goed beeld van wat bijvoorbeeld 'stenengeld' is. 

De update die ik ook wil toevoegen moet ervoor zorgen dat je nog een beter beeld krijgt van de ruilmiddelen, doordat je in de categorie 'munten' weer verder kan klikken en je een nieuwe bar krijgt met de ruilmiddelen die alleen binnen de munten vallen. Zo krijg je een beter overzicht.

### Dinsdag - Data & tooltip
Dinsdag ben ik vooral bezig geweest met kijken naar welke data ik nog meer nodig heb voor mijn concept. Ik wil een clickable bar chart maken waarmee je een categorie verder kan klikken als je op 1 bar klikt. Hiervoor heb ik dus nog een query nodig die alle subcategorien van de ruilmiddelen binnen haalt. De eerste query heb ik al, over de sub categorie van alle ruilmiddelen 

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
Nu wil ik er morgen nog 1 maken met nog een categorie lager.

Verder ben ik vandaag ook begonnen met het maken van de tooltip, ik heb veel filmpjes gekeken en het proberen toe te passen in mijn project. 

### Woensdag - Tooltip en sparql query 

Vandaag heb ik een nieuwe query gemaakt die elke subcategorie van de normale categorieen ophaalt.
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
Deze query is bijna hetzelfde als de eerste query van de eerste categorieen, alleen is de termmaster anders, omdat ik natuurlijk een categorie lager zit. Deze query ga ik proberen samen te voegen met de andere, zodat ik in mijn javascript bestand maar 1 query heb om mee te werken dat lijkt mij makkelijker.

Verder ben ik verder gaan werken aan mijn tooltip en deze verder uitgewerkt, hij staat er nu, maar moet alleen nog goed gestyled worden. Om te zien hoe ik de tooltip heb gemaakt, zie [Interactie toepassing d3](https://github.com/emmaoudmaijer/frontend-data/wiki/D3-toepassing-interactie)

### Donderdag - Wiki, en events voor data veranderen

Donderdag heb ik vooral gewerkt aan mijn wiki en deze goed opgezet. Nadat ik hier naar mijn idee redelijke opzet had ben ik een begin gaan maken aan het update pattern. Ik moest de de queries samenvoegen tot 1 dus ik ben eerst gaan kijken hoe ik dat ging doen. Ook heb ik een click functie gemaakt op de bars zodat als je klikt de data kan gaan opdaten.

Zie [Data uit sparql](https://github.com/emmaoudmaijer/frontend-data/wiki/Data-uit-sparql) Om te zien wat ik met de data doe en hoe ik 1 query heb gemaakt.

### Vrijdag - Check-up en interactie

Vandaag heb ik een check-up gehad en een idee gekregen of ik in de goede richting ging met mijn interacties. Ik moest nog erg veel doen maar ik zat wel in de goede richting gelukkig. Ook heb ik mijn wiki weer bijgewerkt

## ---Weekend---


