## Uitleg dockerfile
Een Dockerfile is een tekstbestand dat stap voor stap beschrijft hoe je Docker image moet worden aangemaakt.

Bij het uitvoeren van docker build leest Docker de Dockerfile van boven naar beneden en voert alles uit.

Zo krijg je een herhaalbaar en geautomatiseerd proccess om jou website te draaien.
### From
* Geeft aan op welke basisimage je nieuwe image wordt gebouwd.

* Dit kan een officiële image zijn.

* Hierdoor hoef je niet alles vanaf nul te installeren.
### workdir
* Stelt de werkdirectory in binnen je container.

* Alle volgende commands worden in deze map uitgevoerd.

* Voorkomt dat je telkens volledige paden moet gebruiken. (bijvoorbeeld https://github.com/vcalleke/DockerWiki/wiki/DCKR%E2%80%90-Docker-file/_edit)
### copy 
* Kopieert bestanden van je pc naar de container.

* Vaak gebruik je copy om de volledige map te kopiëren.
### Run
* Voert commando’s uit tijdens het bouwen van de image.

* Wordt gebruikt om dependencies te installeren, updates uit te voeren ETC.

### cmd 
* Bepaalt het commando dat wordt uitgevoerd wanneer de container start.

* Wordt vaak gebruikt om je applicatie op te starten, bijvoorbeeld CMD ["node", "index.js"].

* Er kan maar één CMD in een Dockerfile staan als je meerdere opgeeft telt alleen de laatste.

![image](https://github.com/user-attachments/assets/a46092fa-b83f-4506-8158-662748decd37)

