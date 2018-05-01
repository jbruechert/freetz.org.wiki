<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Einfache TCP-Verbindungen (rawmsg)
==================================

``` {.wiki}
  Usage: rawmsg [OPTION]... <HOST> <template> [<param>]...
         rawmsg [OPTION]... -t <template> <host> [<param>]...
  Send a message over a plain TCP connection.
  
    -t, --template=FORMAT  use this printf-style template to build the message,
                           all following parameters are filled in
    -d, --default=CODE     default for first parameter (eval'ed later)
    -p, --port=PORT        use a special target port (default 80)
    -w, --timeout=SECONDS  set connect timeout (default 3)
        --help             show this help
```

------------------------------------------------------------------------

![&lt;!&gt;](../../../../chrome/wikiextras-icons-16/exclamation-red.png)
Die **folgenden Funktionen basieren** auf `rawmsg` und unterstützen
daher dieselben Optionen. Passend für den entsprechenden Empfänger sind
URL-Template (`-t`), die Standard-Nachricht (`-d`) und der Port (`-p`)
schon vorbelegt.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](rawmsg%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-20T17%3A01%3A28Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.09.2008 17:01:28">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.09.2008 17:01:28]

</div>

</div>

</div>
