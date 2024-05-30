# Docker en Docker Compose Installatie en Configuratie
> ## 1. Inleiding tot MongoDB

MongoDB is een populaire, open-source, documentgeoriënteerde NoSQL-database die bekend staat om zijn schaalbaarheid en flexibiliteit. In plaats van de traditionele relationele databasebenadering, waarbij gegevens worden opgeslagen in tabelvorm met rijen en kolommen, slaat MongoDB gegevens op in JSON-achtige documenten met dynamische schema's. Dit betekent dat de structuur van de gegevens kan variëren van document tot document.

### Belangrijke Kenmerken van MongoDB

1. **Documentgeoriënteerd**:
   MongoDB slaat gegevens op in BSON (Binary JSON) formaten. Elk document is een set van sleutel-waarde paren, wat het mogelijk maakt om complexe gegevensstructuren op te slaan, zoals geneste documenten en arrays.

2. **Schaalbaarheid en Prestaties**:
   MongoDB ondersteunt horizontale schaalbaarheid door middel van sharding. Dit betekent dat de database over meerdere servers kan worden verdeeld om hoge verkeersvolumes en grote datasets te verwerken. Daarnaast biedt het uitstekende prestaties door het gebruik van ingebouwde indexering en geavanceerde queryoptimalisatie.

3. **Flexibiliteit in Gegevensschema**:
   In tegenstelling tot relationele databases waar het schema van tevoren vastligt, biedt MongoDB een flexibel schemaontwerp. Dit maakt het eenvoudiger om veranderingen in de applicatiegegevens door te voeren zonder complexe migraties.

4. **Rijke Querytaal**:
   MongoDB biedt een krachtige en uitgebreide querytaal die geavanceerde filtermogelijkheden, aggregaties, en andere bewerkingen ondersteunt. Dit maakt het mogelijk om complexere zoekopdrachten en data-analysetaken uit te voeren.

5. **Geïntegreerde Replicatie en Hoge Beschikbaarheid**:
   Door middel van replica sets zorgt MongoDB voor automatische failover en gegevensredundantie. Replica sets bestaan uit een primaire database en secundaire databases die een kopie van de gegevens bevatten, wat bijdraagt aan hoge beschikbaarheid en betrouwbaarheid.

6. **Breed Ecosysteem en Ondersteuning**:
   MongoDB wordt ondersteund door een breed scala aan tools en diensten, waaronder MongoDB Atlas, een volledig beheerde cloudoplossing, en een actieve community die bijdraagt aan de ontwikkeling en ondersteuning van de database.

### Gebruikscases van MongoDB

- **Contentbeheer en Publicatiesystemen**:
  Door de flexibele structuur kunnen inhoudelijke gegevens, zoals artikelen en blogposts, eenvoudig worden beheerd en gewijzigd.

- **Real-time Analyses en Big Data Toepassingen**:
  Dankzij de schaalbaarheid en prestaties kan MongoDB grote hoeveelheden gegevens verwerken en real-time analyses uitvoeren.

- **Mobiele en Sociale Applicaties**:
  MongoDB's capaciteit om grote aantallen gebruikersinteracties en profielen op te slaan en te beheren maakt het ideaal voor mobiele en sociale media-applicaties.

- **IoT (Internet of Things)**:
  Voor IoT-toepassingen waar apparaten voortdurend gegevens genereren, kan MongoDB omgaan met de hoge doorvoer en variabiliteit van de gegevens.

### Conclusie

MongoDB biedt een krachtige en flexibele oplossing voor het beheren van moderne applicaties en gegevensintensieve omgevingen. Het combineert de voordelen van een documentgeoriënteerde benadering met robuuste functies voor schaalbaarheid, prestaties en gegevensbeheer.

Voor meer informatie en documentatie, bezoek de [officiële MongoDB website](https://www.mongodb.com/).

---

***
> ## 1. Docker en Docker Compose Installatie:

Zorg ervoor dat Docker en Docker Compose op uw computer zijn geïnstalleerd. U kunt deze tools downloaden van de officiële Docker-website en de installatie-instructies volgen.

***

> ## 2. Projectdirectory Aanmaken

Maak een directory voor uw project aan en ga naar deze directory. Bijvoorbeeld:

```bash
mkdir IT_Mongo

cd IT_Mongo
```

<img width="463" alt="Screenshot 2024-05-29 at 17 31 38" src="https://github.com/imdatce/IT-Landscape/assets/126975081/2431921b-9247-4140-be51-d866cfa3ef37">

***

> ## 3. Maak het docker-compose.yml Bestand

Maak in de projectdirectory een bestand genaamd `docker-compose.yml` en voeg de volgende inhoud toe:


version: '3.8'

services:

mongo:

image: mongo:latest

container_name: my-mongo-container

ports:

- "27017:27017"

environment:

MONGO_INITDB_ROOT_USERNAME: root

MONGO_INITDB_ROOT_PASSWORD: example

volumes:

- mongo-data:/data/db

volumes:

mongo-data:


<img width="905" alt="Screenshot 2024-05-29 at 17 34 11" src="https://github.com/imdatce/IT-Landscape/assets/126975081/be46ba7b-57ad-4c35-a24f-ddd5fa2eb3ad">


Dit `docker-compose.yml` bestand bevat de volgende componenten:

- **version**: De versie van het Compose-bestand.

- **services**: Definieert de MongoDB containerdienst.

- **mongo**: Naam van de dienst. Dit wordt onze MongoDB container.

- **image**: Geeft aan welke Docker image gebruikt moet worden (`mongo:latest`).

- **container_name**: De naam die aan de container wordt gegeven.

- **ports**: Poorttoewijzing tussen de host en de container (`27017:27017`).

- **environment**: Omgevingsvariabelen (root gebruikersnaam en wachtwoord).

- **volumes**: Een Docker volume voor het opslaan van MongoDB-gegevens.


***

> ## 4. MongoDB Starten met Docker Compose

Voer in de terminal de volgende opdracht uit in de directory waar het `docker-compose.yml` bestand zich bevindt:

```bash
docker-compose up -d
```


<img width="567" alt="Screenshot 2024-05-29 at 17 35 57" src="https://github.com/imdatce/IT-Landscape/assets/126975081/04decce1-07d8-4515-945c-7bf5ef2c967f">


Deze opdracht start de MongoDB container op de achtergrond.

***

> ## 5. Controleren of MongoDB Draait


Gebruik de volgende opdracht om te controleren of MongoDB draait:

```bash
docker ps
```


<img width="572" alt="Screenshot 2024-05-29 at 17 36 29" src="https://github.com/imdatce/IT-Landscape/assets/126975081/e9db7291-352a-41fa-919f-791862ced5c3">


U zou een container met de naam `my-mongo-container` in de uitvoer moeten zien. U kunt ook controleren door verbinding te maken met MongoDB. Gebruik een MongoDB-client of een andere MongoDB-tool (bijvoorbeeld MongoDB Compass):


_**Host: localhost**_

_**Port: 27017**_

_**Username: root**_

_**Password: example**_



***

> ## 6. Verbinden met MongoDB Compass

1. **Download en Installeer MongoDB Compass**: Download en installeer MongoDB Compass vanaf de [MongoDB Compass pagina](https://www.mongodb.com/try/download/compass).

2. **Start MongoDB Compass**.

3. **Voer de Verbinding Informatie In**:
   - **Hostname**: `localhost`
   - **Port**: `27017`
   - **Authentication**: `Username / Password`
   - **Username**: `root`
   - **Password**: `example`
   - **Authentication Database**: `admin`

<img width="999" alt="Screenshot 2024-05-29 at 17 52 36" src="https://github.com/imdatce/IT-Landscape/assets/126975081/d227a1e6-8199-472e-90d8-eb6b23304686">

<img width="1024" alt="Screenshot 2024-05-29 at 17 53 34" src="https://github.com/imdatce/IT-Landscape/assets/126975081/bc0760f6-d8eb-4d9e-bcb2-b14a3dc4e257">



4. **Test de Verbinding**: Klik op de "Test" knop om de verbinding te testen.

5. **Maak Verbinding**: Klik op de "Connect" knop om verbinding te maken.

<img width="510" alt="Screenshot 2024-05-29 at 17 54 41" src="https://github.com/imdatce/IT-Landscape/assets/126975081/a246094a-34d3-4e3c-a0be-4bc37dd73b24">


Door deze stappen te volgen, kunt u eenvoudig verbinding maken met uw MongoDB database, hetzij via de command line client of via MongoDB Compass.

> ## 7. Maak een Database en Collectie
Nadat u bent verbonden, klik op de "Create Database" knop in het navigatiepaneel aan de linkerkant.
Voer een naam in voor de nieuwe database en de eerste collectie. Bijvoorbeeld, database naam: ImdatDbTest, collectie naam: students.


Klik op de "Create Database" knop om uw database en collectie aan te maken.

## Voeg Studentenrecords Toe
Selecteer de students collectie.
Klik op de "Insert Document" knop en voeg studentendocumenten toe in JSON-indeling. Bijvoorbeeld:

```bash
{
  "Name": "Ali",
  "Surname": "Veli",
  "Age": 20,
  "Class": "1"
}
```

Voeg een ander studentendocument toe:

```bash
{
  "Name": "Aisha",
  "Surname": "Yilmaz",
  "Age": 22,
  "Class": "2"
}
```

Voeg de documenten toe en sla ze op.

<img width="817" alt="Screenshot 2024-05-29 at 18 04 52" src="https://github.com/imdatce/IT-Landscape/assets/126975081/3199e05d-5735-4014-931d-37951153db15">


## Data Query en Filtering
Klik op het "Filter" tabblad in de students collectie.
Schrijf de volgende query om studenten te filteren op class:

```bash
{ "class": "1" }
```

Voer de query uit en bekijk de resultaten. Alleen studenten van de "1" afdeling worden weergegeven.

## Data Bijwerken
In de students collectie, selecteer het document dat u wilt bijwerken (bijvoorbeeld, "Ali Veli").
Nadat u het document hebt geselecteerd, klik op de "Edit Document" knop.
Werk de leeftijd van de student bij, bijvoorbeeld:

```bash
{
  "Name": "Ali",
  "Surname": "Veli",
  "AGE": 21,
  "Class": "1"
}
```
Sla de wijzigingen op.

## Aggregatiebewerkingen
Klik op het "Aggregation" tabblad in de students collectie.
Maak een aggregatie-pijplijn om het gemiddelde leeftijd van studenten te berekenen. Bijvoorbeeld:

```bash
[
  { "$group": { "_id": null, "Avg_Age": { "$avg": "$Age" } } }
]
```

Voer de pijplijn uit en bekijk de resultaten.


Samenvatting
Met deze stappen hebben we een studentendatabase gemaakt, studentenrecords toegevoegd, gegevens gequeryd en bijgewerkt, en een eenvoudige aggregatiebewerking uitgevoerd met MongoDB Compass. Deze voorbeeldscenario laat de basisfuncties van MongoDB Compass zien en hoe deze kunnen worden gebruikt.