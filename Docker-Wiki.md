<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Docker Wiki</h1><h2>Inleiding tot Docker</h2><h3>Wat is Docker?</h3><p>Docker is een platform waarmee applicaties in zogenaamde <em>containers</em> kunnen worden uitgevoerd. Een container bevat alles wat nodig is om een applicatie te draaien:</p><ul><li><p>broncode</p></li><li><p>libraries</p></li><li><p>afhankelijkheden</p></li><li><p>configuratiebestanden</p></li></ul><p>Daardoor werkt een applicatie overal op dezelfde manier, ongeacht het besturingssysteem of de omgeving.</p><h3>Waarom wordt Docker gebruikt?</h3><p>Docker wordt gebruikt omdat het verschillende voordelen biedt:</p><ul><li><p>Snelle installatie van software</p></li><li><p>Consistente ontwikkelomgeving</p></li><li><p>Minder problemen met afhankelijkheden</p></li><li><p>Applicaties draaien geïsoleerd van elkaar</p></li><li><p>Eenvoudig deployen naar servers of cloudplatformen</p></li><li><p>Handig voor microservices en DevOps</p></li></ul><h3>Historische context</h3><p>Docker werd gelanceerd in 2013 door Docker Inc. Het maakte containertechnologie populair omdat het veel eenvoudiger werd om software te verpakken en uit te voeren.</p><p>Voor Docker werden vooral virtuele machines gebruikt. Containers zijn lichter en sneller omdat ze dezelfde kernel van het besturingssysteem delen.</p><p>Vandaag wordt Docker wereldwijd gebruikt in:</p><ul><li><p>softwareontwikkeling</p></li><li><p>cloud computing</p></li><li><p>DevOps</p></li><li><p>CI/CD pipelines</p></li><li><p>Kubernetes omgevingen</p></li></ul><hr><h1>Installatie van Docker Desktop</h1><h2>Stap 1: Docker Desktop downloaden</h2><p>Ga naar de officiële website:</p><p><a href="https://www.docker.com/products/docker-desktop">https://www.docker.com/products/docker-desktop</a></p><p>Download de versie voor jouw besturingssysteem.</p><h3></h3><blockquote><p><img width="1044" height="706" alt="image" src="https://github.com/user-attachments/assets/54c168db-a003-42e7-9b5b-daf3daecffeb" /> /></p></blockquote><hr><h2>Stap 2: Installatie uitvoeren</h2><p>Open het installatiebestand en volg de installatiestappen.</p><p>Belangrijke opties:</p><ul><li><p>Enable WSL2 integration (Windows) (komt niet altijd voor optional als het zo is open je cmd en plaats dit wsl --install) </p></li><li><p>Add shortcut to desktop</p></li></ul><blockquote><img width="1197" height="775" alt="image" src="https://github.com/user-attachments/assets/d1c5bc60-382e-4cd0-88dc-1cf14b427b8e" /></blockquote><hr><h2>Stap 3: Docker opstarten</h2><p>Na de installatie start Docker Desktop automatisch op.</p><p>Je ziet een icoon in de taakbalk of menubalk.</p>
<img width="1426" height="850" alt="github_gif_opnamen" src="https://github.com/user-attachments/assets/809d7a6a-957d-4a5f-90b6-d411ab8fbbb2" />
<h2>Stap 4: Installatie testen</h2><p>Open een terminal en voer volgend commando uit:</p><pre><code class="language-bash">docker --version
</code></pre><p>Voorbeeldoutput:</p>Docker version 28.0.1, build abc123
</code></pre><p>Controleer daarna of Docker correct werkt:</p><pre><code class="language-bash">docker run hello-world
</code></pre><p>Docker downloadt automatisch een testcontainer en voert deze uit.<img width="771" height="622" alt="image" src="https://github.com/user-attachments/assets/3dfd43cb-2433-4980-b4f7-2a8f95debc08" /> 
<img width="1263" height="711" alt="image" src="https://github.com/user-attachments/assets/63bd65c0-ed3d-4e7a-a4b6-387a35ed0b95" />
</blockquote><hr><h1>Basiscommando’s van Docker</h1><h2>docker --version</h2><p>Toont welke versie van Docker geïnstalleerd is.</p><pre><code class="language-bash">docker --version
</code></pre><hr><h2>docker pull</h2><p>Downloadt een image van Docker Hub.</p><pre><code class="language-bash">docker pull nginx
</code></pre><p>Veelgebruikte opties:</p><ul><li><p><code inline="">:latest</code> → nieuwste versie</p></li><li><p><code inline="">:tag</code> → specifieke versie</p></li></ul><p>Voorbeeld:</p><pre><code class="language-bash">docker pull ubuntu:22.04
</code></pre><hr><h2>docker images</h2><p>Toont alle lokaal beschikbare images.</p><pre><code class="language-bash">docker images
</code></pre><hr><h2>docker run</h2><p>Start een container vanuit een image.</p><pre><code class="language-bash">docker run nginx
<p>Veelgebruikte opties:</p>
Optie | Betekenis
-- | --
-d | Detached mode
-p | Port mapping
--name | Naam geven aan container
-it | Interactieve terminal
<img width="879" height="277" alt="image" src="https://github.com/user-attachments/assets/1c3bb51c-f5ab-46a9-94b2-7105c2d938f4" />

<p>Voorbeeld:</p><pre><code class="language-bash">docker run -d -p 8080:80 --name webserver nginx

</code></pre><p>Uitleg:</p><ul><li><p><code inline="">-d</code> draait container op achtergrond</p></li><li><p><code inline="">-p 8080:80</code> koppelt
<img width="999" height="386" alt="image" src="https://github.com/user-attachments/assets/5d68f454-6faa-4003-9a26-34a4de3f1df2" /> 
poort 8080 aan poort 80</p></li><li><p><code inline="">--name webserver</code> geeft naam aan container</p></li></ul><hr><h2>docker ps</h2><p>Toont

actieve containers.</p><pre><code class="language-bash">docker ps
</code></pre><p>Alle containers tonen:</p><pre><code class="language-bash">docker ps -a
</code></pre><hr><h2>docker stop</h2><p>Stopt een container.</p><pre><code class="language-bash">docker stop webserver
</code></pre><hr><h2>docker rm</h2><p>Verwijdert een container.</p><pre><code class="language-bash">docker rm webserver
</code></pre><hr><h2>docker rmi</h2><p>Verwijdert een image.</p><pre><code class="language-bash">docker rmi nginx
</code></pre><hr><h2>docker exec</h2><p>Voert een commando uit in een draaiende container.</p><pre><code class="language-bash">docker exec -it webserver

</code></pre><hr><h1>Dockerfile</h1><h2>Wat is een Dockerfile?</h2><p>Een Dockerfile is een tekstbestand met instructies waarmee Docker automatisch een image kan bouwen.</p><p>Het beschrijft:</p><ul><li><p>welke basisimage gebruikt wordt</p></li><li><p>welke software geïnstalleerd wordt</p></li><li><p>welke bestanden gekopieerd worden</p></li><li><p>welk commando uitgevoerd moet worden</p></li></ul><hr><h2>Voorbeeld Dockerfile</h2><pre><code class="language-Dockerfile">FROM node:20


WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
</code></pre><hr><h2>Uitleg van elke regel</h2><h3>FROM node:20</h3><p>Gebruikt Node.js versie 20 als basisimage.</p><hr><h3>WORKDIR /app</h3><p>Stelt de werkmap in binnen de container.</p><hr><h3>COPY package*.json ./</h3><p>Kopieert package.json bestanden naar de container.</p><hr><h3>RUN npm install</h3><p>Installeert alle dependencies.</p><hr><h3>COPY . .</h3><p>Kopieert alle bestanden van het project naar de container.</p><hr><h3>EXPOSE 3000</h3><p>Geeft aan dat de applicatie poort 3000 gebruikt.</p><hr><h3>CMD ["npm", "start"]</h3><p>Start de applicatie wanneer de container opstart.</p><hr><h2>Docker image bouwen</h2><pre><code class="language-bash">docker build -t mijn-app .
</code></pre><p>Uitleg:</p><ul><li><p><code inline="">-t</code> geeft een naam aan de image</p></li><li><p><code inline="">.</code> betekent huidige map</p></li></ul><hr><h2>Container starten</h2><pre><code class="language-bash">docker run -p 3000:3000 mijn-app
</code></pre><hr><h1>Docker Compose</h1><h2>Wat is Docker Compose?</h2><p>Docker Compose wordt gebruikt om meerdere containers tegelijk te beheren.</p><p>In plaats van lange docker run commando’s te gebruiken, beschrijf je alle containers in één YAML-bestand.</p><p>Dit is handig voor applicaties met:</p><ul><li><p>frontend</p></li><li><p>backend</p></li><li><p>database</p></li><li><p>caching services</p></li></ul><hr><h2>Voorbeeld docker-compose.yml</h2><pre><code class="language-yaml">version: '3'
bash
services:
  web:
    image: nginx
    ports:
      - "8080:80"

  database:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
</code></pre><hr><h2>Uitleg van het bestand</h2><h3>version: '3'</h3><p>Geeft de versie van Docker Compose aan.</p><hr><h3>services</h3><p>Hier definieer je alle containers.</p><hr><h3>web</h3><p>Maakt een nginx webserver container aan.</p><pre><code class="language-yaml">ports:
  - "8080:80"
</code></pre><p>Poort 8080 op de computer wordt gekoppeld aan poort 80 van nginx.</p><hr><h3>database</h3><p>Maakt een MySQL databasecontainer aan.</p><pre><code class="language-yaml">environment:
  MYSQL_ROOT_PASSWORD: root
</code></pre><p>Stelt een environment variable in voor het root wachtwoord.</p><hr><h1>Docker Compose commando’s</h1><h2>Containers starten</h2><pre><code class="language-bash">docker compose up
</code></pre><p>Op achtergrond starten:</p><pre><code class="language-bash">docker compose up -d
</code></pre><hr><h2>Containers stoppen</h2><pre><code class="language-bash">docker compose down
</code></pre><hr><h2>Status bekijken</h2><pre><code class="language-bash">docker compose ps
</code></pre><hr><h1>Conclusie</h1><p>Docker maakt het eenvoudiger om applicaties te ontwikkelen, testen en deployen. Dankzij containers werken applicaties consistent op elke omgeving.</p><p>Tijdens dit OPO zal Docker gebruikt worden om:</p><ul><li><p>databases op te starten</p></li><li><p>webservers te draaien</p></li><li><p>programmeeromgevingen te beheren</p></li><li><p>meerdere services samen te laten werken</p></li></ul><p>Docker is vandaag een essentiële technologie binnen moderne softwareontwikkeling en DevOps.</p></body></html><!--EndFragment-->
</body>
</html>