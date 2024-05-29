# Docker en Docker Compose Installatie en Configuratie

***

## 1. Docker en Docker Compose Installatie

Zorg ervoor dat Docker en Docker Compose op uw computer zijn geïnstalleerd. U kunt deze tools downloaden van de officiële Docker-website en de installatie-instructies volgen.

***

## 2. Projectdirectory Aanmaken

Maak een directory voor uw project aan en ga naar deze directory. Bijvoorbeeld:

```bash
mkdir IT_Mongo

cd IT_Mongo
```

<img width="463" alt="Screenshot 2024-05-29 at 17 31 38" src="https://github.com/imdatce/IT-Landscape/assets/126975081/2431921b-9247-4140-be51-d866cfa3ef37">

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

## 4. MongoDB Starten met Docker Compose

Voer in de terminal de volgende opdracht uit in de directory waar het `docker-compose.yml` bestand zich bevindt:

```bash
docker-compose up -d
```


<img width="567" alt="Screenshot 2024-05-29 at 17 35 57" src="https://github.com/imdatce/IT-Landscape/assets/126975081/04decce1-07d8-4515-945c-7bf5ef2c967f">


Deze opdracht start de MongoDB container op de achtergrond.

***

## 5. Controleren of MongoDB Draait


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

## b. Verbinden met MongoDB Compass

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