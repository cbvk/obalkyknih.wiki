==Certifikáty Let's Encrypt==

Jako uživatel <code>root</code><br/>
Výpis certifikátů na daném serveru cacheX:

 certbot certificates

Cache #1:

 certbot --nginx -d cache.obalkyknih.cz -d cache1.obalkyknih.cz --post-hook "/home/okcz/okcz/certs/renewal.sh"

Cache #2:

 certbot --nginx -d cache2.obalkyknih.cz --post-hook "/home/okcz/okcz/certs/renewal.sh"

Cache #3:

 certbot --nginx -d cache3.obalkyknih.cz --post-hook "/home/okcz/okcz/certs/renewal.sh"

Renewal pomocí crontab:

 0 0 * * * certbot renew >/dev/null 2>&1
