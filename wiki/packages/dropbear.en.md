<div id="wikipage" class="trac-content">

Dropbear
--------

Drobear is a small ssh server, client with keygenerator and scp
support.\
More information about dropbear can be found at
<a href="http://matt.ucc.asn.au/dropbear/dropbear.html" class="ext-link"><span class="icon">​</span>http://matt.ucc.asn.au/dropbear/dropbear.html</a>

### Creating a Feetz Image with Dropbrear

Follow the directions from the [Wiki](../WikiStart.en#)\
After the following step you can configure the packages you want to have
included in your image.

``` {.wiki}
make menuconfig
```

Make sure the following is selected:

``` {.wiki}
Package selection  ---> Standard packages  ---> [*] Dropbear 0.53.1
Package selection  ---> Standard packages  ---> [ ]   Without scp & ssh client (NEW)
Package selection  ---> Standard packages  ---> [ ]   With zlib Compression (NEW)
Package selection  ---> Standard packages  ---> [*]   Disable DNS reverse-lookup of the client (NEW)
Package selection  ---> Standard packages  ---> [ ]   Build static binary (NEW)
```

### Setup in Freetz web-interface

Using the Dropbear setup page you can enable Dropbear to start
automatically at bootup.\

[[[![Dropbear
setup](/screenshots/249?width=866&format=raw&height=718)](/screenshots/249?format=raw "Dropbear setup")[Dropbear
setup]]]

From the setup page you can also select to edit authorized\_keys file
which allows you to access the router with pre-shared keys i.s.o. just a
password.\
Selecting to edit the authorized\_keys file will redirect you to SSH
&gt; authorized\_keys\
Look at the [authorized\_key](authorized-keys.html) page for more info.

</div>
