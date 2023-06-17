# Navodila za namestitev in prijavo v sistem

Sledite spodnjim korakom, da namestite in se prijavite v sistem za uporabo naše rešitve.

## 1. Kloniranje repozitorija

1. Odprite ukazno vrstico ali terminal.
2. Premaknite se v mapo, kamor želite klonirati repozitorij.
3. Izvedite naslednji ukaz za kloniranje repozitorija:

```bash
git clone <URL-repozitorija>
```

## 2. Namestitev Conda okolja

1. Če še nimate nameščenega Conda okolja, sledite uradnim navodilom za namestitev Conde: [https://docs.conda.io/projects/conda/en/latest/user-guide/install/](https://docs.conda.io/projects/conda/en/latest/user-guide/install/).

## 3. Ustvarjanje virtualnega okolja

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

## 4. Namestitev zahtev iz datoteke requirements.txt

1. Prepričajte se, da ste v aktiviranem virtualnem okolju.
2. Izvedite naslednji ukaz za namestitev vseh potrebnih odvisnosti:

```bash
pip install -r requirements.txt
```

## 5. Testiranje namestitve

1. Prepričajte se, da ste še vedno v aktiviranem virtualnem okolju.
2. Zaženite preizkusno skripto ali testno datoteko, da preverite, ali so vsa potrebna orodja pravilno nameščena:

```bash
python test.py
```

## 6. Prijavite se v sistem

1. Odprite glavno datoteko sistema.
2. Izberite možnost "Prijava" ali "Sign In".
3. Vnesite svoje uporabniško ime in geslo ter kliknite "Prijava" ali "Sign In".

Po uspešni prijavi boste imeli dostop do sistema in boste lahko začeli uporabljati našo rešitev.

Prosimo, upoštevajte, da so navedeni koraki splošna navodila in se lahko razlikujejo glede na specifično okolje in konfiguracijo. V primeru težav se obrnite na našo podporo za dodatno pomoč.