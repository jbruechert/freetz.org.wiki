<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

PPTP Client
===========

`"PPTP Client is a Linux, FreeBSD, NetBSD and OpenBSD client for the proprietary Microsoft Point-to-Point Tunneling Protocol, PPTP. Allows connection to a PPTP based Virtual Private Network (VPN)."`

Viele Firmen setzen den PPTP-Server von Microsoft ein. Mit dem Client
kann man ein Verbindung zu diesem VPN über das **Point-to-Point
Tunneling Protocol** (**PPTP**) aufbauen

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Das
PPTP-Package benötigt "replace kernel".

PPTP Konfiguration
------------------

\
**Hostname**: `VPN-Server `(Beispiel vpn.tolledomain.de)\
**Benutzername**: `VPN-Benutzername `(Bei Windows bitte Domäne so
schreiben → DOMÄNE/user oder DOMÄNE\\\\user, nicht DOMÄNE\\user)\
**Servername**: `PPTP`

IP Routing
----------

\
Aktivieren und in das Textfeld das Firmennetz samt Subnetzmaske
reinschreiben (z.B. 10.0.0.0 255.255.255.0)

Die Änderungen übernehmen und nochmal auf die Seite. Jetzt auf
`PPPD: chap-secrets bearbeiten` klicken und dort folgendes eintragen:
`VPN-Username PPTP VPN-Password *`\
*Wichtig*: VPN-Username und VPN-Password sind durch eure Sachen zu
ersetzen!

Danach unter Dienste das PPTP-Package starten und per SSH von der
Fritzbox einen Rechner im Firmennetz anpingen.

Routing/NAT infos folgen

Screenshot?

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](pptp%3Faction=diff&version=2.html "Version 2 von oliver")
<a href="/timeline?from=2009-03-31T07%3A57%3A12Z&amp;precision=second" class="timeline" title="Siehe Journal am 31.03.2009 07:57:12">vor 9 Jahren</a>]{}
[Zuletzt geändert am 31.03.2009 07:57:12]

</div>

</div>

-   Tags
-   [daemons](/tags/daemons)
-   [network](/tags/network)
-   [packages](../packages.html)
-   [security](/tags/security)
-   [server](/tags/server)
-   [tunnel](/tags/tunnel)

</div>
