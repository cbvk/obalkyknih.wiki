* Slúži k zberu obálok a odkazov na elektronické dokumenty.
* Pre vyhľadávanie slúži dotaz na OAI PMH v danom rozsahu dní (alebo len dnešný deň).

## Návrh väzieb
* Pre každý nájdený záznam sa vyhľadajú potenciálne väzby.
* Zdroj návrhov je _aleph.nkp.cz:9991_ (databáza _SKC-UTF_) a interná databáza. 
* Skript sa pokúsi vyhľadať podobné záznamy so stotožňujúcimi sa identifikátormi, prípadne titulom + autormi.
* Tieto návrhy budú následne zobrazené na https://obalkyknih.cz/admin_suggestions (pre ich zobrazenie je vyžadované byť prihlásený ako správca)
  * Návrhy je možné buď zavrhnúť, alebo prijať. 
  * Zavrhnuté návrhy sa už viac zobrazovať nebudú. 
  * Prijaté návrhy sa akceptujú a previažu sa s daným titulom.
* [Dokumentácia k návrhu väzieb](https://github.com/cbvk/obalkyknih/wiki/ObalkyKnih-web-pre-vytv%C3%A1ranie-vazieb-medzi-titulmi)
## Odkazy na e-knihy
* Skript pri zberu obálok ukladá aj odkazy na e-knihy.
* Bola vytvorená nová tabulka **_product_params_**, ktorá má nasledovné entity: 
  * id - id väzby
  * book - id knihy
  * product - id produktu
  * ean13 - identifikátor EAN13
  * nbn - identifikátor NBN
  * oclc - identifikátor OCLC
  * other_param_type - typ odkazu na e-book(atribut _id_ v tabulke **_product_params_type_**) 
  * other_param_value - url e-booku
* Príklad odkazu: https://web2.mlp.cz/koweb/00/04/33/25/19/rokle_sere_smrti_iii.pdf

* Tabulka **_product_params_type_**
  * id - id formátu
  * type - formát(pdf, epub, ...)
  * description - popis formátu
  * flag_ebook -  typ formátu (1 = odkaz na ebook)

## Spustenie
* **_perl crawler-ebook.pl today_** pre spustenie pre daný deň
* **_perl crawler-ebook.pl period 2017-01-01 2017-01-31_** pre spustenie v danom intervali.