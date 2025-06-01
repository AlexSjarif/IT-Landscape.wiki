# Wordpress

Wordpress is een Content Management Systeem (cms) waarmee gebruikers website kunnen maken en aanpassen zonder specifieke technische kennis te hebben. Dit systeem is gebaseerd op "PHP" en "MySQL" en wordt wereldwijd gebruikt.(bv. [BBC America](https://www.bbcamerica.com/), [Sony Music](https://www.sonymusic.be/), [Microsoft](https://www.microsoft.com/nl-nl), etc..)

### Waarom Wordpress?
Wordpress is relatief gebruiksvriendelijk zelfs voor beginners. Het is ook zeer populair dus het is ook makkelijker om informatie te vinden mocht er iets mis gaan. <br>
Ik heb persoonlijk al een beetje ervaring om met Wordpress te werken, omdat ik ookal met "combell" heb gewerkt. Je kan daarop aan webhosting doen, een domeinnaam registreren voor je website, etc.. Je hebt dan ook de optie om op combell een Wordpress website te maken waarbij je altijd geholpen kan worden door IT support.


![download](https://github.com/user-attachments/assets/823d3d51-4108-4fde-8c7c-fda47c0ceadb)


# Opstart instructies
We gaan Wordpress opstarten via Docker.
### Stap 1
***
Maak een docker compose bestand aan en koppier de code hieronder.

```bash
services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress:/var/www/html

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:
```


![Schermafbeelding 2025-06-01 151826](https://github.com/user-attachments/assets/abce9d19-9674-41f1-946d-0b6bd3b869af)


### Stap 2
***
In Visual Studio Code heb je de mogelijkheid om de opdrachtprompt te openen waarin je momenteel werkt.<br>
Dit doe je door over jouw bestand te "hoveren" en rechtermuisknop te klikken. Vervolgens selecteer je dan "open in integrated terminal". <br>
Je kan dit ook handmatig doen door naar deze file te navigeren via je standaard opdrachtprompt.<br>
Vervolgens voor je dit commando uit: `docker-compose up -d`.


![stap2](https://github.com/user-attachments/assets/e6f7f6c4-ff7b-4397-a5fe-4f06bdacb5bc)


### Stap 3

***

Ga nu naar je browser en open deze link http://localhost:8080 of http://host-ip:8080 .


### Stap 4

***

Je gaat vervolgens een aantal instructies moeten volgen ivm uw gegevens.

![stap3](https://github.com/user-attachments/assets/509ee138-81a1-49da-982d-266843a675d5)
![stap4](https://github.com/user-attachments/assets/8a938b02-b643-4528-9221-2a593a92ebf9)


### Stap 5

***

Op basis van de gegevens die je in stap4 hebt ingevult kan je nu inloggen en zou je het volgende te zien moeten krijgen


![stap5](https://github.com/user-attachments/assets/2d92bb73-3b67-4351-b1ff-b45a4a8c5d20)


# Mijn cv

* we zullen beginnen met het selecteren van "pagina toevoegen".


![cv3](https://github.com/user-attachments/assets/578a1156-0467-45a7-be17-95b57509e8a9)


* Je gaat vervolgens de optie krijgen om een patroon / sjabloon te kiezen. (wij kiezen cv/bio)


![cv4](https://github.com/user-attachments/assets/47bfc738-38e3-4d5e-bb8b-0cc56b3141f2)


* Vervolgens kan je zelf tekst paragrafen, afbeeldingen, kopteksten, etc.. toevoegen door op de agenda te navigeren.


<img src="https://github.com/user-attachments/assets/d5361851-2566-432c-abd5-47fb6681f4b0" width="400">


<img src="https://github.com/user-attachments/assets/791fef97-5af9-42fc-be25-e985aeb5fbcb" width="400">


* Hieronder zie je dan een voorbeeld eindresultaat.


![cv2](https://github.com/user-attachments/assets/f0b99e86-47f6-4fdd-add3-990797d7c531)




