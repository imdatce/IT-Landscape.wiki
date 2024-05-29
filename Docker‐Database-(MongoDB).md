# Docker en Docker Compose Installatie en Configuratie

***

## 1. Docker en Docker Compose Installatie

Zorg ervoor dat Docker en Docker Compose op uw computer zijn geïnstalleerd. U kunt deze tools downloaden van de officiële Docker-website en de installatie-instructies volgen.

***

## 2. Projectdirectory Aanmaken

Maak een directory voor uw project aan en ga naar deze directory. Bijvoorbeeld:


**_mkdir my-mongo-project_**
**_cd my-mongo-project_**

***

## 3. Maak het docker-compose.yml Bestand

Maak in de projectdirectory een bestand genaamd `docker-compose.yml` en voeg de volgende inhoud toe:


_**version: '3.8'**_
_**services:**_
  _**mongo:**_
    _**image: mongo:latest**_
    _**container_name: my-mongo-container**_
    _**ports:**_
      _**- "27017:27017"**_
    _**environment:**_
      _**MONGO_INITDB_ROOT_USERNAME: root**_
      _**MONGO_INITDB_ROOT_PASSWORD: example**_
    _**volumes:**_
      _**- mongo-data:/data/db**_

_**volumes:**_
  _**mongo-data:**_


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

## 4. MongoDB Starten met Docker Compose

Voer in de terminal de volgende opdracht uit in de directory waar het `docker-compose.yml` bestand zich bevindt:

_**docker-compose up -d**_


Deze opdracht start de MongoDB container op de achtergrond.

***

## 5. Controleren of MongoDB Draait

Gebruik de volgende opdracht om te controleren of MongoDB draait:

_**docker ps**_

U zou een container met de naam `my-mongo-container` in de uitvoer moeten zien. U kunt ook controleren door verbinding te maken met MongoDB. Gebruik een MongoDB-client of een andere MongoDB-tool (bijvoorbeeld MongoDB Compass):


_**Host: localhost**_
_**Port: 27017**_
_**Username: root**_
_**Password: example**_


***

## 6. MongoDB Beheer

De container stoppen:

_**docker-compose down**_


De logs bekijken:

_**docker-compose logs mongo**_

Verbinden met de MongoDB-shell:


_**docker exec -it my-mongo-container mongo -u root -p example**_

***

## 7. Gegevens Opslag

Het `volumes` gedeelte in het `docker-compose.yml` bestand zorgt ervoor dat uw gegevens persistent zijn. Zelfs als de MongoDB-container wordt gestopt en verwijderd, worden de gegevens opgeslagen in het Docker volume `mongo-data`.

***

## 8. Configuratie Wijzigingen

Als u de configuratie van MongoDB wilt wijzigen, kunt u de omgevingsvariabelen en andere instellingen in het `docker-compose.yml` bestand aanpassen. Mogelijk moet u de container opnieuw starten om de wijzigingen door te voeren:

_**docker-compose down**_
_**docker-compose up -d**_

