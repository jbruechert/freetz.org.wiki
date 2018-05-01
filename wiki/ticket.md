<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Was sollte ich bei der Erstellung eines neuen Tickets beachten?
---------------------------------------------------------------

![/!\\](../chrome/wikiextras-icons-16/exclamation.png)
**Grundsätzlich**: Das Bug-Tracking-System (BTS) ist primär für
**Bug-Reports** und **Erweiterungen** vorgesehen. **Support** gibt es im
<a href="http://www.ip-phone-forum.de/forumdisplay.php?f=525" class="ext-link"><span class="icon">​</span>IP-Phone-Forum (IPPF)</a>
oder <a href="help/irc.html" class="wiki">IRC</a>.

-   Bitte nicht vergessen: Entwickler und User wollen sich einen
    **schnellen Überblick** im BTS verschaffen.\
    Wir bitten um etwas Disziplin in den Kommentaren, da sonst die
    Lesebereitschaft und auch die Qualität des BTS leidet.

<!-- -->

-   Vorsicht: Tickets können **nicht gelöscht** werden, daher bitte erst
    unten aufgelistete Punkte abklären, dann Ticket erstellen
    ![:-)](../chrome/wikiextras-icons-16/smiley.png).

<!-- -->

-   Bitte prüfen **bevor** ein **neues Ticket** erstellt wird:
    -   **Reproduzierbarkeit**:\
        Tritt der Fehler immer noch auf:
        -   wenn auf die aktuellste Revision aus dem SVN-Repository
            geupdatet wird (`svn up`)
        -   wenn nochmals frisch (Quellcode vorher löschen) ausgechecked
            wird?
        -   wenn anstatt alter exisitierender ".config" eine neue
            mittels `make menuconfig` erstellt wird?
        -   nach einem `make dirclean` oder `make clean`?
    -   **IRC \#\#fritzbox**:\
        Bitte nachfragen im offiziellen
        <a href="help/irc.html" class="wiki">IRC</a> Support-Channel
        (evtl. lässt sich das Problem direkt im Chat lösen).
    -   **IPPF-Forum**: Zuerst das offizielle
        <a href="http://www.ip-phone-forum.de/forumdisplay.php?f=525" class="ext-link"><span class="icon">​</span>Forum</a>
        konsultieren (evtl. wurde dort schon das Problem geposted).
    -   Bitte auch die Liste der **offenen Tickets** [hier](/report/9)
        inspizieren, um doppelte Einträge zu vermeiden.

<!-- -->

-   Bitte einen **aussagekräftigen Titel** für das Ticket auswählen.
    Dieser sollte eine kurze und exakte Beschreibung des Problems
    enthalten.

<!-- -->

-   Hilfreich zum **Eingrenzen des Problems** (Liste evtl.
    unvollständig). Im Falle eines Tickets vom Typ **defect** sind die
    hinten mit **\[d\]** markierten Punkte **zwingend notwendig**,
    Tickets ohne entsprechende Anhänge/Informationen werden kommentarlos
    als invalid geschlossen:
    -   FritzBox Modell (z.B. FRITZBox Fon WLAN 7170) **\[d\]**
    -   Firmware-Version (z.B. 29.04.87) **\[d\]**
    -   verwendete Freetz-Version bzw. SVN-Branch (z.B. trunk) und
        Revision (z.B.
        <a href="/changeset/7300" class="changeset" title="uClibc-0.9.3x:
         * add some upstream patches, by dileks
         * refs #842, refs ...">r7300</a>) **\[d\]**
    -   nachvollziehbare Fehlerbeschreibung (siehe
        <a href="http://www.chiark.greenend.org.uk/~sgtatham/bugs-de.html" class="ext-link"><span class="icon">​</span>Fehlerberichte</a>
        und
        <a href="http://www.tty1.net/smart-questions_de.html" class="ext-link"><span class="icon">​</span>Wie man Fragen richtig stellt</a>)
    -   Beschreiben was man bisher versucht hat (mit und ohne Erfolg)
    -   Dateianhänge (bitte nicht als Verweis auf eine Pastebin-URL):
        -   Konfigurationsdatei ".config" aus dem Freetz
            Quellcode-Verzeichnis (z.B. als freetz-config.txt) **\[d\]**
        -   Output-Dateien von Debug-Werkzeugen wie strace, ltrace,
            lsof, gdb etc.
        -   Supportdatei (Freetz Webinterface → System → Supportdatei
            erstellen)
    -   Weitere wichtige Felder:
        -   Typ (Fehler, Erweiterung, Aufgabe oder Versionssprung)
        -   Komponente (betroffene Komponente)
        -   Die Felder Priorität und Meilenstein werden von den
            Entwicklern festgelegt.

<!-- -->

-   Die Bereitstellung eines **Patch** kann die Fehlerbehebung unter
    Umständen erheblich beschleunigen.
    -   <a href="patch.html" class="wiki">Patch How-to</a> (noch
        Work-In-Progress)

<!-- -->

-   **Rückmeldung und Testen** von bereitgestellten Patches und/oder
    Lösungsmöglichkeiten trägt zum erfolgreichen Abschluss eines Tickets
    bei.\
    Bitte Aktivitäten im Ticket mitverfolgen, hilfreich "Watch page"
    Funktion.

<!-- -->

-   TIPP: Beim **Editieren** gibt es eine Vorschau-Funktion
    (**Preview**). Bitte damit den Eintrag vorher testen und somit
    unleserliche Einträge vermeiden.

<!-- -->

-   Werden die Daten im Ticket als "ungenügend" oder "formal falsch"
    betrachtet, so wird es auf Status "**invalid**" (ungültig) gesetzt.

<!-- -->

-   Quellcode, Logausgaben usw in {{{ }}} einschließen, siehe
    <a href="WikiFormatting.html" class="wiki">WikiFormatting</a>

[Neues Ticket erstellen](/newticket)

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](ticket%3Faction=diff&version=71.html "Version 71 von er13: mark some bullet points as being mandatory for defects")
<a href="/timeline?from=2013-04-01T14%3A28%3A30Z&amp;precision=second" class="timeline" title="Siehe Journal am 01.04.2013 14:28:30">vor 5 Jahren</a>]{}
[Zuletzt geändert am 01.04.2013 14:28:30]

</div>

</div>

</div>
