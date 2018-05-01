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

*Die Rudi-Shell ist fester Bestandteil von allen Freetz-Versionen. Diese
Anleitung bezieht sich auf den Vorgänger DS-Mod.*

Installation
============

Das Archiv `rudi_shell.zip` kann man als Dateianhang des ersten Postings
aus dem
<a href="http://www.ip-phone-forum.de/showthread.php?p=810641" class="ext-link"><span class="icon">​</span>Forums-Thread zur Rudi-Shell</a>
herunter laden und entpacken.

Nehmen wir an, wir setzen den DS-Mod ein (falls nicht, entfällt dieser
erste Schritt). Dann müssen wir das Menü anpassen. Schauen wir uns im
Mod-Verzeichnis die Datei `root/usr/lib/libmodcgi.sh` an und suchen nach
dem Menüeintrag "Extras". Dort fügen wir die Zeile für Rudi ein (im
Beispiel sieht man noch die bei Ihnen evtl. nicht vorhandene Zeile für
meinen Backup/Restore-Mod):

``` {.wiki}
cat << EOF
<div id="extras"><a href="/cgi-bin/extras.cgi">Extras</a></div>
<div id="backup_restore"><a href="/cgi-bin/backup_restore.cgi">Sichern/Wiederherstellen</a></div>
<div id="rudi_shell"><a href="/cgi-bin/rudi_shell.cgi" target="_blank">Rudi-Shell</a></div>
</div>
EOF
```

Der zweite einfache Schritt ist das Kopieren der drei CGI-Dateien

-   `rudi_shell.cgi` (Hauptseite)
-   `rudi_shellcmd.cgi` (Befehlsausführung, Download)
-   `rudi_upload.cgi` (Upload)

nach `root/usr/mww/cgi-bin`. Bitte anschließend nicht vergessen, die
Dateien mit `chmod +x rudi*` ausführbar zu machen!

Schritt drei fällt nur an, falls Sie *Haserl* nicht sowieso schon in den
Mod integriert haben: Kopieren Sie eine der im Archiv enthaltenen
Dateien *haserl-0.9.16\_26* (für Kernel 2.6) oder *haserl-0.8.0\_24*
(Kernel 2.4) nach `root/usr/bin/haserl` und machen Sie sie ebenfalls mit
`chmod` ausführbar. Der Grund für die ältere Version für Kernel 2.4 ist
einfach, daß ich für die dortige *uClibc-0.9.26* nicht selbst kompiliere
und mir eine vorhandene Version aus dem Forum, gebaut von Oliver
(olistudent), geschnappt habe. Ansonsten würde die 0.9.16 sicher auch
unter dem alten Kernel laufen, nur müßte man sie dafür mal kompilieren.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](install%3Faction=diff&version=2.html "Version 2 von oliver: revised site")
<a href="/timeline?from=2008-09-20T19%3A56%3A27Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.09.2008 19:56:27">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.09.2008 19:56:27]

</div>

</div>

-   Tags
-   [rudi-shell](/tags/rudi-shell)

</div>
