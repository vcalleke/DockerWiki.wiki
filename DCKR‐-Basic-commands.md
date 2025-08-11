### Hier zijn een aantal belangerijke commands met wat ze doen en voorbeelden.
 
 
 
 
### 1. docker build,
docker build maakt een Docker image aan op basis van u code en Dockerfile.

De "-t" geeft de image een naam.

![Schermafbeelding 2025-05-24 134419](https://github.com/user-attachments/assets/fb7cf51a-0285-41e5-9cf4-525b5fe69ca3)
  
 
 
### 2. docker run
Met docker run start je een nieuwe container op basis van een image.

Hierbij wordt het startcommando van de container uitgevoerd.

De optie -d zorgt dat de container op de achtergrond draait.

Bijvoorbeeld de command docker run -d --name voorbeeld-container voorbeeld-image
![image](https://github.com/user-attachments/assets/d693f858-34ec-4f5c-9402-8ccefc72ba1a)
 
 
 
### 3. docker image 
Docker image toont al je images.
![image](https://github.com/user-attachments/assets/033ed690-691c-4b61-bece-4a1a43ffd68e)

### 4. docker ps -a 
Docker ps -a toont een lijst van alle actieve images.
![image](https://github.com/user-attachments/assets/38b9b0d3-d7eb-4a29-9db7-c0f345746c38)

###  5. docker stop (container id)
Docker stop laat de container stoppen met runnen.
![image](https://github.com/user-attachments/assets/c185f5f5-5bb4-4316-a1a4-f43a8b39affa)
