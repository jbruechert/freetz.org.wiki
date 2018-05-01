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

Formatierungs-Guidelines
========================

Damit ein Wiki "wie aus einem Guss" wirken kann, sind einheitliche
Formatierungen vonnöten. Daher soll an dieser Stelle einmal kurz
aufgezeigt werden, nach welchen "Richtlinien" bislang vorgegangen wurde
- was natürlich als Anhaltspunkt bei der Erstellung neuer sowie der
Bearbeitung existierender Artikel gut geeignet sein sollte.

Beispiel-Artikel
----------------

Die Zusammenfassung einmal vorab: So könnte der Artikel für ein fiktives
Paket namens *dummy* aussehen:

``` {.wiki}
[[TOC(heading=Inhaltsverzeichnis)]]

= dummy =

'''dummy''' ist ein Paket, das es nicht wirklich gibt.
Wirklich geben tut es hingegen Pakete wie [wiki:packages/callmonitor CallMonitor]
und [wiki:packages/dtmfbox DTMFBox].

== Installation ==
Die Installation erfolgt wie bei den meisten Paketen direkt bei der
[wiki:help/howtos/common/installation Erstellung des Freetz-Images], indem das Paket
einfach in der
[wiki:help/howtos/common/installation/menuconfig menuconfig] mit ausgewählt wird.

== Einrichtung ==
''dummy'' verfügt über eine Konfigurations-Oberfläche, in der sich alle notwendigen
Einstellungen tätigen lassen:
[[Screenshot(123)]]
 * '''Starttyp''': "Automatisch", wenn ''dummy'' nach jedem Reboot automatisch
gestartet werden soll.
 * '''Punkt1''': Hier trägt man was ein
 * '''Punkt2''': blabla...

== Besonderheiten ==
''dummy'' kann auch zu Debugging-Zwecken mit {{{dummy -D}}} direkt von der Kommandozeile
gestartet werden. Ein Skript für Trallalla könnte so aussehen:
{{{
#!sh
# Irgendwas machen
echo "Trallala!"
# Tschüß sagen
echo "Warnurspaß!"
exit 0
}}}

== Weiterführende Links ==
 * [http://de.wikipedia.org/wiki/Lillibullero Wikipedia Artikel zu Trallala]
 * [http://www.wehavemorefun.de/ More fun to come] (Englisch)
```

Inhaltsverzeichnis
------------------

`[[TOC(heading=Inhaltsverzeichnis)]]`\
Die erste Zeile unseres Beispiel-Artikels enthält den Aufruf eines
<a href="../../TracWikiMacros.html" class="wiki">Makros</a>, das ein
automatisches Inhaltsverzeichnis erstellt. Das macht natürlich nur dann
Sinn, wenn der Artikel auch mehrere (mindestens 3) Überschriften
enthält. In userem Beispiel haben wir dem Makro genau einen Parameter
mitgegeben: Die Überschrift (engl.: heading) des Inhaltverzeichnisses
soll natürlich bei einem deutschsprachigen Artikel auch Deutsch sein.
Default wäre hier Englisch, und zwar "Table of Contents".

Ausführlichere Hilfe zum Inhaltsverzeichnis gibt es
<a href="toc.html" class="wiki">hier</a>.

Überschriften
-------------

`= dummy =`\
Wir beginnen unseren Artikel mit einer Überschrift "Ebene 1" - nennen
wir sie der Einfachheit halber "Hauptüberschrift". In der Regel ist dies
die einzige Hauptüberschrift eines Artikels. Nach "unten" stufen wir
schrittweise ab - Sprünge machen wenig Sinn.

Artikeltext
-----------

`'''dummy''' ist ein Paket...`\
Es ist meist sinnvoll, die erste Erwähnung des Paketnamens mit Fettdruck
zu versehen - insbesondere, wenn man eine davon abweichende
Hauptüberschrift gewählt hat. Hat das Projekt eine Homepage, so macht es
auch Sinn, diese hier zu verlinken. In diesem Falle sähe der Anfang dann
etwa so aus:

`'''[http://www.dummy.dom/ dummy]''' ist ein Paket...`

Anschließend geht es nach gesundem Menschenverstand mit dem passenden
Fließtext weiter, es folgen Aufzählungen, oder was auch sonst in diesem
Zusammenhang benötigt wird.

Screenshots
-----------

`[[Screenshot(123)]]`\
Screenshots und andere Bilder verwalten wir hier mit dem
ScreenshotsPlugin. Näheres zum Umgang damit findet sich
<a href="screenshots.html" class="wiki">an dieser Stelle</a> ausführlich
beschrieben.

Besondere Formatierungen
------------------------

Gesondert hervorgehoben werden sollten:

-   Dateinamen, Pfade, Kommandozeilen-Befehle: eingeschlossen in
    dreifache geschweifte Klammern (`{{{Befehl`}}})
-   Bezüge (wie in unserem Beispiel die Beschreibung der einzelnen
    Konfigurationspunkte) in **Fettdruck**
-   weitere Erwähnungen des Paketnamens (oder auch andere Eigennamen)
    *kursiv*
-   mehrzeilige Skript-Fragmente (oder auch vollständige Skripte) in
    Code-Blöcken (siehe Beispiel). Für das Syntax-Highlighting gibt es
    verschiedene
    <a href="../../WikiProcessors.html" class="wiki">WikiProcessors</a> -
    das Beispiel benutzt den für Shell-Skript zuständigen.

Weiterführende Links
--------------------

Eine gute Sache ist es auch, interessante Links zum Artikel am Ende
(nochmals) zusammenfassend aufzuzählen - auch wenn sie bereits im
Artikeltext selbst benutzt (verlinkt) wurden. Dann muss man nicht ewig
nach ihnen suchen ![:)](../../../chrome/wikiextras-icons-16/smiley.png)

Tags
----

***Nach dem Speichern*** des Artikels klicken wir nun nochmals auf den
*Edit* Button, um den Artikel mit den passenden
<a href="tagging.html" class="wiki">Tags</a> zu versehen. Gleichzeitig
klappt das leider nicht (Bug im TagsPlugin: Es werden dann zwar die Tags
aktualisiert, aber der ganze Artikeltext, bzw. die gemachten Änderungen,
gehen verloren). Wozu Tags nun wiederum wichtig sind, und wie man sie
verwendet, findet sich im gerade dazu verlinkten Artikel.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](formatting_guide%3Faction=diff&version=5.html "Version 5 von kriegaex")
<a href="/timeline?from=2009-02-14T09%3A49%3A25Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.02.2009 09:49:25">vor 9 Jahren</a>]{}
[Zuletzt geändert am 14.02.2009 09:49:25]

</div>

</div>

-   Tags
-   [help](../../help.html)
-   [wikiedit](/tags/wikiedit)

</div>
