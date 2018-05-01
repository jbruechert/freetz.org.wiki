<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Dns2Tcp
=======

**Dns2tcp** wurde entwickelt, um TCP Connections über DNS Traffic zu
"tunneln". Die Datenkapselung erfolgt bereits auf dem TCP Level, sodass
kein gesonderter Treiber (TUN/TAP) benötigt wird. Der *Dns2tcp* Client
muss nicht mit besonderen Rechten laufen.

*Dns2tcp* besteht aus zwei Teilen: Einem Server- und einem
Client-seitigen Tool. Aus seiner Konfigurationsdatei kennt der Server
eine Liste von Resourcen, wobei jede Resource ein lokaler oder
entfernter Dienst ist, der auf TCP Connections "horcht" ("Listener").
Der Client hört auf einen vordefinierten TCP Port, und leitet jede
eingehende Verbindung über DNS an den Zieldienst weiter.

### Using with FreeDNS

None of my hosting providers allowed me to set NS records, not even for
a subdomain, which seems to be common. I found out it is also possible
to use FreeDNS for this purpose.

Assuming you have a
(<a href="http://www.dyndns.com/" class="ext-link"><span class="icon">​</span>DynDNS</a>)
domain name pointing to your Fritz!Box, lets say
*fabulous.fritzbox.org*, you can do this:

1.  Register at
    <a href="http://freedns.afraid.org/" class="ext-link"><span class="icon">​</span>FreeDNS</a>
2.  Create a FreeDNS subdomain:
    -   Type: *NS*
    -   Subdomain: anything you like, for example *dns2tcp*
    -   Domain: anything you like, for example *strangled.ne*t
    -   Destination: for example *fabulous.fritzbox.org*
3.  Set *dns2tcp.strangled.net* as DNS name using the *dns2tcp* WebIF
4.  On the client you should be able to create a DNS tunnel like this
    now:

    ``` {.wiki}
    dns2tcpc -r ssh -l 2222 -z dns2tcp.strangled.net fabulous.fritzbox.org
    ```

5.  If you want a local
    <a href="http://en.wikipedia.org/wiki/SOCKS" class="ext-link"><span class="icon">​</span>SOCKS</a>
    server to browse the internet:

    ``` {.wiki}
    ssh root@localhost -p 2222 -D 8765
    ```

6.  If you want to use [Polipo?] as http proxy:\

    ``` {.wiki}
    ssh root@localhost -p 2222 -L 8123:localhost:8123
    ```

A few notes:

1.  Don't forget to forward port UDP 53 to *dns2tcpd*, for example using
    <a href="avm-firewall.html" class="wiki">AVM-Firewall</a>
2.  *dns2tcp* works with
    <a href="dnsmasq.html" class="wiki">dnsmasq</a>, if you forward to a
    port other than 53
3.  Use <a href="dropbear.html" class="wiki">dropbear</a> or *OpenSSH*
    as SSH server
4.  Security advice: disable SSH password login and use a certificate to
    login
5.  You can setup dynamic DNS using the regular Fritz!Box interface:
    -   Advanced settings | Internet | Permit Access | Dynamic DNS
6.  There is no Windows client available (you could try
    <a href="iodine.html" class="wiki">iodine</a>)

Weiterführende Links
--------------------

-   <a href="http://www.hsc.fr/ressources/outils/dns2tcp/" class="ext-link"><span class="icon">​</span>Dns2Tcp Homepage</a>
-   <a href="https://netzhure.de/2007/10/22/127-TCP-over-DNS-mit-dns2tcp.html" class="ext-link"><span class="icon">​</span>Artikel: TCP over DNS mit dns2tcp</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=156586" class="ext-link"><span class="icon">​</span>IPPF Forumsdiskussion zu Dns2Tcp</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](dns2tcp%3Faction=diff&version=8.html "Version 8 von M66B")
<a href="/timeline?from=2010-06-13T15%3A19%3A50Z&amp;precision=second" class="timeline" title="Siehe Journal am 13.06.2010 15:19:50">vor 8 Jahren</a>]{}
[Zuletzt geändert am 13.06.2010 15:19:50]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [tunnel](/tags/tunnel)

</div>
