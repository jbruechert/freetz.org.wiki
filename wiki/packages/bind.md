<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

bind
====

Mit
<a href="http://isc.org/software/bind" class="ext-link"><span class="icon">​</span>bind</a>
(Berkeley Internet Name Daemon) kann ein DNS-Server zur IP- und
Namensauflösung betrieben werden.

[]

### named.conf

Die möglichen Optionen können der Manpage oder den vielen Internetseiten
entnommen werden.

Minimal *named.conf*:

``` {.wiki}
options {
    directory "/var/media/ftp/uFlash/bind";
    listen-on port 53 { any; };
    allow-query { any; };
    notify no;
};

zone "example.org" in {
      type master;
      file "example.org";
};
```

Minimal zone file */var/media/ftp/uFlash/bind/example.org*:

``` {.wiki}
$TTL 300
@       IN      SOA     @ example.org. (
                        2011032701      ;serial
                        300             ;refresh
                        300             ;retry
                        300             ;expire
                        300             ;minimum
                        )

        IN      NS      ns.example.org.
*       IN      A       85.214.209.234
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](bind%3Faction=diff&version=4.html "Version 4 von cuma")
<a href="/timeline?from=2011-03-29T16%3A45%3A30Z&amp;precision=second" class="timeline" title="Siehe Journal am 29.03.2011 16:45:30">vor 7 Jahren</a>]{}
[Zuletzt geändert am 29.03.2011 16:45:30]

</div>

</div>

</div>
