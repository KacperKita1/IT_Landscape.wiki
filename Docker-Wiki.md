<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Docker Wiki</h1><p>Welkom op de GitHub Wiki over Docker. In deze documentatie leer je wat Docker is, hoe je Docker installeert, welke basiscommando’s belangrijk zijn en hoe Dockerfiles en Docker Compose werken.</p><hr><h1>Inleiding tot Docker</h1><h2>Wat is Docker?</h2><p>Docker is een platform waarmee applicaties in containers kunnen draaien. Een container bevat alles wat nodig is om een applicatie correct uit te voeren:</p><ul><li><p>broncode</p></li><li><p>libraries</p></li><li><p>dependencies</p></li><li><p>configuraties</p></li></ul><p>Hierdoor werkt software op elke computer op exact dezelfde manier.</p><hr><h2>Waarom wordt Docker gebruikt?</h2><p>Docker biedt verschillende voordelen:</p><ul><li><p>Consistente ontwikkelomgeving</p></li><li><p>Snelle installatie van software</p></li><li><p>Applicaties draaien geïsoleerd</p></li><li><p>Minder problemen met afhankelijkheden</p></li><li><p>Eenvoudig deployen naar servers en cloudplatformen</p></li><li><p>Geschikt voor DevOps en CI/CD</p></li></ul><hr><h2>Historische context</h2><p>Docker werd uitgebracht in 2013 door Docker Inc. Het maakte containertechnologie toegankelijk voor ontwikkelaars.</p><p>Voor Docker werden vaak virtuele machines gebruikt. Containers zijn efficiënter omdat ze minder systeemresources gebruiken en sneller opstarten.</p><p>Vandaag wordt Docker gebruikt in:</p><ul><li><p>softwareontwikkeling</p></li><li><p>cloud computing</p></li><li><p>microservices</p></li><li><p>DevOps</p></li><li><p>Kubernetes omgevingen</p></li></ul><hr><h1>Installatie van Docker Desktop</h1><h2>Stap 1: Download Docker Desktop</h2><p>Ga naar de officiële website:</p><p><a href="https://www.docker.com/products/docker-desktop">https://www.docker.com/products/docker-desktop</a></p><p>Download Docker Desktop voor jouw besturingssysteem.</p><h3>Screenshot</h3><blockquote><p>Voeg hier een eigen screenshot toe van de downloadpagina.</p></blockquote><hr><h2>Stap 2: Installatie uitvoeren</h2><p>Open het installatiebestand en volg de stappen.</p><p>Belangrijke opties:</p><ul><li><p>Enable WSL2 integration (Windows)</p></li><li><p>Add Docker to PATH</p></li></ul><h3>Screenshot</h3><blockquote><p>Voeg hier een eigen screenshot toe van de installatie.</p></blockquote><hr><h2>Stap 3: Docker starten</h2><p>Na de installatie start Docker Desktop automatisch op.</p><p>Je ziet een Docker icoon in de taakbalk of menubalk.</p><h3>Screenshot</h3><blockquote><p>Voeg hier een eigen screenshot toe van Docker Desktop.</p></blockquote><hr><h2>Stap 4: Installatie testen</h2><p>Open een terminal en voer volgende commando’s uit:</p><pre><code class="language-bash">docker --version
</code></pre><p>Voorbeeldoutput:</p><pre><code class="language-bash">Docker version 28.0.1
</code></pre><p>Test vervolgens Docker met:</p><pre><code class="language-bash">docker run hello-world
</code></pre><p>Docker downloadt automatisch een testcontainer en voert deze uit.</p><h3>Screenshot</h3><blockquote><p>Voeg hier een eigen screenshot toe van de terminaloutput.</p></blockquote><hr><h1>Basiscommando’s van Docker</h1><h2>docker --version</h2><p>Toont de geïnstalleerde versie van Docker.</p><pre><code class="language-bash">docker --version
</code></pre><hr><h2>docker pull</h2><p>Downloadt een image van Docker Hub.</p><pre><code class="language-bash">docker pull nginx
</code></pre><p>Specifieke versie downloaden:</p><pre><code class="language-bash">docker pull ubuntu:22.04
</code></pre><hr><h2>docker images</h2><p>Toont alle lokaal beschikbare images.</p><pre><code class="language-bash">docker images
</code></pre><hr><h2>docker run</h2><p>Start een container vanuit een image.</p><pre><code class="language-bash">docker run nginx
</code></pre><p>Veelgebruikte opties:</p>
Optie | Betekenis
-- | --
-d | Draait container op achtergrond
-p | Port mapping
--name | Naam geven aan container
-it | Interactieve terminal

<p>Voorbeeld:</p><pre><code class="language-bash">docker run -d -p 8080:80 --name webserver nginx
</code></pre><p>Uitleg:</p><ul><li><p><code inline="">-d</code> draait container op achtergrond</p></li><li><p><code inline="">-p 8080:80</code> koppelt poort 8080 aan poort 80</p></li><li><p><code inline="">--name webserver</code> geeft een naam aan de container</p></li></ul><hr><h2>docker ps</h2><p>Toont actieve containers.</p><pre><code class="language-bash">docker ps
</code></pre><p>Alle containers tonen:</p><pre><code class="language-bash">docker ps -a
</code></pre><hr><h2>docker stop</h2><p>Stopt een container.</p><pre><code class="language-bash">docker stop webserver
</code></pre><hr><h2>docker rm</h2><p>Verwijdert een container.</p><pre><code class="language-bash">docker rm webserver
</code></pre><hr><h2>docker rmi</h2><p>Verwijdert een image.</p><pre><code class="language-bash">docker rmi nginx
</code></pre><hr><h2>docker exec</h2><p>Voert een commando uit binnen een draaiende container.</p><pre><code class="language-bash">docker exec -it webserver bash
</code></pre><hr><h1>Dockerfile</h1><h2>Wat is een Dockerfile?</h2><p>Een Dockerfile is een tekstbestand met instructies waarmee Docker automatisch een image bouwt.</p><p>Het beschrijft:</p><ul><li><p>welke basisimage gebruikt wordt</p></li><li><p>welke software geïnstalleerd wordt</p></li><li><p>welke bestanden gekopieerd worden</p></li><li><p>hoe de applicatie gestart wordt</p></li></ul><hr><h2>Voorbeeld Dockerfile</h2><pre><code class="language-Dockerfile">FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
</code></pre><hr><h2>Uitleg van elke regel</h2><h3>FROM node:20</h3><p>Gebruikt Node.js versie 20 als basisimage.</p><hr><h3>WORKDIR /app</h3><p>Stelt de werkmap in binnen de container.</p><hr><h3>COPY package*.json ./</h3><p>Kopieert package.json bestanden naar de container.</p><hr><h3>RUN npm install</h3><p>Installeert alle dependencies.</p><hr><h3>COPY . .</h3><p>Kopieert alle projectbestanden naar de container.</p><hr><h3>EXPOSE 3000</h3><p>Geeft aan dat de applicatie poort 3000 gebruikt.</p><hr><h3>CMD ["npm", "start"]</h3><p>Start de applicatie wanneer de container wordt opgestart.</p><hr><h2>Image bouwen</h2><pre><code class="language-bash">docker build -t mijn-app .
</code></pre><p>Uitleg:</p><ul><li><p><code inline="">-t</code> geeft een naam aan de image</p></li><li><p><code inline="">.</code> verwijst naar de huidige map</p></li></ul><hr><h2>Container starten</h2><pre><code class="language-bash">docker run -p 3000:3000 mijn-app
</code></pre><hr><h1>Docker Compose</h1><h2>Wat is Docker Compose?</h2><p>Docker Compose wordt gebruikt om meerdere containers tegelijk te beheren via één configuratiebestand.</p><p>In plaats van lange docker run commando’s te schrijven, definieer je alle services in een YAML-bestand.</p><p>Docker Compose wordt vaak gebruikt voor:</p><ul><li><p>frontend + backend</p></li><li><p>databases</p></li><li><p>microservices</p></li><li><p>development omgevingen</p></li></ul><hr><h2>Voorbeeld docker-compose.yml</h2><pre><code class="language-yaml">version: '3'

services:
  web:
    image: nginx
    ports:
      - "8080:80"

  database:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
</code></pre><hr><h2>Uitleg van het bestand</h2><h3>version: '3'</h3><p>Geeft de versie van Docker Compose aan.</p><hr><h3>services</h3><p>Hier worden alle containers gedefinieerd.</p><hr><h3>web</h3><p>Start een nginx webserver container.</p><pre><code class="language-yaml">ports:
  - "8080:80"
</code></pre><p>Poort 8080 van de computer wordt gekoppeld aan poort 80 van nginx.</p><hr><h3>database</h3><p>Start een MySQL databasecontainer.</p><pre><code class="language-yaml">environment:
  MYSQL_ROOT_PASSWORD: root
</code></pre><p>Stelt een environment variable in voor het root wachtwoord.</p><hr><h1>Docker Compose commando’s</h1><h2>Containers starten</h2><pre><code class="language-bash">docker compose up
</code></pre><p>Op achtergrond:</p><pre><code class="language-bash">docker compose up -d
</code></pre><hr><h2>Containers stoppen</h2><pre><code class="language-bash">docker compose down
</code></pre><hr><h2>Status bekijken</h2><pre><code class="language-bash">docker compose ps
</code></pre><hr><h1>Docker 101 Tutorial</h1><p>De Docker 101 tutorial werd gevolgd via:</p><p><a href="https://www.docker.com/101-tutorial">https://www.docker.com/101-tutorial</a></p><p>Tijdens deze tutorial werden volgende concepten behandeld:</p><ul><li><p>images</p></li><li><p>containers</p></li><li><p>Docker Hub</p></li><li><p>volumes</p></li><li><p>networking</p></li><li><p>Docker Compose</p></li></ul><h3>Screenshot</h3><blockquote><p>Voeg hier eigen screenshots toe van de tutorial.</p></blockquote><hr><h1>Conclusie</h1><p>Docker maakt het eenvoudiger om applicaties te ontwikkelen, testen en deployen.</p><p>Dankzij containers werken applicaties consistent op elke omgeving. Dit voorkomt veel problemen met softwareversies en afhankelijkheden.</p><p>Tijdens dit OPO zal Docker gebruikt worden om:</p><ul><li><p>databases op te starten</p></li><li><p>webservers te draaien</p></li><li><p>ontwikkelomgevingen te beheren</p></li><li><p>verschillende technologieën samen te laten werken</p></li></ul><p>Docker is vandaag een belangrijke technologie binnen moderne softwareontwikkeling en DevOps.</p></body></html><!--EndFragment-->
</body>## 
</# html>