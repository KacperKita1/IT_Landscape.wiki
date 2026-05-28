<html>
<body>

<h1>MongoDB Wiki</h1>

<!-- Inleiding -->
<h2>Inleiding tot MongoDB</h2>

<h3>Wat is MongoDB?</h3>

<p>
:contentReference[oaicite:0]{index=0} is een NoSQL database die data opslaat in flexibele JSON-achtige documenten in plaats van klassieke tabellen.
</p>

<p>
Hierdoor is MongoDB zeer geschikt voor moderne applicaties die flexibiliteit en schaalbaarheid nodig hebben.
</p>

<h3>Voordelen van een NoSQL database</h3>

<ul>
<li>Geen vaste datastructuur (schema-less)</li>
<li>Snelle ontwikkeling en flexibiliteit</li>
<li>Goed schaalbaar bij grote hoeveelheden data</li>
<li>Geschikt voor ongestructureerde en semi-gestructureerde data</li>
<li>Hoge prestaties bij grote workloads</li>
</ul>

<hr>

<!-- Toepassingen -->
<h2>Praktische toepassingen van MongoDB</h2>

<ul>
<li>Webapplicaties met gebruikersdata</li>
<li>E-commerce systemen en productcatalogi</li>
<li>Real-time analytics dashboards</li>
<li>IoT toepassingen met sensordata</li>
<li>Mobile apps en cloud applicaties</li>
</ul>

<hr>

<!-- Installatie -->
<h2>Installatie van MongoDB (met Docker)</h2>

<p>
:contentReference[oaicite:1]{index=1} wordt gebruikt om MongoDB eenvoudig te installeren zonder complexe setup.
</p>

<p>
Meer info:
<a href="https://www.docker.com">https://www.docker.com</a>
</p>

<h3>Stap 1: MongoDB image downloaden</h3>

<pre><code class="language-bash">docker pull mongo
</code></pre>
<img width="779" height="224" alt="image" src="https://github.com/user-attachments/assets/da5d0c79-e5f3-4009-92ba-f278ffd78be7" />

<h3>Stap 2: MongoDB container starten</h3>

<pre><code class="language-bash">docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -v mongodb_data:/data/db \
  mongo
</code></pre>
<h4>of alles op 1 lijn </h4>
<pre><code class="language-bash">docker run -d --name mongodb -p 27017:27017 -v mongodb_data:/data/db mongo
</code></pre>
<img width="849" height="238" alt="image" src="https://github.com/user-attachments/assets/22f1b4ad-8e32-478f-80e8-373637444fd1" />


<h3>Stap 3: Installatie testen</h3>

<pre><code class="language-bash">docker ps
docker logs mongodb
</code></pre>

<p>Controleer of de container correct draait.</p>

<h3>Screenshots installatie</h3>
<img width="947" height="370" alt="image" src="https://github.com/user-attachments/assets/632da30d-4636-4560-83e2-a6b4dfdf2fb3" />

<!-- Docker beheer -->
<hr>

<h2>Docker commando’s voor MongoDB beheer</h2>

<h3>Containers bekijken</h3>

<pre><code class="language-bash">docker ps
</code></pre>

<h3>Container stoppen</h3>

<pre><code class="language-bash">docker stop mongodb
</code></pre>

<h3>Container starten</h3>

<pre><code class="language-bash">docker start mongodb
</code></pre>

<h3>Container verwijderen</h3>

<pre><code class="language-bash">docker rm mongodb
</code></pre>

<h3>Logs bekijken</h3>

<pre><code class="language-bash">docker logs mongodb
</code></pre>

<hr>

<!-- Beheersoftware -->
<h2>Bijkomende beheersoftware via Docker</h2>

<p>
Een handige tool om MongoDB te beheren is Mongo Express, een webinterface.
</p>

<h3>Mongo Express starten</h3>

<pre><code class="language-bash">docker run -d \
  --name mongo-express \
  -p 8081:8081 \
  --link mongodb:mongo \
  mongo-express
</code></pre>
 docker run -d --name mongodb -p 27017:27017 -v mongodb_data:/data/db mongo

<h3>Gebruik</h3>

<ul>
<li>Open browser</li>
<li>Ga naar http://localhost:8081</li>
<li>Beheer databases via de interface</li>
</ul>

<hr>

<!-- Beheer -->
<h2>Beheer van MongoDB</h2>

<h3>Back-ups maken</h3>

<pre><code class="language-bash">docker exec mongodb mongodump --out /backup
</code></pre>

<pre><code class="language-bash">docker cp mongodb:/backup ./backup
</code></pre>

<h3>Back-up herstellen</h3>

<pre><code class="language-bash">docker exec mongodb mongorestore /backup
</code></pre>

<h3>Schaalbaarheid</h3>

<ul>
<li>Sharding: data verdelen over meerdere servers</li>
<li>Replica sets: meerdere kopieën voor betrouwbaarheid</li>
</ul>

<h3>Persistente opslag met Docker volumes</h3>

<p>Maak een volume aan:</p>

<pre><code class="language-bash">docker volume create mongodb_data
</code></pre>

<p>Gebruik het volume in je container:</p>

<pre><code class="language-bash">-v mongodb_data:/data/db
</code></pre>

<hr>

<h2>Conclusie</h2>

<p>
MongoDB is een krachtige NoSQL database die samen met Docker eenvoudig inzetbaar is in moderne applicaties.
Het biedt flexibiliteit, schaalbaarheid en een efficiënte manier om data te beheren.
</p>

</body>
</html>