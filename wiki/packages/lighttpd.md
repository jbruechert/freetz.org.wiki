<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

lighttpd Webserver
==================

Mit diesem Paket ist es möglich, den lighttpd Webserver zu erstellen.

Einrichtung
-----------

Um den Webserver nutzen zu können, muss ein Verzeichnis erstellt werden,
in dem der lighttpd agieren kann. Dieses muss unbedingt erstellt und mit
den nötigen Rechten versehen werden.

------------------------------------------------------------------------

**Unbedingt beachten:** In dieser Anleitung wird angenommen, dass
<a href="usbroot.html" class="wiki">USB-root</a> genutzt wird. Sollte
USB-root nicht verwendet werden, muss auf die folgenden
Verzeichnisstrukturen noch größeres Augenmerk gelegt werden. In solch
einem Fall **könnte** `/var/media/ftp/uStor01/rootfs/www` eine Analogie
für `/www` sein.

------------------------------------------------------------------------

Zunächst muss eine Konsolensitzung mit dem Router bestehen, es spielt
keine Rolle, ob dafür Telnet oder
<a href="dropbear.html" class="wiki">SSH</a> genutzt wird.

<div class="code">

    # erstelle Webserver-Verzeichnis und setze 'rwxr-xr-x'-Rechte
    mkdir /www
    chmod -R 755 /www

</div>

Nun kann man im Freetz-Konfigurationsfrontend die Einstellungen für den
lighttpd anpassen und übernehmen. Daraufhin wird die benötigte
Verzeichnisstruktur innerhalb des Webserver-Verzeichnisses angelegt. Die
Dokumente müssen im Verzeichnis `/www/websites` liegen. Je nach
Einstellung ist der Server nun bspw. über `http://fritz.box:8008`
verfügbar.

Perl
----

Will man Perl-Skripte mit dem Webserver benutzen und den `chroot`-Modus
benutzen, muss man sich darum kümmern, dass das Paket
<a href="microperl.html" class="wiki">microperl</a> sowie dessen
Bibliotheken in die Verzeichnisstruktur des lighttpd kopiert wird.

<div class="code">

    # kopiere 'microperl' als 'perl' in das '/usr/bin'-Verzeichnis des Webservers
    cp -p /usr/bin/microperl /www/usr/bin/perl

    # erstelle ein Verzeichnis '/lib' für die Bibliotheken
    mkdir /www/lib

    # kopiere die von 'microperl' benötigten Bibliotheken in das '/lib'-Verzeichnis des Webservers
    # Abhängigkeiten können mit 'ldd /usr/bin/microperl' ausgegeben werden
    cp -p /lib/ld-uClibc.so.0 /www/lib
    cp -p /lib/libc.so.0 /www/lib
    cp -p /lib/libgcc_s.so.1 /www/lib
    cp -p /lib/libm.so.0 /www/lib

</div>

Wenn neben `*.cgi`-Dateien auch `*.pl`-Dateien ausgeführt werden sollen,
muss außerdem noch eine Zeile in die 'Additional'-Konfiguration von
lighttpd (zu finden im Freetz-Konfigurationsmenü unter `Settings` →
`'lighttpd: Additional`):

``` {.wiki}
# aktiviere CGI Unterstützung für *.pl-Dateien
cgi.assign += ( ".pl" => "/usr/bin/perl" )
```

Außerdem muss darauf geachtet werden, dass jegliche Perl-Skripte
Ausführrechte haben, dies ist mit einem einfachen `chmod 755 DATEI.pl`
zu erledigen.

Lua
---

make menuconfig:

-   *lighttpd &gt; build with LUA support*
-   *lighttpd &gt; lighttpd Modules &gt; include mod\_magnet*

Example:

-   put this in *lighttpd &gt; Additional*:

``` {.wiki}
server.modules += ( "mod_magnet" )
magnet.attract-physical-path-to = ( server.document-root + "/ip.lua" )
```

-   put this in *ip.lua* in your document root:

``` {.wiki}
lighty.header["Content-Type"] = "text/html"
lighty.content = { "Your IP-address is: ", lighty.env["request.remote-ip"] }
return 200
```

-   browse to *http://fritz.box:&lt;configured port&gt;/ip.lua*

Links:

-   <a href="http://www.lua.org/" class="ext-link"><span class="icon">​</span>The Programming Language LUA</a>
-   <a href="http://redmine.lighttpd.net/wiki/lighttpd/Docs:ModMagnet" class="ext-link"><span class="icon">​</span>Lighttpd - Docs:ModMagnet - lighty labs</a>
-   <a href="http://redmine.lighttpd.net/wiki/1/AbsoLUAtion" class="ext-link"><span class="icon">​</span>AbsoLUAtion - The powerful combo of Lighttpd + Lua</a>

Advantage over PHP: small, fast, low memory usage, feature rich
programming language.

Weiterführende Links
--------------------

-   <a href="http://de.wikipedia.org/wiki/Lighttpd" class="ext-link"><span class="icon">​</span>Wikipedia Artikel</a>
    zu Lighttpd
-   <a href="http://www.lighttpd.net" class="ext-link"><span class="icon">​</span>Lighttpd Homepage</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=185448" class="ext-link"><span class="icon">​</span>Forumsdiskussion</a>
    im IPPF zu diesem Paket
-   <a href="http://www.howtoforge.com/setting-up-webdav-with-lighttpd-debian-etch" class="ext-link"><span class="icon">​</span>HowTo</a>
    setting up webdav with lighttpd in Debian Etch
-   <a href="http://www.howtoforge.de/howto/wie-man-webdav-mit-lighttpd-auf-debian-etch-konfiguriert" class="ext-link"><span class="icon">​</span>HowTo</a>
    (s.o., auf Deutsch)

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](lighttpd%3Faction=diff&version=5.html "Version 5 von M66B: Added LUA links")
<a href="/timeline?from=2011-04-29T17%3A24%3A46Z&amp;precision=second" class="timeline" title="Siehe Journal am 29.04.2011 17:24:46">vor 7 Jahren</a>]{}
[Zuletzt geändert am 29.04.2011 17:24:46]

</div>

</div>

-   Tags
-   [daemons](/tags/daemons)
-   [packages](../packages.html)
-   [server](/tags/server)
-   [web](/tags/web)

</div>
