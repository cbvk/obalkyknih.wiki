#výpis
<pre>
iptables -t nat -L -n -v
</pre>

#přidání
<pre>
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 1337
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j REDIRECT --to-port 1338
</pre>

#mazání
<pre>
iptables -t nat -D PREROUTING 1
</pre>

Iptables pravidla se drží v operační paměti, nikde se neukládají a automaticky se nenačítají po restartu. Balíkem iptables-persistent je možné obsah aktuálních iptables ukládat do suboru a obnovat v případě restartu

#je potřeba nainstalovat iptables-persistent
<pre>
apt-get install iptables-persistent
</pre>

#uložit obsah iptables do suboru
<pre>
iptables-save > /etc/iptables/rules
</pre>

#zabezpečit načtení po restartu
<pre>
vi /etc/network/if-pre-up.d/iptables

#!/bin/sh
/sbin/iptables-restore < /etc/iptables/rules

chmod +x /etc/network/if-pre-up.d/iptables
</pre>