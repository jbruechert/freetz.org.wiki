<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Mit diesem Patch werden 2 zusätzliche frei verwendbare rules erstellt
und nach /tmp/flash/mod/ verlinkt. Diese können mit dem Webinterface in
einem Unterpunkt von "Freetz" bearbeitet werden.

-   first (00-custom.rules): wird vor allen Regeln von AVM ausgeführt
-   final (99-custom.rules): wird nach allen Regeln von AVM ausgeführt

Damit können USB Geräte fest zugeordnet werden:

``` {.wiki}
SUBSYSTEMS=="usb", KERNEL=="ttyUSB*", ATTRS{serial}=="7CF6976", SYMLINK+="reader1"
SUBSYSTEMS=="usb", KERNEL=="ttyUSB*", ATTRS{serial}=="FDF4F0D", SYMLINK+="reader2"
SUBSYSTEMS=="usb", KERNEL=="ttyUSB*", ATTRS{serial}=="40ABBFF", SYMLINK+="lcd1"
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](custom_udev_rules%3Faction=diff&version=3.html "Version 3 von cuma")
<a href="/timeline?from=2012-01-13T00%3A07%3A06Z&amp;precision=second" class="timeline" title="Siehe Journal am 13.01.2012 00:07:06">vor 6 Jahren</a>]{}
[Zuletzt geändert am 13.01.2012 00:07:06]

</div>

</div>

</div>
