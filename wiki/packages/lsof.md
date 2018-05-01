<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

lsof
====

Mit `lsof` lässt sich feststellen, welche Dateien wo und von wem gerade
geöffnet sind. Dies kann sehr hilfreich sein, wenn man z.B. ein
angeschlossenes Wechselmedium (USB-Stick oder USB-Festplatte) von der
Box entfernen will, sich das Dateisystem aber nicht "unmounten" lässt,
weil es noch in Benutzung ist ("still in use") - mount sagt einem ja
nur, dass dem so sei, gibt aber keine Details bekannt.

Beispiel:

``` {.wiki}
# lsof /var
COMMAND     PID     USER   FD   TYPE DEVICE SIZE/OFF     NODE NAME
syslogd     350     root    5w  VREG  222,5        0 440818 /var/adm/messages
syslogd     350     root    6w  VREG  222,5   339098   6248 /var/log/syslog
cron        353     root  cwd   VDIR  222,5      512 254550 /var -- atjobs
```

Weitere Informationen finden sich u.a. bei
<a href="http://en.wikipedia.org/wiki/Lsof" class="ext-link"><span class="icon">​</span>Wikipedia</a>.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](lsof%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-22T13%3A33%3A21Z&amp;precision=second" class="timeline" title="Siehe Journal am 22.09.2008 13:33:21">vor 9 Jahren</a>]{}
[Zuletzt geändert am 22.09.2008 13:33:21]

</div>

</div>

-   Tags
-   [filesystem](/tags/filesystem)
-   [packages](../packages.html)

</div>
