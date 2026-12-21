# Ocena uporabnosti z metodo KLM: Objava oglasa

**Avtor:** Žiga Gračner
**Testni scenarij:** T02 – Objava novega oglasa (`testni-scenariji/scenarij-2-objava-oglasa.md`)

## Predpostavke

- Na začetku je roka na miški.
- Izbira v spustnem seznamu = klik na seznam + klik na možnost.
- Za tipkanje vzamemo povprečno dolžino: naslov ≈ 20 znakov, cena ≈ 2 znaka, opis ≈ 30 znakov.
- Odziv sistema (R) je izmerjen v brskalniku (DevTools → Network → DOMContentLoaded), povprečje več meritev:
  - nalaganje strani »Nov oglas« (objava.html): 409 ms, 65 ms, 73 ms → povprečje ≈ 0,18 s
  - nalaganje strani »Domov« (domov.html): 78 ms, 84 ms → povprečje ≈ 0,08 s

## Tabela

| Korak | Opis | Operatorji | Čas |
|---|---|---|---|
| 1 | Klik na »Objavi oglas« | M P B B R | 2,83 s |
| 2 | Izbira vrste oglasa | M P B B | 2,65 s |
| 3 | Vpis naslova | P B B H M 20K | 8,65 s |
| 4 | Izbira fakultete, smeri in predmeta | H 3×(M P B B P B B) | 12,25 s |
| 5 | Vpis cene | M P B B H 2K | 3,61 s |
| 6 | Izbira stanja | H M P B B P B B | 4,35 s |
| 7 | Vpis opisa | P B B H M 30K | 11,45 s |
| 8 | Klik na »Objavi« | H M P B B R | 3,13 s |

## Skupni predvideni čas

**≈ 48,9 s**

## Komentar

Največ časa vzameta **tipkanje** (naslov in opis, ≈ 20 s) in **izbiranje iz spustnih seznamov** (fakulteta, smer, predmet in stanje, ≈ 16,6 s). Uporabnik mora pri tem večkrat premakniti roko med miško in tipkovnico.

**Predlog izboljšave:** fakulteta in smer naj se samodejno izpolnita iz uporabniškega profila. Tako odpadeta dva spustna seznama in uporabnik prihrani približno 8 s (≈ 41,0 s namesto ≈ 48,9 s).
