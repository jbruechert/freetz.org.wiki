<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

FREETZMOUNT
===========

1.  Replaces and deselects usb-storage patch. The names of USB storage
    directories can be defined by WebIF (default: uStorXY) or by volume
    LABEL.
2.  Replaces and deselects autorun.sh/ autoend.sh patch.
    -   - autorun/ autoend behaviour can be activated/ deactivated via
        WebIF.
    -   - autorun/ autoend are useful to start/ terminate applications
        located on USB devices, e.g. apache, samba or even swapfiles,
        after connecting or before disconnecting of USB devices.
3.  Auto-mounted USB storage devices will be fully accessible, e.g. it
    is now possible to put user home directories (e.g. for FTP) on a
    FAT32-formatted partition and permit shell and FTP users to actually
    write to their own home directories.
4.  Avoid deleting whole filesystems on USB devices.
5.  Enhanced behaviour during mounting and unmounting.

**Notes:**

1.  fstyp is not needed and can be deselected in Package-Selection →
    Testing.
2.  You should not externalize ef2progs or blkid onto the same USB
    device(s) which you later want to use freetzmount for.

Further information (in German) is available in the following threads of
the IP-Phone forum:

-   <a href="http://www.ip-phone-forum.de/showthread.php?t=200293" class="ext-link"><span class="icon">​</span>FREETZMOUNT: Mounten ohne 1000 und ein Mal zu patchen</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=200293" class="ext-link"><span class="icon">​</span>/etc/hotplug/run_mount modifizieren</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=181859" class="ext-link"><span class="icon">​</span>Skript für immer gleiche Mountpoints (auch nach Verlust des Mounts)</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](freetzmount.en%3Faction=diff&version=2.html "Version 2 von ao: minor correction")
<a href="/timeline?from=2010-06-25T08%3A17%3A40Z&amp;precision=second" class="timeline" title="Siehe Journal am 25.06.2010 08:17:40">vor 8 Jahren</a>]{}
[Zuletzt geändert am 25.06.2010 08:17:40]

</div>

</div>

-   Tags
-   [patches](../patches.html)

</div>
