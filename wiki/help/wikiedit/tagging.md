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

Tagging
=======

Was und wozu sind Tags?
-----------------------

*Tags* kann man auf Deutsch am ehesten mit "Markierungen" wiedergeben.
In unserem Kontext sind es "benannte Markierungen", die u.a. bei der
Suche nach bestimmten Informationen hilfreich sind. Am besten erklärt
sich das an einem Beispiel:

Angenommen jemand möchte wissen, welche Dateisysteme auf einer an die
FritzBox angeschlossenen USB-Festplatte unterstützt werden. In der
Beschreibung der Pakete taucht nun nicht unbedingt das Wort
"Dateisystem" auf. Wurden die passenden Tags vergeben, führt hier eine
Suche nach "[packages filesystem](/tags?q=packages+filesystem)" zum
gewünschten Ziel.

Desweiteren werden Tags auch benutzt, um vorhandene
<a href="../../packages_tagged.html" class="wiki">Packages nach Anwendungsgebieten</a>
sortiert aufzulisten.

Ich denke, allein diese beiden Beispiele zeigen schon, wie sinnvoll und
hilfreich Tags sein können.

Wie vergibt man Tags?
---------------------

Um einem Wiki-Artikel (oder auch einem Ticket) passende Tags zu
vergeben, findet sich auf der Bearbeitungsseite ein Formularfeld namens
"Tag under:". Direkt anbei gibt es auch einen Link "[view all
tags](/tags)", mit dem sich vorhandene Tags anzeigen lassen.

Welche Tags sollte man vergeben?
--------------------------------

Das hängt sicher vom Einzelfall ab. Dennoch lassen sich ein paar
"Richtlinien" aufzeigen:

-   "viele Köche verderben den Brei": "Nimm viel" hilft hier nicht
    unbedingt viel. Die ausgewählten Tags sollten schon zutreffend und
    möglichst eingrenzend sein.
-   Die Beschreibung eines Paketes sollte immer auch mit dem Tag
    "[packages](/tags?q=packages)" versehen sein. Gleiches gilt für
    Patches und das Tag [patches](/tags?q=patches).
-   Zu allgemeine Tags ("Wiki") sollten möglichst vermieden werden -
    genau wie zu spezielle (z.B. der Name des Paketes).
-   Der Einheitlichkeit halber schreiben wir alle Tags nur mit
    ~Kleinbuchstaben~.

Für Paketbeschreibungen findet man die passenden Tags am einfachsten,
indem man die
<a href="../../packages_tagged.html" class="wiki">nach Anwendungsgebieten sortierte Paketliste</a>
aufruft, und sich dort die Tags zu Paketen in der treffenden
Anwendungsgruppe anschaut. Es gibt auch eine [Liste aller Tags](/tags) -
aus dieser sollte man sich jedoch in der Regel auf solche Tags
konzentrieren, die möglichst groß dargestellt sind.

Was ist noch zu beachten?
-------------------------

Wenn man einen Artikel *und* die zugehörigen Tags editieren möchte,
sollte man dies besser in zwei Schritten tun (also z.B. erst die Tags
editieren, speichern, und dann den Artikeltext editieren und speichern).
Versucht man beides gleichzeitig, gehen häufig die Änderungen am
Artikeltext verloren - was wohl ein Bug im Tags-Plugin zu sein scheint.

Ähnlich verhält es sich beim Umbenennen einer Seite: Laut Dokumentation
des Tags-Plugins sollte man hier zunächst die Tags entfernen, den
Artikel umbenennen, und schließlich die Tags wieder hinzufügen.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](tagging%3Faction=diff&version=4.html "Version 4 von oliver: Use TracLinks")
<a href="/timeline?from=2008-10-20T14%3A48%3A49Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.10.2008 14:48:49">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.10.2008 14:48:49]

</div>

</div>

-   Tags
-   [help](../../help.html)
-   [wikiedit](/tags/wikiedit)

</div>
