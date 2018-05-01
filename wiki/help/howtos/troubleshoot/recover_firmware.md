<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Original Firmware wiederherstellen
==================================

Wenn die Box nicht mehr ansprechbar ist, die Power LED leuchtet und die
übrigen LEDs in regelmäßigen Abständen aufblinken, dann kann folgende
Vorgehensweise die Box wieder zum Leben erwecken. In diesen Fällen ist
mtd1 (Kernel + Filesystem) betroffen, nicht mtd3 / mtd4
(![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png) mtd2
auf **KEINEN** Fall anrühren).

1.  Der Computer muss sich im gleichen Subnetz (und auch
    Broadcast-Domäne) wie die Box befinden: 192.168.178.0/24
    (![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png)
    Achtung: Die Boot-IP der Box muss nicht gleich der IP im normalen
    Betrieb sein!)
2.  `make recover`
3.  Den Anweisungen folgen (zur Zeit leider nicht bei allen
    Fritzbox-Typen möglich)

Am bequemsten funktioniert es, wenn nach einem `make` Freetz noch nicht
mit `make clean`, `make dirclean` oder `make distclean` bereinigt wurde,
und noch eine für die Box passende Konfiguartion des Mods vorhanden ist.
In diesem Fall lädt `make recover` die unmodifizierte original Firmware
auf die Box.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](recover_firmware%3Faction=diff&version=2.html "Version 2 von oliver: revised site")
<a href="/timeline?from=2008-09-21T22%3A54%3A15Z&amp;precision=second" class="timeline" title="Siehe Journal am 21.09.2008 22:54:15">vor 9 Jahren</a>]{}
[Zuletzt geändert am 21.09.2008 22:54:15]

</div>

</div>

-   Tags
-   [firmware](/tags/firmware)
-   [howtos](/tags/howtos)

</div>
