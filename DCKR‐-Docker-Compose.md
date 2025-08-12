## docker compose uitleg
Met Docker Compose kun je meerdere containers tegelijk starten met één commando.

Je definieert alle services die je nodig hebt in een docker-compose.yml bestand, waarin je aangeeft welke delen je wilt opstarten (bijvoorbeeld een database, backend en frontend).

Dit maakt het vooral handig bij projecten met meerdere onderdelen, omdat je niet elk onderdeel apart hoeft te starten.

In mijn geval geeft Docker momenteel geen poorten weer van mijn containers, waardoor ik voorbeeldpoorten in het yml-bestand heb gezet.
(Mijn docker doet moeilijk dus ik krijg geen ports te zien van mijn containers waardoor ik die niet in de yml  file kan zetten dus dat zijn voorbeeld ports.)
![image](https://github.com/user-attachments/assets/b01e4305-ae45-4e29-9ca3-859fc467c508)

Na het aanmaken kan je met docker compose up de hele inboedel met 1 command starten.
