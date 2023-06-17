# Dokumentacija izvedenih lastnosti (Feature Documentation)

V tej sekciji dokumentacije bomo podrobneje opisali implementacijo ključnih lastnosti naše rešitve. Vsaka lastnost ali podopravilo je opisano s kratko opredelitvijo namena implementacije in načina uporabe. Spodaj so opisane naslednje funkcionalnosti:

## Predprocesiranje slike

- Namena implementacije: Omogočiti uporabniku, da vnese sliko, na kateri aplikacija označi pešce, in shrani rezultat v novo sliko.
- Način implementacije:
  - Uporabnik kliče aplikacijo s podano sliko.
  - Aplikacija izvede detekcijo pešcev na sliki in označi jih z ustrezno označbo (bounding box).
  - Rezultat, ki vključuje označene pešce, je shranjen v novo sliko.
  - Uporabnik lahko pregleda izhodno sliko, ki prikazuje označene pešce.

## Postprocesiranje posnetka

- Namena implementacije: Omogočiti uporabniku, da vnese posnetek, na katerem aplikacija označi pešce, in shrani rezultat v nov posnetek. Pri tem je pomembno ohraniti izvorno ločljivost, hitrost in dolžino posnetka.
- Način implementacije:
  - Uporabnik kliče aplikacijo s podanim posnetkom.
  - Aplikacija izvede detekcijo pešcev na posnetku in označi jih z ustrezno označbo (bounding box).
  - Rezultat, ki vključuje označene pešce, je shranjen v novem posnetku.
  - Pri postprocesiranju posnetka je pomembno ohraniti izvorno ločljivost, hitrost in dolžino posnetka, da se ne izgubi kakovost ali informacije.

## Detekcija na podatkovnem toku (Real-time detekcija)

- Namena implementacije: Omogočiti aplikaciji, da izvaja detekcijo pešcev v realnem času na toku podatkov, bodisi neposredno iz shranjenega posnetka bodisi iz kamere.
- Način implementacije:
  - Aplikacija prejema neprekinjen tok podatkov, ki vključuje posamezne sličice (okvire) iz shranjenega posnetka ali iz kamere.
  - V vsakem trenutku se uporablja trenutna sličica za izvedbo detekcije pešcev v realnem času.
  - Aplikacija označuje pešce z ustrezno označbo (bounding box) na toku podatkov.
  - Rezultat detekcije se prikazuje v realnem času, kar omogoča uporabniku spremljan