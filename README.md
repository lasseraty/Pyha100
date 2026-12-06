# PYHÄ 100 kahdelle

## Julkaisu GitHub Pagesiin

Lisää koko `v2`-kansio GitHubin `main`-haaran juureen niin, että tiedostopolut ovat `v2/index.html`, `v2/data/lasse.json` ja `v2/data/tommi.json`. Nykyisillä Pages-asetuksilla uusi versio aukeaa osoitteessa [lasseraty.github.io/Pyha100/v2/](https://lasseraty.github.io/Pyha100/v2/) julkaisun valmistuttua.

Pages-sivu ja sen JSON-tiedostot ovat julkisia. Julkaiskaa vain tiedot, jotka kumpikin haluaa jakaa. Strava-tunnisteen saa jättää pois, jolloin lajikuvakkeessa ei ole linkkiä. Harjoitusten nimet, päivät, kilometrit, kalorit ja Oura-luvut näkyvät julkaistun tiedoston sisällössä. Yksityiseen jakoon tarvitaan kirjautumisen takana toimiva julkaisu.

## Päivitys omalla GPT:llä

Tommi avaa GitHubista `v2/data/tommi.json`-tiedoston ja antaa sen sekä uudet harjoitus- ja Oura-tiedot GPT:lle. Valmis JSON tallennetaan takaisin samaan tiedostoon. Julkisessa repossa hän voi ehdottaa päivitystä pull requestilla omalta GitHub-tililtään. Jos haluat antaa hänelle kirjoitusoikeuden koko repoon, kutsu hänet GitHubin Collaborators-asetuksista. Pages päivittyy, kun muutos on `main`-haarassa. Lasse päivittää vastaavasti `v2/data/lasse.json`-tiedostoa.

GPT:lle voi antaa tämän pyynnön.

> Päivitä liitteenä oleva oman urheilijani JSON-tiedosto antamillani harjoituksilla ja Oura-arvoilla. Noudata alla olevaa kenttäkuvausta. Jos tiedoston exampleData on true, korvaa kaikki esimerkkikirjaukset antamillani oikeilla tiedoilla ja poista exampleData. Muuten säilytä aiemmat kirjaukset ja muuta niitä vain, jos annan korjauksen. Tunnista samat Strava-harjoitukset id:n perusteella, kun se on tiedossa. Päivitä asOf viimeiseen päivään, johon asti aineisto on tarkistettu, ja käytä vain antamiani arvoja. Palauta koko päivitetty JSON-tiedosto samalla nimellä.

## Kentät

- `asOf` on viimeinen tarkistettu päivä muodossa `YYYY-MM-DD`. Käytä `null`, kun tietoja ei vielä ole. Harjoitusten ja Oura-arvojen tulee olla kaudelta 29.11.2026–7.3.2027 ja korkeintaan tähän päivään asti.
- `activities` sisältää harjoitukset. Kentät `date`, `sport`, `name` ja `seconds` ovat pakollisia. Omat kuvakkeet ovat lajeilla `ski`, `bike`, `run`, `gym`, `walk`, `tennis` ja `padel`. Uudelle lajille voi antaa oman lajikoodin. Se näkyy ❔-kuvakkeena ja lasketaan mukaan harjoituskestoon. Kentät `km`, `kcal` ja Stravan numeerinen `id` voi jättää pois tai merkitä arvolla `null`.
- `resilience` sisältää päiväkohtaiset tasot. Käytä arvoja `Limited`, `Adequate`, `Solid`, `Strong` tai `Exceptional`. Jätä puuttuva päivä pois.
- `ouraWeeks` sisältää viikkokohtaiset mittaukset. Esimerkiksi `"2026-49": {"cardio":296,"vo2":38}`. Käytä ISO-viikon vuotta ja numeroa ilman etunollaa. Puuttuvan arvon voi jättää pois tai merkitä arvolla `null`.
- `beerDates` on lista päivämääristä. `readinessExample` on esimerkkiluku tai `null`.
- `exampleData: true` merkitsee koko tiedoston sisällön kuvitteelliseksi esimerkkiaineistoksi.

Julkaistu sivu lataa aina `data`-kansion JSON-tiedostot automaattisesti. Julkaisupäivitykseen riittää oman JSON-tiedoston muutos.

Suoraan levyltä avattu `index.html` näyttää tiedostoon upotetun esikatseluversion. Paikallisen esikatselun voi päivittää `v2`-kansiossa komennolla `node refresh-preview.mjs`, jos JSON-tiedostoja on muokattu. GitHub Pages ei tarvitse tätä komentoa.
