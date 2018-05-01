<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Wiki Bearbeitung - Tipps und
    Tricks](../wikiedit#WikiBearbeitung-TippsundTricks)
    1.  [Erste Schritte](../wikiedit#ErsteSchritte)
    2.  [Weitere Lektüre](../wikiedit#WeitereLektüre)
2.  [Wiki Goodies](goodies#WikiGoodies)
    1.  [Smileys](goodies#Smileys)
    2.  [Symbols](goodies#Symbols)
    3.  [Entities](goodies#Entities)
3.  [Formatierungs-Guidelines](formatting_guide#Formatierungs-Guidelines)
    1.  [Beispiel-Artikel](formatting_guide#Beispiel-Artikel)
    2.  [Inhaltsverzeichnis](formatting_guide#Inhaltsverzeichnis)
    3.  [Überschriften](formatting_guide#Überschriften)
    4.  [Artikeltext](formatting_guide#Artikeltext)
    5.  [Screenshots](formatting_guide#Screenshots)
    6.  [Besondere
        Formatierungen](formatting_guide#BesondereFormatierungen)
    7.  [Weiterführende Links](formatting_guide#WeiterführendeLinks)
    8.  [Tags](formatting_guide#Tags)
4.  [Tabellen](tables#Tabellen)
    1.  [Überblick der verschiedenen
        Formate](tables#ÜberblickderverschiedenenFormate)
        1.  [Standard](tables#Standard)
        2.  [RST](tables#RST)
        3.  [MediaWiki](tables#MediaWiki)
    2.  [Anwendung: Wie erstelle ich eine
        Tabelle?](tables#Anwendung:WieerstelleicheineTabelle)
        1.  [Standard](tables#Standard1)
        2.  [RST](tables#RST1)
        3.  [MediaWiki](tables#MediaWiki1)
            1.  [Einfaches Beispiel](tables#EinfachesBeispiel)
            2.  [komplexeres Beispiel](tables#komplexeresBeispiel)
5.  [Inhaltsverzeichnis erstellen
    (lassen)](toc#Inhaltsverzeichniserstellenlassen)
    1.  [Unterseiten einbeziehen](toc#Unterseiteneinbeziehen)
    2.  [Ebenentiefe einschränken](toc#Ebenentiefeeinschränken)
    3.  [Mehrere TOC Blöcke](toc#MehrereTOCBlöcke)
    4.  [Weitere Möglichkeiten](toc#WeitereMöglichkeiten)
6.  [Tagging](tagging#Tagging)
    1.  [Was und wozu sind Tags?](tagging#WasundwozusindTags)
    2.  [Wie vergibt man Tags?](tagging#WievergibtmanTags)
    3.  [Welche Tags sollte man
        vergeben?](tagging#WelcheTagssolltemanvergeben)
    4.  [Was ist noch zu beachten?](tagging#Wasistnochzubeachten)
7.  [Screenshots](screenshots#Screenshots)
    1.  [Screenhots hochladen](screenshots#Screenhotshochladen)
    2.  [Screenhots finden](screenshots#Screenhotsfinden)
        1.  [Screenshot Matrix](screenshots#ScreenshotMatrix)
        2.  [Screenshots Liste](screenshots#ScreenshotsListe)
    3.  [Screenshots
        referenzieren](screenshots#Screenshotsreferenzieren)

</div>

Inhaltsverzeichnis erstellen (lassen)
=====================================

Am rechten Rand ist ja ein Inhaltsverzeichnis zu sehen, welches sich
sogar über mehrere Artikel erstreckt. Dafür wurde ein
<a href="../../TracWikiMacros#AvailableMacros" class="wiki">Makro</a>
verwendet, dessen genaue Syntax sich auf der soeben angegebenen Seite
findet. Damit die Überschrift hier auch auf Deutsch ist, verwenden wir
auf deutschsprachigen Seiten das Argument `heading=Inhaltsverzeichnis` -
als Beispiel für ein einfaches Inhaltsverzeichnis für die aktuell
bearbeitete Seite sähe das dann so aus:

``` {.wiki}
[[TOC(heading=Inhaltsverzeichnis)]]
```

Unterseiten einbeziehen
-----------------------

Es lassen sich auch Unterseiten (oder ganz andere Seiten) mit
einbeziehen, sodass ein Inhaltsverzeichnis entsteht, welches mehrere
Artikel überspannt. Hierzu gibt man die zu indizierenden Seiten explizit
an:

``` {.wiki}
[[TOC(help/wikiedit,help/wikiedit/toc,help/wikiedit/goodies,heading=Inhaltsverzeichnis)]]
```

etwa würde die angegebenen Seiten in das automatische Inhaltsverzeichnis
einbeziehen. Da man auf diese Art allerdings jedesmal, wenn eine neue
Unterseite angelegt wird, das TOC-Makro auf allen beteiligten Seiten
wieder anpassen müsste, geht das auch einfacher:

``` {.wiki}
[[TOC(help/wikiedit,help/wikiedit/*,heading=Inhaltsverzeichnis)]]
```

Das ist der Vorteil eines hierarchischen Wikis: Das *WildCard* "\*"
greift nicht zu weit um sich, sondern bleibt beim Thema.

Ebenentiefe einschränken
------------------------

Werden die Unterseiten dann doch zahlreicher, und die mit dem TOC-Makro
zusammengefassten Überschriften sprengen ob der Schachtelungstiefe die
Seiten (etwa, weil eine oder mehrere Seiten ziemlich viele Überschriften
niedrigerer Ebenen, also quasi "2.1.3.5", haben), lässt sich die
maximale Tiefe der vom TOC-Makro anzuzeigenden Überschriften ebenfalls
einschränken, wozu der Parameter `depth` herangezogen werden kann. Soll
das TOC-Makro also beispielsweise nur die Überschriften der Ebenen 1 und
2 anzeigen, sähe das so aus:

``` {.wiki}
[[TOC(help/wikiedit,help/wikiedit/*,depth=2,heading=Inhaltsverzeichnis)]]
```

Mehrere TOC Blöcke
------------------

Tja, das klappt leider nicht sauber: Das themenüberspannende, jedoch auf
2 Ebenen eingeschränkte TOC-Makro mit einem seitenspezifischen zu
verbinden, welches alle Ebenen umfasst. Auch ein zusätzliches, zweites
TOC-Makro geht gehörig schief: Es positioniert sich nämlich nicht
unterhalb des ersten, sondern unmittelbar links daneben - damit ist von
der Seitenbreite dann nicht mehr viel übrig; ganz davon abgesehen, dass
es ziemlich dämlich aussieht.

Was aber nun tun, wenn ein zweiter Block benötigt wird? Sofern es nur
darum geht, die Überschriften aufzulisten - und es nicht unbedingt der
"schöne gelbe Kasten da rechts" sein muss, bietet das Keyword `inline`
hier Abhilfe:

``` {.wiki}
[[TOC(help/wikiedit,help/wikiedit/*,inline,noheading)]]
```

wäre etwa geeignet, den entsprechenden Index mitten im Artikel - also
so, als hätte man die einzelnen Punkte mit ihren Links selbst abgetippt
- darzustellen.

Weitere Möglichkeiten
---------------------

Es gibt noch weitere Parameter, und somit weitere Möglichkeiten, das
TOC-Makro zu manipulieren. Diese werden auf der
<a href="../../WikiMacros.html" class="wiki">WikiMakros</a> Seite
erläutert.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](toc%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-23T05%3A38%3A15Z&amp;precision=second" class="timeline" title="Siehe Journal am 23.09.2008 05:38:15">vor 9 Jahren</a>]{}
[Zuletzt geändert am 23.09.2008 05:38:15]

</div>

</div>

-   Tags
-   [help](../../help.html)
-   [wikiedit](/tags/wikiedit)

</div>
