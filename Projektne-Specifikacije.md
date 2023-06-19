# 1. Povzetek projektnih specifikacij

Namen študentskega projekta je bil seznanit se z orodji, ki omogočajo lažjo vodenje skupinskega dela ter razviti sistem, ki omogoča voznikom in drugim udeležencem v prometu večjo varnost. Sistem je namenjen vsem voznikom in deluje, kot zaščita pred nevarnostjo, ki lahko doleti vsako osebo izmed nas v trenutko nepozornosti zaradi utrujenosti.

# 2. Opis rešitve

Z umetno inteligenco in računalniškim vidom, omogočimo vozniku realno-časovni sistem, ki voznika opozarja z glasnimi zvoki, kadar model zazna, da ima voznik predolgo časa zaprte uči in ali je voznikova glava v položaju, ki osebo opredeli, kot utrujeno. Naš sistem uporablja kamero, nameščeno v kabini avtomobila, ki je usmerjena proti vozniku.

Glavne komponente našega sistema vključujejo:

1. Zajem slike iz kamere v kabini avtomobila.
2. Klasificiranje voznikovih očeh kot odpre ali zaprte, klasificiranje obraza kot ne utrujenega ali utrujenga.
3. Sprejemanje odločitev na podlagi prepoznanih klasifikacijah.

# 3. Funkcionalne zahteve

## 3.1 Glavne funkcionalnosti

1. Zajem slike:
   - Sistem mora biti sposoben zajeti sliko iz kamere v realnem času.

2. Klasifikacija:
   - Sistem mora prepoznati omenjene karekteristike voznika.
   - Prepoznavanje naj poteka z visoko natančnostjo in hitrostjo.

3. Sprejemanje odločitev za varnost voznika:
   - Na podlagi prepoznanih klasifikacij mora sistem opozoriti voznika.

## 3.2 Sistemski zahtevi

1. Hardverski zahtevi:
   - Kamero je treba namestiti v kabino avtomobila in jo povezati s sistemom.
   - Računalniški sistem mora imeti zadostno procesorsko moč in pomnilnik za obdelavo slik v realnem času ter omogoča predvajanje zvoka, za opozorila.

2. Programska oprema:
   - Sistem zasnovan v tem repozitoriju.
