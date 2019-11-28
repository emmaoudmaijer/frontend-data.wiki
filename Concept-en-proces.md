Tijdens het project bij functional programming ben ik bezig geweest met maken van een datavisualisatie voor het nationaal museum van wereldculturen [NMWC](https://www.afrikamuseum.nl/nl/themas/onze-collectie-1?gclid=Cj0KCQjw6eTtBRDdARIsANZWjYaDdzuJw6gfUXT65gssgV_yT2V9FASpszgdB04drYlTOWh2ZV4CmXQaAhKsEALw_wcB). 

Eerst begon ik om te gaan kijken wat een interessant onderwerp was om een datavisualisatie over te gaan maken. 
verschillende ideeen die in me op kwamen:
* Vervoersmiddelen uit de collectie
* Genezingstradities wereldwijd
* Ruilmiddelen

Eigenlijk leek mij de ruilmiddelen het meest interessantst om iets mee te gaan doen. De collectie van de ruilmiddelen bevat bijna 7000 objecten en is best wel belangrijk in de geschiedenis van handel. In traditionele samenlevingen was 'geld' niet het algemeen geldige waardemiddel, dat het in de moderne economie is. Men gebruikte voor verschillende doeleinden verschillende ruilmiddelen. Het lijkt me interessant om door middel van een datavisualisatie te laten zien waar de ruilmiddelen het meest voor kwamen.

De interactie die ik wil gaan toevoegen is een tooltip en een update aan de bar chart. De tooltip lijkt me goed om toe te voegen omdat je als bezoeker van het museum niet echt een idee hebt van wat er allemaal in ruilmiddelen zit. In de tooltip krijg je bij elke categorie nu een afbeelding te zien van een voorwerp uit de categorie. Zo krijg je een goed beeld van wat bijvoorbeeld 'stenengeld' is. 

De update die ik ook wil toevoegen moet ervoor zorgen dat je nog een beter beeld krijgt van de ruilmiddelen, doordat je in de categorie 'munten' weer verder kan klikken en je een nieuwe bar krijgt met de ruilmiddelen die alleen binnen de munten vallen. Zo krijg je een beter overzicht.

Vervolgens heb ik een onderwerp gekozen welke mij het meest interessants lijkt om uit te werken. Hiervan ben ik verschillende versies van gaan schetsen. 
![schets concept](images/schets1.png)
![schets concept](images/schets2.png)

### Het concept:
De datavisualisatie laat zien hoeveel ruilmiddelen er zijn binnen de collectie van het NMWC binnen de catagorie Geld. Onder geld zitten weer verschillende soorten geld en met deze visualisatie kun je zien wat voor soort geld er is en hoeveel objecten er zijn binnen de verschillende categorieën.

### Features
- Je kunt met de muis over een categorie gaan en dan zie je een duidelijke lijn van hoeveel objecten er onder die categorie vallen.
- Je kunt op de categorie munten door klikken om zo bij de subcategorieën van de munten te komen en weer een nieuwe bar chart krijgt met nieuwe inhoud.
- Je krijgt een toolbar te zien zodat je een beter beeld krijg van wat er allemaal in de categorie van elke bar zit.

### Welke data heb ik daar voor nodig om mijn idee uit te gaan werken?

Lees [Data uit sparql](https://github.com/emmaoudmaijer/frontend-data/wiki/Data-uit-sparql) voor de samenvatting van welke data ik heb gebruikt om zo een beter beeld te krijgen van mijn concept

### Uitwerking
#### De datavisualisatie
 ![datavisualisatie](images/bloggif_5dde7dd9700e8.gif)

### Beginscherm bar chart:
![datavisualisatie](images/uitwerking1.png)
### Als je klikt op munten kom je hier, een categorie verder:
![datavisualisatie](images/uitwerking2-kopie.png)

### Om meer te weten over wat ik per dag heb gedaan zie: 
 * [Week 1](https://github.com/emmaoudmaijer/functional-programming/wiki/Week1-Functional-programming)
 * [Week 2](https://github.com/emmaoudmaijer/functional-programming/wiki/Week2-Functional-programming)