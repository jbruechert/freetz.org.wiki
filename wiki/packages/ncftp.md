<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

ncftp
=====

*"NcFTP Client (also known as just NcFTP) is a set of FREE application
programs implementing the File Transfer Protocol (FTP)."*

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Was ist NcFTP?](ncftp.html#WasistNcFTP)
2.  [Wozu kann NcFTP benutzt
    werden?](ncftp.html#WozukannNcFTPbenutztwerden)
3.  [Wie installiere ich NcFTP?](ncftp.html#WieinstalliereichNcFTP)
4.  [Wie starte ich NcFTP?](ncftp.html#WiestarteichNcFTP)
5.  [Wie ist der Befehl im upload.sh-Skript
    aufgebaut?](ncftp.html#WieistderBefehlimupload.sh-Skriptaufgebaut)
6.  [Wie sieht der Befehl für ein download.sh Skript
    aus?](ncftp.html#WiesiehtderBefehlfüreindownload.shSkriptaus)
7.  [Wie kann ich einen abweichenden Port
    nutzen?](ncftp.html#WiekannicheinenabweichendenPortnutzen)

</div>

Was ist NcFTP?
--------------

NcFTP Client ist ein FTP Client für die Kommandozeile. Er besitzt
fortgeschrittene Funktionen wie z.B. automatisches Vervollständigen von
Dateinamen, Hintergrundverarbeitung, Bookmarks, Herunterladen ganzer
Verzeichnissbäume oder Verzeichniscaching.

NcFTP bringt die Befehle ncftpget, ncftpput, ncftpls mit. Mit diesen
können Dateien direkt via Kommandozeilenbefehl herunter- oder
heraufgeladen bzw. Verzeichnisse angezeigt werden. Dies ist besonders
für Shell-Scripte äußerst hilfreich.

Quelle:
<a href="http://www.apfelwiki.de/Main/NcFTPClient" class="ext-link"><span class="icon">​</span>apfelwiki</a>

Wozu kann NcFTP benutzt werden?
-------------------------------

1.) Upload von Dateien ohne, dass der PC gestartet sein muß.\
2.) <a href="../Download.html" class="wiki">Download</a> von Datein
ohne, dass der PC gestartet sein muß.\

Wie installiere ich NcFTP?
--------------------------

Das NcFTP-Package ist beim Bauen eines neuen Freetz-Images auszuwählen.
Im Trunk ist NcFTP unter Packages→Testing zu finden.

[[[![Ort im
Trunk](/screenshots/214?width=445&format=raw&height=314)](/screenshots/214?format=raw "Ort im Trunk")[Ort
im Trunk]]]

Wie starte ich NcFTP?
---------------------

Als erstes schreibt man ein Skript z.B. **upload.sh** mit folgendem
Inhalt:

``` {.wiki}
nohup ncftpput -u XXX -p XXX remote-host /remote/path/ /local/path/*
```

Anschließend startet man es per Telnet/SSH mit dem Befehl **sh
upload.sh**.

Wie ist der Befehl im upload.sh-Skript aufgebaut?
-------------------------------------------------

``` {.wiki}
nohup ncftpput -u (Username) -p (Password) -m (Adresse des FTP-Servers) /(Zielordner auf dem FTP)/ /(Pfad zum lokalen/eigenen Ordner)/*
```

Beispiel:

``` {.wiki}
nohup ncftpput -u freetz -p mypass -m mustermann.no-ip.org /Uploads/ /var/media/ftp/uStor01/User/Mustermann/Downloads/*
```

**Zur Info:** Das **nohup** sorgt dafür das das Skript weiter läuft
obwohl Putty beendet wird.\

Wie sieht der Befehl für ein download.sh Skript aus?
----------------------------------------------------

``` {.wiki}
nohup ncftpget -u (Username) -p (Password) (Ziel-FTP) (local-Verzeichnis) /(remote-Verzeichnis)/*
```

Beispiel:

``` {.wiki}
nohup ncftpget -u freetz -p mypass mustermann.no-ip.org /var/media/ftp/uStor01/Downloads /Downloads/*
```

Wie kann ich einen abweichenden Port nutzen?
--------------------------------------------

Falls nicht der Standard-Port (21) genutzt werden soll kann man den
gewünschten Port über den Parameter **-P xx** angeben. Der angegebene
Port sollte natürlich zu dem Port passen auf dem der Server hört.

``` {.wiki}
nohup ncftpput -u (Username) -p (Password) -P (Ziel-Port) -m (Adresse des FTP-Servers) /(Zielordner auf dem FTP)/ /(Pfad zum lokalen/eigenen Ordner)/*
```

Beispiel:

``` {.wiki}
nohup ncftpput -u freetz -p mypass -P 1234 -m mustermann.no-ip.org /Uploads/ /var/media/ftp/uStor01/User/Mustermann/Downloads/*
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](ncftp%3Faction=diff&version=6.html "Version 6 von oliver")
<a href="/timeline?from=2011-04-30T13%3A04%3A15Z&amp;precision=second" class="timeline" title="Siehe Journal am 30.04.2011 13:04:15">vor 7 Jahren</a>]{}
[Zuletzt geändert am 30.04.2011 13:04:15]

</div>

</div>

-   Tags
-   [filetransfer](/tags/filetransfer)
-   [ftp](/tags/ftp)
-   [network](/tags/network)
-   [packages](../packages.html)

</div>
