<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Bedienung](dtach.html#Bedienung)
2.  [Weiterführende Links](dtach.html#WeiterführendeLinks)

</div>

dtach
=====

*"dtach is a free (GPL'ed) program for POSIX-compliant OSs intended to
provide similar functionality to that of the GNU Project's Screen, but
stripping out what the developer (Ned T. Crigler) considers to be
unneeded features to provide a much slimmer product; in addition, it is
intended to interfere less with key bindings than Screen does."*
(source: Wikipedia - see below)

*Dtach* is a tiny program that emulates the detach feature of
*<a href="screen.html" class="wiki">screen</a>*, allowing you to run a
program in an environment that is protected from the controlling
terminal and attach to it later. It was introduced in Freetz trunk
<a href="/changeset/2636" class="changeset" title="add new package: dtach (detaches a program from the terminal, similar to ...">2636</a>
by whoopie. It is smaller than the aforementioned *screen*.

Bedienung
---------

Erstellen einer neuen dtach-Session am Beispiel von
<a href="mcabber.html" class="wiki">mcabber</a>:

``` {.wiki}
dtach -c /tmp/mcabber.dtach mcabber
```

Erstellen einer neuen dtach-Session, aber direkt wieder die Session
verlassen bzw. im Hintergrund starten:

``` {.wiki}
dtach -n /tmp/mcabber.dtach mcabber
```

Mit "*Strg + \\*" kann man die Session verlassen.

Wieder in die Session "einklinken":

``` {.wiki}
dtach -a /tmp/mcabber.dtach
```

Weiterführende Links
--------------------

-   <a href="http://dtach.sourceforge.net" class="ext-link"><span class="icon">​</span>Sourceforge-Projektseite (Englisch)</a>
-   <a href="http://en.wikipedia.org/wiki/Dtach" class="ext-link"><span class="icon">​</span>Wikipedia (Englisch)</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=176923" class="ext-link"><span class="icon">​</span>Thread for discussion in IP-Phone-Forum.de</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](dtach%3Faction=diff&version=5.html "Version 5 von oliver: Add dtach example by Whoopie")
<a href="/timeline?from=2009-11-20T08%3A43%3A18Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.11.2009 08:43:18">vor 8 Jahren</a>]{}
[Zuletzt geändert am 20.11.2009 08:43:18]

</div>

</div>

-   Tags
-   [console](/tags/console)
-   [packages](../packages.html)
-   [tools](/tags/tools)

</div>
