<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Möglichkeiten der Nutzung von
    WoL](wol.html#MöglichkeitenderNutzungvonWoL)
2.  [Callmonitor](wol.html#Callmonitor)
3.  [Shellscripte](wol.html#Shellscripte)
    1.  [Wake on LAN-Skript](wol.html#WakeonLAN-Skript)
    2.  [Wake on LAN automatisieren (über
        SSH)](wol.html#WakeonLANautomatisierenüberSSH)

</div>

![&lt;!&gt;](../../../../chrome/wikiextras-icons-16/exclamation-red.png)
***In Überarbeitung***

Wake on Lan (WoL) mit der Fritzbox
==================================

Möglichkeiten der Nutzung von WoL
---------------------------------

Freetz bietet hier mehrere Möglichkeiten der Nutzung:

-   Weboberfläche
    (<a href="../../../packages/wol.html" class="wiki">wol-cgi</a>)
-   Callmonitor
-   Shellscripte

Standardmäßig wird hierzu das ether-wake Applet der busybox verwendet.
Bei Problemen kann mit dem optional auswählbaren
<a href="../../../packages/wol.html" class="wiki">wol</a> Binary
getestet werden.

Callmonitor
-----------

TODO

Shellscripte
------------

### Wake on LAN-Skript

Um nicht über die Fritzbox-Weboberfläche arbeiten zu müssen, sondern
schnell per Kommandozeile einen PC aufzuwecken, kann folgendes Skript
verwendet werden (einfach in die `rc.custom` eintragen):

``` {.wiki}
# Skript für 'wakeup HOSTNAME' erstellen
# WAKEUPPATH should be root's homedirectory, if you want to login via
# ssh root@fritz.box './wakeup HOSTNAME'
WAKEUPPATH=~root
WAKEUP=$WAKEUPPATH/wakeup
echo 'PATH=$PATH:'$WAKEUPPATH >> ~root/.profile
touch $WAKEUP
chmod +x $WAKEUP
echo '#!/bin/sh' >> $WAKEUP
echo 'test -z "$1" && echo "Syntax: wakeup HOSTNAME" && return 1' >> $WAKEUP
echo '# Hostname auf Macadresse mappen (steht in /var/tmp/ethers)' >> $WAKEUP
echo 'macadresse=$(sed -ne "/[[:blank:]]$1$/{s/[[:blank:]].*$//p;q}" /var/tmp/ethers)' >> $WAKEUP
echo 'test -z "$macadresse" && echo "Macadresse von $1 wurde nicht gefunden!" && return 1' >> $WAKEUP
echo '# Etherwake ausführen' >> $WAKEUP
echo 'ether-wake $macadresse 2> /dev/null' >> $WAKEUP
```

Ab sofort kann dann mit Hilfe von `wakeup HOSTNAME` ein PC aufgeweckt
werden.

### Wake on LAN automatisieren (über SSH)

Um per Doppelklick oder durch einfaches Ausführen eines Skriptes einen
PC aufzuwecken, kann das unter
<a href="wol.html#WakeonLAN-Skript%7C" class="wiki">Wake on LAN-Skript</a>
erwähnte Skript über eine
<a href="../../../packages/dropbear.html" class="wiki">SSH</a>-Verbindung
ausgeführt werden. Hier eine kurze Anleitung zur "vollständigen
Automation" für Wake-On-Lan:

-   <a href="wol.html#WakeonLAN-Skript" class="wiki">Wake on LAN-Skript einrichten</a>
-   <a href="../../../packages/dropbear.html#SSH-ZugangohnePasswortHost-basedAuthentication" class="wiki">SSH-Zugang ohne Passwort einrichten</a>
-   <a href="../../../packages/dropbear.html#möglicheAnwendungvonssh" class="wiki">Wake on LAN-Skript ausführen</a>:
    `ssh -i <identityfile> root@fritz.box './wakeup <hostname>'`

Kommentar: Sollte dieses Wake on LAN-Skript nicht in eines der Packages?
Oder gibt es das vielleicht schon?

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](wol%3Faction=diff&version=9.html "Version 9 von oliver")
<a href="/timeline?from=2011-05-05T07%3A16%3A39Z&amp;precision=second" class="timeline" title="Siehe Journal am 05.05.2011 07:16:39">vor 7 Jahren</a>]{}
[Zuletzt geändert am 05.05.2011 07:16:39]

</div>

</div>

-   Tags
-   [howto](/tags/howto)
-   [wol](/tags/wol)

</div>
