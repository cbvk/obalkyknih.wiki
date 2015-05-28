===Komunikace mezi BE a FE===

<pre>
http://www.obalkyknih.cz/api/books?books=[{"bibinfo":{"isbn":"xxx","nbn":"yyy","oclc":"zzz"},"permalink":"a"}]&review=1&toc_full_text=1
</pre>

Pro lepší přehled ve výstupu je možné použít [http://jsonformatter.curiousconcept.com/]
Nástroj pro případné URL encode/decode [http://meyerweb.com/eric/tools/dencoder/]

===Komunikace mezi FE a knihovním systémem případně sken. klientem===

<pre>
http://cache.obalkyknih.cz/api/books?multi=[{"isbn":"xxx","nbn":"yyy","oclc":"zzz"}]&pretty=1
</pre>

Dotaz na obálku, náhled obsahu a pdf obsahu:

<pre>
http://cache.obalkyknih.cz/api/cover?multi={"isbn":"xxx","nbn":"yyy","oclc":"zzz"}
http://cache.obalkyknih.cz/api/toc/thumbnail?multi={"isbn":"xxx","nbn":"yyy","oclc":"zzz"}
http://cache.obalkyknih.cz/api/toc/pdf?multi={"isbn":"xxx","nbn":"yyy","oclc":"zzz"}
</pre>