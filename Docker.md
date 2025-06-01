# Wat is Docker?
Docker is een platform dat gebruikt word voor software te ontwikkelen en verpakken in "containers". Een "container" bevat dan de applicatie en alles wat de applicatie nodig zou hebben voor een specifieke applicatie uit te voeren zoals bv: de runtime, bestanden, systeembronnen, libraries, etc ...
De "containers" worden gemaakt met behulp van "containerization", dit is een proces zodat applicaties kunnen worden ingepakt in lightweight en protable "containers". Elke "container" wordt dan afzonderlijk uitgevoert.
### Waarom wordt Docker gebruikt?
Voordat Docker bestond gebruikte veel ontwikkelaars gebruik van vm's (virtuele machines) om software te isoleren. De vm's simuleren dan niet enkel de software, maar ook de hardware. 
Docker werdt dan als alternatief gemaakt en bestaat al sinds 2013.
### Voordelen van Docker
* Werkt overal: De containers gaan overal op dezelfde manier draaien omdat die geïsoleerd zijn van elkaar. Dus als het op jouw laptop werkt dan gaat het op andere toestellen ook werken. 
* Is sneller: in tegenstelling tot een vm die de "hardware" gaat simuleren gaat een docker container de os simuleren. Containers zijn ook lightweight en portable.

# Installatie Docker
### Stap 1

***

klik op deze link: https://www.docker.com/products/docker-desktop/ <br>
en navigeer vervolgens naar "download docker desktop" en selecteer de download file voor jouw toestel.
<img width="953" alt="insta1" src="https://github.com/user-attachments/assets/01642e77-0e8b-4420-bfa7-ed4f01880e0e" />
### Stap 2

***

In jouw download pagina klik je dan op het .exe  bestand dat je zonet hebt gedownload <br>
en volg vervolgens de download instructies.

<img width="758" alt="insta3" src="https://github.com/user-attachments/assets/887bd40a-b5ae-4b01-b3a1-ecc7e5440932" />

<img width="959" alt="insta4" src="https://github.com/user-attachments/assets/9e163e0e-10d1-4c9b-bc4c-7c419adc4e1c" />

### Stap 3

***

Start vervolgens docker desktop op. <br>
Voor het registreren heb je verschillende mogelijkheden waar je uit kan kiezen. (in het voorbeeld zullen we github gebruiken)
<img width="476" alt="insta5" src="https://github.com/user-attachments/assets/3c42c393-6cfc-4c3f-ae94-7613d9bfa70a" />

<img width="625" alt="insta6" src="https://github.com/user-attachments/assets/218806de-6fd3-4388-a75a-a466476830fa" style="margin-top: 20px; margin-bottom: 200px;" />

<img width="508" alt="insta7" src="https://github.com/user-attachments/assets/bc107b0d-36b3-483b-b612-4f840e1cd86a" style="margin-top: 20px; margin-bottom: 20px;" />

**Vervolgens zal je dit scherm dan te zien krijgen.**

<img width="959" alt="insta8" src="https://github.com/user-attachments/assets/cfb5dbdd-4b86-4f68-8808-d4b0a0f86c31" style="margin-top: 20px; margin-bottom: 20px;" />


### Stap 4 (optioneel)

***

Als je van start wilt geraken met docker. <br>
Open je opdrachtprompt en voor dan dit commando uit: 
```bash
docker run -dp 80:80 docker/getting-started
```


<img width="954" alt="insta9" src="https://github.com/user-attachments/assets/2150cffc-35ea-48c3-986b-4f5a0324d627" style="margin-top: 20px; margin-bottom: 200px;" /> <br>




**Klik vervolgens dan op deze link: http://localhost/** <br>


<img width="959" alt="start" src="https://github.com/user-attachments/assets/06394e3d-0efd-4db4-a40f-e9930286c15f" />

# Basiscommando’s 
1. `docker run [Image]`. Dit wordt gebruikt voor een container op te starten. (we starten hieronder de site op van stap 4)



![coman1](https://github.com/user-attachments/assets/b434746e-5ddf-417d-868a-0b0a72a80b16)


2. `docker stop [Container ID]`. Dit stopt het draaien van de container met overeenkomstige ID.



![coman2](https://github.com/user-attachments/assets/74f4ec4f-eb62-4e4a-8014-dff385c03043)



3. `docker start [Container ID]`. Dit start de gestopte container terug op met overeenkomstige ID.


![coman3](https://github.com/user-attachments/assets/f0fc807a-7b89-438a-bf02-078d7a803bd6)


4. `docker ps`. Geeft alle actieve containers weer.


![coman4](https://github.com/user-attachments/assets/922881e5-813a-4374-8ec0-64755626b442)



5. `docker images`. Toont alle gedownloade images.


![coman5](https://github.com/user-attachments/assets/282991d4-9f98-4273-84da-acb77ba6a163)


6. `docker version`. Geeft een overzicht van informatie over jouw huidige versie van docker dat je hebt geïnstalleerd.


![coman6](https://github.com/user-attachments/assets/ec9fc25d-09a4-4c34-bba5-6abe483b08fb)



7. `docker --help`. Dit geeft een overzicht met wat je eventueel kan uitvoeren met een commando. <br>
 (je kan '--help' bij andere commando's ook toevoegen zoals bijvoorbeeld `docker run --help`)


![coman7](https://github.com/user-attachments/assets/bf972df3-5ec7-4ab8-9d40-2d3075141cb4)



# Wat is een Dockerfile?
een Dockerfile is een tekstbestand waarin je stap voor stap uitgelegd hoe een Docker-image moet worden gemaakt. Dit bevat dan bestanden die gekopieerd moeten worden, hoe de applicatie gestart moet worden, en de image maken die nodig is om de applicatie uit te voeren in een container. <br>
(Voorbeeld van een Dockerfile)


![file1](https://github.com/user-attachments/assets/729cebce-ad0f-414c-adac-8795475e8faa)



### Wat er gebeurt

* `FROM python:3.11` <br>
Dit gaat tegen Docker zeggen dat die de gegeven versie van Python gaat installeren.

* `WORKDIR \app` <br>
"WORKDIR" komt van working directory en met dit commando gaan we dan de map instellen waarop we gaan werken. <br>
In dit geval wordt er een dan een map "app" gemaakt binnen onze container.

* `COPY test123.txt .` <br>
Dit commando kopieert dan het tekstbestand vanuit jouw computer naar de map "app". In dit tekstbestand kan er bijvoorbeeld een lijst staan met Python-packages die onze app nodig gaat hebben.

* `RUN pip install -r test123.txt` <br>
Dit commando gaat dan alle Python-packages installereen die in het tekstbestand stonden.

* `COPY . .` <br>
Dit commando kopieert dan de rest van de bestanden die in de map staan op jouw computer. (bv. app.py, style.css, index.html, etc..)

* `EXPOSE 5000` <br>
Dit commando geeft aan dat de app binnen de container op de gegeven poor draait (in dit geval 5000).

* `CMD ["python", "app.py"]` <br>
Dit commando zorgt ervoor dat bij het opstarten van deze image het programma "app.py" wordt opgestart.

# Wat is Docker Compose?
Docker Compose is een tool van Docker waarmee je meerdere containers tegelijkertijd kunt definiëren en beheren. Dit gebeurt met behulp van een YAML-configuratiebestand (docker-compose.yml). Hierin kan je verschillende services, netwerkinstellingen en/of andere configuratie opties instellen. <br>


Omdat we meerdere containers tegelijk runnen gaan we niet elke keer `docker run` gebruiken, maar `docker compose up`. <br>
Dit commando start dan alle bestanden op.

### Een voorbeeld van een Docker Compose bestand


![comp1](https://github.com/user-attachments/assets/bb914973-a406-4c5b-bb61-998d98e2a7af)


`version: "3.9"` is de versie van de Docker Compose

`services:` bevat de container(s) die we opstarten. (in het voorbeeld is dat dus alleen web)

`web:` is de naam van onze container.

`build: .` dit bouwt een Docker image vanuit een Dockerfile uit de huidige map.

`ports:` koppelt de poort van je computer aan de poort van de container. (in dit gaval is dat dus poort 5000 aan poort 5000)

`volumes:` hier "mappen" we onze directory met de map in de container. (in het voorbeeld is dat dus "/app")

`environment:` hier laat je de omgevingsvariabele op zodat Flask weet dat dit een "development" variabele is.

### Basis Docker Compose commando's

`docker compose up` dit commando start alle containers op.

`docker compose ps` toont de status van de containers.

`docker compose stop` dit commando stopt de containers.

`docker compose start` dit commando start dan de gestopte containers terug op.

`docker compose down` dit stopt de containers EN verwijderd de containers.


```bash
docker run -dp 80:80 docker/getting-started
https://www.docker.com/products/docker-desktop/
> ;llllmk
k``
`jkbjk`
<pre> ```bash docker run -dp 80:80 docker/getting-started ``` </pre>