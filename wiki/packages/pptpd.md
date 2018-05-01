<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [PoPTop - PPTP-VPN-Server](pptpd.html#PoPTop-PPTP-VPN-Server)
    1.  [What is PPTP?](pptpd.html#WhatisPPTP)
    2.  [What is Poptop?](pptpd.html#WhatisPoptop)
2.  [Installation](pptpd/install.html#Installation)
    1.  [Kernel 2.6 (Freetz)](pptpd/install.html#Kernel2.6Freetz)
    2.  [Kernel 2.4 (ds-mod)](pptpd/install.html#Kernel2.4ds-mod)
        1.  1.  [Vorbereitungen](pptpd/install.html#Vorbereitungen)

        2.  [Patch einspielen](pptpd/install.html#Patcheinspielen)
        3.  [Kernel konfigurieren und
            kompilieren](pptpd/install.html#Kernelkonfigurierenundkompilieren)
        4.  [Kompilieren des Images vorbereiten und
            durchführen](pptpd/install.html#KompilierendesImagesvorbereitenunddurchführen)
3.  [Das Web-Frontend zum
    Paket](pptpd/webif.html#DasWeb-FrontendzumPaket)
    1.  [Portweiterleitung](pptpd/webif.html#Portweiterleitung)
4.  [Konfiguration](pptpd/config.html#Konfiguration)
    1.  [pptpd.conf](pptpd/config.html#pptpd.conf)
    2.  [options.pptpd](pptpd/config.html#options.pptpd)
    3.  [chap-secrets](pptpd/config.html#chap-secrets)
    4.  [Troubleshooting](pptpd/config.html#Troubleshooting)
    5.  [Troubleshooting keine
        Fehlermeldung](pptpd/config.html#TroubleshootingkeineFehlermeldung)

</div>

PoPTop - PPTP-VPN-Server
========================

Paket aus dem Thread:
<a href="http://www.ip-phone-forum.de/showthread.php?p=714224" class="ext-link"><span class="icon">​</span>PPTP Server auf der Fritzbox und Speedport W701 V/W 900 V funktioniert</a>

Als erstes ein großer Dank an
<a href="http://www.ip-phone-forum.de/member.php?u=93421" class="ext-link"><span class="icon">​</span>gamf</a>
und
<a href="http://www.ip-phone-forum.de/member.php?u=63500" class="ext-link"><span class="icon">​</span>hehol</a>
für die Bereitstellung der Patches und des Pakets.

What is PPTP?
-------------

PPTP stands for Point to Point Tunneling Protocol. It was developed by a
consortium including Microsoft and is used for establishing VPN (Virtual
Private Network) tunnels across the Internet. This allows remote users
to securely and inexpensively access their corporate network from
anywhere on the Internet.

PPTP uses a client-server model for establishing VPN connections. Most
Microsoft operating systems ship with a PPTP client, so there is no need
to purchase third-party client software. PPTP has the additional
advantage over other VPN technologies of being easy to setup.

What is Poptop?
---------------

Before Poptop, no solution existed if you wish to connect PPTP clients
to Linux servers. Using Poptop, Linux servers can now function
seamlessly in a PPTP VPN environment. This enables administrators to
leverage the considerable benefits of both Microsoft and Linux operating
systems.

The current release version supports Windows 95/98/Me/NT/2000/XP PPTP
clients and Linux PPTP clients.

Quelle und weitere Infos:
<a href="http://www.poptop.org/" class="ext-link"><span class="icon">​</span>http://www.poptop.org/</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](pptpd%3Faction=diff&version=3.html "Version 3 von oliver: Fix toc")
<a href="/timeline?from=2009-03-30T17%3A25%3A24Z&amp;precision=second" class="timeline" title="Siehe Journal am 30.03.2009 17:25:24">vor 9 Jahren</a>]{}
[Zuletzt geändert am 30.03.2009 17:25:24]

</div>

</div>

</div>
