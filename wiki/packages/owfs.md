<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

owfs
====

Dieses Paket bietet ähnliche Funktionen wie das digitemp Paket, mit dem
Vorteil, dass eine größere Auswahl an Chips unterstützt wird. Eine
Integration in die Freetz Oberfläche ist jedoch noch nicht vorhanden.

Der 1-Wire-Bus sollte für längere Distanzen (x00m) mindestens mit
Shielded/TwistedPair Kabeln aufgebaut werden. Wie bei jedem Bus dürfen
die Zweige nicht zu lang werden, dh. &lt; 1m, damit die Reflexionen das
Datensignal nicht überlagern.\
Als Busmaster wurde derzeit der USB-1.1 Adapter DS9490R an einer
Fritzbox getestet.

Das Paket wird ohne Fuse-Support gebaut, die Shelltools erlauben jedoch
gleichwertige Funktionen. Grundsätzlich muss ein owserver gestartet
werden, er serialisiert/managed die Anfragen an den Bus.\
Verbindungen laufen standardmäßig über Port 4304.\
` owserver --usb=ALL `\

owhttpd ist ein mini Webserver und erlaubt komfortables BUS-Debugging
per Webbrowser
(<a href="http://fritz.box:99" class="ext-link"><span class="icon">​</span>http://fritz.box:99</a>)\
` owhttpd -s 127.0.0.1:4304 -p 99 `\
Dieser muss natürlich nicht zwingend auf der fritzbox laufen, denn die
option -s bestimmt die tcp/ip Verbindungsparameter zu irgendeinem
`owserver`.

owdir owread owwrite: erlaubt das einfache Auslesen und Beschreiben von
1-Wire Devices in der Shell bzw. in Shell-Skripten.

Mehr Infos gibts in den manpages unter "weiterführende Links".

Weiterführende Links
--------------------

-   <a href="http://owfs.org/" class="ext-link"><span class="icon">​</span>http://owfs.org/</a>
-   <a href="http://1wire.org/index.html?target=p_2.html&amp;lang=en-us" class="ext-link"><span class="icon">​</span>A Guide to the 1WRJ45 Standard</a>

------------------------------------------------------------------------

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](owfs%3Faction=diff&version=5.html "Version 5 von JackTheSiper")
<a href="/timeline?from=2010-03-22T20%3A19%3A43Z&amp;precision=second" class="timeline" title="Siehe Journal am 22.03.2010 20:19:43">vor 8 Jahren</a>]{}
[Zuletzt geändert am 22.03.2010 20:19:43]

</div>

</div>

-   Tags
-   [homeautomation](/tags/homeautomation)
-   [packages](../packages.html)

</div>
