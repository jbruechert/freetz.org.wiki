<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Wiki Bearbeitung - Tipps und
    Tricks](../wikiedit.html#WikiBearbeitung-TippsundTricks)
    1.  [Erste Schritte](../wikiedit.html#ErsteSchritte)
    2.  [Weitere Lektüre](../wikiedit.html#WeitereLektüre)
2.  [Wiki Goodies](goodies.html#WikiGoodies)
    1.  [Smileys](goodies.html#Smileys)
    2.  [Symbols](goodies.html#Symbols)
    3.  [Entities](goodies.html#Entities)
3.  [Formatierungs-Guidelines](formatting_guide.html#Formatierungs-Guidelines)
    1.  [Beispiel-Artikel](formatting_guide.html#Beispiel-Artikel)
    2.  [Inhaltsverzeichnis](formatting_guide.html#Inhaltsverzeichnis)
    3.  [Überschriften](formatting_guide.html#Überschriften)
    4.  [Artikeltext](formatting_guide.html#Artikeltext)
    5.  [Screenshots](formatting_guide.html#Screenshots)
    6.  [Besondere
        Formatierungen](formatting_guide.html#BesondereFormatierungen)
    7.  [Weiterführende
        Links](formatting_guide.html#WeiterführendeLinks)
    8.  [Tags](formatting_guide.html#Tags)
4.  [Tabellen](tables.html#Tabellen)
    1.  [Überblick der verschiedenen
        Formate](tables.html#ÜberblickderverschiedenenFormate)
        1.  [Standard](tables.html#Standard)
        2.  [RST](tables.html#RST)
        3.  [MediaWiki](tables.html#MediaWiki)
    2.  [Anwendung: Wie erstelle ich eine
        Tabelle?](tables.html#Anwendung:WieerstelleicheineTabelle)
        1.  [Standard](tables.html#Standard1)
        2.  [RST](tables.html#RST1)
        3.  [MediaWiki](tables.html#MediaWiki1)
            1.  [Einfaches Beispiel](tables.html#EinfachesBeispiel)
            2.  [komplexeres Beispiel](tables.html#komplexeresBeispiel)
5.  [Inhaltsverzeichnis erstellen
    (lassen)](toc.html#Inhaltsverzeichniserstellenlassen)
    1.  [Unterseiten einbeziehen](toc.html#Unterseiteneinbeziehen)
    2.  [Ebenentiefe einschränken](toc.html#Ebenentiefeeinschränken)
    3.  [Mehrere TOC Blöcke](toc.html#MehrereTOCBlöcke)
    4.  [Weitere Möglichkeiten](toc.html#WeitereMöglichkeiten)
6.  [Tagging](tagging.html#Tagging)
    1.  [Was und wozu sind Tags?](tagging.html#WasundwozusindTags)
    2.  [Wie vergibt man Tags?](tagging.html#WievergibtmanTags)
    3.  [Welche Tags sollte man
        vergeben?](tagging.html#WelcheTagssolltemanvergeben)
    4.  [Was ist noch zu beachten?](tagging.html#Wasistnochzubeachten)
7.  [Screenshots](screenshots.html#Screenshots)
    1.  [Screenhots hochladen](screenshots.html#Screenhotshochladen)
    2.  [Screenhots finden](screenshots.html#Screenhotsfinden)
        1.  [Screenshot Matrix](screenshots.html#ScreenshotMatrix)
        2.  [Screenshots Liste](screenshots.html#ScreenshotsListe)
    3.  [Screenshots
        referenzieren](screenshots.html#Screenshotsreferenzieren)

</div>

Tabellen
========

Auch hier haben wir dem "schnöden Standard" ein wenig nachgeholfen - und
so gibt es verschiedene Möglichkeiten der Tabellen-Formatierung. Den
einzelnen Details möchte ich eine kurze Übersicht voranstellen:

Überblick der verschiedenen Formate
-----------------------------------

### Standard

Den Standard haben wir ein klein wenig "aufgebohrt", sodass er im
Allgemeinen ausreichen sollte. Hier stehen innerhalb der einzelnen
Zellen alle Trac-Wiki Formatierungen zur Verfügung - dafür gestaltet es
sich etwas schwieriger, Zeilenumbrüche einzubringen oder Zellen zu
verbinden. Normalerweise ist dieses Format jedoch die erste Wahl.

### RST

<a href="http://de.wikipedia.org/wiki/ReStructuredText" class="ext-link"><span class="icon">​</span>Re-Structured Text</a>
bietet bei relativ einfacher Syntax zahlreiche zusätzliche
Formatierungsmöglichkeiten (siehe auch
<a href="../../WikiRestructuredText.html#BiggerReSTExample" class="wiki">hier</a>.
Dafür sind innerhalb eines solchen Blocks keinerlei Wiki-Markups möglich
- womit RST für viele Dinge nicht in Frage kommt.

### MediaWiki

Da wir auch das
<a href="http://trac-hacks.org/wiki/MediaWikiPluginMacro" class="ext-link"><span class="icon">​</span>MediaWiki Plugin</a>
eingebunden haben, bieten sich damit zahlreiche zusätzliche
Möglichkeiten. Aber auch hier gilt: Trac-Wiki Syntax ist innerhalb eines
Media-Wiki Blocks nicht möglich.

Anwendung: Wie erstelle ich eine Tabelle?
-----------------------------------------

### Standard

Mit dem Trac-Wiki Standard (in gepatchter Form
![;)](../../../chrome/wikiextras-icons-16/smiley-wink.png)) ist dies am
einfachsten möglich:

``` {.wiki}
|||   ||| 1 ||| 2 ||| 3 ||
||| A ||  X ||    ||  X ||
||| B ||    ||  X ||    ||
||| C ||  X ||  X ||    ||
```

wird zu

  ----- ----- ----- -----
  |     | 1   | 2   | 3
  | A   X           X
  | B         X     
  | C   X     X     
  ----- ----- ----- -----

### RST

Hier sieht das ein wenig anders aus:

``` {.wiki}
{{{
#!rst
=====  =====  ======
   Inputs     Output
------------  ------
  A      B    A or B
=====  =====  ======
False  False  False
True   False  True
False  True   True
True   True   True
=====  =====  ======
}}}
```

Wird zu

<div class="document">

Inputs
Output
A
B
A or B
False
False
False
True
False
True
False
True
True
True
True
True

</div>

### MediaWiki

Hier haben wir auch wieder zahlreiche Möglichkeiten - von denen hier nur
zwei aufgezeigt werden sollen:

#### Einfaches Beispiel

Gibt man folgendes ein:

``` {.wiki}
{{{
#!mediawiki
{|class="table"
|-
! Überschrift 1. Spalte
! Überschrift 2. Spalte
|-
| Inhalt 1.Zeile 1.Spalte
| Inhalt 1.Zeile 2.Spalte
|}
}}}
```

kommt dabei das heraus:

  Überschrift 1. Spalte     Überschrift 2. Spalte
  ------------------------- -------------------------
  Inhalt 1.Zeile 1.Spalte   Inhalt 1.Zeile 2.Spalte

#### komplexeres Beispiel

Zu guter Letzt ein leicht komplexeres Beispiel, bei dem einige
Formatierungen (Hintergrund-Farbe etc.) explizit mit vorgegeben, und
auch ein paar Zellen verbunden werden. Eingegeben wurde also:

``` {.wiki}
{{{
#!mediawiki
{|border="1" cellpadding="2px" style="border-collapse:collapse;border:1px solid #8cacbb;border-width:1px;"
|-
!background-color="#ff0"|'''Überschrift'''
!background-color="#ff0"|'''Zweite Überschrift'''
|-
| Inhalt Zelle 1-1
| Inhalt Zelle 1-2
|-
| colspan="2" align="center"|Verbundene Zellen zentriert
|-
| Inhalt Zelle 3-1
| rowspan="2"|Verbundene Zelle
|-
| Inhalt Zelle 4-1
|}
}}}
```

Und dabei kam folgendes heraus:

**Überschrift**
**Zweite Überschrift**
Inhalt Zelle 1-1
Inhalt Zelle 1-2
Verbundene Zellen zentriert
Inhalt Zelle 3-1
Verbundene Zelle
Inhalt Zelle 4-1

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](tables%3Faction=diff&version=2.html "Version 2 von Izzy")
<a href="/timeline?from=2008-09-20T21%3A48%3A22Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.09.2008 21:48:22">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.09.2008 21:48:22]

</div>

</div>

-   Tags
-   [help](../../help.html)
-   [wikiedit](/tags/wikiedit)

</div>
