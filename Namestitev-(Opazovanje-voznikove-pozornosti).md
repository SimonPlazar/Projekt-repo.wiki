# Navodila za namestitev in prijavo v sistem

## 1. Ponovimo vse korake iz Namestitve (Prepoznava Peščev)


## 2. Namestitev Docker okolja in zagon strežnikov

1. Naložimo programsko opremo Docker iz https://www.docker.com/ in ga poženemo
2. Se pomaknemo z našo ukazno vrstico, ki ima aktivirano okolje v naš direktori driver_attention_monitoring
   ```bash
   cd driver_attention_monitoring
   ```
3. Pomaknemo v direktorij start-up
   ```bash
   cd start-up
   ```
4. Zaženemo strežnike
   ```bash
   docker-compose up -d
   ```
## 3. Zaženemo program za predvajanje ali zajemanje videja v živo
1. Odpremo ponovno ukazno vrstico
2. Aktiviramo okolje
3. Naredimo ponovni premik v direktorij start-up
4. Zaženemo program SISvideo.py
   ```bash
   python SISvideo.py
   ```
5. Na grafičnemu vmesniku izberemo video, ki se bo predvajal ali pa izpustimo ta del za opcijo, da program zajema video v živo
6. Kliknemo gumb Start in se začne video.

## 4. Zaženemo strežnik za sprejemanje odločitev, s klikom na gumb Logika server
## 5. Zaženemo program za zaznavanje karakteristik
   ```bash
   python con_pro_detect.py
   ```

