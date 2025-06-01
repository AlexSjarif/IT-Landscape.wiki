# Databanken

Er zijn verschillende soorten databanken. Je hebt SQL Databanken die al jaren de standaard zijn voor gestructureerd gegevens en relaties. Programmeer richtingen werken vaak met dit soort databanken en gebruiken dan "MySQL", "PostgresSQL", etc .. <br>
de NoSQL Databanken zijn dan onstaan om beter om te gaan met flexibiliteit, schaalbaarheid en de ongestructureerde gegevens. (het is niet altijd volledig ongestructureerd)

### MongoDB
Wij gaan het hebben over MongoDB. MongoDb is een NoSQL database dat werkt met documentgebaseerde opslag en is geschreven in C++. Deze documenten worden dan in een JSON-achtige structuur opgeslagen voor flexibiliteit en schaalbaarheid.


MongoDB kan worden gebruikt voor: moderne webapplicaties, grote data-applicaties, "realtime data-analyse", etc ... Dit komt wegens de voordelen van het gebruiken van MongoDB.
* **Schaalbaarheid**: MongoDb is vanaf de basis ontworpen om eenvoudg te kunnen over schalen naar meerdere servers en datacenters.
* **Prestatie**: MongoDb leunt veel op het RAM geheugen met als gevolg dat die queries snel kan uitvoeren.
* **Ontwikkelaarsvriendelijk**: de documentstructuur is geschikt voor moderne programmeertalen.
* **Hoge beschikbaarheid**: Door middel van functies zoals indexering is het opvragen van documenten makkelijker.

# Installatie & Opstarten MongoDB
Wij zullen stap voor stap over het installatie en opstart proces gaan voor MongoDB. Vervolgens gaan we dan die connecteren met visual studio code met behulp van een extensie.
### Stap1
***

In de opdrachtprompt voer je deze code uit:
```bash
docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongopass-p 27017:27017 mongo:7.0
```

![mon1](https://github.com/user-attachments/assets/77296a56-b3e5-4639-9097-c81dfaff8e09)

![mon2](https://github.com/user-attachments/assets/7e1e6c85-10c0-43db-b746-65bad654a5f8)

### Stap2
***
Voer het commando `docker ps` uit **of** open Docker Desktop om te kijken of de container opgestart is.


![mon3](https://github.com/user-attachments/assets/9cec0ae1-92da-4711-9902-b98593cb31b8)


### Stap3
***
Als we momenteel met deze databank gaan werken worden de bestanden verwijderd als we de container verwijderen. Dit willen we soms niet dus gaan we gebruik maken van een **`Volume`**. Dit zorgt er dan voor dat onze bestanden lokaal worden opgeslagen en dat je toegang geeft aan de databank om die bestanden te lezen.

Dit doen we door het volgende commando uit te voeren:


```bash
docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongopass-p 27017:27017 -v mongodemo:/data/db mongo:7.0
```

![mon4](https://github.com/user-attachments/assets/86f48053-d86f-41b8-a04a-cca39430e196)

(Het kan zijn dat je voorgaande container moet verwijderen)


Je kan dus ook op Docker Desktop zien wat je zonet hebt aangemaakt.

<img src="https://github.com/user-attachments/assets/a55cb2b4-d9fd-49d6-8ec4-92e64fb88dae" width="450">

<img src="https://github.com/user-attachments/assets/d6fc51f6-ea18-45a2-8c1c-4ee4b83a367e" width="450">

### Stap4
***
Op Visual Studio Code gaan we de extensie `MongoDb for VS Code` installeren. 



![ext](https://github.com/user-attachments/assets/ee44b737-5a3a-4ddb-b16f-75532707ccfa)


### Stap5
***

We gaan nu de extensie connecteren met de databank.
1. Selecteer `Open form`

![ext4](https://github.com/user-attachments/assets/ab1a78a6-2781-44a3-8d77-c2a596fddc63)

2. Vul de Host en poort in.

![ext3](https://github.com/user-attachments/assets/4ec20784-179d-4407-ba36-ba20ee7b68c7)

3. Vul de authenticatie aan met de gegevens die je hebt gebruikt in stap1 / stap3.

![ext5](https://github.com/user-attachments/assets/11a66899-8e48-46cb-93aa-ec50f2158857)

4. Je zou dan links dan de databanken zien.

![ext7](https://github.com/user-attachments/assets/46713d63-2235-4e6a-97e0-ba4d600dd12e)


### Stap6
***
We gaan nu de databank aanpassen. <br>
Klik met uw rechtermuisknop op "localhost:27017" en daarna op "Add Database...". Hier krijg je dan het javascript bestand te zien. <br>
Voer de volgende code uit in dat bestand.

```bash
const database = "demo";
const collectionName = "users";

use(database);

const collection = db.getCollection(collectionName);

const users = [
    {name: 'User1', email: 'user1@voorbeeld.com'},
    {name: 'User2', email: 'user2@voorbeeld.com'},
    {name: 'User3', email: 'user3@voorbeeld.com'},
    {name: 'User4', email: 'user4@voorbeeld.com'},
    {name: 'User5', email: 'user5@voorbeeld.com'},
    {name: 'User6', email: 'user6@voorbeeld.com'},
    {name: 'User7', email: 'user7@voorbeeld.com'},
    {name: 'User8', email: 'user8@voorbeeld.com'},
];


collection.insertMany(users);
```


![exttt](https://github.com/user-attachments/assets/af78109b-fa08-4d71-b25e-6f1dcd6fc967)


### Stap7
***
Voor te zien wat er gebeurt gaan we onderaan het javascript bestand `collection.find();` toevoegen. <br>

Na het uitvoeren van het commando krijg je een "array" met alle gebruikers in "users"


![ext9](https://github.com/user-attachments/assets/7cacd246-133c-4fa6-b21e-062eaa372562)



# Beheer
* `docker stop mongodb` stopt de container die je hebt opgestart.

![beh1](https://github.com/user-attachments/assets/a55cf32f-d7cc-460c-a133-6c99fe30834f)

* `docker start mongodb` start de container terugop die je hebt gestopt.

![beh2](https://github.com/user-attachments/assets/9142098f-b308-40f9-a430-942ae4625a4a)

* `docker volume ls` geeft alle volumes weer.

![beh3](https://github.com/user-attachments/assets/f60bb62a-1f56-4194-bfd4-a2e8fb708445)

*  `docker exec mongodb mongodump --out /data/backup` & `docker cp mongodb:/data/backup ./mongo-backup` deze commando's maken een back-up door een kopie te maken die je opslaagt op je toestel. <br>
(achter "mongodump" is het mogelijk dat je nog `--username [gebruikersnaam]` , `--password [wachtwoord]` en `--authenticationDatabase admin` moet toevoegen.)

![beh4](https://github.com/user-attachments/assets/b253a458-9ce0-4d0e-ac08-44502c642685)


