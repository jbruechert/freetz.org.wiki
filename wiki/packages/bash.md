<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Bash
====

Bei der **B**ourne **A**gain **Sh**ell handelt es sich um eine
<a href="http://de.wikipedia.org/wiki/Unix-Shell" class="ext-link"><span class="icon">​</span>Unix Shell</a>
- oder, anders ausgedrückt, um einen "Kommandozeilen Interpreter" für
Unix- und Linuxsysteme. Dabei ist die *Bash* nicht einfach irgend eine
Shell, sondern die wohl am meisten verbreitete - und findet sich daher
auch auf fast allen Unix-/Linuxsystemen wieder. *Bash* ist Teil des
<a href="http://de.wikipedia.org/wiki/GNU-Projekt" class="ext-link"><span class="icon">​</span>GNU Projekts</a>.

Der Name wurde absichtlich vieldeutig gewählt. So ist die *Bash* voll
kompatible zur originalen *Bourne Shell* (sh) (also "(schon) wieder eine
Bourne Shell", oder die "Wiedergeborene Shell"). Andere leiten den Namen
vom Verb "to bash" (schlagen) oder auch vom Substantiv "bash" (Feier,
Party, Schlag) ab…

Wie bereits erwähnt, ist die Bash für viele Systeme verfügbar: Unixe,
Linux,
<a href="http://de.wikipedia.org/wiki/Cygwin" class="ext-link"><span class="icon">​</span>Cygwin</a>,
<a href="http://de.wikipedia.org/wiki/MSYS" class="ext-link"><span class="icon">​</span>MSYS</a>
und sogar die
<a href="http://de.wikipedia.org/wiki/Microsoft_Windows_Services_for_UNIX" class="ext-link"><span class="icon">​</span>Microsoft Windows Services for UNIX</a>
gehören dazu. Und hiermit natürlich auch die Freetz Box
![:-?](../../chrome/wikiextras-icons-16/smiley-confuse.png)

Hinweis: Die im Folgenden beschriebene manuelle Anpassung des Prompts
ist seit
<a href="http://trac.freetz.org/changeset/5803" class="ext-link"><span class="icon">​</span>Changeset 5803</a>
(freetz-devel) nicht mehr nötig, da es dort bereits eingebaut ist.

Man kann den sog. Prompt anpassen, also das, was jeweils vor dem Cursor
angezeigt wird. Dazu muss man die Variable PS1 anpassen, was man sehr
bequem über das Freetz-WebGUI unter Einstellungen/.profile machen kann.
Die Bash kennt für den Prompt u.a. folgende Variablen für PS1:

``` {.wiki}
\h : Host name
\H : Host name inklusive Domain
\d : Datum
\t : time Zeit
\u : User Benutzerkennung
\w : Working directory, aktuelles Arbeitsverzeichnis
\l : Terminalname, zum Beispiel tty1
\# : Eingabezeilennummer
\\ : Das Zeichen "\"
```

So lassen sich im Prompt z.B. auch noch User- und Hostname zusätzlich
zum aktuellen Pfad anzeigen:

``` {.wiki}
export PS1="\u@\h \w \$ "
```

Das Resultat mit o.g. Beispiel sieht dann so aus:

``` {.wiki}
root@fb1 /var/mod/root $ 
```

Der Host (die Fritzbox) heisst genauso wie es in der Variable
/proc/sys/kernel/hostname steht, hier also "fb1" (Standard ist
"fritz.box").

Ash
===

Das Ganze funktioniert sowohl für bash (mit diesem Paket installiert)
als auch für ash (Standard in Freetz, ohne zusätzliches Paket), wobei
ash nur folgendes unterstützt:

``` {.wiki}
\h : Host name
\u : User Benutzerkennung
\w : Working directory, aktuelles Arbeitsverzeichnis
\# : Eingabezeilennummer
```

Bash als Loginshell
===================

TODO

Weiterführende Links
--------------------

-   <a href="http://de.wikipedia.org/wiki/Unix-Shell#Die_Bourne-Again-Shell" class="ext-link"><span class="icon">​</span>Wikipedia Artikel</a>
-   <a href="http://en.wikipedia.org/wiki/Bash" class="ext-link"><span class="icon">​</span>Englischer Wikipedia Artikel</a>
    mit umfangreicheren Details
-   <a href="http://www.gnu.org/software/bash/bash.html" class="ext-link"><span class="icon">​</span>Homepage der Bash</a>
-   <a href="http://tldp.org/LDP/Bash-Beginners-Guide/html/index.html" class="ext-link"><span class="icon">​</span>Bash Guide</a>
    for Beginners
-   <a href="http://tldp.org/LDP/abs/html/index.html" class="ext-link"><span class="icon">​</span>ABS</a> -
    der **A**dvanced **B**ash **S**cripting Guide
-   <a href="http://bashscripts.org/" class="ext-link"><span class="icon">​</span>Bash Online Forum</a>
-   <a href="http://linuxwiki.de/Bash" class="ext-link"><span class="icon">​</span>bash - Die Bourne again shell im LinuxWiki</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](bash%3Faction=diff&version=6.html "Version 6 von ao")
<a href="/timeline?from=2010-11-05T18%3A33%3A16Z&amp;precision=second" class="timeline" title="Siehe Journal am 05.11.2010 18:33:16">vor 7 Jahren</a>]{}
[Zuletzt geändert am 05.11.2010 18:33:16]

</div>

</div>

-   Tags
-   [console](/tags/console)
-   [packages](../packages.html)

</div>
