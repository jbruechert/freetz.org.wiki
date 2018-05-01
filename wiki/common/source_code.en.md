<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Source code
===========

The Freetz source code is managed in a
<a href="http://subversion.apache.org" class="ext-link"><span class="icon">​</span>Subversion</a>
repository. Subversion is generally abbreviated by SVN.

Developer version (trunk)
-------------------------

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) This version
is only for experienced users and developers who know how to help
themselves! The trunk changes continuously and might temporarily contain
bugs or not work at all.

Check out from SVN:

``` {.wiki}
$ svn co http://svn.freetz.org/trunk                     <--- check out current trunk revision
$ svn co http://svn.freetz.org/trunk trunk_7843 -r 7843  <--- check out specific trunk revision (here: 7843) into subdirectory
                                                              "trunk_7843", so as not to overwrite the current trunk directory
```

Check out from Git
(![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Git is not
the leading system and is officially unsupported presently. We provide
it "as is" for test purposes.):

``` {.wiki}
$ git clone https://github.com/Freetz/freetz.git freetz-devel  <--- freetz-devel: local copy of Git repository
```

Updates
-------

How to update an existing local SVN repository (here: developer
version):

``` {.wiki}
$ cd trunk
$ svn up         <--- update to current revision
$ svn up -r 7843 <--- update to specific revision (here: 7843)
```

How to update an existing local Git repository (here: developer
version):

``` {.wiki}
$ cd freetz-devel
$ git pull
```

Stable version
--------------

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) **The "stable"
version is not maintained anymore. Newer boxes as well as firmwares are
not available there. Please use whenever possible the trunk as mentioned
above.** ![/!\\](../../chrome/wikiextras-icons-16/exclamation.png)

For some box types no firmware is available on AVM servers. Help
yourself using this [info](../FAQ.html#Couldnotdownloadfirmwareimage).

Depending on your hardware type you need one of the following Freetz
versions:

**freetz-2.0**: current stable version (list of supported boxes and
[firmware versions])

``` {.wiki}
$ svn co http://svn.freetz.org/branches/freetz-stable-2.0
```

**ds-0.2.9-p8** (kernel 2.4): for very old boxes which do not get AVM
firmware updates anymore (more
<a href="http://www.ip-phone-forum.de/showthread.php?t=135253" class="ext-link"><span class="icon">​</span>info</a>)

``` {.wiki}
$ svn co http://svn.freetz.org/tags/ds-0.2.9-p8
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](source_code.en%3Faction=diff&version=5.html "Version 5 von er13: update git-repository URL")
<a href="/timeline?from=2016-04-09T09%3A12%3A00Z&amp;precision=second" class="timeline" title="Siehe Journal am 09.04.2016 09:12:00">vor 23 Monaten</a>]{}
[Zuletzt geändert am 09.04.2016 09:12:00]

</div>

</div>

</div>
