# Docker
Docker on virtualisointi alusta sovellusvirtualisointiin. Sitä käytetään yleensä linux-alustalla ta windowsin linux-alijärsjestelmän kautta. sitä voi ajaa myös HyperV.n Virtualbox:n avulla. Järjestelmässä se on asenettu Linux Mint -koneesee. 'www3.sysmaintenance.intra' Asenusohje: http://computingforgeeks.com/install-docker-compose-on-linux-mint/

## Docker-komennnot
Docker virtualisointi tehdään ``Docker image:n`` avulla. sen voi luoda itse ohjelmointiympäristössä tai ladata valmiin sovelluksen sopivasta repositiosta. Yleiseen käyttöön tarkoitettuja image-tiedostoija voi ladata **dockerhub** :sta Dokkeria varten on tehty joukko graafisia käyttöliittymiä.Mutta yleensä lataus ja docker-kontin luiominen tehdään komentorivillä.

Tärkeimmät komennot löytyvät seuraavasta kuvasta.
![Docker-komennot](https://raw.githubusercontent.com/sangam14/dockercheatsheets/master/dockercheatsheet8.png) 

## Trilium Notes
Trilium Notes -palvelinta käytetään docker-kontin kautta. Trillium käyttää porttia `8080`, joka on jo topmcat-palvelimen käytössä. Portti udelleen ohjataan porttiin`9000`

### Asennus
Trillium notes -palvelimeen image asennetaan komenolla ´docker pull zadam/trillium`,
siitä luodaan kontti docker run -p 9000:8080 trillium