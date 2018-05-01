<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

igmpproxy
=========

**<a href="http://sourceforge.net/projects/igmpproxy/" class="ext-link"><span class="icon">​</span>igmpproxy</a>**
ist ein einfacher multicast routing Daemon der für multicast forwarding
zwischen Netzwerken z.B. für IPTV benutzt wird.

``` {.wiki}
Usage: igmpproxy [-h] [-d] [-v [-v]] <configfile>

   -h   Display this help screen
   -d   Run in debug mode. Output all messages on stderr
   -v   Be verbose. Give twice to see even debug messages.
```

Configfile:

``` {.wiki}
########################################################
#
#   Example configuration file for the IgmpProxy
#   --------------------------------------------
#
#   The configuration file must define one upstream
#   interface, and one or more downstream interfaces.
#
#   If multicast traffic originates outside the
#   upstream subnet, the "altnet" option can be
#   used in order to define legal multicast sources.
#   (Se example...)
#
#   The "quickleave" should be used to avoid saturation
#   of the upstream link. The option should only
#   be used if it's absolutely nessecary to
#   accurately imitate just one Client.
#
########################################################

##------------------------------------------------------
## Enable Quickleave mode (Sends Leave instantly)
##------------------------------------------------------
quickleave

##------------------------------------------------------
## Configuration for nas0 (Upstream Interface)
##------------------------------------------------------
phyint nas0 upstream  ratelimit 0  threshold 1
        altnet 10.1.12.0/24
        
##------------------------------------------------------
## Configuration for lan (Downstream Interface)
##------------------------------------------------------
phyint lan downstream  ratelimit 0  threshold 1

##------------------------------------------------------
## Configuration for Disabled Interfaces
##------------------------------------------------------
phyint dsl disabled
phyint lo disabled
```

Damit igmpproxy auf der FritzBox läuft muss multid mit der option "-i"
(disable IGMP-Proxy) gestarted werden. Die Namen der Interfaces sind
abhängig von der Konfiguration der Box und müssen angepasst werden. Im
Beispiel wird das von
<a href="br2684ctl.html" class="wiki">br2684ctrl</a> erzeugte "nas0" als
Upstream Interface verwendet.

Derzeit ist igmpproxy nur als Binary (0.1) für Freetz verfügbar, d.h. es
gibt noch kein WebGUI für grafische Einstellungen.

Weiterführende Links
--------------------

-   <a href="http://sourceforge.net/projects/igmpproxy/" class="ext-link"><span class="icon">​</span>igmpproxy SourceForge</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=208004&amp;highlight=aontv" class="ext-link"><span class="icon">​</span>IPPF-Thread: AONTV mit der FritzBox</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](igmpproxy%3Faction=diff&version=4.html "Version 4 von oliver: Fix link")
<a href="/timeline?from=2010-05-27T13%3A09%3A18Z&amp;precision=second" class="timeline" title="Siehe Journal am 27.05.2010 13:09:18">vor 8 Jahren</a>]{}
[Zuletzt geändert am 27.05.2010 13:09:18]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [routing](/tags/routing)

</div>
