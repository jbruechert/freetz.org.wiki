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

Screenshots
===========

Hier möchte ich ein paar Tipps zum Umgang mit Screenshots geben:

Screenhots hochladen
--------------------

[[[![Trac: Screenshots
hochladen](/screenshots/37?width=100&format=raw&height=155)](/screenshots/37?format=raw "Trac: Screenshots hochladen")[[Trac:
Screenshots hochladen](/screenshots/37 "Trac: Screenshots hochladen")]]]
Wer die nötigen Berechtigungen dafür hat, kann auch selbst Screenshots
hochladen. Die Möglichkeit dazu findet sich, wenn man in der Navbar oben
auf "Screenshots" klickt (damit gelandt man zunächst zur "Matrix-View"),
und dort den Button "Add" betätigt. Damit gelang man zur nebenstehenden
Maske.

Für jeden klar ist sicherlich, wie das hochzuladene Bild auszuwählen
ist. Wichtig ist aber auch, dass ein kurzer, aber aussagekräftiger
**Name** (dieser erscheint dann in der "Matrix-View" unterhalb des
Bildes) sowie auch eine prägnante, nicht zu lange **Description**
(Beschreibung - diese wird später unterhalb des Bildes angezeigt, wenn
es
<a href="screenshots.html#Screenshotsreferenzieren" class="wiki">in einem Wiki-Artikel referenziert</a>
wurde) einzutragen. Das erleichtert später sowohl das Auffinden, als
auch das Einbinden des Screenshots in einen Artikel.

Ebenfalls hilfreich ist es, wenn jetzt noch die zugehörige(n)
Komponente(n) sowie Version(en) ausgewählt werden. Darüber lässt sich
u.a. in der
"<a href="screenshots.html#ScreenshotMatrix" class="wiki">Matrix-View</a>"
die Anzeige eingrenzen, sodass das gewünschte Bild schneller aufgefunden
wird.

Screenhots finden
-----------------

Hierfür gibt es (mindestens) zwei Möglichkeiten:

### Screenshot Matrix

In der Navigationsleiste findet sich auch der Punkt "Screenshots". Wer
diesem folgt, kann in der Liste verfügbarer Screenshots blättern. Es
besteht außerdem die Möglichkeit, die Treffermenge anhand von
Komponenten einzuschränken.

### Screenshots Liste

Mit dem Makro `[[ScreenshotsList()]]` lässt sich eine Liste von
Screenshots anzeigen. Der Aufbau der Liste lässt sich mit dem einzigen
zu übergebenden (optionalen) Argument bestimmen, etwa
`[[ScreenshotsList($name - $description ($widthx$height))]]`. Verfügbare
Eigenschaften sind:

-   `$id` - ID des Bildes
-   `$name` - Name des Bildes
-   `$author` - Wer hat das Bild hochgeladen?
-   `$time` - Wann wurde das Bild hochgeladen?
-   `$file` - Dateiname
-   `$description` - Detaillierte Beschreibung
-   `$width` - Originale Breite des Bildes
-   `$height` - Originale Höhe des Bildes
-   `$tags` - Komma-separierte Liste zugehöriger Tags
-   `$components` - Komma-separierte Liste zugehöriger Komponenten
-   `$versions` - Komma-separierte Liste zugehöriger Versionen

Screenshots referenzieren
-------------------------

… kann ein wenig tricky sein. Hier ein paar Hinweise:

-   Gibt man keine Größe an, wird die Bildgröße 1:1 übernommen:
    `[[Screenshot(6)]]`. Wer eine andere Größe will, muss Höhe **und**
    Breite angeben, da sonst das Bild verzerrt wird:
    `[[Screenshot(6,width=200,height=145)]]`
-   Gibt man keine Ausrichtung an, wird "mittig" ausgerichtet - es
    "passt" also nur eine Zeile neben das Bild. Daher besser angeben, wo
    das Bild hin soll: `[[Screenshot(6,align=left)]]`\
    ![&lt;!&gt;](../../../chrome/wikiextras-icons-16/exclamation-red.png)
    Soll das Bild "alleine stehen", *ohne* dass der Text um selbiges
    fließt, darf das Keyword `align` **nicht** verwendet werden.
-   Das Bild ist immer so verlinkt, das ein Klick darauf zum
    <a href="../../Download.html" class="wiki">Download</a> führt. Um
    die Anzeige des Bildes in Originalgröße zu ermöglichen, kann man
    sich eines Tricks bedienen, und den passenden Link in die
    Beschreibung packen:

    ``` {.wiki}
    [[Screenshot(6,width=200,height=145,align=right,description=[screenshot:6 $description])]]
    ```

-   Weitere Informationen finden sich auf der
    <a href="http://trac-hacks.org/wiki/ScreenshotsPlugin" class="ext-link"><span class="icon">​</span>Projektseite</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](screenshots%3Faction=diff&version=3.html "Version 3 von oliver: Fix screenshot")
<a href="/timeline?from=2009-11-08T10%3A17%3A24Z&amp;precision=second" class="timeline" title="Siehe Journal am 08.11.2009 10:17:24">vor 8 Jahren</a>]{}
[Zuletzt geändert am 08.11.2009 10:17:24]

</div>

</div>

-   Tags
-   [help](../../help.html)
-   [wikiedit](/tags/wikiedit)

</div>
