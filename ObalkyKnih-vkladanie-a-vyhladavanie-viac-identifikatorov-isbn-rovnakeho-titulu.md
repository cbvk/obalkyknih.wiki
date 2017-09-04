## Ukladanie viacerých ISBN
* Pomocou [skenovacieho klienta](https://github.com/cbvk/obalkyknih/wiki/ObalkyKnih-skenovani-titulov-s-viac-isbn) je teraz možné uložiť viaceré identifikátory ISBN rovnakého titulu.

### Systém vkladania
* Pred importovaním záznamu sa skontroluje existencia titulu(vyhľadáva sa podľa metadát titulu + všetkých identifikátorov ISBN). Ak titul v databázi už existuje, pridajú sa novo vložené identifikátory do tabulky _**product_params**_. 
* Táto tabulka obsahuje všetky "ostatné" identifikátory ISBN daného titulu(v hlavnej tabulke "book" a "product" je uložený vždy len jeden identifikátor ISBN).
* Pri úspešnom importe záznamu sa uložia ostatné identifikátory do tabulky _**product_params**_. 

### Systém vyhľadávania
* Pri vyhľadávaní podľa ISBN sa taktiež skontroluje tabulka s ostatnými ISBN identifikátormi, a pri úspešnom najdení zobrazí daný záznam.