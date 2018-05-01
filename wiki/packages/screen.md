<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Bedienung](screen.html#Bedienung)
    1.  [aushängen/detach](screen.html#aushängendetach)
    2.  [einhängen/attach](screen.html#einhängenattach)
2.  [PuTTY-Tip: Änderung der Fensterbreite beim Screen-Start
    verhindern](screen.html#PuTTY-Tip:ÄnderungderFensterbreitebeimScreen-Startverhindern)
3.  [Weiterführende Links](screen.html#WeiterführendeLinks)

</div>

screen
======

*"Screen is a full-screen window manager that multiplexes a physical
terminal between several processes, typically interactive shells."*
<a href="http://www.gnu.org/software/screen/" class="ext-link"><span class="icon">​</span>http://www.gnu.org/software/screen/</a>

*screen* erzeugt eine Shell welche auch nach einem Ausloggen bestehen
bleibt und die man aushängen (detach) und sich auch beliebig wieder
einhängen (attach) kann, jedesmal wird dabei der Bildschirm
wiederhergestellt, auch wenn er sich verändert haben sollte.

Bedienung
---------

*screen* kann ohne alles aufgerufen werden und bietet dann eine ganz
normale Shell an. *screen* kann aber auch mit einem Befehl als Argument
aufgerufen werden, woraufhin dieser ausgeführt wird bis er sich selbst
beendet oder der Prozess beendet wird. Oder auch: die Daemon-Version für
Arme (den jeder Prozess ist so im Hintergrund ausführbar ohne als Daemon
programmiert worden zu sein).

### aushängen/detach

Mit *CTRl+A* und dann *D* kann man sich aus einer Shell aushängen die
auch dann im Hintergrund weiterläuft.

### einhängen/attach

Ausserhalb der ausgehängten Shell kann man mit `screen -x` sich in die
Shell einhängen aus der man sich ausgehangen hat (wenn es nur eine gibt)
Mit `screen -list` kann man sich eine Liste der Shells anzeigen die im
Hintergrund laufen. Die Namen (die man mit `screen -t <neuerName>`
ändern kann) werden dazu benutzt mit `screen -r <Name>` ausgewählt zu
werden.

PuTTY-Tip: Änderung der Fensterbreite beim Screen-Start verhindern
------------------------------------------------------------------

Kleiner Tip für *PuTTY*-Benutzer: Beim Starten von *screen* verändert
das Programm gern mal eigenmächtig die Fensterbreite auf 80 Zeichen. Man
kann das entweder durch eine entsprechende Einstellung in *screen*
verhindern (Kommando
<a href="http://lists.gnu.org/archive/html/screen-users/2005-10/msg00006.html" class="ext-link"><span class="icon">​</span>termcapinfo</a>),
wovon ich aber nicht genug verstehe, oder man kann durch eine
*PuTTY*-Einstellung serverseitige Größenänderungen am Terminal verbieten
- siehe Bild. Trotzdem kann man noch clientseitig die Fenstergröße
verändern.

[[[![PuTTY Terminal
Konfiguration](/screenshots/35?width=456&format=raw&height=442)](/screenshots/35?format=raw "PuTTY Terminal Konfiguration")[PuTTY
Terminal Konfiguration]]]

Weiterführende Links
--------------------

-   <a href="http://de.wikipedia.org/wiki/Screen" class="ext-link"><span class="icon">​</span>Screen</a>
    bei Wikipedia

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](screen%3Faction=diff&version=3.html "Version 3 von oliver: revised site")
<a href="/timeline?from=2008-09-21T00%3A04%3A39Z&amp;precision=second" class="timeline" title="Siehe Journal am 21.09.2008 00:04:39">vor 9 Jahren</a>]{}
[Zuletzt geändert am 21.09.2008 00:04:39]

</div>

</div>

-   Tags
-   [console](/tags/console)
-   [packages](../packages.html)
-   [tools](/tags/tools)

</div>
