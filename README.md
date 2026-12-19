# Kotikeskus

Kodin kotityöt, ruokalista, kaapit ja ostoslista samassa paikassa. Sovellus on tehty Samsung Galaxy Tab A8 -tabletille, mutta toimii millä tahansa selaimella.

## Kokeile tietokoneella

Avaa `index.html` selaimessa (Chrome tai Edge) kaksoisnapsauttamalla. Tiedot tallentuvat sen selaimen muistiin.
Tabletin kokoista näkymää voi kokeilla kehittäjätyökaluilla: F12 → laitekuvake → mitat 1280 × 800 (vaaka) tai 800 × 1280 (pysty).

## Julkaisu GitHub Pagesiin

1. Luo GitHubissa uusi repository, esim. `kotikeskus` (Public).
2. Valitse **Add file → Upload files** ja vedä sinne kaikki paketin tiedostot **sekä `fonts`-kansio** (raahaa kansio sellaisenaan, niin GitHub säilyttää rakenteen):
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`, `fonts/`.
3. Valitse **Settings → Pages** ja aseta *Source*: **Deploy from a branch**, *Branch*: `main` / `(root)`. Tallenna.
4. Noin minuutin kuluttua sovellus on osoitteessa `https://<käyttäjänimi>.github.io/kotikeskus/`.

Osoite on julkinen, mutta teidän tietonne eivät ole GitHubissa. Ne ovat vain tabletin muistissa, joten muut näkevät vain tyhjän sovelluksen.

## Asennus tabletille

1. Avaa osoite tabletin **Chromessa**.
2. Valitse valikko **⋮ → Lisää aloitusnäyttöön / Asenna sovellus**.
3. Kotikeskus aukeaa nyt omana sovelluksenaan koko näytölle ja toimii myös ilman nettiä.

## Tietojen siirto tietokoneelta tabletille

Jos olet muokannut kotitöitä, reseptejä tai kaappeja tietokoneella:
1. Tietokoneella: **Asetukset → Tallenna varmuuskopio** (syntyy `.json`-tiedosto).
2. Siirrä tiedosto tabletille, esim. sähköpostilla, Google Driven kautta tai USB:llä.
3. Tabletilla: **Asetukset → Palauta tiedostosta** ja valitse tiedosto.

Ota varmuuskopio tabletilta silloin tällöin. Jos Chromen tiedot tyhjennetään, sovelluksen tiedot katoavat niiden mukana.

## Kirjasin

Sovellus käyttää Schibsted Grotesk -kirjasinta (SIL Open Font License, ks. `fonts/OFL.txt`). Kirjasin on paketissa mukana, joten se toimii myös ilman nettiä.

## Päivittäminen

Kun korvaat `index.html`:n GitHubissa uudella versiolla, tabletti hakee sen automaattisesti seuraavalla avauskerralla (kun netti on päällä). Tiedot säilyvät.
Jos muutat `sw.js`-tiedostoa, vaihda sen alussa oleva `CACHE`-nimi (esim. `kotikeskus-v2`).

## Toiminnot lyhyesti

- **Kalenteri:** neuvolat, lääkäriajat, autohuollot ja muut menot. Jokaisella tapahtumalla on päivä, kellonaika ja lisätieto. Tapahtuma näkyy Koti-näkymässä *Tulossa*-kortissa ja korostetaan valitun ajan ennen (esim. 3 päivää). Puhelimeen ei tule ilmoituksia.
- **Koti:** tämän päivän ruoka ja tulevat päivät, erääntyneet kotityöt, ostoslista ja kaapeista loppuneet tuotteet.
- **Kotityöt:** kuittaus yhdellä napautuksella. Seuraava kerta lasketaan viimeisestä tekemisestä. Kynä-napista voi muokata nimeä, tiheyttä ja viimeksi tehtyä päivää.
- **Ruokalista:** juokseva jono. Jokaisella ruoalla on *kerrat*, eli monenako päivänä sitä syödään. Kalenteri näyttää, mitä minäkin päivänä syödään. Jono etenee automaattisesti päivä kerrallaan.
  - *Ainekset ostoslistalle* kerää jonossa olevien ruokien ainekset. Se, mitä kaapeissa jo on, on valmiiksi ruksittu pois.
  - *Täytä 7 päivää* arpoo ruokia jonoon. *Tänään jotain muuta* siirtää jonoa päivällä eteenpäin.
- **Kaapit:** ruksi tarkoittaa, että tuote on kaapissa. Kun ruksin poistaa tai määrä menee nollaan, tuote siirtyy ostoslistalle. Määrällä seurattaville tuotteille (maito, jogurtti…) voi asettaa *vähissä*-rajan.
- **Ostoslista:** tuotteet on ryhmitelty kaupan osastoittain. Kun ostettu tuote ruksitaan, kaapin määrä kasvaa automaattisesti.
- **Mitä voin tehdä nyt?** (Koti, Ruokalista ja Kaapit): vertaa omia reseptejäsi kaappien sisältöön ja näyttää ensin ruoat, joiden kaikki ainekset löytyvät. *Tarkista* tarkoittaa ainesta, jota ei seurata Kaapit-näkymässä. Kun lisäät sen kaappeihin, vertailu tarkentuu.
- **Reseptit:** omat ruoat, niiden ainekset ja ohjeet. Aineksiin merkitään, mitä yksi valmistuskerta vaatii, ja ohjeeseen kirjoitetaan yksi vaihe per rivi. Kun napautat *Ohje*, avautuu kokkausnäkymä, jossa tehdyt vaiheet ja käytetyt ainekset voi ruksia.
- **Pidä näyttö päällä** (Asetukset): kun Kotikeskus on auki, näyttö pysyy päällä valitun ajan viimeisestä kosketuksesta, jonka jälkeen tabletin oma aikakatkaisu sammuttaa sen. Toimii, kun sovellus avataan GitHub Pagesista (https).
- **Kumoa:** jokaisen muutoksen jälkeen näkyy hetken *Kumoa*-painike.
