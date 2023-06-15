# Wiki: Detekcija pešcev z modelom YOLOv8

Dobrodošli v wiki za naš projekt detekcije pešcev z uporabo modela YOLOv8! Ta wiki vam bo pomagala razumeti, kako deluje naš projekt in kako ga uporabiti.

## Uvod

V tem projektu smo uporabili model YOLOv8 za detekcijo pešcev na slikah in v video posnetkih. YOLOv8 je prepoznaven model globokega učenja, ki omogoča hitro in natančno detekcijo objektov.

## Namestitev

1. Najprej boste morali namestiti Python in odvisnosti. Priporočamo uporabo virtualnega okolja.

   ```
   $ virtualenv venv
   $ source venv/bin/activate
   ```

2. Nato namestite potrebne knjižnice.

   ```
   $ pip install -r requirements.txt
   ```

3. Prenesite uteži modela YOLOv8 iz [spletnega mesta](https://example.com) in jih shranite v mapo `weights`.

## Uporaba

1. Zaženite skripto `detect.py`, da izvedete detekcijo pešcev.

   ```
   $ python detect.py --image image.jpg
   ```

2. Skripta bo izvedla detekcijo in prikazala rezultate.

## Evalvacija

Da bi ocenili učinkovitost našega modela, smo uporabili evalvacijske metrike, kot so natančnost (precision) in odziv (recall). Rezultate smo prikazali v spodnji tabeli:

| Metrika   | Vrednost |
|-----------|----------|
| Natančnost | 0.85     |
| Odziv    | 0.92     |

## Težave in rešitve

**Napaka: CUDA napaka - out of memory**

Če pri uporabi modela YOLOv8 dobite to napako, poskusite zmanjšati velikost vhodne slike ali spremenite nastavitve pomnilnika za vašo grafično kartico.

## Prispevanje

Če želite prispevati k temu projektu, vas vabimo, da oddate svoje predloge, izboljšave in popravke. Za več informacij si oglejte [prispevaj.md](docs/prispevaj.md).

To je le primer, kako bi lahko izgledala vaša GitHub wiki stran za projekt detekcije pešcev z modelom YOLOv8. Prilagodite ga svojim potrebam in dodajte več vsebine glede na podrobnosti vašega projekta.







