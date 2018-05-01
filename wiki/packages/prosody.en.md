<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Prosody IM
==========

"*Prosody is a flexible communications server for Jabber/XMPP written in
Lua. It aims to be easy to use, and light on resources. For developers
it aims to be easy to extend and give a flexible system on which to
rapidly develop added functionality, or prototype new protocols.*"

***This package is a work in progress!***

Configuration
-------------

-   Forward TCP ports 5222 (client-to-server) and 5269
    (server-to-server) using the
    <a href="avm-firewall.html" class="wiki">AVM-Firewall</a> package
-   Define a virtual host for your (sub)domain
    -   The (sub)domain should point to your FritzBox
-   Creating users:
    -   Check *Allow registration* (temporarily) to create your
        account(s) from a XMPP client
    -   Or use *prosodyctl adduser \[user\]@\[domain\]*
-   Generate and configure a private key and belonging server
    certificate (free at
    <a href="http://www.cacert.org/" class="ext-link"><span class="icon">​</span>cacert.org</a>)

Links
-----

-   <a href="http://prosody.im/" class="ext-link"><span class="icon">​</span>Prosody IM homepage</a>
-   <a href="http://trac.freetz.org/ticket/858" class="ext-link"><span class="icon">​</span>Ticket with patches</a>
-   <a href="http://www.lua.org/" class="ext-link"><span class="icon">​</span>Lua homepage</a>
-   <a href="lua.html" class="wiki">Lua package</a>
-   <a href="http://en.wikipedia.org/wiki/Extensible_Messaging_and_Presence_Protocol" class="ext-link"><span class="icon">​</span>Wikipedia: XMPP</a>
    (Jabber)
-   <a href="http://open-wrt.ru/forum/viewtopic.php?id=21643" class="ext-link"><span class="icon">​</span>OpenWrt thread</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](prosody.en%3Faction=diff&version=2.html "Version 2 von M66B: Style fix")
<a href="/timeline?from=2011-07-25T16%3A48%3A48Z&amp;precision=second" class="timeline" title="Siehe Journal am 25.07.2011 16:48:48">vor 7 Jahren</a>]{}
[Zuletzt geändert am 25.07.2011 16:48:48]

</div>

</div>

</div>
