# Voordelen van CI/CD
### 1.  Minder handmatig werk -> minder kans op menselijke fouten.

### 2. Automatische testen zorgen voor hogere codekwaliteit.

### 3.Snelle en consistente deployments.

### 4. Altijd een up-to-date en werkende versie van je applicatie beschikbaar.

### 5. Snelle feedback: je ziet direct of een commit werkt of breekt.


# Installatie
## stap 1.
 Ga in GitHub naar je repository -> Settings -> Secrets and variables -> Actions.

 Geef daar je login gegevens in (DOCKER_USERNAME en DOCKER_PASSWORD).

 Zo staan u gevoelige gegevens niet in u code.

![Schermafbeelding 2025-05-27 130559](https://github.com/user-attachments/assets/c9c5e222-aa98-4628-859a-d77390d2ea7a)

## stap 2.
Maak ergens in je Repo de map .github/workflows/ .

Plaats daar je .yml file.
 
Hier is een voorbeeld van een .yml file

![Schermafbeelding 2025-05-27 132921](https://github.com/user-attachments/assets/66e13632-36de-46ad-bb97-e696179282c4)

## stap 3. 
Om te testen of het werkt commit je iets en push je dat naar de main branch.

Je kan nu checken in github actions of het gewerkt heeft.
![image](https://github.com/user-attachments/assets/47d39013-b552-4c89-9241-84e30651f4c9)
