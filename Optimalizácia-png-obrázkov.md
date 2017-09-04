# Optimalizácia png obrázkov
* Slúži k zmenšeniu veľkosti obrázkov bez straty kvality.
* Pre optimalizáciu sa používa [ZopfliPNG](https://github.com/google/zopfli) algoritmus.
* Informácie o kvalite kompresie sa po ukončení behu skriptu ukladajú do _/opt/obalky/data/fileblob_compressor_log.csv_.

## Optimalizácia obrázkov uložených v DB
* Automatizovaný skript - postupne optimalizuje všetky obrázky vo formáte **png**, ktoré sú uložené v databázi.
* Skript si pamätá, kde naposledy skončil. Pri ďaľšom spustení skript pokračuje v optimalizovaní.
* Výsledná veľkosť obrázku je v priemere menšia o 15% (v rozmedzí 7% až 25%).

#### Spustenie
* **_perl image_compressor.pl_**

## Optimalizácia náhľadov
* Automatizovaný skript - postupne vytvára a optimalizuje náhľady obrázkov.
* Skript si pamätá, kde naposledy skončil. Pri ďaľšom spustení skript pokračuje vo vytváraní a optimalizovaní náhľadov.
* Skript konvertuje obrázky do formátu **png**.
* Konvertovaný obrázok obsahuje veľa metadát, ktoré [ZopfliPNG](https://github.com/google/zopfli) dokáže odstrániť. Pri optimalizovaní náhľadov môže dojsť ku zmenšeniu až o **40%**, preto sa odporúča skript spustiť s parametrom **_-o_**.
* Rozlíšenie väčších obrázkov upraví na šírku 510px a výšku zmení tak, aby sa zachovali pomery strán

#### Spustenie
* [Odporúčané] **_perl image_resizer.pl -o_**, pričom **_-o_** parameter značí, že prebehne optimalizácia náhľadu.
* **_perl image_resizer.pl_** pre vytvorenie náhľadu **bez** ich optimalizácie.
