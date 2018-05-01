<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

FritzBox als Printserver für mehrere Drucker
============================================

Dieser Patch baut auf der Idee aus
<a href="http://www.ip-phone-forum.de/showthread.php?t=161756&amp;p=1075666" class="ext-link"><span class="icon">​</span>diesem Beitrag</a>
auf, angeschlossene Drucker und den jeweiligen Printserver-Port mittels
des physikalischen USB-Ports aneinander zu koppeln. Damit ist eine feste
Zuordnung gewährleistet.

Da der AVM-Printserver jeweils zwei Ports belegt (n+1), wird immer ein
Port übersprungen:\

``` {.wiki}
phys. USB-Port 0 => Port 9100
phys. USB-Port 1 => Port 9102
phys. USB-Port 2 => Port 9104
...
```

Alle Drucker sollten an dem gleichen USB-Hub angeschlossen werden.
Prinzipiell sind mit Einschränkungen aber auch unterschiedliche Hubs
möglich.

In der Übersicht "USB-Geräte" werden alle angeschlossenen Drucker mit
den vergebenen Printserver-Ports aufgelistet.

Der Drucker am phys. USB-Port 0 (Port 9100) wird zudem - sofern
angeschlossen - immer als Standard-Drucker (Device-Node /dev/usblp0)
registriert. Das macht spätestens dann Sinn, wenn die Fritz Box mal
eigene Druckfunktionen (wie z.B. einen direkten Faxausdruck) mitbringen
sollte.

Einschränkungen
---------------

Der dargestellte Druckerstatus wechselt beliebig zwischen den
angeschlossenen Druckern.

—by IPPF User thimo

Weiterführende Links
--------------------

-   <a href="http://www.ip-phone-forum.de/showthread.php?t=161756" class="ext-link"><span class="icon">​</span>http://www.ip-phone-forum.de/showthread.php?t=161756</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=195811" class="ext-link"><span class="icon">​</span>http://www.ip-phone-forum.de/showthread.php?t=195811</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](multpile_printers%3Faction=diff&version=1.html "Version 1 von oliver: Add ippf post to multiple_printers page")
<a href="/timeline?from=2011-03-21T15%3A58%3A31Z&amp;precision=second" class="timeline" title="Siehe Journal am 21.03.2011 15:58:31">vor 7 Jahren</a>]{}
[Zuletzt geändert am 21.03.2011 15:58:31]

</div>

</div>

-   Tags
-   [patches](../patches.html)

</div>
