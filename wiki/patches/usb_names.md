<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Patch USB storage names, make FAT filesystems world-writable, automount feature
===============================================================================

Hinter diesem Menüpunkt verstecken sich gleich eine ganze Reihe von
Modifikationen. Einige davon sind auch bereits per Default aktiviert -
es ist empfehlenswert, sie auch aktiviert zu lassen!

Was passiert nun im einzelnen?

-   das USB-Storage Verzeichnis wird umbenannt in uStorXY
-   auf automatisch eingebundene USB Speichermedien besteht voller
    Zugriff - man kann also z.B. auch "home directories" (z.B. für FTP)
    hier anlegen, und den betroffenen Benutzern dort Schreibzugriff
    geben
-   das (versehentliche) Löschen des gesamten USB Dateisystems wird
    unterbunden

Dieser Patch ist in freetzmount eingeflossen und steht nicht mehr zur
Verfügung.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](usb_names%3Faction=diff&version=2.html "Version 2 von oliver: Add hint to freetzmount")
<a href="/timeline?from=2011-03-21T15%3A52%3A39Z&amp;precision=second" class="timeline" title="Siehe Journal am 21.03.2011 15:52:39">vor 7 Jahren</a>]{}
[Zuletzt geändert am 21.03.2011 15:52:39]

</div>

</div>

-   Tags
-   [patches](../patches.html)

</div>
