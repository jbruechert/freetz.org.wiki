<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

*TODO: Paket überarbeiten, so dass die Optionen vom AVM ftpd übernommen
werden, falls gewünscht. Dann kann hier auch was dokumentiert werden.*

VSFTPd
======

**vsFTP** steht für **v**ery **s**ecure **F**ile **T**ransfer
**P**rotocol. Der
<a href="http://vsftpd.beasts.org/" class="ext-link"><span class="icon">​</span>vsftpd</a>
bietet z.B. folgende Features:

-   virtuelle IPs
-   virtuelle User
-   Konfiguration pro User, pro Source-IP
-   Limits pro Source-IP
-   Bandweitenbeschränkung
    (<a href="http://en.wikipedia.org/wiki/Bandwidth_throttling" class="ext-link"><span class="icon">​</span>Bandwidth throttling</a>)
-   IPv6
-   SSL Verschlüsselung

Package ins Image einbinden
---------------------------

Im menuconfig unter `Package selection ---> Standard packages --->`
findet sich

-   *Vsftpd 2.x.y*\
    Damit wird der FTP-Zugriff über vsFTP möglich.

Verwandte Themen
----------------

Unter `Patches --->` findet sich

-   *Patch USB storage names* … mit zusätzlichen Unterpunkten.\
    Hierdurch wird dem USB-Speicher ein einheitlicher Name gegeben.
-   *Execute autorun.sh/autoend.sh script on (un)mount*\
    Führt die entsprechenden Skripte beim An- und Abstecken des
    USB-Speichers aus.

Freigaben und Benutzer für vsFTP in Freetz einrichten
-----------------------------------------------------

Es folgt eine ausführliche Anleitung für das Erstellen von FTP-Freigaben
und Nutzern mit verschiedenen Lese/Schreib-Rechten, die unabhängig von
Linux-Zugriffsrechten funktioniert und somit auch für FAT- und
NTFS-Platten eingesetzt werden kann. Hierbei können mit dem aktuellen
Linux Kernel jedoch nur Lese/Schreib-Rechte auf Benutzer- und nicht auf
Ordnerebene gesetzt werden.

Hier eine Übersicht über die in dieser Anleitung erstellten Ordner mit
Zugangsbeschränkungen für zwei reguläre Nutzer (user1, user2) und einen
Gast-Account (gast).

-   **Ordner → Zugangsberechtigte Benutzer**
-   user1 → user1
-   user2 → user2
-   shared → user1, user2
-   public → user1, user2, gast

Diese können leicht an den eigenen Bedarf angepasst werden.

#### Order-Struktur auf der USB-Platte wird vorbereitet.

Dazu die folgenden Ordner im Hauptverzeichnis der Platte erstellen:

``` {.wiki}
user1        #Heimverzeichnis user1
user1/shared
user1/public
user2        #Heimverzeichnis user2
user2/shared
user2/public
shared       #gemeinsamer Ornder user1, user2
public       #Heimverzeichnis gast
```

#### Die AVM-Lösungen von FTP wird abgeschaltet.

*fritz.box* → *Einstellungen* → *Erweiterte Einstellungen* →
*USB-Geräte* → *USB-Speicher* *USB-Speicher FTP-Zugriff aktivieren* →
Häkchen weg.\
Dies ist nicht zwingend notwendig, sofern der vsftpd auf einem anderen
als Port 21 läuft.

#### Diensteinstellungen werden im Freetz-Menü eingestellt.

*Pakete* → *vsftpd*

*Starttyp* → automatisch

→ *Zugriff*

``` {.wiki}
[ ]Anonymes FTP
[X]Lokale Benutzer
[X]chroot jail
[ ]Erlaube root login
[ ]Erlaube ftpuser login
```

So ist sichergestellt, dass nur die genannten Nutzer und diese nur auf
ihr Verzeichnis zugreifen können.\
Wenn der AVM FTP-Server parallel genutzt wird, **muss** hier auch der
Haken bei **Erlaube ftpuser login** gesetzt werden.

→ *Zusätzliche Konfigurationsoptionen (für Experten)*

``` {.wiki}
user_config_dir=/var/media/ftp/uStor01/vsftp_user_conf
```

Später werden wir die Schreibrechte für die Benutzer getrennt festlegen.

→*Übernehmen*←

``` {.wiki}
Saving settings...done.
Saving vsftpd.cfg...done.

Writing /var/flash/freetz...done.
10752 bytes written.
```

#### TelNet-Zugang wird gestartet.

*Dienste* → *telnetd* → *start*

Nun geht es auf der Kommandozeile weiter.

#### Die lokalen Benutzer werden eingerichtet.

Jeder Benutzer erhält dabei ein explizites Heim-Verzeichnis welches von
vsFTP automatisch übernommen wird.

``` {.wiki}
adduser -h /var/media/ftp/uStor01/user1 user1
adduser -h /var/media/ftp/uStor01/user2 user2
adduser -h /var/media/ftp/uStor01/public gast
```

``` {.wiki}
/var/media/ftp/uStor01/ # adduser -h /var/media/ftp/uStor01/user1/ user1
adduser: /var/media/ftp/uStor01/user1/: File exists
Changing password for user1
New password:
Retype password:
Password for user1 changed by root
/var/media/ftp/uStor01/ # adduser -h /var/media/ftp/uStor01/user2/ user2
adduser: /var/media/ftp/uStor01/user2/: File exists
Changing password for user2
New password:
Retype password:
Password for user2 changed by root
/var/media/ftp/uStor01/ # adduser -h /var/media/ftp/uStor01/public/ gast
adduser: /var/media/ftp/uStor01/public/: File exists
Changing password for gast
New password:
Retype password:
Password for gast changed by root
```

Die neuen Zugangsdaten werden erstmal gespeichert.

``` {.wiki}
modsave all
```

``` {.wiki}
/var/media/ftp/uStor01/technik # modsave all
Saving users, groups and passwords...done.
Saving config...done.
Writing /var/flash/freetz...done.
10752 bytes written.
```

#### Die Verzeichnisse *shared* und *public* werden in die jeweiligen Heim-Verzeichnisse der Benutzer eingebunden.

Dies soll immer sichergestellt werden, wenn die USB-Platte an die
FritzBox angeschlossen wird. Dazu wird die Datei *autorun.sh* im
Hauptverzeichnis der USB-Platte erstellt. Dass nach ordnungsgemäßem
Abhängen der Platte die mounts auch wieder entfernt werden schreiben wir
unmount-Befehle in die *autoend.sh*.

*/var/media/ftp/uStor01/autorun.sh*

``` {.wiki}
mount -o bind /var/media/ftp/uStor01/shared /var/media/ftp/uStor01/user1/shared
mount -o bind /var/media/ftp/uStor01/shared /var/media/ftp/uStor01/user2/shared

mount -o bind /var/media/ftp/uStor01/public /var/media/ftp/uStor01/user1/public
mount -o bind /var/media/ftp/uStor01/public /var/media/ftp/uStor01/user2/public
```

*/var/media/ftp/uStor01/autoend.sh*

``` {.wiki}
umount /var/media/ftp/uStor01/user1/shared
umount /var/media/ftp/uStor01/user2/shared

umount /var/media/ftp/uStor01/user1/public
umount /var/media/ftp/uStor01/user2/public
```

#### FTP-Schreibrechte für die Benutzer werden gesetzt.

Dazu erhält jeder Benutzer eine Datei mit seinem Dateinamen im Ordner
*/var/media/ftp/uStor01/vsftp\_user\_conf/*, die festlegt, ob er
Schreibrechte hat oder nicht.

*/var/media/ftp/uStor01/vsftp\_user\_conf/user1*

``` {.wiki}
write_enable=yes
```

*/var/media/ftp/uStor01/vsftp\_user\_conf/user2*

``` {.wiki}
write_enable=yes
```

*/var/media/ftp/uStor01/vsftp\_user\_conf/gast*

``` {.wiki}
write_enable=no
```

Über diese Benutzerdateien ist es auch möglich einzelne FTP-Befehle
(<a href="http://en.wikipedia.org/wiki/List_of_FTP_commands" class="ext-link"><span class="icon">​</span>Liste</a>)
für Benutzer zu verbieten. Hierzu fügt man folgende Zeile in die Datei
ein und entfernt die nicht gewünschten Befehle:

``` {.wiki}
cmds_allowed=ABOR,ACCT,ALLO,APPE,AUTH,CDUP,CWD,DELE,EPRT,EPSV,FEAT,HELP,LIST,MDTM,MKD,MODE,NLST,NOOP,OPTS,PASS,PASV,PBSZ,PORT,PROT,PWD,QUIT,REIN,REST,RETR,RMD,RNFR,RNTO,SITE,SMNT,STAT,STOR,STOU,STRU,SYST,TYPE,USER
```

Alternativ kann man auch einzelne FTP-Befehle verbieten (ab vsftpd
Version 2.1.0):

``` {.wiki}
cmds_denied=DELE,RMD
```

**Hinweiß:** Wenn wie Oben beschrieben das verbieten von Befehlen über
**cmds\_denied=** nicht Funktioniert hat, gibt es noch einen zweiten Weg
das Ausführen von Befehle für einige User zu verbieten.

Gelöst wird das ganze ebenfalls über die Benutzerdateien. Hierzu fügt
man folgende Zeile in die Datei ein und **entfernt** die Befehle die der
User nicht ausführen darf:

``` {.wiki}
cmds_allowed=ABOR,ACCT,ALLO,APPE,AUTH,CDUP,CWD,DELE,EPRT,EPSV,FEAT,HELP,LIST,MDTM,MKD,MODE,NLST,NOOP,OPTS,PASS,PASV,PBSZ,PORT,PROT,PWD,QUIT,REIN,REST,RETR,RMD,RNFR,RNTO,SITE,SMNT,STAT,STOR,STOU,STRU,SYST,TYPE,USER
```

**Beispiel:** user1 darf Dateien auf den FTP kopieren und Verzeichnisse
anlegen, jedoch diese nicht wieder löschen. Also muß folgendes in der
Datei stehen:

``` {.wiki}
cmds_allowed=ABOR,ACCT,ALLO,APPE,AUTH,CDUP,CWD,EPRT,EPSV,FEAT,HELP,LIST,MDTM,MKD,MODE,NLST,NOOP,OPTS,PASS,PASV,PBSZ,PORT,PROT,PWD,QUIT,REIN,REST,RETR,RNFR,RNTO,SITE,SMNT,STAT,STOR,STOU,STRU,SYST,TYPE,USER
```

> **DELE** (Delete file), **RMD** (Remove a directory) wurden aus dem
> oben angegebenen String gelöscht.\
> \
> \
> Sollte etwas immer noch nicht gehen, dann einfach mal den Router neu
> starten.( Reboot der FritzBox )

\
Eine Liste aller FTP-Befehle und ihre Bedeutung findet ihr hier:
<a href="http://en.wikipedia.org/wiki/List_of_FTP_commands" class="ext-link"><span class="icon">​</span>Liste</a>\

#### Das wars!

Die Ordner sind nun per FTP
(<a href="ftp://fritz.box" class="ext-link"><span class="icon">​</span>ftp://fritz.box</a>)
mit den gegebenen Zugangsdaten erreichbar.

Anmeldebildschirm bei vsftpd ändern
-----------------------------------

\
Hier wird nun kurz beschrieben wie ihr den Anmeldebildschirm von VSFTP
ändern bzw. anpassen könnt.\
\
1.) Folgende Datei erzeugen:\
\
Name: **ftp-startbild**\
Inhalt:\

``` {.wiki}
Herzlich Willkommen bei 
  _   _   _   _   _   _   _   _   _    
 / \ / \ / \ / \ / \ / \ / \ / \ / \ / \ 
( M ) u ) s ) t ) e ) r ) m ) a ) n ) n )
 \_/ \_/ \_/ \_/ \_/ \_/ \_/ \_/ \_/ \_/  
```

Sehr hilfreich bei der Erzeugung des Schriftzuges ist diese Seite:
<a href="http://www.ihr-freelancer.de/asciiart" class="ext-link"><span class="icon">​</span>AsciiArt Generator</a>
(Schriftart:Bubble)\
\
2.) Diese Datei wird dann einfach auf Eurer Festplatte abgelegt.\
Ort: **/var/media/ftp/uStor01/**\
\
3.) Nun muß diese Datei nur noch über das WebIF ins Freetz eingebunden
werden.\
hierzu wird nun im Freetz-WebIF das VSFTP-Menue aufgerufen und folgender
Eintrag unter **Zusätzliche Konfigurationsoptionen (für Experten)**
eingetragen.

``` {.wiki}
banner_file=/var/media/ftp/uStor01/ftp-startbild
```

[[[![](/screenshots/126?width=609&format=raw&height=125)](/screenshots/126?format=raw)[]]]\
4.) Nun nur noch Übernehmen und schon sollte sich Eure Box / der FTP mit
dem neuen Anmeldebildschirm melden.\
[[[![](/screenshots/127?width=409&format=raw&height=325)](/screenshots/127?format=raw)[]]]
[[[![](/screenshots/128?width=409&format=raw&height=325)](/screenshots/128?format=raw)[]]]

<div style="height:325px">

 

</div>

\

Weiterführende Links
--------------------

-   <a href="http://vsftpd.beasts.org/" class="ext-link"><span class="icon">​</span>Project Homepage</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=176105" class="ext-link"><span class="icon">​</span>IPPF Thread</a>:
    Aktives/passives FTP auf die Box von außen mit *vsftpd* auf der Box
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=187488" class="ext-link"><span class="icon">​</span>IPPF Thread</a>:
    vsFTP und Samba mit Benutzerrechten für FAT32-USB-Platte

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](vsftpd%3Faction=diff&version=17.html "Version 17 von gismotro")
<a href="/timeline?from=2011-04-12T10%3A13%3A46Z&amp;precision=second" class="timeline" title="Siehe Journal am 12.04.2011 10:13:46">vor 7 Jahren</a>]{}
[Zuletzt geändert am 12.04.2011 10:13:46]

</div>

</div>

-   Tags
-   [filetransfer](/tags/filetransfer)
-   [ftp](/tags/ftp)
-   [network](/tags/network)
-   [packages](../packages.html)
-   [server](/tags/server)
-   [überarbeiten](/tags/%C3%BCberarbeiten)

</div>
