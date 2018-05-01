<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Here some examples using the tools for configuration handling to explain
the behavior of the available commands.\

Example to disable the freetz http web-interface (web-server):

+-----------------------------------+-----------------------------------+
| 1.  vi /mod/etc/conf/mod.cfg      | > Change MOD\_HTTPD=’yes’ to      |
| 2.  modconf save mod              | > MOD\_HTTPD=’no’\                |
| 3.  modsave flash                 | > will update/ (create if not     |
|                                   | > existing) /tmp/flash/mod.diff\  |
|                                   | > saves content of /tmp/flash/ to |
|                                   | > tffs, including the new         |
|                                   | > mod.diff file                   |
+-----------------------------------+-----------------------------------+

or use a shortcut for step 2 and 3:

+-----------------------------------+-----------------------------------+
| 2.  modsave                       | > This will update all            |
|                                   | > /tmp/flash/&lt;package&gt;.diff |
|                                   | > files, and save resulting       |
|                                   | > content of /tmp/flash/ to tffs  |
+-----------------------------------+-----------------------------------+

The above steps is to give examples of the available commands.\
\
To more comfortably obtain the same results:

1.  modconf set mod MOD\_HTTPD=no
2.  modconf save mod
3.  modsave flash

or use a shortcut for step 2 and 3:

2.  modsave

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](example_config_handling%3Faction=diff&version=1.html "Version 1 von RomMon")
<a href="/timeline?from=2014-01-25T12%3A52%3A18Z&amp;precision=second" class="timeline" title="Siehe Journal am 25.01.2014 12:52:18">vor 4 Jahren</a>]{}
[Zuletzt geändert am 25.01.2014 12:52:18]

</div>

</div>

</div>
