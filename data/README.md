# PYHÄ 100 · JSON-päivitysohje

Lasse päivittää tiedostoa [lasse.json](lasse.json) ja Tommi tiedostoa [tommi.json](tommi.json). Kun päivitetty JSON tallennetaan GitHubissa `main`-haaraan, [dashboard](https://lasseraty.github.io/Pyha100/) latautuu uusilla tiedoilla GitHub Pagesin julkaisun jälkeen.

## Kopioi tämä pyyntö GPT:lle

> Päivitä liitteenä oleva oman urheilijani JSON-tiedosto antamillani harjoitus- ja Oura-tiedoilla. Käytä pohjana uusinta GitHubissa olevaa tiedostoa. Säilytä aiemmat kirjaukset, lisää vain uudet harjoitukset ja tee vain antamani korjaukset. Vältä tuplia vertaamalla ensin Strava-tunnistetta ja sen puuttuessa päivää, lajia, nimeä ja kestoa. Käytä alla olevaa kenttäkuvausta. Jos tiedostossa on `"exampleData": true`, korvaa esimerkkikirjaukset oikeilla tiedoilla ja poista merkintä. Säilytä `previousSeason` ennallaan, ellei mukana ole erillisiä Garmin-tietoja talvelta 2025–2026. Älä keksi puuttuvia arvoja. Palauta koko JSON samalla tiedostonimellä.

## Kentät

- `asOf` on nykykauden viimeinen tarkistettu päivä muodossa `YYYY-MM-DD`. Nykykausi on 29.11.2026–7.3.2027. Käytä `null`, jos nykykauden tietoja ei ole vielä tarkistettu.
- `activities` sisältää yhden kirjauksen per harjoitus. Pakollisia kenttiä ovat `date`, `sport`, `name` ja `seconds` (kesto kokonaisina sekunteina). Valinnaisia ovat `km`, `kcal` ja numeerinen Strava-tunniste `id`. Lajikoodit ovat `ski`, `roller_ski` (rullahiihto, 🛼), `bike`, `run`, `gym`, `walk`, `tennis` ja `padel`. Uudelle lajille voi antaa oman koodin, joka näkyy kalenterissa ❔-kuvakkeena. Vain `ski` (lumella hiihdetty hiihto) kerryttää hiihtokilometrejä. Rullahiihto merkitään aina `roller_ski`-lajiksi; sen kesto lasketaan harjoitusaikaan mutta kilometrit eivät kerrytä hiihtotavoitetta.
- `resilience` sisältää Oura-resilienssin päivittäin. Päivämäärät ovat avaimia. Arvot ovat `Limited`, `Adequate`, `Solid`, `Strong` tai `Exceptional`.
- `ouraWeeks` sisältää viikoittaiset `cardio`- ja `vo2`-arvot. Viikkoavain on ISO-vuosi ja viikko ilman etunollaa, esimerkiksi `2027-1`. Jätä puuttuva mittaus pois tai anna sille arvo `null`.
- `previousSeason` sisältää 2026-vertailukäyrän. Anna `skiing`-listassa Garminista oikeat maastohiihdot ajalta 29.11.2025–5.3.2026 muodossa `{"date":"YYYY-MM-DD","km":0}`. Anna `through`-kentässä viimeinen päivä, johon asti vertailukauden tiedot on tarkistettu. Kun historia puuttuu, käytä `{"through":null,"skiing":[]}`.
- `beerDates` on lista päivämääristä. `readinessExample` on esimerkkiluku tai `null`. Säilytä ne ennallaan, ellei päivityksessä pyydetä muuttamaan niitä.

JSON-tiedostot ovat julkisia. Lisää vain tiedot, jotka haluat jakaa. Tallenna kilometrit ja mittaukset numeroina desimaalipisteellä. Dashboard laskee viikko- ja kausisummat itse.
