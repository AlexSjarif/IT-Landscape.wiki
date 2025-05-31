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
1. 





```bash
docker run -dp 80:80 docker/getting-started
https://www.docker.com/products/docker-desktop/
> ;llllmk
k``
`jkbjk`
<pre> ```bash docker run -dp 80:80 docker/getting-started ``` </pre>