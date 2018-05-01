<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Rudi-Shell](rudi-shell.html#Rudi-Shell)
    1.  [Feature-Übersicht](rudi-shell.html#Feature-Übersicht)
    2.  [Systemvoraussetzungen](rudi-shell.html#Systemvoraussetzungen)
        1.  [Server](rudi-shell.html#Server)
        2.  [Client](rudi-shell.html#Client)
        3.  [Was NICHT gebraucht
            wird](rudi-shell.html#WasNICHTgebrauchtwird)
        4.  [Platzbedarf der
            Rudi-Shell](rudi-shell.html#PlatzbedarfderRudi-Shell)
2.  [Installation](rudi-shell/install.html#Installation)
3.  [Funktionsweise](rudi-shell/functions.html#Funktionsweise)
4.  [Illustrierte
    Anwendungsfälle](rudi-shell/usage.html#IllustrierteAnwendungsfälle)
    1.  [Shell-Skript
        ausführen](rudi-shell/usage.html#Shell-Skriptausführen)
    2.  [Historie verwenden](rudi-shell/usage.html#Historieverwenden)
    3.  [Download Tar-Archiv](rudi-shell/usage.html#DownloadTar-Archiv)
    4.  [Download langer
        Konsolenausgabe](rudi-shell/usage.html#DownloadlangerKonsolenausgabe)
    5.  [Datei-Upload](rudi-shell/usage.html#Datei-Upload)
5.  [Grenzen &
    Einschränkungen](rudi-shell/limits.html#GrenzenEinschränkungen)
6.  [Tips & Tricks](rudi-shell/tips.html#TipsTricks)
    1.  [Sicherer Zugriff via
        HTTPS](rudi-shell/tips.html#SichererZugriffviaHTTPS)
    2.  [HTTPS-Zugriff reloaded &
        improved](rudi-shell/tips.html#HTTPS-Zugriffreloadedimproved)
    3.  [Firmware remote
        flashen](rudi-shell/tips.html#Firmwareremoteflashen)

</div>

Rudi-Shell
==========

"Rudi" steht für rudimentär, denn wir haben es mit einem rudimentären
Shell-Ersatz via CGI-Interface zu tun. Ich hatte angefangen, ihn recht
komplex zu gestalten und mich dann eines Besseren besonnen: Small is
beautiful. Rudi kann inzwischen nicht weniger als ursprünglich geplant,
aber die Oberfläche ist puristischer als noch während der ersten
Entwicklungsphase. Nicht zuletzt sind auch die CGI-Quelldateien
inzwischen viel kleiner und einfacher geworden. Puristischere
Oberflächen erfordern andererseits etwas mehr Dokumentation, also
beschreibe ich im Folgenden, teils bebildert, was man mit Rudi so
anstellen kann - kurz: **alles!**

Feature-Übersicht
-----------------

Mit Rudi kann man direkt über eine Weboberfläche Folgendes tun:

-   Beliebige (eingetippte oder per Copy & Paste ins Befehlsfenster
    eingefügte) **Shell-Skripte** auf der FritzBox ausführen.
    Root-Rechte sind selbstverständlich.
-   In einer beliebig langen **Historie** der zuletzt eingegebenen
    Befehle und Ausgaben(!) blättern, alte Befehle (bzw. Skripten)
    editieren und/oder erneut ausführen
-   Wählen, ob die **Befehls-Ausgabe in Textform** inline im Browser
    angezeigt **oder als Datei-Download** gespeichert werden soll.
    Dieses Konzept ist sehr mächtig, denn man kann z.B. die Ausgabe
    eines *Tar*-Befehls so umleiten, daß man auf einfache Weise Backups
    beliebiger Dateien oder Verzeichnisse anfertigen kann.
-   Lokale **Dateien** (auch Archive) **hochladen** an einen beliebigen
    Zielort auf der Box, um sie dort anschließend ggf. mit weiteren
    Befehlen zu bearbeiten: Archiv auspacken, Patch für `debug.cfg`
    einspielen, mittels <a href="mini_fo.html" class="wiki">mini_fo</a>
    (falls installiert) nur lesbare Dateien zum Test mit einer
    Schattenkopie überschreiben usw.

Systemvoraussetzungen
---------------------

Ich habe die Rudi-Shell entwickelt für den Danisahne-Mod, genauer gesagt
für Olivers (olistudent) Version mit Kernel 2.6. Getestet habe ich
konkret auf meiner FritzBox Fon WLAN 7170 mit Firmware 29.04.29,
ds-0.2.9\_26-13, Kernel 2.6.13.1, Busybox 1.4.1, Haserl 0.9.16
CGI-Handler. Grundsätzlich sollte meiner Meinung nach aber Folgendes
ausreichen (*ohne* DS-Mod/Freetz):

### Server

-   beliebige Box (genug Platz zum Speichern und Ausführen von Rudi
    vorausgesetzt)
-   beliebiger Kernel (2.4.x oder 2.6.x)
-   beliebige
    <a href="http://www.busybox.net/" class="ext-link"><span class="icon">​</span>Busybox</a>-Version
    mit *httpd* und *sed*
-   beliebige
    <a href="http://haserl.sourceforge.net/" class="ext-link"><span class="icon">​</span>Haserl</a>-Version
    (z.B. die aktuelle *stable* 0.8.0)

### Client

-   Web-Browser mit eingeschaltetem
    <a href="http://de.wikipedia.org/wiki/JavaScript" class="ext-link"><span class="icon">​</span>Javascript</a>;
    getestetet mit IE7, Opera 9.10, Firefox 2.0.0.2. Es wird ein wenig
    Javascript benutzt, um im
    <a href="http://de.wikipedia.org/wiki/Document_Object_Model" class="ext-link"><span class="icon">​</span>DOM</a>
    zu navigieren, die Historie zu steuern und
    <a href="http://de.wikipedia.org/wiki/Common_Gateway_Interface" class="ext-link"><span class="icon">​</span>CGI</a>-Unterprozesse
    in einem unsichtbaren
    <a href="http://de.wikipedia.org/wiki/Iframe" class="ext-link"><span class="icon">​</span>IFrame</a>
    auszuführen und mit deren Ergebnisse die Hauptseite zu aktualisieren
    (Konsolenausgabe).

### Was NICHT gebraucht wird

-   Auf dem Server sind grundsätzlich weder Telnet noch
    <a href="dropbear.html" class="wiki">SSH</a> noch
    <a href="openvpn.html" class="wiki">OpenVPN</a> notwendig, d.h. Rudi
    sollte auch (und gerade) für "schwachbrüstige" Boxen mit wenig
    Speicher interessant sein.
-   Eine Dateisystem-Verbindung, gleich in welche Richtung, ist auch
    nicht notwendig. D.h., wir brauchen weder
    <a href="samba.html" class="wiki">Samba</a> noch smbmount noch
    <a href="nfs.html" class="wiki">NFS</a>.
-   Es ist keine Filetransfer-Verbindung via FTP notwendig, alles läuft
    mittels HTTP, auch Up- und
    <a href="../Download.html" class="wiki">Downloads</a>.
-   Zum Datenaustausch wird auch kein externes Speichermedium
    (USB-Stick, Festplatte) und somit kein USB-Anschluß an der Box
    benötigt.

### Platzbedarf der Rudi-Shell

-   Der Patch besteht aus drei CGI-Skripten im horrenden
    ![;-)](../../chrome/wikiextras-icons-16/smiley-wink.png)
    Gesamtumfang von 3,5 KB sowie ggf. einer Textzeile für das Menü von
    Freetz.
-   Hinzu kommt Haserl. Das Binary meiner Version 0.9.16 für Kernel 2.6
    ist knapp 24 KB groß. Im Vergleich dazu ist bereits
    <a href="bftpd.html" class="wiki">bftpd</a> 67 KB groß (und man kann
    weniger damit tun!) und
    <a href="dropbear.html" class="wiki">Dropbear</a> mit 179 KB riesig.
    Ein <a href="samba.html" class="wiki">Samba-Server</a> schlägt gar
    mit knapp 900 KB zu Buche.
-   Rudi verwendet von sich aus keine temporären Dateien für die
    auszuführenden Skripten oder die Befehlsausgaben. Alles läuft direkt
    durch anonyme
    <a href="http://de.wikipedia.org/wiki/Pipe_%28Informatik%29#Unix" class="ext-link"><span class="icon">​</span>UNIX-Pipes</a>,
    von der Eingabe über die Verarbeitung bis zur Ausgabe. Lediglich,
    wenn der Benutzer selbst Dateien durch Ausgabeumleitung oder
    Datei-Uploads erstellt, wird Platz im Dateisystem benötigt.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](rudi-shell%3Faction=diff&version=2.html "Version 2 von oliver: revised site, ds-mod -> freetz")
<a href="/timeline?from=2008-09-20T19%3A54%3A04Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.09.2008 19:54:04">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.09.2008 19:54:04]

</div>

</div>

-   Tags
-   [cgi](/tags/cgi)
-   [packages](../packages.html)
-   [tools](/tags/tools)

</div>
