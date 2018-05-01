<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Vorteile](exec_autorun.html#Vorteile)
2.  [Nachteile](exec_autorun.html#Nachteile)

</div>

Execute autorun.sh/autoend.sh script on (un)mount
=================================================

Diese Funktion kann recht praktisch sein - birgt jedoch auch ihre
Tücken: Hat man "Automount" aktiviert, werden z.B. neu angesteckte
USB-Sticks automatisch eingebunden (Fachjargon: "gemountet"), und stehen
somit sofort zur Verfügung. Erlaubt man jetzt auch noch "Autorun", wird
eine im Wurzelverzeichnis des Sticks (also /var/media/ftp/uStorXY/)
befindliche `autorun.sh` anschließend auch ohne Rückfrage ausgeführt
(sowie `autoend.sh` beim Auswerfen des Sticks über das AVM WebIF).

> ![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Falls ein
> Dateisystem mit Berechtigungen genutzt wird, müssen die Dateien
> ausführbar gemacht werden.

Diese Vor- und Nachteile sollten vor der Entscheidung abgewogen werden:

Vorteile
--------

-   zusätzliche Module können durch einfaches Einstecken des Sticks
    geladen werden
-   Aktionen können ausgelöst werden - z.B. bei Einstecken eines Sticks
    mit MP3 Dateien den MediaServer informieren, o.ä.

Nachteile
---------

-   ![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) ein "böser
    Bube" könnte auf diese Weise in die Box eindringen, ohne das
    Passwort zu kennen - sofern er "physischen Zugang" hat (also ein
    USB-Gerät an die Box anschließen, bzw. ein für diesen Zweck ständig
    verwendetes Medium modifizieren kann)

Hinweis
=======

Dieser Patch ist in
<a href="freetzmount.html" class="wiki">Freetzmount</a> eingeflossen.
Hier können die Einstellungen dazu im Webinterface vorgenommen werden.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](exec_autorun%3Faction=diff&version=6.html "Version 6 von oliver: Update hint to freetzmount")
<a href="/timeline?from=2011-03-21T15%3A53%3A42Z&amp;precision=second" class="timeline" title="Siehe Journal am 21.03.2011 15:53:42">vor 7 Jahren</a>]{}
[Zuletzt geändert am 21.03.2011 15:53:42]

</div>

</div>

-   Tags
-   [patches](../patches.html)

</div>
