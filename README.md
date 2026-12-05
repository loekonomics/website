# loek.fi

LOEK Economicsin yksisivuinen verkkosivusto. Staattinen sivu, joka julkaistaan GitHub Pagesissa.

## Tiedostot

- `index.html`: väliaikainen etusivu ("Sivusto avautuu pian")
- `matti.png`: henkilökuva tausta-osioon (lisää itse repositorion juureen, neliö, vähintään 400 × 400 px)
- `esikatselu-595fgo/index.html`: varsinainen sivusto. Jaa tämä linkki: https://loek.fi/esikatselu-595fgo/
- `fonts/`: EB Garamond ja Jost (SIL Open Font License). Fontit ovat sivuston omia, joten kävijöiden tietoja ei välity Googlelle.
- `favicon.svg`: selainvälilehden kuvake
- `CNAME`: kertoo GitHub Pagesille, että sivu näkyy osoitteessa loek.fi

## Julkaisu

1. Luo GitHubiin uusi julkinen repositorio, esimerkiksi `loek-site`.
2. Valitse "uploading an existing file" ja vedä kaikki tiedostot ja `fonts`-kansio selaimeen. Tallenna (Commit changes).
3. Avaa Settings → Pages. Kohdassa Build and deployment valitse Source: Deploy from a branch, Branch: `main` ja kansio `/ (root)`.
4. Kirjoita Custom domain -kenttään `loek.fi` ja tallenna.
5. Lisää domainin välittäjän DNS-asetuksiin:
   - A-tietueet juuridomainille (`@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - CNAME-tietue: `www` → `KÄYTTÄJÄNIMI.github.io`
6. Kun DNS on päivittynyt, valitse Pagesin asetuksista Enforce HTTPS.
7. Vahvista domain tilin asetuksista: Settings → Pages → Add a domain (Verified domains).

## Esikatselu ja hakukoneet

Molemmilla sivuilla on rivi `<meta name="robots" content="noindex, nofollow">`, joten hakukoneet eivät ota niitä hakutuloksiin.

Kun sivusto julkaistaan virallisesti:
1. Korvaa juuren `index.html` kansion `esikatselu-595fgo` sisällä olevalla `index.html`-tiedostolla.
2. Muuta uudessa juuren tiedostossa polut `../fonts/` muotoon `fonts/` ja `../favicon.svg` muotoon `favicon.svg`.
3. Poista noindex-rivi ja kansio `esikatselu-595fgo`.

## Muokkaaminen

Sivuston tekstit ovat tiedostossa `esikatselu-595fgo/index.html`, ja niitä voi muokata GitHubissa selaimessa (kynäkuvake). Muutos näkyy sivulla noin minuutin kuluttua.

Ennen julkaisua tarkista ainakin:
- sähköpostiosoite (`matti@loek.fi`, molemmissa index.html-tiedostoissa)
- esimerkkiluvut, jos laskelma päivittyy
