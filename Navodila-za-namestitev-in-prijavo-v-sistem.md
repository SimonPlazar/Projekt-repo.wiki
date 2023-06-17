# Navodila za namestitev in prijavo v sistem

Sledite spodnjim korakom, da namestite in testirate sistem za uporabo naše rešitve.

## 1. Kloniranje repozitorija

1. Odprite ukazno vrstico ali terminal.
2. Premaknite se v mapo, kamor želite klonirati repozitorij.
3. Izvedite naslednji ukaz za kloniranje repozitorija:

```bash
git clone <URL-repozitorija>
```

## 2. Namestitev Pythona

1. Preverite, ali je Python že nameščen v vašem sistemu tako, da v ukazni vrstici ali terminalu izvedete naslednji ukaz:

   ```bash
   python --version
   ```

   Če je Python že nameščen, boste videli izpis s trenutno nameščeno različico Pythona. Če Python ni nameščen, nadaljujte na naslednji korak.

2. Za namestitev Pythona obiščite uradno spletno stran Pythona na naslovu [https://www.python.org/downloads/](https://www.python.org/downloads/) in sledite navodilom za prenos in namestitev Pythona za svoj operacijski sistem.

3. Po uspešni namestitvi preverite, ali je Python pravilno nameščen, tako da ponovno izvedete zgornji ukaz.
   Tokrat bi morali dobiti izpis z različico Pythona.

## 3. Preverjanje namestitve orodja Pip

1. Preverite, ali je orodje Pip pravilno nameščeno v vašem Python okolju tako, da v ukazni vrstici ali terminalu izvedete naslednji ukaz:

   ```bash
   pip --version
   ```

   Če je Pip že nameščen, boste videli izpis s trenutno nameščeno različico Pipa. Če Pip ni nameščen, nadaljujte na naslednji korak.

2. Namestite Pip tako, da sledite uradnim navodilom za namestitev, ki jih najdete na spletni strani PyPI na naslovu [https://pip.pypa.io/en/stable/installing/](https://pip.pypa.io/en/stable/installing/).

3. Po uspešni namestitvi preverite, ali je Pip pravilno nameščen, tako da ponovno izvedete zgornji ukaz.
   Tokrat bi morali dobiti izpis z različico Pipa.

## 4. Namestitev Conda okolja

1. Če še nimate nameščenega Conda okolja, sledite uradnim navodilom za namestitev Conde: [https://docs.conda.io/projects/conda/en/latest/user-guide/install/](https://docs.conda.io/projects/conda/en/latest/user-guide/install/).

## 5. Ustvarjanje virtualnega okolja

1. Odprite ukazno vrstico ali terminal.
2. Premaknite se v mapo, kjer je bil kloniran repozitorij.
3. Ustvarite virtualno okolje z naslednjim ukazom:

```bash
conda create --name ime-virtualnega-okolja python=3.8
```

4. Aktivirajte virtualno okolje s sledečim ukazom:

```bash
conda activate ime-virtualnega-okolja
```

## 6. Namestitev zahtev iz datoteke requirements.txt

1. Prepričajte se, da ste v aktiviranem virtualnem okolju.
2. Izvedite naslednji ukaz za namestitev vseh potrebnih odvisnosti:

```bash
pip install -r requirements.txt
```

## 7. Testiranje namestitve WIP

1. Prepričajte se, da ste še vedno v aktiviranem virtualnem okolju.
2. Zaženite preizkusno skripto ali testno datoteko, da preverite, ali so vsa potrebna orodja pravilno nameščena:

```bash
python test.py
```