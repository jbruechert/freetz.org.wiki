<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Onlinechanged
=============

Dieses Feature ist ab
<a href="/changeset/2850" class="changeset" title="* Add patch that enhances posibilities of /bin/onlinechanged (proposals by ...">r2850</a>
(trunk) in Freetz und wurde implementiert weil AVM in der Firmware
54.04.67 das Verhalten von /bin/onlinechanged geändert hat. Bisher
handelte sich bei /bin/onlinechanged um ein Symlink auf das Skript
/var/tmp/onlinechanged. Die Entstehung kann in Ticket \#271
(<a href="/ticket/271" class="closed ticket" title="defect: Changed behaviour of /bin/onlinechanged in 54.04.63-12365 (closed: fixed)">#271</a>)
nachverfolgt werden.

Um das Verhalten zu vereinheitlichen gilt ab
<a href="/changeset/2850" class="changeset" title="* Add patch that enhances posibilities of /bin/onlinechanged (proposals by ...">r2850</a>
für /bin/onlinechanged: Beim Wechsel des Online Status wird das Skript
vom multid mit online bzw. offline als Parameter aufgerufen und ruft
dann selbst folgende Skripte auf:

  ---- ----------------------------- ------------------------------------
  1.   /var/tmp/onlinechanged        Kompatibilität zum alten Verhalten
  2.   /etc/onlinechanged/\*         neues AVM Verhalten
  3.   /tmp/flash/onlinechanged/\*   Skripte im Freetz Flash
  ---- ----------------------------- ------------------------------------

Ein Skript in /etc/onlinechanged könnte zum Beispiel folgendermaßen
aussehen:

<div class="code">

    #!/bin/sh

    case "$1" in
       online )
              /etc/init.d/rc.package online
          ;;
              
       offline ) 
             /etc/init.d/rc.package offline
          ;;
    esac

</div>

An application: update external IP-address for dnsd:

``` {.wiki}
EXTIP="`/usr/bin/get_ip -d`"
sed "s/#EXTIP#/$EXTIP/g"</tmp/flash/dnsd/dnsd_template.conf >/tmp/flash/dnsd/dnsd.conf
modsave
/etc/init.d/rc.dnsd restart
logger -t dnsd "IP set to $EXTIP"
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](onlinechanged%3Faction=diff&version=2.html "Version 2 von M66B: Added application example")
<a href="/timeline?from=2011-04-27T10%3A47%3A43Z&amp;precision=second" class="timeline" title="Siehe Journal am 27.04.2011 10:47:43">vor 7 Jahren</a>]{}
[Zuletzt geändert am 27.04.2011 10:47:43]

</div>

</div>

</div>
