### Linkit

* [Idyllin omat ohjeet](https://idyll-lang.org/docs)
* [Esimerkkiprojekti](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/master/content/maa3/version1.idl)
* [Githubin Markdown ohjeet](https://guides.github.com/features/mastering-markdown/)
* [KaTeX:n tukemat funktiot](https://katex.org/docs/supported.html)
* [LaTeX dokumentaatio](https://www.latex-project.org/help/documentation/)

# Idyll-ohje

Sisällysluettelo

* [Käyttöohje Idyll-kieleen](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki/Idyll-ohje#k%C3%A4ytt%C3%B6ohje-idyll-kieleen)
* [Idyll-komponentit](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki/Idyll-ohje#idyll-komponentit)
* [LaTeX:n käyttö](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki/Idyll-ohje#latexn-k%C3%A4ytt%C3%B6)

# Käyttöohje Idyll-kieleen
Idyll-kielellä voidaan kirjoittaa Markdownia, LaTeXia (KaTeX) ja tämän lisäksi käyttää sekä Idyllin omia komponentteja, että myös itse luotuja komponentteja. Sekä Idyllin valmiiden, että itse luotujen komponenttien käyttäminen on samanlaista. Komponentteja käytetään seuraavalla tavalla: 

* Kutsutaan komponenttia
* Lisätään komponentin sisälle muita komponentteja tai tekstiä
* Suljetaan komponentti 

Idyll-kielellä toimenpiteet ovat seuraavat:

[Chapter]

[Equation]1=1[/Equation]

[/Chapter]

Komponenteille voi myös antaa muuttujia niitä kutsuessa. Muuttujia käytetään komponentissa määritetyllä tavalla. Esimerkiksi Chapterille voidaan antaa muuttuja header, joka luo kappaleelle otsikon.

[Chapter header:'LUVUN TAVOITTEET']

Idyll mahdollistaa komponenttien käytön lisäksi myös LaTeXilla ja Markdownilla kirjoittamisen. Markdownia ei tarvitse kirjoittaa komponenttien sisään, vaan kaikki teksti voidaan tyylittää Markdownin komennoilla ([Githubin Markdown ohjeet](https://guides.github.com/features/mastering-markdown/)). Tekstiä kirjoittaessa tulee kuitenkin muistaa, että kaikki teksti tulkitaan Markdownina. Markdownin takia sisennyksiä ei käytetä.

Latexia voidaan kirjoittaa Equation-komponentin sisään. Esimerkiksi näin: [Equation]1=1[/Equation].

## Idyll-komponentit

Seuraavana on listattu Idyll-komponentteja, ja näille annettavia muuttujia. [Tästä linkistä](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/master/content/Example%20course/version1.idl) löytyy esimerkkiprojekti, joka on kirjoitettu näitä komponentteja käyttäen.

Vielä hieman yleisiä ohjeita komponenttien käyttämiseen. Idyll-komponenttien ja tekstin välissä tulee olla rivinvaihto. Kaikki komponenttien kutsut päätetään uudella komponentilla, jossa on /-merkki alussa (esimerkki [/Chapter]). Header määrittää aina otsikon.

Luvut, tehtävät ja vastaukset ovat piilotettavissa ja avattavissa uudelleen.
* [CourseNumberer]. On komponentti jonka sisälle laitetaan koko kurssi, sen avulla tehdään kaikki automaattinen numerointi (esim. tehtävät ja kurssin osat)
* Kurssimenu luodaan ja numeroidaan automaattisesti. Riittää, että kirjoitat osioiden otsikot CourseSection komponentin header-kenttään.

    ![alt text](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/komponenttikuvat/coursetab.png)
* [CourseSection header:'2. asteen yhtälöt']. CourseSectionilla luodaan uusi luku. Luvut numeroitaan automaattisesti.
* [Chapter header:'Kurssin tavoitteet ja keskeiset sisällöt']. Chapterilla luodaan kurssin luvulle uusi kappale.
![alt text](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/komponenttikuvat/chapter.png)
* [Definition header:'']. Definitiolla voidaan luoda määritelmiä. Otsikossa oleva 'Määritelmä: ' luodaan automaattisesti. ![alt text](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/komponenttikuvat/chapter%20with%20definition.png)
* [Picture imagesrc:'/img/maa3/suoraK04.png' imagestyle:'borderStyle: dotted;width:300px'/]. Komponentilla luodaa kuva. imagesrc-muuttuja määrittelee kuvan polun. Omat kuvat tulee tallentaa kansioon ***/dist/img/omanKurssisiNimi/***. imagestyle-muuttujalla voi halutessaan antaa erikseen tyylityksiä kuville. ![alt text](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/komponenttikuvat/chapter%20with%20image.png)
* [Exercise header:'SUORAKULMION PINTA-ALA' open:true]. Komponentilla voidaan luoda tehtävä. Tehtävissä on automaattinen numerointi. Open-parametri ei ole pakollinen, vaan voidaan lisätä mikäli halutaan tehtävän olevan valmiiksi auki. Exercise-komponentti sisältää myös UUID:n, joka lisätään ajamalla scripti. Tarkemmat ohjeet [täällä.](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/wiki#uuden-kurssin-luominen)
* [Answer]. Vastaus, jota käytetään Exercise-komponentin sisällä.
![alt text](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/komponenttikuvat/chapter%20with%20exercise%20and%20answer.png)

* [Theorem header:'KOLMION PINTA-ALA (TEOREEMA 1)']. Määritellään uusi teoria-osuus. Teoreemat numeroidaan automaattisesti.
* [Proof]. Teorian-osuuden liitteeksi voidaan liittää myös perustelut teorialle. ![alt text](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/komponenttikuvat/chapter_with_theorem_and_proof.png)

![alt](https://github.com/Matikkaprojekti/kisallioppiminen-frontend/blob/wiki-kuvat/Images/komponenttikuvat/kokokuva.png)

## LaTeX:n käyttö

Materiaaliin on mahdollista kirjoittaa funktiota ja matemaattisia ilmaisuja käyttäen Idyll-komponenttia Equation. Kyseinen komponenttia käyttää KaTeXia, joka voi kirjoittaa samoilla ilmaisuilla kuin LaTeXia. Matemaattiset ilmaisut kirjoitetaan suoraan [Equation]-komponentin sisään.

Esimerkiksi:
* [Equation]\text{Noin} 29 \\%[/Equation]
* [Equation]\frac {(a+x)h}{2}[/Equation]

Lisää apua ja dokumentaatiota LaTeX:n ja KaTeX:n käyttöön löytyy seuraavissa linkeissä:
* [KaTeX:n tukemat funktiot](https://katex.org/docs/supported.html)
* [LaTeX dokumentaatio](https://www.latex-project.org/help/documentation/)