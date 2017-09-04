# Import e-knih z báze MLP
* Slúži k zberu obálok a odkazov na elektronické dokumenty.
* Pre vyhľadávanie slúži dotaz na OAI PMH v danom rozsahu dní (alebo len dnešný deň).

## Návrh väzieb
* Pre každý nájdený záznam sa vyhľadajú potenciálne väzby.
* Zdroj návrhov je _aleph.nkp.cz:9991_ (databáza _SKC-UTF_) a interná databáza. 
* Skript sa pokúsi vyhľadať podobné záznamy so stotožňujúcimi sa identifikátormi, prípadne titulom + autormi.
* Tieto návrhy budú následne zobrazené na https://obalkyknih.cz/admin_suggestions obálky (pre ich zobrazenie je vyžadované byť prihlásený ako správca)
  * Návrhy je možné buď zavrhnúť, alebo prijať. 
  * Zavrhnuté sa návrhy už viac zobrazovať nebudú. 
  * Prijaté návrhy sa akceptujú a naviažu sa na daný záznam.
## Odkazy na e-knihy
* Skript pri zberu obálok ukladá aj odkazy na e-knihy.
* Ukladajú sa informácie o obálke, typu dokumentu (pdf, epub, ...) a odkaz.
* Príklad odkazu: https://web2.mlp.cz/koweb/00/04/33/25/19/rokle_sere_smrti_iii.pdf

#### Spustenie
* **_perl crawler-ebook today_** pre spustenie pre daný deň
* **_perl crawler-ebook period 2017-01-01 2017-01-31_** pre spustenie v danom intervali.