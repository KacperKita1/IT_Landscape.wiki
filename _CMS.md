# Drupal CV Project

In deze opdracht werd een interactieve CV-website ontwikkeld met behulp van Drupal binnen een Docker omgeving. Het doel van deze opdracht was om de sterktes van Drupal te gebruiken om een professionele online CV-website te maken.

---

# Inleiding tot Drupal

## Wat is Drupal?
Drupal is een open-source Content Management System (CMS) waarmee websites en webapplicaties ontwikkeld en beheerd kunnen worden.

Drupal wordt vaak gebruikt voor:
* bedrijfswebsites
* overheidswebsites
* portfolio websites
* nieuwswebsites
* grote dynamische platformen

## Waarom koos ik Drupal?
Ik koos voor Drupal omdat:
* het zeer flexibel is
* het krachtige content management mogelijkheden heeft
* het veel modules ondersteunt
* het goed schaalbaar is
* het eenvoudig opgestart kan worden via Docker
* het geschikt is voor professionele websites

## Belangrijkste concepten van Drupal
Drupal bevat verschillende belangrijke onderdelen:
* content types
* blocks
* modules
* themes
* views
* media management
* gebruikersrollen en permissies

## Editors
Drupal gebruikt verschillende editors zoals:
* CKEditor
* Block editor

Met deze editors kunnen pagina’s eenvoudig opgebouwd en aangepast worden zonder manueel HTML te schrijven.

## Achterliggende programmeertaal
Drupal gebruikt verschillende technologieën zoals:
* PHP
* JavaScript
* HTML/CSS
* MySQL of MariaDB

## Populaire websites die Drupal gebruiken
Voorbeelden van websites die Drupal gebruiken:
* NASA
* Tesla
* The Economist
* Belgische overheidswebsites

---

# Opstarten van Drupal via Docker (Tutorial)

### Stap 1: Docker Desktop installeren
Zorg dat Docker Desktop actief is. Controleer de installatie in je terminal:
```bash
docker --version
```
<img width="373" height="118" alt="image" src="https://github.com/user-attachments/assets/db4ece4d-1ce7-4900-90a0-d9a8334eab99" />


# Stap 2: Docker Compose bestand aanmaken
Open je projectmap in Visual Studio Code. Maak een bestand docker-compose.yml aan:

<img width="1735" height="549" alt="image" src="https://github.com/user-attachments/assets/a96bd287-3e84-4162-af48-5a56b9f954d8" />

Voeg volgende code toe:

```bash
services: 
  drupal:
    image: drupal:latest # Gebruik de nieuwste Drupal image
    ports:
      - "8080:80" # Map port 80 in the container to port 8080 on the host
    depends_on:
      - database # Zorg ervoor dat de database service eerst start

  database: # Onze database service 
    image: mariadb:10.6
    environment:
      MYSQL_DATABASE: drupal
      MYSQL_USER: drupaluser
      MYSQL_PASSWORD: drupalpassword
      MYSQL_ROOT_PASSWORD: rootpassword
```
<html>
<body>

</code></pre><hr><h1>Uitleg van het docker-compose.yml bestand</h1><p><strong>drupal service</strong></p><p>Deze service maakt automatisch een Drupal container aan.</p><pre><code class="language-yaml">image: drupal:latest
</code></pre><p>Docker Gebruik de nieuwste Drupal image van Docker Hub.</p><hr><p><strong>ports</strong></p><pre><code class="language-yaml">ports:
  - "8080:80"
</code></pre><p>Poort 8080 van jouw computer wordt gekoppeld aan poort 80 van Drupal.</p><p>Daardoor kan Drupal geopend worden via:</p><pre><code class="language-text">http://localhost:8080



https://github.com/user-attachments/assets/11f83b0b-f556-476c-8959-194cf477c804

</code></pre><hr><p><strong>database service</strong></p><p>Deze service maakt een MySQL databasecontainer aan.</p><p>Drupal gebruikt deze database om:</p><ul><li><p>pagina’s</p></li><li><p>gebruikers</p></li><li><p>instellingen</p></li><li><p>content</p></li></ul><p>op te slaan.</p><hr><h1>Stap 3: Containers opstarten</h1><p>Open een terminal in Visual Studio Code.</p><p>Voer volgend commando uit:</p><pre><code class="language-bash">docker compose up -d
</code></pre><p>Docker zal nu:</p><ul><li><p>de Drupal image downloaden</p></li><li><p>de MySQL image downloaden</p></li><li><p>beide containers opstarten</p></li></ul><p>Controleer daarna de actieve containers:</p><pre><code class="language-bash">docker ps
</code></pre><blockquote><p><img width="993" height="126" alt="image" src="https://github.com/user-attachments/assets/fe8ee605-5249-4ac9-b675-ab225b17f88f" /></p></blockquote><hr><h1>Stap 4: Drupal openen</h1><p>Open je browser en ga naar:</p><pre><code class="language-text">http://localhost:8080
</code></pre><p>Nu verschijnt het Drupal installatiescherm.</p><blockquote><img width="1141" height="677" alt="image" src="https://github.com/user-attachments/assets/be78c05d-7fce-475a-9a7d-5341448691e6" /></blockquote><hr><h1>Stap 5: Installatie starten</h1><p>Kies:</p><ul><li><p>taal</p></li><li><p>installatieprofiel</p></li></ul><p>Klik daarna op:</p><pre><code class="language-text">Save and continue
</code></pre><blockquote></blockquote><hr><h1>Stap 6: Database configureren</h1><p>Vul volgende gegevens in:</p>
Instelling | Waarde
-- | --
Database name | drupal
Database username | drupal
Database password | drupal

<p>Klik daarna op:</p><pre><code class="language-text">Save and continue
</code></pre><blockquote></blockquote><hr><h1>Stap 7: Website configureren</h1><p>Vul nu:</p><ul><li><p>sitenaam</p></li><li><p>admin gebruikersnaam</p></li><li><p>wachtwoord</p></li><li><p>e-mailadres</p></li></ul><p>in.</p><p>Drupal zal daarna automatisch geïnstalleerd worden.</p><blockquote></blockquote><hr><h1>Stap 8: Drupal Dashboard</h1><p>Na de installatie kom je terecht op het Drupal dashboard.</p><p>Van hieruit kan je:</p><ul><li><p>pagina’s maken</p></li><li><p>themes installeren</p></li><li><p>modules toevoegen</p></li><li><p>content beheren</p></li></ul><blockquote><img width="1919" height="892" alt="image" src="https://github.com/user-attachments/assets/54d5eb51-18a9-4eaa-b592-26cbc72f964e" /></blockquote><hr><h1>Belangrijke Docker Commando’s</h1><p><strong>Containers starten</strong></p><pre><code class="language-bash">docker compose up -d
</code></pre><hr><p><strong>Containers stoppen</strong></p><pre><code class="language-bash">docker compose down
</code></pre><hr><p><strong>Containers bekijken</strong></p><pre><code class="language-bash">docker ps
</code></pre><hr><h1>Handige Hulpbronnen</h1><h2>Officiële Drupal documentatie</h2><p><a href="https://www.drupal.org/docs?utm_source=chatgpt.com">Drupal Documentation</a></p><hr><h2>Docker documentatie</h2><p><a href="https://docs.docker.com/?utm_source=chatgpt.com">Docker Documentation</a></p><hr><h2>Drupal Docker image</h2><p><a href="https://hub.docker.com/_/drupal?utm_source=chatgpt.com">Drupal Docker Hub</a></p><hr><h1>Conclusie</h1><p>Met Docker kan Drupal eenvoudig lokaal opgestart worden zonder alles manueel te installeren.</p><p>Docker zorgt ervoor dat:</p><ul><li><p>Drupal</p></li><li><p>MySQL</p></li><li><p>alle configuraties</p></li></ul><p>automatisch correct samenwerken.</p><p>Daardoor kan snel gestart worden met het ontwikkelen van een Drupal website.</p></body></html><!--EndFragment-->
</body>
</html># Drupal Installatie Tutorial met Docker

In deze tutorial wordt stap voor stap uitgelegd hoe Drupal opgestart en geïnstalleerd wordt via Docker.

---

# Benodigdheden

Voor je begint heb je volgende software nodig:

* Docker Desktop
* Visual Studio Code

Download [Docker Desktop](https://www.docker.com/products/docker-desktop?utm_source=chatgpt.com) via:

[Docker Desktop](https://www.docker.com/products/docker-desktop?utm_source=chatgpt.com)

---

# Stap 1: Nieuwe projectmap maken

Maak eerst een nieuwe map aan voor het Drupal project.

Voorbeeld:

```text id="mjlwm2"
drupal-project
```

Open deze map in Visual Studio Code.


---

# Stap 2: docker-compose.yml bestand maken

Maak in de projectmap een nieuw bestand aan met de naam:

```text id="0wqs2h"
docker-compose.yml
```

Voeg volgende code toe:

```yaml id="vjlwm3"
version: '3'

services:
  drupal:
    image: drupal:10
    ports:
      - "8080:80"
    volumes:
      - drupal_data:/var/www/html
    depends_on:
      - database

  database:
    image: mysql:8
    environment:
      MYSQL_DATABASE: drupal
      MYSQL_USER: drupal
      MYSQL_PASSWORD: drupal
      MYSQL_ROOT_PASSWORD: root
    volumes:
      - db_data:/var/lib/mysql

volumes:
  drupal_data:
  db_data:
```

---

# Uitleg van het docker-compose.yml bestand

**drupal service**

Deze service maakt automatisch een Drupal container aan.

```yaml id="mjlwm4"
image: drupal:10
```

Docker downloadt automatisch de officiële Drupal image van Docker Hub.

---

**ports**

```yaml id="njlwm5"
ports:
  - "8080:80"
```

Poort 8080 van jouw computer wordt gekoppeld aan poort 80 van Drupal.

Daardoor kan Drupal geopend worden via:

```text id="pjlwm6"
http://localhost:8080
```

---

**database service**

Deze service maakt een MySQL databasecontainer aan.

Drupal gebruikt deze database om:

* pagina’s
* gebruikers
* instellingen
* content

op te slaan.

---

# Stap 3: Containers opstarten

Open een terminal in Visual Studio Code.

Voer volgend commando uit:

```bash id="qjlwm7"
docker compose up -d
```

Docker zal nu:

* de Drupal image downloaden
* de MySQL image downloaden
* beide containers opstarten

Controleer daarna de actieve containers:

```bash id="rjlwm8"
docker ps 
```



---

# Stap 4: Drupal openen

Open je browser en ga naar:

```text id="sjlwm9"
http://localhost:8080
```

Nu verschijnt het Drupal installatiescherm.

---

# Stap 5: Installatie starten

Kies:

* taal
* installatieprofiel

Klik daarna op:

```text id="tjlwm0"
Save and continue
```

---

# Stap 6: Database configureren

Vul volgende gegevens in:

| Instelling        | Waarde |
| ----------------- | ------ |
| Database name     | drupal |
| Database username | drupal |
| Database password | drupal |

Klik daarna op:

```text id="ujlwm1"
Save and continue
```

---

# Stap 7: Website configureren

Vul nu:

* sitenaam
* admin gebruikersnaam
* wachtwoord
* e-mailadres

in.

Drupal zal daarna automatisch geïnstalleerd worden.

---

# Stap 8: Drupal Dashboard

Na de installatie kom je terecht op het Drupal dashboard.

Van hieruit kan je:

* pagina’s maken
* themes installeren
* modules toevoegen
* content beheren



---

# Belangrijke Docker Commando’s

**Containers starten**

```bash id="vjlwm2"
docker compose up -d
```

---

**Containers stoppen**

```bash id="wjlwm3"
docker compose down
```

---

**Containers bekijken**

```bash id="xjlwm4"
docker ps
```

---

# Handige Hulpbronnen

## Officiële Drupal documentatie

[[Drupal Documentation](https://www.drupal.org/docs?utm_source=chatgpt.com)](https://www.drupal.org/docs?utm_source=chatgpt.com)

---

## Docker documentatie

[[Docker Documentation](https://docs.docker.com/?utm_source=chatgpt.com)](https://docs.docker.com/?utm_source=chatgpt.com)

---

## Drupal Docker image

[[Drupal Docker Hub](https://hub.docker.com/_/drupal?utm_source=chatgpt.com)](https://hub.docker.com/_/drupal?utm_source=chatgpt.com)

---

# Conclusie

Met Docker kan Drupal eenvoudig lokaal opgestart worden zonder alles manueel te installeren.

Docker zorgt ervoor dat:

* Drupal
* MySQL
* alle configuraties

automatisch correct samenwerken.

Daardoor kan snel gestart worden met het ontwikkelen van een Drupal website.