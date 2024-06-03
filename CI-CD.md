
## CI/CD-Pipeline voor het Automatisch Pushen van een Docker-Image naar GitHub Image Repository

### Deel 1: Basis Docker Image Creëren

#### 1. Vereisten
- Installeer de nieuwste versie van Docker Desktop.
- Installeer een Git-client.
- Gebruik een IDE of teksteditor om bestanden te bewerken (bijvoorbeeld Visual Studio Code).

#### 2. Haal de Applicatie op
Kloon de repository met de volgende opdracht:
```bash
git clone https://github.com/docker/getting-started-app.git
```
<img width="569" alt="1" src="https://github.com/imdatce/IT-Landscape/assets/126975081/9d7b852a-dd8c-483a-ad2c-c0f9e1843fab">

***

Controleer de inhoud van de gekloonde repository:
```
├── getting-started-app/
│   ├── package.json
│   ├── README.md
│   ├── spec/
│   ├── src/
│   └── yarn.lock
```
<img width="385" alt="2" src="https://github.com/imdatce/IT-Landscape/assets/126975081/bbbb70b9-cb31-483e-bb27-5e946b3a388c">

***

#### 3. Bouw het Docker Image

##### 3.1 Dockerfile Maken
Navigeer naar de `getting-started-app` directory en maak een leeg bestand genaamd `Dockerfile`:
```bash
cd /path/to/getting-started-app
touch Dockerfile
```
<img width="423" alt="3" src="https://github.com/imdatce/IT-Landscape/assets/126975081/52c8d491-e2ab-46c3-8b57-16e7419d1c50">

***
 
Voeg de volgende inhoud toe aan de Dockerfile met een teksteditor:
```Dockerfile
# syntax=docker/dockerfile:1

FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```
<img width="678" alt="4" src="https://github.com/imdatce/IT-Landscape/assets/126975081/cf6cc431-6914-48bd-847d-e74707b40f10">

***
 
##### 3.2 Image Bouwen
Bouw het Docker image met de volgende opdracht:
```bash
docker build -t getting-started .
```
<img width="574" alt="5" src="https://github.com/imdatce/IT-Landscape/assets/126975081/443c4ac1-e14a-4997-9bd8-17e99d523fd4">

***
 
#### 4. Start een Container
Start de container met de volgende opdracht:
```bash
docker run -dp 127.0.0.1:3000:3000 getting-started
```
<img width="568" alt="6" src="https://github.com/imdatce/IT-Landscape/assets/126975081/ebdc7b3d-c2e5-4c7a-9e4f-5a2645f23319">

***
 
Controleer of de container draait door `docker ps` uit te voeren:
```bash
docker ps
```

***
 
<img width="560" alt="Screenshot 2024-06-03 at 09 46 25" src="https://github.com/imdatce/IT-Landscape/assets/126975081/bb943390-a1e8-45b9-b9f5-bc13a65f77a0">
<img width="1073" alt="Screenshot 2024-06-03 at 09 45 54" src="https://github.com/imdatce/IT-Landscape/assets/126975081/fc459d20-6d25-4af0-86c9-b8e572d79b25">

***
 
Open je webbrowser en ga naar [http://localhost:3000](http://localhost:3000). Je zou nu de applicatie moeten zien draaien.
<img width="598" alt="Screenshot 2024-06-03 at 09 44 27" src="https://github.com/imdatce/IT-Landscape/assets/126975081/41220781-f64c-4c1b-b02a-2899594d0aeb">
<img width="569" alt="Screenshot 2024-06-03 at 09 45 09" src="https://github.com/imdatce/IT-Landscape/assets/126975081/1086e170-dc3f-4b3d-9525-3848dd8204fa">

***
 
### Deel 2: Image Automatisch Pushen naar GitHub Packages

#### 1. Workflow Bestanden Maken
Maak een nieuwe directory `.github/workflows` in je project en voeg een nieuw YAML-bestand toe, bijvoorbeeld `docker-publish.yml`.

<img width="327" alt="Screenshot 2024-06-03 at 10 26 31" src="https://github.com/imdatce/IT-Landscape/assets/126975081/6b6291b9-591e-4bbc-9718-d8f47ecc2c38">

***
 
#### 2. Inhoud van de Workflow Bestanden
Voeg de volgende inhoud toe aan `docker-publish.yml` om je image automatisch te bouwen en te pushen naar GitHub Packages wanneer je een nieuwe release maakt:

```yaml
name: Create and publish a Docker image

on:
  push:
    branches: ['release']

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push-image:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Log in to the Container registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

      - name: Generate artifact attestation
        uses: actions/attest-build-provenance@v1
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```
<img width="881" alt="Screenshot 2024-06-03 at 10 38 54" src="https://github.com/imdatce/IT-Landscape/assets/126975081/31b3f2a1-0dbc-4c06-b498-96dfae4b68a4">

***
 
### Uitleg van de Workflow Stappen

1. **Triggeren op push naar `release` branch:**
   ```yaml
   on:
     push:
       branches: ['release']
   ```

2. **Omgevingsvariabelen definiëren:**
   ```yaml
   env:
     REGISTRY: ghcr.io
     IMAGE_NAME: ${{ github.repository }}
   ```

3. **Job configureren om te draaien op Ubuntu:**
   ```yaml
   jobs:
     build-and-push-image:
       runs-on: ubuntu-latest
   ```

4. **Repository uitchecken:**
   ```yaml
   steps:
     - name: Checkout repository
       uses: actions/checkout@v4
   ```

5. **Inloggen bij GitHub Container Registry:**
   ```yaml
   - name: Log in to the Container registry
     uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
     with:
       registry: ${{ env.REGISTRY }}
       username: ${{ github.actor }}
       password: ${{ secrets.GITHUB_TOKEN }}
   ```

6. **Metadata extraheren:**
   ```yaml
   - name: Extract metadata (tags, labels) for Docker
     id: meta
     uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
     with:
       images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
   ```

7. **Docker image bouwen en pushen:**
   ```yaml
   - name: Build and push Docker image
     id: push
     uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
     with:
       context: .
       push: true
       tags: ${{ steps.meta.outputs.tags }}
       labels: ${{ steps.meta.outputs.labels }}
   ```

8. **Artifact attestation genereren:**
   ```yaml
   - name: Generate artifact attestation
     uses: actions/attest-build-provenance@v1
     with:
       subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
       subject-digest: ${{ steps.push.outputs.digest }}
       push-to-registry: true
   ```

### Conclusie

Door deze stappen te volgen, kun je een Docker-image bouwen en automatisch pushen naar je GitHub Container Registry wanneer er een wijziging naar de `release` branch wordt gepusht. Dit helpt bij het automatiseren van je deployment-proces en zorgt ervoor dat je altijd de nieuwste versie van je applicatie beschikbaar hebt.


### CI/CD-Pipeline voor het Publiceren van een Docker Image naar Docker Hub en GitHub Packages

Hieronder volgt een uitleg van elke stap in de workflow:

1. **Naam van de Workflow en Trigger-Event**:
   ```yaml
   name: Publiceer Docker-image

   on:
     release:
       types: [published]
   ```
   - De workflow heet "Publiceer Docker-image".
   - Deze wordt geactiveerd wanneer er een nieuwe release wordt gepubliceerd op GitHub.

2. **Jobconfiguratie**:
   ```yaml
   jobs:
     push_to_registries:
       name: Push Docker-image naar meerdere registries
       runs-on: ubuntu-latest
       permissions:
         packages: write
         contents: read
         attestations: write
         id-token: write
   ```
   - Een enkele job met de naam "push_to_registries" wordt uitgevoerd op de nieuwste versie van Ubuntu.
   - De job heeft toestemming om pakketten te schrijven, inhoud te lezen, attestaties te schrijven en het ID-token te gebruiken.

3. **Stappen om de Job uit te voeren**:

   a. **Repository Uitchecken**:
      ```yaml
      steps:
        - name: Repo uitchecken
          uses: actions/checkout@v4
      ```
      - Deze stap haalt de repository op naar de runner.

   b. **Inloggen bij Docker Hub**:
      ```yaml
      - name: Inloggen bij Docker Hub
        uses: docker/login-action@f4ef78c080cd8ba55a85445d5b36e214a81df20a
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      ```
      - Logt in bij Docker Hub met de inloggegevens die zijn opgeslagen in GitHub Secrets (`DOCKER_USERNAME` en `DOCKER_PASSWORD`).

   c. **Inloggen bij GitHub Container Registry**:
      ```yaml
      - name: Inloggen bij de Container-registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      ```
      - Logt in bij de GitHub Container Registry met het `GITHUB_TOKEN`-geheim.

   d. **Metadata Extraheren voor Docker**:
      ```yaml
      - name: Metadata (tags, labels) extraheren voor Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: |
            mijn-docker-hub-namespace/mijn-docker-hub-repository
            ghcr.io/${{ github.repository }}
      ```
      - Extracteert metadata (tags en labels) voor het Docker-image.
      - Gebruikt `docker/metadata-action` om de benodigde metadata te genereren voor zowel Docker Hub als GitHub Packages.

   e. **Docker-images Bouwen en Pushen**:
      ```yaml
      - name: Docker-images bouwen en pushen
        id: push
        uses: docker/build-push-action@3b5e8027fcad23fda98b2e3ac259d8d67585f671
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
      ```
      - Bouwt en pusht het Docker-image met behulp van `docker/build-push-action`.
      - De context is ingesteld op de huidige directory.
      - Het image wordt gepusht naar zowel Docker Hub als GitHub Packages met de gegenereerde tags en labels.

   f. **Genereren van Artifact-Attestatie**:
      ```yaml
      - name: Artifact-attestatie genereren
        uses: actions/attest-build-provenance@v1
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
      ```
      - Genereert een artifact-attestatie voor het Docker-image om de beveiliging van de supply chain te vergroten.

### Volledige Workflow YAML
Hier is de volledige YAML voor de GitHub Actions-workflow:
```yaml
name: Publiceer Docker-image

on:
  release:
    types: [published]

jobs:
  push_to_registries:
    name: Push Docker-image naar meerdere registries
    runs-on: ubuntu-latest
    permissions:
      packages: write
      contents: read
      attestations: write
      id-token: write
    steps:
      - name: Repo uitchecken
        uses: actions/checkout@v4

      - name: Inloggen bij Docker Hub
        uses: docker/login-action@f4ef78c080cd8ba55a85445d5b36e214a81df20a
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Inloggen bij de Container-registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Metadata (tags, labels) extraheren voor Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: |
            mijn-docker-hub-namespace/mijn-docker-hub-repository
            ghcr.io/${{ github.repository }}

      - name: Docker-images bouwen en pushen
        id: push
        uses: docker/build-push-action@3b5e8027fcad23fda98b2e3ac259d8d67585f671
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

      - name: Artifact-attestatie genereren
        uses: actions/attest-build-provenance@v1
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```
### Workflow Testen

Nadat je deze stappen hebt voltooid, zal deze workflow automatisch worden geactiveerd wanneer je een nieuwe release aanmaakt in je GitHub repository en je Docker-image publiceren naar zowel Docker Hub als GitHub Packages.

1. Ga naar de Code (Code) tab van je GitHub repository.
2. Klik op de Releases tab in de rechterbovenhoek.
3. Klik op de Draft a new release knop.
4. Voeg een nieuwe release tag en titel toe, en klik vervolgens op de Publish release knop.


Nadat dit is voltooid, zal de workflow worden geactiveerd en je Docker-image uploaden naar zowel Docker Hub als GitHub Packages. Je kunt de status en uitvoer van de workflow volgen vanuit het Actions tabblad.

***
 
<img width="770" alt="Screenshot 2024-06-03 at 10 13 24" src="https://github.com/imdatce/IT-Landscape/assets/126975081/cdd52efa-c512-45e6-b05e-beb28cde4fdf">

***
 
<img width="241" alt="Screenshot 2024-06-03 at 10 28 18" src="https://github.com/imdatce/IT-Landscape/assets/126975081/0c6304e8-e35a-43c6-b9c4-bd9beedfab02">

***
 
<img width="981" alt="Screenshot 2024-06-03 at 10 41 46" src="https://github.com/imdatce/IT-Landscape/assets/126975081/109960ce-4eca-4fb5-89d3-91bcbab744f7">

***
 
