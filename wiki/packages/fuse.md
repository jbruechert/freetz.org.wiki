<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

FUSE
====

**<a href="http://de.wikipedia.org/wiki/Filesystem_in_Userspace" class="ext-link"><span class="icon">​</span>FUSE</a>**
(<a href="http://de.wikipedia.org/wiki/Dateisystem" class="ext-link"><span class="icon">​</span>Filesystem</a>
in
<a href="http://de.wikipedia.org/wiki/Userspace" class="ext-link"><span class="icon">​</span>Userspace</a>)
ist ein
<a href="http://de.wikipedia.org/wiki/Kernel-Modul" class="ext-link"><span class="icon">​</span>Kernel-Modul</a>,
das es ermöglicht, Dateisystem-Treiber aus dem
<a href="http://de.wikipedia.org/wiki/Betriebssystemkern" class="ext-link"><span class="icon">​</span>Kernel-Mode</a>
in den
<a href="http://de.wikipedia.org/wiki/Ring_(CPU)" class="ext-link"><span class="icon">​</span>User-Mode</a>
zu verlagern. Auf diese Weise können auch nicht-priviligierte Benutzer
(also jene, die nicht *root* heißen) Dateisysteme einbinden bzw.
erstellen. Die *FUSE* Module agieren quasi als "Bridge" zu den
Kernel-Schnittstellen.

*FUSE* lässt sich besonders gut einsetzen, um virtuelle Dateisysteme zu
verwirklichen. Anders als bei traditionellen Dateisystemen, die sich um
das Speichern und Laden von Daten auf der Disk zu kümmern haben,
speichern virtuelle Dateisysteme selbst keine Daten. Sie sind vielmehr
eine "View" oder "Übersetzung" eines bereits existierenden Datei- oder
Speichersystems. Im Prinzip kann jede für *FUSE* verfügbare Resource als
Dateisystem exportiert werden.

In Freetz basiert z.B. das <a href="ntfs-3g.html" class="wiki">NTFS</a>
Paket auf *FUSE*.

Weiterführende Links
--------------------

-   <a href="http://de.wikipedia.org/wiki/Filesystem_in_Userspace" class="ext-link"><span class="icon">​</span>Wikipedia: FUSE</a>
-   <a href="http://fuse.sourceforge.net/" class="ext-link"><span class="icon">​</span>FUSE Project Homepage</a>
    (Sourceforge)
-   <a href="http://fuse.sourceforge.net/wiki/index.php/FileSystems" class="ext-link"><span class="icon">​</span>Official list of FUSE filesystems</a>
-   <a href="http://www.ibm.com/developerworks/linux/library/l-fuse/" class="ext-link"><span class="icon">​</span>Develop your own filesystem with FUSE</a>
-   s3fslite für Freetz:
    <a href="/ticket/796" class="new ticket" title="addition: New package &#39;s3fs&#39; (almost) (new)">#796</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](fuse%3Faction=diff&version=3.html "Version 3 von oliver: Fix link")
<a href="/timeline?from=2010-05-27T12%3A54%3A25Z&amp;precision=second" class="timeline" title="Siehe Journal am 27.05.2010 12:54:25">vor 8 Jahren</a>]{}
[Zuletzt geändert am 27.05.2010 12:54:25]

</div>

</div>

-   Tags
-   [filesystem](/tags/filesystem)
-   [packages](../packages.html)

</div>
