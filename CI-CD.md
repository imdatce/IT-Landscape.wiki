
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

Controleer de inhoud van de gekloonde repository:
```
├── getting-started-app/
│   ├── package.json
│   ├── README.md
│   ├── spec/
│   ├── src/
│   └── yarn.lock
```

#### 3. Bouw het Docker Image

##### 3.1 Dockerfile Maken
Navigeer naar de `getting-started-app` directory en maak een leeg bestand genaamd `Dockerfile`:
```bash
cd /path/to/getting-started-app
touch Dockerfile
```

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

##### 3.2 Image Bouwen
Bouw het Docker image met de volgende opdracht:
```bash
docker build -t getting-started .
```

#### 4. Start een Container
Start de container met de volgende opdracht:
```bash
docker run -dp 127.0.0.1:3000:3000 getting-started
```

Controleer of de container draait door `docker ps` uit te voeren:
```bash
docker ps
```

Open je webbrowser en ga naar [http://localhost:3000](http://localhost:3000). Je zou nu de applicatie moeten zien draaien.

### Deel 2: Image Automatisch Pushen naar GitHub Packages

#### 1. Workflow Bestanden Maken
Maak een nieuwe directory `.github/workflows` in je project en voeg een nieuw YAML-bestand toe, bijvoorbeeld `docker-publish.yml`.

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