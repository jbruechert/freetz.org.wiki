<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Rudi-Shell](../rudi-shell.html#Rudi-Shell)
    1.  [Feature-Übersicht](../rudi-shell.html#Feature-Übersicht)
    2.  [Systemvoraussetzungen](../rudi-shell.html#Systemvoraussetzungen)
        1.  [Server](../rudi-shell.html#Server)
        2.  [Client](../rudi-shell.html#Client)
        3.  [Was NICHT gebraucht
            wird](../rudi-shell.html#WasNICHTgebrauchtwird)
        4.  [Platzbedarf der
            Rudi-Shell](../rudi-shell.html#PlatzbedarfderRudi-Shell)
2.  [Installation](install.html#Installation)
3.  [Funktionsweise](functions.html#Funktionsweise)
4.  [Illustrierte
    Anwendungsfälle](usage.html#IllustrierteAnwendungsfälle)
    1.  [Shell-Skript ausführen](usage.html#Shell-Skriptausführen)
    2.  [Historie verwenden](usage.html#Historieverwenden)
    3.  [Download Tar-Archiv](usage.html#DownloadTar-Archiv)
    4.  [Download langer
        Konsolenausgabe](usage.html#DownloadlangerKonsolenausgabe)
    5.  [Datei-Upload](usage.html#Datei-Upload)
5.  [Grenzen & Einschränkungen](limits.html#GrenzenEinschränkungen)
6.  [Tips & Tricks](tips.html#TipsTricks)
    1.  [Sicherer Zugriff via HTTPS](tips.html#SichererZugriffviaHTTPS)
    2.  [HTTPS-Zugriff reloaded &
        improved](tips.html#HTTPS-Zugriffreloadedimproved)
    3.  [Firmware remote flashen](tips.html#Firmwareremoteflashen)

</div>

Funktionsweise
==============

[[[![Freetz
Menü](/screenshots/39?width=158&format=raw&height=275)](/screenshots/39?format=raw "Freetz Menü")[Freetz
Menü]]]

Der Einstieg in die Rudi-Shell erfolgt in Freetz übers Hauptmenü (siehe
Bild). Direkt kann sie ebenfalls erreicht werden, und zwar über
<a href="http://fritz.box:81/cgi-bin/rudi_shell.cgi" class="ext-link"><span class="icon">​</span>http://fritz.box:81/cgi-bin/rudi_shell.cgi</a>.

Die Oberfläche präsentiert sich spartanisch, aber funktionell und
besteht aus folgenden Elementen:

-   Mehrzeiliges **Eingabefenster** für
    <a href="http://de.wikipedia.org/wiki/Unix-Shell" class="ext-link"><span class="icon">​</span>UNIX-Shell</a>-Skripte.
    Verwendet wird die auch von der Original-Firmware bekannte
    Standard-Shell `/bin/sh` der Busybox, die
    <a href="http://en.wikipedia.org/wiki/Almquist_shell" class="ext-link"><span class="icon">​</span>ash</a>
    (eine
    <a href="http://de.wikipedia.org/wiki/Bourne_Shell#Die_Bourne-Shell" class="ext-link"><span class="icon">​</span>Bourne-Shell</a>-Variante).
-   **Ausführen-Knopf**, um die Skripten zur FritzBox zu schicken und
    dort auszuführen.
-   **Ergebnis-Ausgabe** (scrollbar) im unteren Fensterbereich. Dorthin
    werden Standard- und Fehlerausgabe der Shell umgelenkt, sofern
    nichts anderes angegeben ist.
-   **Befehls-Historie**, bestehend aus einer numerierten Auswahlliste.
    [\#0] ist immer die zuletzt eigegebene Befehlsfolge, die höheren
    Nummern sind entsprechend ältere Skripten. Die Anzahl der Einträge
    ist grundsätzlich unbegrenzt. Sollte der Browser irgendwann
    langsamer werden, weil er zu viele Informationen puffert, einfach
    auf den **Löschen-Knopf** drücken.
-   **<a href="../../Download.html" class="wiki">Download</a>-Schalter**,
    um die Befehls-Ausgabe anstatt auf der Konsole als Datei zu
    empfangen. Normalerweise hat der
    <a href="../../Download.html" class="wiki">Download</a> den (im
    Speichern-Dialog des Browsers änderbaren) Namen *rudi\_download*.
-   Kreuzt man zusätzlich einen der **Dateiendung-Schalter (.tar, .gz)**
    an, wird die entsprechende Endung (oder beide zusammen, also
    .tar.gz) an den Namensvorschlag angehängt. Das dient nur zur
    Bequemlichkeit, man kann es auch selbst beim Speichern machen. Für
    Benutzer mit
    <a href="../../Download.html" class="wiki">Download</a>-Manager und
    ausgeschaltetem Speichern-Dialog ist es so ein bißchen einfacher.
    ![/!\\](../../../chrome/wikiextras-icons-16/exclamation.png)
    Achtung: Die Schalter ändern *nicht* das Dateiformat, nur die
    Dateiendung.
-   **Datei-Uploads** werden über die beiden Textfelder "Quelldatei" und
    "Zieldatei" abgewickelt. Die Quelldatei kann mit "Durchsuchen"
    direkt über einen Datei-Browser ausgewählt werden, die Zieldatei hat
    den änderbaren Vorschlagsnamen `/var/tmp/rudi_upload`. Es sollte
    natürlich ein existierendes, beschreibbares Verzeichnis gewählt
    werden. Ein nicht existierendes kann ja vorher über die
    Befehlseingabe erzeugt werden.
    ![/!\\](../../../chrome/wikiextras-icons-16/exclamation.png)
    **Achtung:** Bitte nicht versuchen, Dateien nach `/var/flash`
    hochzuladen. Immer erst temporär woanders speichern und mittels
    `cat` ins *tffs* schreiben!
    ![/!\\](../../../chrome/wikiextras-icons-16/exclamation.png)

![/!\\](../../../chrome/wikiextras-icons-16/exclamation.png) **Achtung,
besonders wichtig: Die Rudi-Shell, insbesondere die Historie,
funktioniert ohne Navigation auf der Hauptseite. D.h., Sie brauchen
weder die Schaltflächen "Vor/Zurück" noch "Neu laden" des Browsers. Im
Gegenteil, wenn Sie sie benutzen, werden erstens die Historie gelöscht
und zweitens alle Schalter und Textfelder auf ihre Standardwerte
zurückgesetzt.**
![/!\\](../../../chrome/wikiextras-icons-16/exclamation.png) *Für die
Techniker unter uns: Alles, was an Rudi-Shell dynamisch ist, passiert in
einem unsichtbaren IFrame bzw. auf der Hauptseite durch
javascript-basierte Änderungen am DOM der Seite.*

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](functions%3Faction=diff&version=3.html "Version 3 von Izzy")
<a href="/timeline?from=2008-09-21T13%3A32%3A24Z&amp;precision=second" class="timeline" title="Siehe Journal am 21.09.2008 13:32:24">vor 9 Jahren</a>]{}
[Zuletzt geändert am 21.09.2008 13:32:24]

</div>

</div>

-   Tags
-   [rudi-shell](/tags/rudi-shell)

</div>
