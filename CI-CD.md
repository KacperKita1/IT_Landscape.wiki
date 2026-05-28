<html>
<body>

<h1>CI/CD Pipeline</h1>

<h2>Wat is CI/CD?</h2>

<p>
CI/CD staat voor Continuous Integration en Continuous Deployment.
Het is een methode waarbij code automatisch getest, gebouwd en gedeployed wordt.
</p>

<h3>Continuous Integration (CI)</h3>

<ul>
<li>Code wordt automatisch getest bij elke commit</li>
<li>Fouten worden sneller gedetecteerd</li>
<li>Teamleden integreren hun code vaker</li>
</ul>

<h3>Continuous Deployment (CD)</h3>

<ul>
<li>Applicaties worden automatisch gebouwd en gedeployed</li>
<li>Nieuwe versies worden sneller beschikbaar</li>
<li>Minder manuele fouten</li>
</ul>

<hr>

<h2>Voordelen van CI/CD</h2>

<ul>
<li>Snellere development cycle</li>
<li>Minder fouten in productie</li>
<li>Automatische builds</li>
<li>Betere samenwerking in teams</li>
<li>Consistente deployments</li>
</ul>

<hr>

<h2>Mijn CI/CD Pipeline</h2>

<h3>Gebruikte technologieën</h3>

<ul>
<li>GitHub Actions</li>
<li>Docker</li>
<li>GitHub Container Registry (GHCR)</li>
</ul>

<h3>Opzet van de pipeline</h3>

<p>
Elke keer wanneer er een wijziging gebeurt in de repository, wordt automatisch een workflow gestart.
</p>

<ol>
<li>Code wordt gepulled uit GitHub</li>
<li>Docker image wordt gebouwd</li>
<li>Image wordt gepusht naar GHCR</li>
</ol>

<hr>

<h2>GitHub Actions workflow</h2>

<pre><code class="language-yaml">
on:
  push:
    branches:
      - main
</code></pre>

<p>Deze trigger zorgt ervoor dat de pipeline start bij elke wijziging.</p>

<hr>




<p>Voorbeeld:</p>

<pre><code>
<img width="1155" height="1079" alt="image" src="https://github.com/user-attachments/assets/3eda922d-59c5-43dd-ab93-57c08fc7b5a5" />
</code></pre>

<hr>

<h2>Conclusie</h2>

<p>
CI/CD zorgt ervoor dat software automatisch gebouwd en gedeployed wordt.
Dit maakt ontwikkeling sneller, stabieler en minder foutgevoelig.
</p>

</body>
</html>