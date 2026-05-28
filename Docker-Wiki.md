<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-md"># Docker Wiki

Welkom op de GitHub Wiki over Docker. In deze documentatie leer je wat Docker is, hoe je Docker installeert, welke basiscommando’s belangrijk zijn en hoe Dockerfiles en Docker Compose werken.

---

# Inleiding tot Docker

**Wat is Docker?**

Docker is een platform waarmee applicaties in containers kunnen draaien. Een container bevat alles wat nodig is om een applicatie correct uit te voeren:

- broncode
- libraries
- dependencies
- configuraties

Hierdoor werkt software op elke computer op exact dezelfde manier.

---

**Waarom wordt Docker gebruikt?**

Docker biedt verschillende voordelen:

- Consistente ontwikkelomgeving
- Snelle installatie van software
- Applicaties draaien geïsoleerd
- Minder problemen met afhankelijkheden
- Eenvoudig deployen naar servers en cloudplatformen
- Geschikt voor DevOps en CI/CD

---

**Historische context**

Docker werd uitgebracht in 2013 door Docker Inc. Het maakte containertechnologie toegankelijk voor ontwikkelaars.

Voor Docker werden vaak virtuele machines gebruikt. Containers zijn efficiënter omdat ze minder systeemresources gebruiken en sneller opstarten.

Vandaag wordt Docker gebruikt in:

- softwareontwikkeling
- cloud computing
- microservices
- DevOps
- Kubernetes omgevingen

---

# Installatie van Docker Desktop

**Stap 1: Download Docker Desktop**

Ga naar de officiële website:

https://www.docker.com/products/docker-desktop

Download Docker Desktop voor jouw besturingssysteem.

&gt; Voeg hier een eigen screenshot toe van de downloadpagina.

---

**Stap 2: Installatie uitvoeren**

Open het installatiebestand en volg de stappen.

Belangrijke opties:

- Enable WSL2 integration (Windows)
- Add Docker to PATH

&gt; Voeg hier een eigen screenshot toe van de installatie.

---

**Stap 3: Docker starten**

Na de installatie start Docker Desktop automatisch op.

Je ziet een Docker icoon in de taakbalk of menubalk.

&gt; Voeg hier een eigen screenshot toe van Docker Desktop.

---

**Stap 4: Installatie testen**

Open een terminal en voer volgende commando’s uit:

```bash
docker --version
</code></pre><p>Voorbeeldoutput:</p><pre><code class="language-bash">Docker version 28.0.1
</code></pre><p>Test vervolgens Docker met:</p><pre><code class="language-bash">docker run hello-world
</code></pre><p>Docker downloadt automatisch een testcontainer en voert deze uit.</p><blockquote><p>Voeg hier een eigen screenshot toe van de terminaloutput.</p></blockquote><hr><h1>Basiscommando’s van Docker</h1><p><strong>docker --version</strong></p><p>Toont de geïnstalleerde versie van Docker.</p><pre><code class="language-bash">docker --version
</code></pre><hr><p><strong>docker pull</strong></p><p>Downloadt een image van Docker Hub.</p><pre><code class="language-bash">docker pull nginx
</code></pre><p>Specifieke versie downloaden:</p><pre><code class="language-bash">docker pull ubuntu:22.04
</code></pre><hr><p><strong>docker images</strong></p><p>Toont alle lokaal beschikbare images.</p><pre><code class="language-bash">docker images
</code></pre><hr><p><strong>docker run</strong></p><p>Start een container vanuit een image.</p><pre><code class="language-bash">docker run nginx
</code></pre><p>Veelgebruikte opties:</p>
Optie | Betekenis
-- | --
-d | Draait container op achtergrond
-p | Port mapping
--name | Naam geven aan container
-it | Interactieve terminal

<p>Voorbeeld:</p><pre><code class="language-bash">docker run -d -p 8080:80 --name webserver nginx
</code></pre><p>Uitleg:</p><ul><li><p><code inline="">-d</code> draait container op achtergrond</p></li><li><p><code inline="">-p 8080:80</code> koppelt poort 8080 aan poort 80</p></li><li><p><code inline="">--name webserver</code> geeft een naam aan de container</p></li></ul><hr><p><strong>docker ps</strong></p><p>Toont actieve containers.</p><pre><code class="language-bash">docker ps
</code></pre><p>Alle containers tonen:</p><pre><code class="language-bash">docker ps -a
</code></pre><hr><p><strong>docker stop</strong></p><p>Stopt een container.</p><pre><code class="language-bash">docker stop webserver
</code></pre><hr><p><strong>docker rm</strong></p><p>Verwijdert een container.</p><pre><code class="language-bash">docker rm webserver
</code></pre><hr><p><strong>docker rmi</strong></p><p>Verwijdert een image.</p><pre><code class="language-bash">docker rmi nginx
</code></pre><hr><p><strong>docker exec</strong></p><p>Voert een commando uit binnen een draaiende container.</p><pre><code class="language-bash">docker exec -it webserver bash
</code></pre><hr><h1>Dockerfile</h1><p><strong>Wat is een Dockerfile?</strong></p><p>Een Dockerfile is een tekstbestand met instructies waarmee Docker automatisch een image bouwt.</p><p>Het beschrijft:</p><ul><li><p>welke basisimage gebruikt wordt</p></li><li><p>welke software geïnstalleerd wordt</p></li><li><p>welke bestanden gekopieerd worden</p></li><li><p>hoe de applicatie gestart wordt</p></li></ul><hr><p><strong>Voorbeeld Dockerfile</strong></p><pre><code class="language-Dockerfile">FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
</code></pre><hr><p><strong>Uitleg van elke regel</strong></p><p><strong>FROM node:20</strong></p><p>Gebruikt Node.js versie 20 als basisimage.</p><p><strong>WORKDIR /app</strong></p><p>Stelt de werkmap in binnen de container.</p><p><em><em>COPY package</em>.json ./</em>*</p><p>Kopieert package.json bestanden naar de container.</p><p><strong>RUN npm install</strong></p><p>Installeert alle dependencies.</p><p><strong>COPY . .</strong></p><p>Kopieert alle projectbestanden naar de container.</p><p><strong>EXPOSE 3000</strong></p><p>Geeft aan dat de applicatie poort 3000 gebruikt.</p><p><strong>CMD ["npm", "start"]</strong></p><p>Start de applicatie wanneer de container wordt opgestart.</p><hr><p><strong>Image bouwen</strong></p><pre><code class="language-bash">docker build -t mijn-app .
</code></pre><hr><p><strong>Container starten</strong></p><pre><code class="language-bash">docker run -p 3000:3000 mijn-app
</code></pre><hr><h1>Docker Compose</h1><p><strong>Wat is Docker Compose?</strong></p><p>Docker Compose wordt gebruikt om meerdere containers tegelijk te beheren via één configuratiebestand.</p><p>In plaats van lange docker run commando’s te schrijven, definieer je alle services in een YAML-bestand.</p><p>Docker Compose wordt vaak gebruikt voor:</p><ul><li><p>frontend + backend</p></li><li><p>databases</p></li><li><p>microservices</p></li><li><p>development omgevingen</p></li></ul><hr><p><strong>Voorbeeld docker-compose.yml</strong></p><pre><code class="language-yaml">version: '3'

services:
  web:
    image: nginx
    ports:
      - "8080:80"

  database:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
</code></pre><hr><p><strong>Uitleg van het bestand</strong></p><p><strong>version: '3'</strong></p><p>Geeft de versie van Docker Compose aan.</p><p><strong>services</strong></p><p>Hier worden alle containers gedefinieerd.</p><p><strong>web</strong></p><p>Start een nginx webserver container.</p><pre><code class="language-yaml">ports:
  - "8080:80"
</code></pre><p>Poort 8080 van de computer wordt gekoppeld aan poort 80 van nginx.</p><p><strong>database</strong></p><p>Start een MySQL databasecontainer.</p><pre><code class="language-yaml">environment:
  MYSQL_ROOT_PASSWORD: root
</code></pre><hr><h1>Docker Compose commando’s</h1><p><strong>Containers starten</strong></p><pre><code class="language-bash">docker compose up
</code></pre><p>Op achtergrond:</p><pre><code class="language-bash">docker compose up -d
</code></pre><hr><p><strong>Containers stoppen</strong></p><pre><code class="language-bash">docker compose down
</code></pre><hr><p><strong>Status bekijken</strong></p><pre><code class="language-bash">docker compose ps
</code></pre><hr><h1>Docker 101 Tutorial</h1><p>De Docker 101 tutorial werd gevolgd via:</p><p><a href="https://www.docker.com/101-tutorial">https://www.docker.com/101-tutorial</a></p><p>Tijdens deze tutorial werden volgende concepten behandeld:</p><ul><li><p>images</p></li><li><p>containers</p></li><li><p>Docker Hub</p></li><li><p>volumes</p></li><li><p>networking</p></li><li><p>Docker Compose</p></li></ul><blockquote><p>Voeg hier eigen screenshots toe van de tutorial.</p></blockquote><hr><h1>Conclusie</h1><p>Docker maakt het eenvoudiger om applicaties te ontwikkelen, testen en deployen.</p><p>Dankzij containers werken applicaties consistent op elke omgeving. Dit voorkomt veel problemen met softwareversies en afhankelijkheden.</p><p>Tijdens dit OPO zal Docker gebruikt worden om:</p><ul><li><p>databases op te starten</p></li><li><p>webservers te draaien</p></li><li><p>ontwikkelomgevingen te beheren</p></li><li><p>verschillende technologieën samen te laten werken</p></li></ul><p>Docker is vandaag een belangrijke technologie binnen moderne softwareontwikkeling en DevOps.</p><pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>