<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

iodine
======

**<a href="http://code.kryo.se/iodine/" class="ext-link"><span class="icon">​</span>iodine</a>**
erlaubt es, IPv4 Daten über DNS zu tunneln. Eine hilfreiche Sache, wenn
man z.B. hinter einer restriktiven Firewall sitzt - da DNS Traffic in
den seltensten Fällen geblockt wird
![;)](../../chrome/wikiextras-icons-16/smiley-wink.png)

Weiterführende Links
--------------------

-   <a href="http://code.kryo.se/iodine/" class="ext-link"><span class="icon">​</span>iodine Homepage</a>
-   <a href="http://linux.die.net/man/8/iodine" class="ext-link"><span class="icon">​</span>iodine Man page</a>
-   <a href="http://code.kryo.se/iodine/README.html" class="ext-link"><span class="icon">​</span>iodine documentation</a>

Using with FreeDNS
------------------

See package <a href="dns2tcp.html" class="wiki">dns2tcp</a> for signing
up with FreeDNS and some other details.

Put this in your *rc.custom* (there is no WebIF):

``` {.wiki}
mkdir /tmp/iodine
chown nobody /tmp/iodine 
iodined -c -P <password> -u nobody -t /tmp/iodine 10.0.0.1 -p 10053 dns2tcp.strangled.net
```

(assuming user *nobody* exists)

The trunk version of Freetz has an iodine WebIF now (changeset [\#6657];
thanks oliver!)

Create a tunnel from the client like this:

``` {.wiki}
sudo ./bin/iodine -f -P <password> dns2tcp.strangled.net
```

To connect to [Polipo?]:

``` {.wiki}
ssh root@10.0.0.1 -L 8123:localhost:8123
```

The advantages over <a href="dns2tcp.html" class="wiki">dns2tcp</a> are:

-   There is an iodine Windows client available
-   It is possible to run iodine on Android
-   Traffic can easily be route through the tunnel

Building
<a href="http://blog.bokhorst.biz/5123/computers-en-internet/iodine-for-android/" class="ext-link"><span class="icon">​</span>iodine for Android</a>.

Security
--------

Install <a href="iptables.html" class="wiki">iptables</a> and add these
rules to allow only traffic to the internet and not your local net:

``` {.wiki}
iptables -I OUTPUT -o dns0 -s 192.168.178.0/24 -j DROP
iptables -I INPUT -i dns0 -d 192.168.178.0/24 -j DROP
iptables -A FORWARD -i dns0 -o dsl -j ACCEPT
iptables -A FORWARD -i dns0 -j DROP
```

Of course you can always allow specific traffic from tunnel to your
local net, for example to a SSH server by using something like:

``` {.wiki}
iptables -I INPUT -i dns0 -p tcp --dport 22 -j ACCEPT
```

Forwarding
----------

iodine can forward DNS requests for unknown (sub)domains to a real
DNS-server on another port with this switch:

``` {.wiki}
-b 5353
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](iodine%3Faction=diff&version=11.html "Version 11 von M66B: Added forwarding")
<a href="/timeline?from=2011-03-30T16%3A53%3A56Z&amp;precision=second" class="timeline" title="Siehe Journal am 30.03.2011 16:53:56">vor 7 Jahren</a>]{}
[Zuletzt geändert am 30.03.2011 16:53:56]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [tunnel](/tags/tunnel)

</div>
