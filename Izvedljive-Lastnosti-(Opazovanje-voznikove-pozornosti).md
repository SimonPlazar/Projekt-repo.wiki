# Dokumentacija izvedenih lastnosti (Feature Documentation)

V tej sekciji dokumentacije bomo podrobneje opisali implementacijo ključnih lastnosti naše rešitve. Vsaka lastnost ali podopravilo je opisano s kratko opredelitvijo namena implementacije in načina uporabe. Spodaj so opisane naslednje funkcionalnosti:

## Komunikacija strežnikov medseboj

- Namena implementacije: Omogočiti aplikaciji komuniciranje med deležniki sistema, kar omogoča njihovo hkratno delovanje, ter učinkovitost celothenga sistema
- Način implementacije:
  - S pomočjo Redis podatkovne baze, shranimo zajeto sliko
  - S pomočjo Kafke, sporočimo deležnikom, da je bilo shranjena nova slika, ki jo nato preberejo in uporabijo v svoje namene
  - S pomočjo Kafke, se nato deli rezultate od zaznave s strežnikom za sprejemanje odločitev

## Detekcija karakteristik

- Namena implementacije: Omogočiti aplikaciji, da zaznava karakteristike, ki sistemu pomagajo, sprejemati odločitve
- Način implementacije:
  - S pomočjo Pytorcha naložimo modela YOLO, eden za zaznavo zaprih oči, drugi za zaznavo utrujenosti
  - Modeloma posredujemo trenutno sliko
  - Rezultata shranimo in jih delimo

## Uporabljanje rezultatov detekcije 

- Namena implementacije: Omogoča uporabniku prejemanje opozorilnih zvokov.
- Način implementacije:
  - Preko kafke, sprejemamo rezultate detekcij
  - Za vsako zaporedno isto detekcijo modela štejemo ponovitve in če se nezaželena detekcija ponovi 4 krat, se sproži klic funkcije, ki začne predvajat opozorilni zvok
  - Funkcija, ki to sproži ustvari novo nit
  - Ta nova nit pa se konča, kadar ta deležnik sprejme 4 krat isto detekcijo modela, ki je zaželena, to so odprte oči in ne utrujenost. Ko se nit konča se konča tudi opozorilni zvok.
