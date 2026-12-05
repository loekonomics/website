# loek.fi

LOEK Economicsin yksisivuinen verkkosivusto. Staattinen sivu, joka julkaistaan GitHub Pagesissa.

## Tiedostot

- `index.html`: koko sivu, tyylit ja pieni skripti samassa tiedostossa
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

## Muokkaaminen

Tekstit ovat suoraan `index.html`-tiedostossa, ja niitä voi muokata GitHubissa selaimessa (kynäkuvake). Muutos näkyy sivulla noin minuutin kuluttua.

Ennen julkaisua tarkista ainakin:
- sähköpostiosoite (`info@loek.fi`, kaksi kohtaa)
- esimerkkiluvut, jos laskelma päivittyy
