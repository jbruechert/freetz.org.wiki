<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

cifsmount
=========

[[[![](/screenshots/146?width=731&format=raw&height=506)](/screenshots/146?format=raw)[]]]
In diesem Paket kommen die Helferlein für das Einbinden von CIFS
Netzwerkfreigaben - inklusive eines Web-Interfaces für die einfache
Konfiguration von bis zu drei "Mounts", optional mit automatischen
start/stop Events.

CIFS (**C**ommon **I**nternet **F**ile **S**ystem) ist eine erweiterte
Version von
<a href="http://de.wikipedia.org/wiki/Server_Message_Block" class="ext-link"><span class="icon">​</span>SMB</a>
- dem Protokoll, welches bei MS Windows und auch
<a href="samba.html" class="wiki">Samba</a> zum Einsatz kommt, um sowohl
Ordner und Dateien als auch Drucker im Netz bereitzustellen. Somit kann
cifsmount einen Samba-Client ersetzen - mit einem weiteren großen
Vorteil, wenn wir an unsere FritzBox denken: cifsmount benötigt
wesentlich weniger Speicherplatz - und ist damit die "Erste Wahl" für
diejenigen, die Windows- oder Samba-Shares auf der FritzBox mounten
möchten.\
\

Konfiguration cifsmount
-----------------------

**Starttyp:** Automatisch (mit dem Starten der Box), oder Manuell
(starten des Dienstes von Hand).\
**Shares:** Bis zu fünf Shares können über das Webinterface angelegt
werden.\
**Share:** Hier wird die Freigabe, welche gemountet werde soll
eingetragen.\
**User:** Benutzername der Freigabe.\
**Pass:** Passwort der Freigabe.\
**Mountpoint:** Der Ort, wohin die Freigabe auf der Box gemountet werden
soll.\
**Mountoptions:** Zusätzliche Option die dem Mountbefehl angehängt wird,
zB `noserverino` bei sehr großen Festplatten.\

Fehlersuche
-----------

Mit `echo 1 > /proc/fs/cifs/cifsFYI` kann man cifs etwas gesprächiger
machen. Anschauen kann man sich die Meldungen mit `dmesg | tail`. Bei
fehlendem Benutzername oder falschem Passwort sieht das Beispielsweise
so aus:

``` {.wiki}
root@fritz:/var/mod/root# mount -t cifs //192.168.1.1/Freetz /var/media/ftp
 CIFS VFS: Send error in SessSetup = -13
 CIFS VFS: Send error in SessSetup = -13
mount: mounting //192.168.1.172/Freetz on /var/media/ftp failed: Permission denied
root@fritz:/var/mod/root# dmesg | tail
 CIFS VFS: No username specified
Status code returned 0xc000006d NT_STATUS_LOGON_FAILURE
 CIFS VFS: Send error in SessSetup = -13
```

\

Weiterführende Links
--------------------

-   <a href="http://de.wikipedia.org/wiki/Server_Message_Block" class="ext-link"><span class="icon">​</span>Wikipedia Artikel</a>
    zum SMB Protokoll und CIFS
-   <a href="http://www.obdev.at/resources/sharity/manual/manCifsmount.html" class="ext-link"><span class="icon">​</span>cifsmount Man page</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](cifsmount%3Faction=diff&version=5.html "Version 5 von cuma: refs #1886")
<a href="/timeline?from=2012-07-18T15%3A01%3A36Z&amp;precision=second" class="timeline" title="Siehe Journal am 18.07.2012 15:01:36">vor 6 Jahren</a>]{}
[Zuletzt geändert am 18.07.2012 15:01:36]

</div>

</div>

-   Tags
-   [filesystem](/tags/filesystem)
-   [packages](../packages.html)
-   [samba](/tags/samba)

</div>
