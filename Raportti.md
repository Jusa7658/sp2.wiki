Tehtävää 4 varten kloonasin opettajan tarjoaman repositorion omalle koneelle. 

Tämän jälkeen käytin gitin komentorivityökalua siirtääkseni repositorion omaan github-repositorioon. Tein deploymentin herokuun aluksi omalta koneelta ohjeiden mukaisesti. 

Kun koodi pyöri herokussa, varmistin sen toiminnan siten, että pilvessä ajettava koodi laittaa datan mongodb:hen eri nimiseen kokoelmaan (sensordatapilvi) kuin lokaalisti ajettu node red -sovellus (test). Datapaketteja on kertynyt kirjoitushetkellä 35 kpl.

<img width="1726" alt="ss3" src="https://github.com/user-attachments/assets/fda62f2e-8eb9-4dbf-ac4b-bd05a4631ea2" />


Tehtävää 5 varten liitin herokun asetuksista käynnissä olevan sovelluksen omaan github-repositoriooni. Nyt heroku on paritettu github-repositorioon siten, että kun repositorioon ajetaan uusi versio, sille tehdään automaattisesti uusi deployment.

<img width="1726" alt="ss1" src="https://github.com/user-attachments/assets/dd8addec-cb0f-457f-801c-d5f677424854" />
<img width="1726" alt="ss2" src="https://github.com/user-attachments/assets/d5830d4f-aaca-40ac-b6b2-e4ad34191bf8" />

Deploymentin toiminta on testattu samaan tapaan kuin pilviapplikaation eli siten, että vaihdoin githubissa mqtt_mongo.js -tiedostoon tietokannan kokoelman nimeä ja tein uuden commitin. Tietokantaan alkoi tulla dataa uuteen kokoelmaan ilman että tein mitään herokussa. 


