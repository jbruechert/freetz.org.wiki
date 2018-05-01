<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Dynamische Bandbreitenanzeige per SVG
=====================================

Bei dd-wrt und OpenWRT gibt's ein putziges SVG, das den aktuellen
Durchsatz der verschiedenen Interfaces anzeigt - In/Out mit Werten und
als Graphik, jede Sekunde aktualisiert. Firefox zeigt SVG an, aber auch
z.B. Opera 9.51 für Windows Mobile. Mit winzigen Änderungen läuft das
auch auf Freetz, ausgeführt vom busybox-httpd.

Anleitung zur Test-Installation
-------------------------------

1.  Das
    <a href="http://www.ip-phone-forum.de/attachment.php?attachmentid=28097&amp;d=1220733960" class="ext-link"><span class="icon">​</span>graph_if.tar.gz</a>
    auf die Box übertragen und irgendwo auspacken:
    <div class="code">

        tar xzf graph_if.tar.gz

    </div>

    Dadurch wird ein Unterverzeichnis graph\_if erstellt.
2.  In das Verzeichnis wechseln und den BusyBox-httpd auf einem freien
    Port starten:
    <div class="code">

        cd graph_if
        httpd -f -v -p 83

    </div>

    Wenn es dann läuft, kann man das -f -v weglassen.
3.  Jetzt sollte beim Aufruf von
    <a href="http://fritz.box:83/cgi-bin/graph_if_svg.cgi?eth0" class="ext-link"><span class="icon">​</span>http://fritz.box:83/cgi-bin/graph_if_svg.cgi?eth0</a>
    der Graph für die Schnittstelle `eth0` zu sehen sein. Die anderen
    Interfaces kann man sehen, wenn man sie in der URL statt eth0
    angibt.
4.  Eine Test-HTML-Seite, auf der alle Interfaces ausser lo angezeigt
    werden, findet sich unter
    <a href="http://fritz.box:83/cgi-bin/all_ifs.cgi" class="ext-link"><span class="icon">​</span>http://fritz.box:83/cgi-bin/all_ifs.cgi</a>

Zu Testzwecken kann man als Parameter "object", "embed" oder "iframe"
angeben, dann werden die SVG-Graphen in die entsprechenden Tags gehüllt.
"iframe" ist der Default.

*(Quelle:
<a href="http://www.ip-phone-forum.de/showthread.php?t=174653" class="ext-link"><span class="icon">​</span>IPPF Thread</a>)*

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](bandwidth_svg%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-10-03T15%3A54%3A20Z&amp;precision=second" class="timeline" title="Siehe Journal am 03.10.2008 15:54:20">vor 9 Jahren</a>]{}
[Zuletzt geändert am 03.10.2008 15:54:20]

</div>

</div>

-   Tags
-   [howtos](/tags/howtos)
-   [install](/tags/install)

</div>
