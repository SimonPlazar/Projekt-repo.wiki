# Ključni primeri uporabe

V tem delu bomo predstavili najpogostejše načine uporabe naše rešitve. Navodila bodo v obliki tutorialov, ki opisujejo postopek uporabe rešitve. Spodaj so opisani posamezni primeri uporabe, ki izhajajo iz namena projekta.

## Primer uporabe 1: Uporaba predvajalnika

1. Uporabnik želi predvajati video posnetek ali pretakanje v realnem času in izvesti različne filtre ali detekcijo pešcev.

2. Koraki izvedbe:
   - Odprite terminal ali ukazni poziv in aktivirajte okolje.
   - Postavite se v projektni direktorij.
   - Zaženite predvajalnik s pomočjo naslednjega ukaza:
     ```bash
     python predvajalnik.py [zastavice]
     ```
   - Možne zastavice:
     - `-h`: Izpiše pomoč in primer uporabe.
     - `-i` ali `-input`: Določi ime vhodnega posnetka, ki mora biti shranjen v direktoriju `Data`.
     - `-c`: Vhod bo kamera (device 0).
     - `-o` ali `-output`: Določi ločljivost izhodnega posnetka/pretakanja v formatu `[width]x[height]`.

3. Rezultat:
   - Aplikacija bo odprla okno, na katerem bo prikazan posnetek.
   - Uporabnik lahko izvede različne filtre ali detekcijo pešcev.
   - Prepoznani pešci bodo označeni na posnetku s pravokotniki, ki bodo obarvani glede na razdaljo od kamere.

## Primer uporabe 2: Detektiranje datotek v direktoriju

1. Uporabnik želi izvesti detekcijo pešcev na vseh video posnetkih v določenem direktoriju.

2. Koraki izvedbe:
   - Odprite terminal ali ukazni poziv in aktivirajte okolje.
   - Postavite se v projektni direktorij.
   - Zaženite skripto za procesiranje datotek s pomočjo naslednjega ukaza:
     ```bash
     python ProcessFiles.py -d [ime_direktorija]
     ```
   - Možne zastavice:
     - `-d`: Določi pot do pod-direktorija, v katerem bodo procesirani posnetki in izvedena detekcija.

3. Rezultat:
   - Program bo prebral vsak posnetek v določenem direktoriju in označil pešce, ki se pojavijo.
   - Prepoznani pešci bodo označeni na posnetku s pravokotniki, ki bodo obarvani glede na razdaljo od kamere.
   - Procesirani posnetki se shranijo v direktorij "Output", kjer jih lahko uporabnik pregleda.

Opomba: Ta primer aplikacije ne predvaja posnetka v realnem času, temveč izvaja detekcijo na vseh datotekah v podanem pod-direktoriju Data.

## Primer uporabe 3: Detektiranje slike v direktoriju

Kaj uporabnik želi narediti:
Uporabnik želi izvesti detekcijo pešcev na sliki v določenem direktoriju.

Koraki izvedbe:
1. Odprite terminal ali ukazni poziv in aktivirajte okolje.
2. Postavite se v projektni direktorij.
3. Zaženite skripto za procesiranje datotek s pomočjo naslednjega ukaza:
   ```
   python ProcessFiles.py -i [pot_do_slike]
   ```
   Možne zastavice:
   - `-i` ali `-input`: Določi pot do slike v direktoriju `Data`.

Rezultat:
- Program bo prebral sliko na podani poti in izvedel detekcijo pešcev na njej.
- Prepoznani pešci bodo označeni na sliki s pravokotniki, ki bodo obarvani glede na razdaljo od kamere.
- Obdelana slika bo shranjena v direktorij "Output", kjer jo lahko uporabnik pregleda.

Opomba: Ta primer aplikacije ne predvaja prikaže slike, temveč izvaja detekcijo na posameznih slikah v podanem pod-direktoriju Data.