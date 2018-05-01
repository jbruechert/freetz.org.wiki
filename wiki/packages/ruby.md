<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Ruby
====

**<a href="http://www.ruby-lang.org/de/" class="ext-link"><span class="icon">​</span>Ruby</a>**
ist eine dynamische Programmiersprache mit dem Fokus auf Produktivität
und Einfachheit. Es verfügt über eine elegante Syntax, die sich
natürlich liest und einfach zu schreiben ist. Und dann ist das Ganze
natürlich auch noch Open Source…

Das *Ruby* Paket enthält:

-   den *Ruby* Interpreter (ca. 800kb "stripped size")
-   die interaktive *Ruby* Konsole (`irb`)
-   das komplette *Ruby*
    <a href="http://de.wikipedia.org/wiki/Programmierschnittstelle" class="ext-link"><span class="icon">​</span>API</a> -
    also alle `*.rb` Module (ca. 4.7MB)
-   alle zugehörigen `*.so` Erweiterungs-Bibliotheken (ca. 1MB)\
    *Diese können auch statisch gelinkt oder weggelassen werden, aber
    dafür gibt es (noch?) keinen Eintrag in
    <a href="../help/howtos/common/install/menuconfig.html" class="wiki">menuconfig</a>.
    Wer dies also machen möchte, muss es "zu Fuß" nach den Angaben in
    der `README` Datei tun.*

Das summiert sich auf ca. 5.5MB für alle installierten Dateien, wobei
man ungewünschte noch manuell entfernen kann (dies muss nach
`make precompiled`, jedoch vor `make` passieren). Klingt jetzt echt
fett, aber: *Ruby* Module lassen sich wunderbar packen, so dass die
"volle Ladung" im gepackten Squash nur noch ca. 1.3MB Platz benötigt.
Wer also eine Box mit "mehr Speicher" (ab 8MB aufwärts) benutzt, kann
*Ruby* also durchaus auch in der Firmware selbst unterbringen. Naja,
u.U. muss dafür so einiges anderes weggelassen werden
![:-)](../../chrome/wikiextras-icons-16/smiley.png)

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) **Achtung:**
Auf dem "Build-Host" muss die gleiche *Ruby* Version installiert sein,
die man für die Box bauen möchte!

Weiterführende Links
--------------------

-   <a href="http://www.ruby-lang.org/de/" class="ext-link"><span class="icon">​</span>Ruby Homepage</a>
-   <a href="http://de.wikipedia.org/wiki/Ruby_(Programmiersprache)" class="ext-link"><span class="icon">​</span>Wikipedia Artikel</a>
-   <a href="http://de.wikibooks.org/wiki/Ruby-Programmierung" class="ext-link"><span class="icon">​</span>WikiBooks: Ruby Programmierung</a>

------------------------------------------------------------------------

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](ruby%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-25T09%3A07%3A15Z&amp;precision=second" class="timeline" title="Siehe Journal am 25.09.2008 09:07:15">vor 9 Jahren</a>]{}
[Zuletzt geändert am 25.09.2008 09:07:15]

</div>

</div>

-   Tags
-   [packages](../packages.html)
-   [programming](/tags/programming)

</div>
