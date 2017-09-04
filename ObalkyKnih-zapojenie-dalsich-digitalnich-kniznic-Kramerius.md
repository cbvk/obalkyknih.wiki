# Kramerius
* Modul Kramerius teraz umožňuje zber obálok a TOC digitalizovaných objektov zo všetkých dostupných knižníc, ktoré využívajú systém Kramerius.

* Pre každú z knižníc sú prehľadávané tieto typy záznamov:
  * monograph
  * periodicalitem
  * soundrecording
  * archive
  * graphic
  * sheetmusic
  * manuscript

## Register digitálnych knižníc
* Zdrojom zoznamu všetkých digitálnych knižníc je [Registr Krameriů](http://registr.digitalniknihovna.cz/).
* Skript priebežne aktualizuje zoznam knižníc z registru.

#### Spustenie
* **_perl crawler-kramerius.pl continue_** pre spustenie pre posledný deň
* **_perl crawler-kramerius.pl period 2017-01-01 2017-01-31_** pre spustenie v danom intervali.