# CampusShare

## Opis projekta

CampusShare je spletna aplikacija za študente slovenskih fakultet. Študenti si na njej izmenjujejo študijske zapiske ter prodajajo ali izposojajo študijske pripomočke (učbenike, kalkulatorje, laboratorijsko opremo).

Spletna stran je objavljena na: https://zigecxd.github.io/CapusShare/

## Namestitev in zagon

Projekt je narejen v HTML in CSS, zato ne potrebuje nobene namestitve.

1. Kloniraj repozitorij:
   ```bash
   git clone https://github.com/zigecXD/CapusShare.git
   ```
2. Odpri mapo `CapusShare`.
3. Z dvoklikom odpri datoteko `index.html` v brskalniku (npr. Google Chrome).

Lahko pa stran odpreš kar na povezavi zgoraj (GitHub Pages).

## Glavne funkcionalnosti

| Stran | Datoteka | Opis |
|---|---|---|
| Prijava | `index.html` | Prijava s študentskim e-naslovom ali brskanje brez prijave |
| Domov | `domov.html` | Seznam oglasov, iskanje in filtri (fakulteta, smer, predmet, cena) |
| Oglas | `oglas.html` | Podrobnosti oglasa in zahtevek za izposojo z datumi |
| Nov oglas | `objava.html` | Obrazec za objavo oglasa (prodaja, izposoja, zapiski) |
| Profil | `profil.html` | Podatki uporabnika in njegovi oglasi |

Celoten seznam načrtovanih funkcionalnosti je v datoteki [FUNKCIONALNOSTI.md](FUNKCIONALNOSTI.md).

## Znane pomanjkljivosti

- Stran je samo prototip (HTML in CSS), nima zalednega dela (backend) in baze podatkov.
- Prijava ne preverja e-naslova in gesla.
- Objavljen oglas se ne shrani in se ne prikaže na domači strani.
- Iskanje in filtri še ne delujejo.
- Klepet, ocene, obvestila in administracija še niso narejeni.

## Testiranje

- Testni scenariji: [testni-scenariji](testni-scenariji/)
- Ocene uporabnosti z metodo KLM: [klm](klm/)

## Dokumentacija

- [Dokumentacija](Dokumentacija/) (LaTeX in PDF)
- [Wireframe](WireFRAME/)

## Člani skupine

| Ime | GitHub | Vloga |
|---|---|---|
| Žiga Gračner | [@zigecXD](https://github.com/zigecXD) | vodja |
| Alex Stropnik | [@malijoza](https://github.com/malijoza) | član |
