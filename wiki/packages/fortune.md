<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

fortune
=======

Das Computerprogramm Fortune ist traditionell auf Computern mit Unix
oder Linux als Betriebssystem zu finden. Es existieren aber auch für
Windows entsprechende Programme.\
Seine Funktion besteht darin, "fortune cookies" (Glückskekse) und andere
humorvolle Aphorismen anzuzeigen.\
\
Dank an
<a href="http://www.ip-phone-forum.de/member.php?u=234921" class="ext-link"><span class="icon">​</span>zyrill</a>
für dieses sinnfreie aber äußerst lustige Paket. So macht Konsole wieder
Spaß.\

Paket konfigurieren
-------------------

[[[![Fortune
Einstellungen](/screenshots/220?width=490&format=raw&height=245)](/screenshots/220?format=raw "Fortune Einstellungen")[[Fortune
Einstellungen](/screenshots/220 "Fortune Einstellungen")]]] Falls man
das Paket fortune im menuconfig ausgewählt hat kann man es über das
Webinterface konfigurieren. Dazu ist nur der Pfad mit den Keksen
anzugeben und nach dem Speichern kann man sich sofort an den Sprüchen
erfreuen. Solche fortune-Dateien findet man zum Beispiel
<a href="http://www.freebsd.org/cgi/cvsweb.cgi/src/games/fortune/datfiles/" class="ext-link"><span class="icon">​</span>hier</a>.\

Anzeigen von fortunes beim Konsolen-Login
-----------------------------------------

Meist werden fortunes automatisch beim Systemstart oder Einloggen
gestartet. Das Unix-Shell-Kommando für Fortune ist ***fortune***\
Um dies zu bewerkstelligen, müssen die entsprechenden Befehle in die
*.profile* im HOME-Directory des users eingefügt werden.\
Dies kann zum einen über das Freetz-Webinterface unter *Freetz:.profile*
geschehen, oder über die Konsole in der */var/mod/root/.profile*\
Folgendes reicht dafür aus:

``` {.wiki}
echo
/usr/bin/fortune
echo
```

\
\
Nach erfolgtem Login auf der Box per telnet bzw. ssh begrüßt die Box
euch mit einem zufällig gewählten Glückskeks:

``` {.wiki}
   __  _   __  __ ___ __
  |__ |_) |__ |__  |   /
  |   |\  |__ |__  |  /_

   The fun has just begun...


BusyBox v1.15.3 (2010-01-21 20:22:22 CET) built-in shell (ash)
Enter 'help' for a list of built-in commands.

ermittle die aktuelle TTY
tty is "/dev/pts/0"
Console Ausgaben auf dieses Terminal umgelenkt

GRAMMAR IS NOT A TIME OF WASTE
GRAMMAR IS NOT A TIME OF WASTE
GRAMMAR IS NOT A TIME OF WASTE
GRAMMAR IS NOT A TIME OF WASTE

        Bart Simpson on chalkboard in episode AABF10

/var/mod/root #
```

Weiterführende Links
--------------------

-   <a href="http://en.wikipedia.org/wiki/Fortune_%28Unix%29" class="ext-link"><span class="icon">​</span>fortune auf Wikipedia</a>\
-   <a href="http://linux.die.net/man/6/fortune" class="ext-link"><span class="icon">​</span>fortune man page</a>\
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=196686" class="ext-link"><span class="icon">​</span>IPPF-Thread</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](fortune%3Faction=diff&version=5.html "Version 5 von oliver: Add screenshot")
<a href="/timeline?from=2011-07-04T09%3A21%3A54Z&amp;precision=second" class="timeline" title="Siehe Journal am 04.07.2011 09:21:54">vor 7 Jahren</a>]{}
[Zuletzt geändert am 04.07.2011 09:21:54]

</div>

</div>

-   Tags
-   [packages](../packages.html)

</div>
