<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Blocklist
---------

If you want to use a peer-blocklist (you can enable this in the web
interface if you are using the trunk version of Freetz), you have to
know that you have to provide a blocklist yourself. The simplest is to
make a 'update-blocklist.sh' with the content below and to invoke it
daily or so using cron (don't forget to make the file executable).

``` {.wiki}
#!/var/tmp/sh

cd /path-to/bittorrent/config/blocklists/
if wget -q http://www.bluetack.co.uk/config/level1.gz ; then
        rm -f level1 && gunzip level1.gz
        killall -HUP transmission-daemon
        logger -s -t transmission "blocklist updated"
else
        logger -s -t transmission "blocklist not updated"
fi
```

This can be done from the transmission web interface too now.

Number of peers
---------------

It is probably a good idea to reduce the number of peers by editing the
*…/bittorrent/config/settings.json* file:

``` {.wiki}
    "peer-limit-global": 150,
    "peer-limit-per-torrent": 50,
```

You have to stop transmission before changing this! Or you could use
this command to reload the config file:

``` {.wiki}
killall -HUP transmission-daemon
```

This can be done from the transmission web interface too now.

Memory usage
------------

Huge, relatively.

You will probably need a swap file and you may want to increase
<a href="http://lwn.net/Articles/83588/" class="ext-link"><span class="icon">​</span>swappiness</a>
to 80 or something (in Freetz WebIF since
<a href="/changeset/6886" class="changeset" title="swapiness: 
 * set default value in .cfg (like all other variables in all ...">[6886]</a>).

  ------------------------- ------------ -----------
                            **VmSize**   **VmRSS**
  No blocklist              \~8,5 mB     \~6 mB
  level1 blocklist          \~17 mB      \~8 mB
  One torrent + blocklist   \~19 mB      \~12 mB
  ------------------------- ------------ -----------

You can monitor these values easily with the patch from ticket
<a href="/ticket/1308" class="closed ticket" title="enhancement: Show memory usage services (closed: fixed)">#1308</a>.

Limit memory usage
------------------

To prevent memory shortage (could cause reboots and crashing processes):

``` {.wiki}
    "cache-size-mb": 1,
    "open-file-limit": 32,
```

The cache size is by default 2 MiB and the open file limit is by default
32.

To minimize the number of connections you could decide to forward TCP
traffic only and not UDP traffic.

Watchdog
--------

It may be necessary to disable the watchdog by adding this line to for
example *rc.custom*:

``` {.wiki}
    echo "disable">/dev/watchdog
```

Links
-----

-   <a href="http://transmissionbt.com/" class="ext-link"><span class="icon">​</span>Transmission</a>
    (external)
-   <a href="https://trac.transmissionbt.com/wiki/EditConfigFiles" class="ext-link"><span class="icon">​</span>Editing Configuration Files</a>
    (external)
-   <a href="http://trac.transmissionbt.com/wiki/Scripts/BlockListUpdater" class="ext-link"><span class="icon">​</span>Block List Updater Script</a>
    (external)
-   <a href="http://en.wikipedia.org/wiki/Micro_Transport_Protocol" class="ext-link"><span class="icon">​</span>Wikipedia about µTP</a>
-   <a href="http://code.google.com/p/transmisson-remote-gui/" class="ext-link"><span class="icon">​</span>Transmission Remote GUI</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](transmission.en%3Faction=diff&version=14.html "Version 14 von M66B: Added link")
<a href="/timeline?from=2011-05-18T08%3A32%3A53Z&amp;precision=second" class="timeline" title="Siehe Journal am 18.05.2011 08:32:53">vor 7 Jahren</a>]{}
[Zuletzt geändert am 18.05.2011 08:32:53]

</div>

</div>

</div>
