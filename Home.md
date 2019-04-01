### Linkit
[Idyll-ohjeet](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki/Idyll-ohje)

# Kurssimateriaalin luominen ja muokkaus
Sisällysluettelo
* [Alkutoimet](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki#alkutoimet)
* [Työympäristön luominen](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki#ty%C3%B6ymp%C3%A4rist%C3%B6n-luominen)
* [Uuden kurssin luominen](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki#uuden-kurssin-luominen)
* [Olemassa olevan version muokkaaminen](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki#olemassa-olevan-version-muokkaaminen)
* [Muutosten saaminen sivustolle](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki#muutosten-saaminen-sivustolle)

### Alkutoimet
1. Asenna itsellesi [node.js](https://nodejs.org/en/) 
2. Luo github tunnus jos sinulla ei sellaista ole

### Työympäristön luominen
1. Kirjaudu sisään githubiin
1. Forkkaa repositorio itsellesi, aloita painamalla ylhäällä olevaa `fork` -nappulaa

![Location of fork button](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/find_fork_button.png)


Nyt tulee esiin ikkuna josta valitset minne forkkaat (yleensä valitset itsesi)


![You in fork window](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/find_yourself_from_fork.png)


3. Pienen odotuksen jälkeen sinun tulisi päätyä forkkaamaasi repositorioon josta löydät linkin kloonaamista varten painamalla vihreää `clone or download` -nappia


![clone or download](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/clone_or_download.png)


Voit halutessasi käyttää SSH linkkiä painamalla `Use SSH`, mutta jos et tiedä kumpaa haluat käyttää, haluat todennäköisesti käyttää HTTPS linkkiä.


4. Navigoi haluamaasi kansioon ja kloonaa projekti käyttämällä komentorivillä komentoa `git clone <url>`
2. Siirry uuteen kansioon komennolla `cd kisallioppiminen-frontend`
3. Suorita `npm install`

### Vanhan forkin päivittäminen ajantasalle
1. Lisää remote alkuperäiseen git repositorioon antamalla komento `git remote add upstream <url>`.
Url saadaan alkuperäisestä git repositoriosta `clone or download` -nappia painamalla.
2. sen jälkeen käytä komentoa `git pull upstream master`

### Uuden kurssin luominen
jos olet muokkaamassa olemassa olevaa versiota kurssista siirry kohtaan [Olemassa olevan version muokkaaminen](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki#olemassa-olevan-version-muokkaaminen)

1. Siirry kurssien materiaalit sisältävään kansioon. `cd content`
2. * Jos luot kokonaan uutta kurssia, luo uusi kansio kurssiasi varten `mkdir <kurssin tunnus>`.
   * Jos teet uutta versiota olemassa olevasta kurssista, siirry kohtaan 3.
3. Siirry kurssin kansioon `cd <kurssin tunnus>`.
3. Luo uusi Idyll-tiedosto, johon kirjoitetaan koko kurssin sisältö, esimerkiksi komennolla `touch <version nimi>.idl`.
3. Kurssin sisältö kirjoitetaan [Idyll-kielellä](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki/Idyll-ohje).
4. Kun olet kirjoittanut kurssin sisällön, lisää kurssin tiedot `content` -kansiossa olevaan `content_config.json` -tiedostoon. Alla esimerkki ja selitys vaadituista tiedoista ja syntaksista.
```
[
  {
    "id": "1",
    "courseName": "MAY1 - Luvut ja lukujonot",
    "quickLinks": ["Luvut ja laskutoimitukset", "Potenssit ja logaritmit", "Lukujonot ja summat", "Funktio", "Potenssilaskenta"],
    "contentFiles": [
      {
        "version": 1.0,
        "path": "./content/may1/version1.idl"
      }
    ]
  },
  {
    "id": "2",
    "courseName": "MAA2 - Polynomifunktiot ja -yhtälöt",
    "quickLinks": ["Ensimmäisen asteen polynomifunktio"],
    "contentFiles": [
      {
        "version": 1.0,
        "path": "./content/maa2/version1.idl"
      },
      {
        "version": 2.0,
        "path": "./content/maa2/version2.idl"
      }
    ]
  },
 //...
]
```
Jos loit kokonaan uuden kurssin, luot myös tiedostoon kokonaan uuden kurssin tiedot
```
  {
    "id": <id>,
    "courseName": <kurssin nimi>,
    "quickLinks": [<kurssin osioiden nimet>],
    "contentFiles": [
      {
        "version": <versio>, 
        "path": <polku tekemääsi tiedostoon>
      },
    ]
  },
```
Jos teit vain uuden version, etsi kurssi tiedostosta ja lisää uusi versio
```
      {
        "version": <versio>, 
        "path": <polku tekemääsi tiedostoon>
      },
```
Id on kurssin uniikki tunniste , joka pitää valitettavasti nyt laittaa itse.

7. Jos käytit materiaalin pohjana jotain jo olemassa olevaa kurssia (tai esimerkkikurssipohjaa), varmista, ettei tehtävä komponenteissa ole UUID-kenttiä. Ne luodaan automaattisesti skriptillä (ks. seuraava askel), eikä kahden eri kurssin tai kurssiversion tehtävillä voi olla samaa UUID:tä.
8. Aja `scripts` kansiossa oleva scripti `createUuids.js`, joka luo tehtäville niiden uniikit UUID:t. Projektin juurikansiossa tämä onnistuu komennolla `node ./scripts/createUuids.js`
9. Esikatsele käynnistämällä sovellus paikallisesti komennolla `npm run watch`
10. Mene selaimella osoitteeseen `localhost:3000`

### Olemassa olevan version muokkaaminen

HUOM! On suositeltavaa, että et muokkaa toisten tekemiä versioita ilman heidän lupaa, voit hyvin tehdä oman version johon olet kopioinut toisen kurssin ja teet siihen haluamasi muutokset. Tällöin mene kohtaan [Uuden kurssin luominen](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki#uuden-kurssin-luominen)

1. Mene muokkamaan haluamaasi kurssin versiota `./content/<kurssin tunnus>/<version nimi>.idl`
2. Tässä vielä [idyll ohjeita](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki/Idyll-ohje)
2. Koska uusia tiedostoja tai kansioita ei luotu voit tallentamisen jälkeen jatkaa eteenpäin
4. Jos lisäsit tehtäviä, aja `scripts` kansiossa oleva scripti `createUuids.js`, joka luo tehtäville niiden uniikit UUID:t. Projektin juurikansiossa tämä onnistuu komennolla `node ./scripts/createUuids.js`

### Muutosten saaminen sivustolle
1. Siirry juuri kansioon
2. Lisää muutoksesi git-versiohallintaan komennolla `git add .`
3. Tee muutoksista commit komennolla `git commit -m "<lyhyt kuvaus muutoksista>"`
4. Nyt voit puskea muutokset (commitin) githubiin komennolla `git push` (Tässä kohtaa sinulta saatetaan kysyä github tunnuksiasi)
5. Mene nyt oman forkkisi github sivulle, avaa `Pull requests` -tabi ja paina siellä `New pull request`

![Pull request buttons](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/pull_request_buttons.png)

6. Paina seuraavaksi `Create pull request`

![Create pull request](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/create_pull_request.png)

7. Lisää sopiva otsikko, haluamasi kommentti ja paina `Create pull request`

![title, comment and create](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/title_and_message.png)

Nyt pull request on luotu ja muutoksesi päätyy sivustolle sitten kun ylläpitäjä sen hyväksyy.
Voit halutessasi tehdä lisää muutoksia luomaasi materiaaliin niin kauan, kunnes pull request on hyväksytty. Muutokset päätyvät pull requestiin automaattisesti, kunhan ne on commitoitu ja puskettu Gitiin.
