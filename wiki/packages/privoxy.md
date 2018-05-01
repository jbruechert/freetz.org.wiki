<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Filter und Aktionen](privoxy.html#FilterundAktionen)
2.  [Zugriffskontrolle](privoxy.html#Zugriffskontrolle)
3.  [Privoxy und Tor](privoxy.html#PrivoxyundTor)
4.  [Transparenter Proxy](privoxy.html#TransparenterProxy)
5.  [Werbefilter](privoxy.html#Werbefilter)
6.  [Installation](privoxy.html#Installation)
7.  [Diskussion](privoxy.html#Diskussion)

</div>

Privoxy
=======

<a href="http://www.privoxy.org" class="ext-link"><span class="icon">​</span>Privoxy</a>
ist ein HTTP Proxy mit umfangreichen Filtermöglichkeiten zum **Schutz
der Privatsphäre** und zum Filtern von Webseiten-Inhalten: Privoxy
**entfernt Werbung und Popups**, bietet eine vollständig konfigurierbare
**Zugriffskontrolle** auf das Internet ("Kindersicherung") sowie die
Verwaltung und Kontrolle von Cookies.

Das Privoxy Paket enthält neben einem vorkompilierten Privoxy mitsamt
Standardkonfiguration vordefinierte Standard-Filter sowie ein
Webfrontend zur Konfiguration. Das nachstehende Bild zeigt die Version
ab Revision 2938 (neu hinzugekommen sind die Optionen
enable-remote-toggle und enforce-blocks)

[[[![Privoxy Configuration since Rev.
2938](/screenshots/11?width=600&format=raw&height=700)](/screenshots/11?format=raw "Privoxy Configuration since Rev. 2938")[[Privoxy
Configuration since Rev.
2938](/screenshots/11 "Privoxy Configuration since Rev. 2938")]]]

Filter und Aktionen
-------------------

Eine detailierte Beschreibung der mächtigen und umfangreichen
Filter-Funktionen liefert das
<a href="http://www.privoxy.org/user-manual/" class="ext-link"><span class="icon">​</span>Privoxy Benutzerhandbuch</a>
in den Kapiteln
<a href="http://www.privoxy.org/user-manual/filter-file.html" class="ext-link"><span class="icon">​</span>Filter Files</a>
und
<a href="http://www.privoxy.org/user-manual/actions-file.html" class="ext-link"><span class="icon">​</span>Actions Files</a>
(englisch).

Zugriffskontrolle
-----------------

Die Privoxy Zugriffskontrolle ist über das Freetz Webinterface
steuerbar. Eine detailierte Beschreibung dazu findet man ebenfalls im
<a href="http://www.privoxy.org/user-manual/" class="ext-link"><span class="icon">​</span>Privoxy Benutzerhandbuch</a>
im Kapitel
<a href="http://www.privoxy.org/user-manual/config.html#ACCESS-CONTROL" class="ext-link"><span class="icon">​</span>Zugriffskontrolle</a>
(englisch).

Privoxy und Tor
---------------

Privoxy ist auch ideal für die Verwendung zusammen mit
<a href="tor.html" class="wiki">Tor</a>, um anonym und sicher im
Internet surfen zu können.

Dazu muss in der Privoxy Konfiguration der Port und der IP-Adresse des
Tor Proxy Servers angeben werden. Wenn der Tor Proxy auf der selben
Fritzbox läuft, so kann man z.B. *127.0.0.1:9050* eintragen.

Transparenter Proxy
-------------------

In manchen Fällen ist es gewünscht, dass jeglicher Webtraffic durch den
Proxy geleitet wird und so ohne Konfiguration auf dem Client-PC zu
filtern. Dazu wird zusätzlich
<a href="iptables.html" class="wiki">Iptables</a> mit den Modulen
**ip\_tables**, **iptable\_filter**, **x\_tables**, **xt\_tcpudp**,
**ipt\_REDIRECT**, **ip\_nat** und **iptable\_nat** benötigt.\

Um die Umleitung zu aktivieren folgendes ausführen (Konsole oder
rc.custom):

``` {.wiki}
modprobe ip_tables
modprobe iptable_filter
modprobe x_tables
modprobe xt_tcpudp
modprobe ipt_REDIRECT
modprobe ip_nat
modprobe iptable_nat
iptables -t nat -A PREROUTING -p tcp -i lan --dport 80 -j REDIRECT --to 8118
[ -z "$(grep accept-intercepted-requests /var/mod/etc/privoxy/config)" ] && echo "accept-intercepted-requests 1" >> /var/mod/etc/privoxy/config
```

Werbefilter
-----------

Um den Privoxy als Werbefilter zu nutzen ist es notwendig eine aktuelle
und gute Filterliste zu haben. Um die Daten nicht selbst pflegen zu
müssen ist es hilfreich beispielsweise auf die Filterlisten des
Firefox-Plugins AdBlockPlus zuzugreifen.\
Da diese Listen ziemlich groß sind, wird es im Flashspeicher der
Fritz.Box etwas eng. Deswegen ist es nützliche die Listen beim Start der
Fritz.Box neu zu laden.

``` {.wiki}
URL="http://adblockplus.mozdev.org/easylist/easylist.txt"
ACTION=/var/tmp/flash/privoxy/user.action
FILTER=/var/tmp/flash/privoxy/user.filter
FILE=$(basename ${URL})
LIST=${FILE%\.*}
wget -qO ${FILE} ${URL}
echo -e "{ +block{${LIST}} }" > ${ACTION}
sed '/^!.*/d;1,1 d;/^@@.*/d;/\$.*/d;/#/d;s/\./\\./g;s/\?/\\?/g;s/\*/.*/g;s/(/\\(/g;s/)/\\)/g;s/\[/\\[/g;s/\]/\\]/g;s/\^/[\/\&:\?=_]/g;s/^||/\./g;s/^|/^/g;s/|$/\$/g;/|/d' ${FILE} >> ${ACTION}
echo "FILTER: ${LIST} Tag filter of ${LIST}" > ${FILTER}
sed '/^#/!d;s/^##//g;s/^#\(.*\)\[.*\]\[.*\]*/s|<([a-zA-Z0-9]+)\\s+.*id=.?\1.*>.*<\/\\1>||g/g;s/^#\(.*\)/s|<([a-zA-Z0-9]+)\\s+.*id=.?\1.*>.*<\/\\1>||g/g;s/^\.\(.*\)/s|<([a-zA-Z0-9]+)\\s+.*class=.?\1.*>.*<\/\\1>||g/g;s/^a\[\(.*\)\]/s|<a.*\1.*>.*<\/a>||g/g;s/^\([a-zA-Z0-9]*\)\.\(.*\)\[.*\]\[.*\]*/s|<\1.*class=.?\2.*>.*<\/\1>||g/g;s/^\([a-zA-Z0-9]*\)#\(.*\):.*[:[^:]]*[^:]*/s|<\1.*id=.?\2.*>.*<\/\1>||g/g;s/^\([a-zA-Z0-9]*\)#\(.*\)/s|<\1.*id=.?\2.*>.*<\/\1>||g/g;s/^\[\([a-zA-Z]*\).=\(.*\)\]/s|\1^=\2>||g/g;s/\^/[\/\&:\?=_]/g;s/\.\([a-zA-Z0-9]\)/\\.\1/g' ${FILE} >> ${FILTER}
echo "{ +filter{${LIST}} }" >> ${ACTION}
echo "*" >> ${ACTION}
echo "{ -block }" >> ${ACTION}
sed '/^@@.*/!d;s/^@@//g;/\$.*/d;/#/d;s/\./\\./g;s/\?/\\?/g;s/\*/.*/g;s/(/\\(/g;s/)/\\)/g;s/\[/\\[/g;s/\]/\\]/g;s/\^/[\/\&:\?=_]/g;s/^||/\./g;s/^|/^/g;s/|$/\$/g;/|/d' ${FILE} >> ${ACTION}
echo "{ -block +handle-as-image }" >> ${ACTION}
sed '/^@@.*/!d;s/^@@//g;/\$.*image.*/!d;s/\$.*image.*//g;/#/d;s/\./\\./g;s/\?/\\?/g;s/\*/.*/g;s/(/\\(/g;s/)/\\)/g;s/\[/\\[/g;s/\]/\\]/g;s/\^/[\/\&:\?=_]/g;s/^||/\./g;s/^|/^/g;s/|$/\$/g;/|/d' ${FILE} >> ${ACTION}
```

Nähere Infos unter:
<a href="http://andrwe.org/doku.php/scripting/bash/privoxy-blocklist" class="ext-link"><span class="icon">​</span>http://andrwe.org/doku.php/scripting/bash/privoxy-blocklist</a>

If you want to store the action and filter file external in stead of
flash:

``` {.wiki}
ACTION=/var/media/ftp/uFlash/privoxy/user.action
FILTER=/var/media/ftp/uFlash/privoxy/user.filter
```

``` {.wiki}
rm /tmp/flash/privoxy/user.filter
rm /tmp/flash/privoxy/user.action
ln -s /var/media/ftp/uFlash/privoxy/user.filter /tmp/flash/privoxy/user.filter
ln -s /var/media/ftp/uFlash/privoxy/user.action /tmp/flash/privoxy/user.action
modsave
```

Installation
------------

Das Paket kann während der
<a href="../help/howtos/common/install.html" class="wiki">Freetz-Installation</a>
einfach mit ausgewählt werden, und wird somit Bestandteil der
selbstgebauten Firmware.

Diskussion
----------

Fragen und Anmerkungen zu diesem Paket werden in
<a href="http://www.ip-phone-forum.de/showthread.php?t=115778" class="ext-link"><span class="icon">​</span>diesem Thread</a>
diskutiert.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](privoxy%3Faction=diff&version=6.html "Version 6 von M66B: Updated URL")
<a href="/timeline?from=2011-04-16T17%3A32%3A29Z&amp;precision=second" class="timeline" title="Siehe Journal am 16.04.2011 17:32:29">vor 7 Jahren</a>]{}
[Zuletzt geändert am 16.04.2011 17:32:29]

</div>

</div>

-   Tags
-   [daemons](/tags/daemons)
-   [network](/tags/network)
-   [packages](../packages.html)
-   [privacy](/tags/privacy)
-   [proxy](/tags/proxy)
-   [server](/tags/server)
-   [transparent](/tags/transparent)
-   [werbung](/tags/werbung)

</div>
