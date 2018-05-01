<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Sonstige Infos für Newbie's
===========================

#### Inhaltsverzeichnis

1.  [Wie könnte mein nächstes Image
    aussehen:](other.html#WiekönntemeinnächstesImageaussehen:)
    1.  [VirtualBox starten](other.html#VirtualBoxstarten)
    2.  [Einstellen des menuconfig](other.html#Einstellendesmenuconfig)
    3.  [Image auf den PC kopieren](other.html#ImageaufdenPCkopieren)
    4.  [Freetz-Linux beenden](other.html#Freetz-Linuxbeenden)
    5.  [Der Flashvorgang](other.html#DerFlashvorgang)
        1.  [Konfiguration der neuen
            Plugins](other.html#KonfigurationderneuenPlugins)
    6.  [Freetz-WebIF einstellen](other.html#Freetz-WebIFeinstellen)
    7.  [USB-Stick erstellen](other.html#USB-Stickerstellen)
    8.  [SWAP-File einrichten](other.html#SWAP-Fileeinrichten)
    9.  [Samba](other.html#Samba)
        1.  [Einstellungen](other.html#Einstellungen)
        2.  [Erweitert](other.html#Erweitert)
        3.  [Freigaben](other.html#Freigaben)
    10. [VSFTPD](other.html#VSFTPD)
        1.  [Einstellungen](other.html#Einstellungen1)
        2.  [Rechtevergabe für FTP-User (wie ändere ich die
            Beispieldateien aus dem ZIP
            richtig)](other.html#RechtevergabefürFTP-UserwieändereichdieBeispieldateienausdemZIPrichtig)
    11. [FTP-User erzeugen](other.html#FTP-Usererzeugen)
        1.  [Wie ist der
            adduser-Befehl:;](other.html#Wieistderadduser-Befehl:)
    12. [AVM-Firewall](other.html#AVM-Firewall)
        1.  [Einstellungsseite](other.html#Einstellungsseite)
2.  [Sonstige Fragen](other.html#SonstigeFragen)
    1.  [Wie muß ich meinen PC einstellen damit ich ein Image bauen
        kann](other.html#WiemußichmeinenPCeinstellendamiticheinImagebauenkann)
        1.  [Linux](other.html#Linux)
        2.  [Windows](other.html#Windows)
    2.  [Image auf den PC kopieren](other.html#ImageaufdenPCkopieren1)
    3.  [Wie kann man eine gefreetzte Fritzbox
        updaten](other.html#WiekannmaneinegefreetzteFritzboxupdaten)
    4.  [Einige Programme haben ähnliche Funktionen, welche sind
        performanter?](other.html#EinigeProgrammehabenähnlicheFunktionenwelchesindperformanter)
3.  [Linux-Befehle (Zielgruppe
    Newbies)](other.html#Linux-BefehleZielgruppeNewbies)
    1.  [allgemeine Linux-Befehle](other.html#allgemeineLinux-Befehle)
    2.  [Der vi Editor](other.html#DerviEditor)

\
Wie könnte mein nächstes Image aussehen:
----------------------------------------

Freetz-Image inkl. AVM-Firewall CGI, SAMBA und VSFTP

### VirtualBox starten

[Wie starte ich VirtualBox](../newbie.html#StartenvonFreetz). Dieser
Pkt. kann aber übersprungen werden, wenn VirtualBox und Putty noch
gestartet sind.\

### Einstellen des menuconfig

Zur Erstellung eines neuen Image müssen wir wieder das **menuconfig**
aufrufen.\
[[[![Mainpage
](/screenshots/154?width=409&format=raw&height=325)](/screenshots/154?format=raw "Mainpage ")[Mainpage]]]
In dieser Oberfläche wählt man dann den zu patchenden Router und die
gewünschten Pakete aus. Für dieses HowTo haben wir Beispielhaft die
7270\_v3 gewählt.\
\
[[[![Auswahl des
Boxtyps](/screenshots/259?width=409&format=raw&height=325)](/screenshots/259?format=raw "Auswahl des Boxtyps")[Auswahl
des Boxtyps]]]\
Dieses Image soll am Ende folgende Elemente enthalten und darum wählen
wir nun folgende Punkt aus:\
\
**a.) unter other patches:**\

-   **FREETZMOUNT : Patch AVMs hotplug script, …..**
-   **Automount filesystem** einfach gesetzt lassen.
-   **ext2** (linux Dateisystem)
-   **ext3** (linux Dateisystem)
-   **fat** /Windows Dateisystem)
-   **NTFS** (Muß aktivier sein wenn man NTFS formatierte Platten an der
    Box nutzen möchte)\

[[[![Fielsystem](/screenshots/92?width=409&format=raw&height=325)](/screenshots/92?format=raw "Fielsystem")[Fielsystem]]]
**b.) unter Packages —&gt; Web interface —&gt;**\

-   **AVM-Firewall 2.0.4\_rc5** (Web-Oberfläche um die von AVM dem User
    vorenthaltene integrierte Firewall zu administrieren)\
-   **spindown-cgi 0.2** (Web-Oberfläche für sg3\_utils (Sleep-Modus für
    angeschlossene Festplatten)\
-   **Syslogd CGI** (Log-Datei zum Auswerten vom System z.B. bei der
    Fehlersuche)\

[[[![](/screenshots/94?width=409&format=raw&height=325)](/screenshots/94?format=raw)[]]]
**c.) unter unter Packages —&gt; Standard packages —&gt;**\

-   **Samba suite** —&gt; **version (samba 3.0.37)** (dies ist der
    Server der den Zugriff auf die USB Medien an der FB von Windows
    erlaubt).\
    -   Ebenfalls müssen folgende Haken bei folgenden Unterpunkten
        gesetzt werden:\
        -   **smbd** (file sharing server)
        -   **nmbd** (NetBIOS name server)
        -   **smbclient**
        -   **nmblookup**

[[[![Samba
suite](/screenshots/260?width=409&format=raw&height=325)](/screenshots/260?format=raw "Samba suite")[Samba
suite]]]

-   **vsftp 3.0.2** (FTP-Server). Hier bitte keine weiteren Haken bei
    den Unterpunkten setzen.\

[[[![vsftp](/screenshots/164?width=409&format=raw&height=325)](/screenshots/164?format=raw "vsftp")[vsftp]]]
Weitere Pakete und Patches incl. der Beschreibungen findet ihr auf der
Website :
<a href="../../../../packages.html" class="wiki">wiki:packages</a>\
Nachdem alle Pakete und Patches ausgewählt sind, beendet man Freetz und
gibt auf der Kommandozeile der Shell Konsole **make** ein.\
Der Rest des Buildprozesses läuft wieder wie gewohnt ab. Die
Abschlussmeldung sieht dann wie folgt aus:
[[[![](/screenshots/157?width=409&format=raw&height=325)](/screenshots/157?format=raw)[]]]\
\
Nun müssen wir das Image auf den PC kopieren.\

### Image auf den PC kopieren

Info's findet ihr
<a href="other.html#ImageaufdenPCkopieren1" class="wiki">HIER</a>\

### Freetz-Linux beenden

Euer Ubuntu-Linux könnt ihr nun mit dem Befehl : **sudo shutdown -h
now** sauber herunter fahren. Diese Eingabe muß jedoch noch mit einem
**freetz** erneut bestätigt werden.\

### Der Flashvorgang

Info's zum Flashforgang sind
<a href="../newbie.html#DerFlashvorgang" class="wiki">HIER</a> zu
finden.\

#### Konfiguration der neuen Plugins

Nachdem eure FB wieder problemlos angelaufen ist, könnt ihr wie gewohnt
per Browser über
**<a href="http://fritz.box" class="ext-link"><span class="icon">​</span>http://fritz.box</a>**
einloggen. Zusätzlich gibt es aber jetzt die Freetz Oberfläche, die über
den Link
**<a href="http://fritz.box:81" class="ext-link"><span class="icon">​</span>http://fritz.box:81</a>**
erreicht werden kann. Hier loggt man sich mit **admin** und **freetz**
ein. Danach sieht man folgende Maske:
[[[![Startbildschirm](/screenshots/261?width=409&format=raw&height=325)](/screenshots/261?format=raw "Startbildschirm")[Startbildschirm]]]\

### Freetz-WebIF einstellen

1.) Wechseln nach ⇒ **Freetz** ⇒ **Einstellungen** und dort unter
**Freetzmount** den Haken bei **Partitionsname (falls vorhanden) als
Mountpoint nutzen**.\
[[[![Freetzmount](/screenshots/262?width=409&format=raw&height=325)](/screenshots/262?format=raw "Freetzmount")[Freetzmount]]]
2.) Wechseln nach ⇒ **Freetz** ⇒ **Weboberfläche** und kontrollieren ob
dort folgende Haken gesetzt sind:

-   **Untermenü**
-   **Hauptseite**
-   **mit Knöpfen**
-   **Box-Info**
-   **Freetz-Info**

[[[![Freetz-Weboberfläche](/screenshots/263?width=409&format=raw&height=325)](/screenshots/263?format=raw "Freetz-Weboberfläche")[Freetz-Weboberfläche]]]\

### USB-Stick erstellen

Nun formatieren wir unseren USB-Stick oder USB-Festplatte am PC in
**NTFS**, und geben ihm den Namen **USB** und legen folgende Ordner
darauf an:

-   **admin**
    -   **gast (Unterordner von admin)**
    -   **musik (Unterordner von admin)**
    -   **bilder (Unterordner von admin)**
    -   **filme (Unterordner von admin)**
    -   **dokumente (Unterordner von admin)**

Diesen so erstellten Stick stecken wir nun in den USB-Port der Fritzbox
und starten diese neu (reboot).\
Nach dem Reboot solltet ihr nun folgendes Freetz-Menu sehen:\
[[[![Neues Freetz-WebIF inkl gemounteten
USB-Stick](/screenshots/264?width=409&format=raw&height=325)](/screenshots/264?format=raw "Neues Freetz-WebIF inkl gemounteten USB-Stick")[Neues
Freetz-WebIF inkl gemounteten USB-Stick]]] Ganz unten kann man nun sehen
das der USB-Stick als **USB** (/var/media/ftp/**USB** ) gemountet wurde.
Sollte dort **uStor01** stehen, müsst ihr die letzten Schritte nochmals
kontrollieren.

### SWAP-File einrichten

1.) Wechseln nach ⇒ **Freetz** ⇒ **Einstellungen**\
2.) unter **Swap** den Pkt. **Aktiviert** aktivieren.\
3.) unter Pfad tragen wir nun folgendes ein:
**/var/media/ftp/USB/swapfile**\
4.) und unter Größe : **20** ein.\
5.) nun drücken wir den Button **Swap-Datei anlegen**\
6.) Im nächsten Fenster sollte man jetzt sehen wie die SWAP-Datei
angelegt wird.

``` {.wiki}
 Erstelle leere Datei ...
 20+0 records in
 20+0 records out
 Bereite Datei für Swap-Benutzung vor ...
 Setting up swapspace version 1, size = 20967424 bytes
```

Dieses Fenster kann man danach einfach schließen.\
Sollte alles richtig eingestellt sein, kann man SWAP über den Button
Start nun starten. Die Anzeige **stopped** sollte nach **running**
wechseln.\
\

### Samba

#### Einstellungen

##### Starttyp

alles auf **Automatisch**\

##### Konfiguration:

-   Samba security = Share
-   Benutzername: ftpuser
-   Passwort: \* \* \* \* \* \* (einfach leer lassen, Die Pkt. werden
    trotzdem angezeigt)
-   IP-Adresse: 192.168.178.1(255.255.255.0
-   Netbios Name: NAS
-   Arbeitsgruppe: WORKGROUP
-   Beschreibung: %h (Samba %v) ⇒ (ich würde diesen Inhalt löschen)
-   OS Level für Election: 20
-   Haken bei Bevorzugter Master

##### Standardfreigaben

Beide Haken setzen / gesetzt lassen\
[[[![Samba-
Einstellungen](/screenshots/79?width=409&format=raw&height=325)](/screenshots/79?format=raw "Samba- Einstellungen")[Samba-
Einstellungen]]]

#### Erweitert

In das leere Feld kopiert man nun folgenden Text:\

``` {.wiki}
log level = 1
socket options = TCP_NODELAY IPTOS_LOWDELAY
read raw = yes
write raw = yes
oplocks = yes
max xmit = 65535
dead time = 15
getwd cache = yes
lpq cache = 30 
unix charset = UTF-8
```

#### Freigaben

In das leere Feld kopiert man nun folgenden Text:\

``` {.wiki}
/var/media/ftp/USB USB-Stick 1 0 - USB-Stick
/var/media/ftp/USB/data/gast Gast 1 0 - Gast
/var/media/ftp/USB/data/musik Musik 1 0 - Musik
/var/media/ftp/USB/data/filme Filme 1 0 - Filme
/var/media/ftp/USB/data/bilder Bilder 1 0 - Bilder
/var/media/ftp/USB/data/dokumente Dokumente 1 0 - Dokumente
```

Wir haben nun 6 Windows-Freigaben für unserem USB-Stick erzeugt.

-   **USB-Stick** (hier sieht man den gesamten Inhalt des Sticks)
-   **Gast** (Freigegebener Ordner)
-   **Musik** (Freigegebener Ordner)
-   **Filme** (Freigegebener Ordner)
-   **Bilder** (Freigegebener Ordner)
-   **Dokumente** (Freigegebener Ordner)

[[[![Samba-Freigaben am
PC](/screenshots/265?width=409&format=raw&height=325)](/screenshots/265?format=raw "Samba-Freigaben am PC")[Samba-Freigaben
am PC]]] Diese können nun per **Netzlaufwerk verbinden** mit dem PC
verbinden.\
\
Hier eine kurze Beschreibung der Parameter anhand der ersten Freigabe:
(Diese Einträge sind jedoch nur möglich, wenn die aktuelle
<a href="../../../../FAQ.html#KonfigurationinderaktuellenSicherheitsstufenichtverf%C3%BCgbar" class="wiki">Sicherheitsstufe</a>
auf 0 gesetzt ist bzw. wird.)\
\
**Beispiel:**

``` {.wiki}
/var/media/ftp/USB USB-Stick 1 0 - USB-Stick 
```

> **/var/media/ftp/USB** dies ist der interner Pfad zum USB-Stick\
> **/USB-Stick** das ist das Freigegebenes Verzeichnis\
> **USB-Stick** Name der Freigabe der in der Windows-Netzwerkumgebung
> als Freigabe angezeigt wird.\
> **1** Gast-Zugang erlaubt, kein Benutzername und Passwort nötig\
> **0** Schreib-Lesezugriff aktiviert\
> **-** Grund für das - ????? (Muß rein, Begründung folgt !)\
> **USB-Stick** Kommentar\

Da wir als Netbiosname **NAS** vergeben hatte, lautet der Zugriff von
Windows auf die Freigabe nun:

``` {.wiki}
\\NAS\USB-Stick
```

[[[![Freigabe am PC
mounten](/screenshots/266?width=409&format=raw&height=325)](/screenshots/266?format=raw "Freigabe am PC mounten")[Freigabe
am PC mounten]]]\

### VSFTPD

#### Einstellungen

##### Starttyp

Starttyp auf **Automatisch** stellen

##### FTP Server

Server binden an Port: 2121 (Dieser Port muß von 21 nach 2121 geändert
werden da sich sonst VSFTPD nicht starten läßt. Möchte man den Port 21
benutzen, muß der AVM-FTP (ftpd) gestoppt werden (inetd muß dazu unter
Dienste auf stopped gesetzt werden).\

> **Achtung, das Stoppen von ftpd hat aber Auswirkung auf einige
> AVM-Dienste**\

##### Zugriff

Folgende Haken müssen wie folgt gesetzt sei:

-   **Anonymes FTP =** Nein
-   **Lokale Benutzer =** **Ja**
-   **chroot jail =** **Ja**
-   **Erlaube root login =** Nein
-   **Erlaube ftpuser login =** Nein

##### Erweiterte Einstellungen

-   Anzahl Verbindungen:
    -   insgesamt : **25**
    -   pro Client : **25**
-   Passive Ports:
    -   Minimum : **0**
    -   Maximum : **0**
-   Sonst sind keine Haken gesetzt

[[[![Zugriff und Erweiterte
Einstellungen](/screenshots/267?width=409&format=raw&height=325)](/screenshots/267?format=raw "Zugriff und Erweiterte Einstellungen")[Zugriff
und Erweiterte Einstellungen]]]

##### Zusätzliche Konfigurationsoptionen (für Experten)

In das leere Feld kopiert man nun folgenden Text:\

``` {.wiki}
user_config_dir=/var/media/ftp/USB/vsftp_user_conf
```

##### Logging

-   Logging aktivieren = angehakt
-   zusätzlich Protokoll-Log = leer

<!-- -->

-   Syslog = deaktiviert
-   Datei = aktiviert mit folgendem Text:

    ``` {.wiki}
    /var/media/ftp/USB/logs/vsftpd.log
    ```

[[[![Zusätzliche Konfig. +
Logging](/screenshots/268?width=409&format=raw&height=325)](/screenshots/268?format=raw "Zusätzliche Konfig. + Logging")[Zusätzliche
Konfig. + Logging]]]

##### Änderungen am USB-Stick

Folgende Ordner müssen noch direkt auf dem USB-Stick erzeugt werden:

-   **logs**
-   **vsftp\_user\_conf**

In diese Ordner kopieren wir nun die Datein aus diesem
[ZIP](/attachment/wiki/help/howtos/common/newbie/other/vsftpd.zip) wie
folgt:

-   **logs**
    -   syslog.log
    -   vsftpd.log
-   **vsftp\_user\_conf**
    -   admin
    -   gast
    -   mary
    -   paul

Das Kopieren der Dateien kann ja nun Dank gestartetem SAMBA direkt
passieren ohne das der USB-Stick von der Box getrennt werden muß.\

#### Rechtevergabe für FTP-User (wie ändere ich die Beispieldateien aus dem ZIP richtig)

Ob ein Neuer FTP-User Schreibrechte erhalten soll oder nur lesen können
soll wird wie folgt geregelt:\
Jeder Benutzer erhält eine Datei mit seinem Dateinamen im Ordner
**/var/media/ftp/USB/vsftp\_user\_conf/**

##### Inhalt der Datei :

1.) Mary und Admin: **write\_enable=yes** (User hat Schreibrechte und
Löschrechte)\
\
2.) Gast : **write\_enable=no** (User hat **keine** Schreibrechte)\
\
3.) Paul : Über diese Benutzerdateien ist es auch möglich einzelne
FTP-Befehle
(<a href="http://en.wikipedia.org/wiki/List_of_FTP_commands" class="ext-link"><span class="icon">​</span>Liste</a>)
für Benutzer zu verbieten. Hierzu fügt man folgende Zeile in die Datei
ein und entfernt die Befehle die der User nicht ausführen darf:

``` {.wiki}
cmds_allowed=ABOR,ACCT,ALLO,APPE,AUTH,CDUP,CWD,DELE,EPRT,EPSV,FEAT,HELP,LIST,MDTM,MKD,MODE,NLST,NOOP,OPTS,PASS,PASV,PBSZ,PORT,PROT,PWD,QUIT,REIN,REST,RETR,RMD,RNFR,RNTO,SITE,SMNT,STAT,STOR,STOU,STRU,SYST,TYPE,USER
```

So mit darf Paul Dateien auf den FTP kopieren und Verzeichnisse anlegen,
jedoch diese nicht wieder löschen. Also muß folgendes in der Datei
stehen:

``` {.wiki}
cmds_allowed=ABOR,ACCT,ALLO,APPE,AUTH,CDUP,CWD,EPRT,EPSV,FEAT,HELP,LIST,MDTM,MKD,MODE,NLST,NOOP,OPTS,PASS,PASV,PBSZ,PORT,PROT,PWD,QUIT,REIN,REST,RETR,RNFR,RNTO,SITE,SMNT,STAT,STOR,STOU,STRU,SYST,TYPE,USER
```

> **DELE** (Delete file), **RMD** (Remove a directory) wurden aus dem
> oben angegebenen String gelöscht.\
> \
> \
> Sollte etwas immer noch nicht gehen, dann den Router einfach nochmal
> neu starten.(Reboot der FritzBox).\

### FTP-User erzeugen

1.) **Telnet-Dienst** unter Freetz ⇒ Dienste starten.\
2.) [Putty starten](../newbie.html#PuTTYstarten) und sich per telnet mit
der Box verbinden (nicht per ssh)\

> Putty wird wie folgt eingestellt:

[[[![](/screenshots/87?width=409&format=raw&height=325)](/screenshots/87?format=raw)[]]]

> Nach drücken von **Open** und Eingabe folgender Daten **\[ login: root
> \]** und **\[ Password: freetz \]** solltet ihr folgendes Bild sehen:

[[[![](/screenshots/88?width=409&format=raw&height=325)](/screenshots/88?format=raw)[]]]\
\
3.) Nach dem Einloggen können wir nun beginnen FTP-User anzulegen.\

#### Wie ist der adduser-Befehl:;

> `adduser -h '''Verzeichnis''' '''Benutzername'''`\
>
> > **Verzeichnis**: Ordner auf dem Stick, der dem Benutzer zugeordnet
> > werden soll, z.B. **/var/media/ftp/USB/**\
> > **Benutzername**: Name des Benutzers\

Beim Erstellen des Benutzers wird danach gleich das Passwort abgefragt.
Dieses muss zweimal eingegeben werden, und es wird dabei nichts am
Bildschirm angezeigt, auch keine Sterne.\

##### FTP-User für unser Image anlegen:

Erzeugen wollen wir nun folgende User:\

-   **admin**
-   **paul**
-   **mary**
-   **gast**

Hierzu werden nun folgende Befehle in Putty eingegeben (Bitte auf Groß
und Kleinschreibung achten):

###### admin

``` {.wiki}
adduser -h /var/media/ftp/USB admin
```

###### paul

``` {.wiki}
adduser -h /var/media/ftp/USB/data paul
```

###### mary

``` {.wiki}
adduser -h /var/media/ftp/USB/data mary
```

###### gast

``` {.wiki}
adduser -h /var/media/ftp/USB/data/gast gast
```

So sollte z.B. die Meldung für admin im Putty-Fenster aussehen:\

``` {.wiki}
/var/mod/root # adduser -h /var/media/ftp/USB admin
adduser: /var/media/ftp/USB: Operation not permitted
Changing password for admin
New password:
Bad password: too short
Retype password:
Password for admin changed by root
```

Die Meldung `Operation not permitted` kommt, wenn es sich um ein
Dateisystem mit FAT oder NTFS Dateisystem handelt.\

Wenn man das Paßwort erneut wegen Falscheingabe ändern will, verwendet
man dazu den Befehl `passwd `**`Benutzername`**. Man wird dann wieder
zweimal nach dem neuen Paßwort gefragt.\
Einen Benutzer löschen kann man mit dem Befehl
`deluser `**`Benutzername`**.\
In jedem Fall müssen die Änderungen mit dem Befehl **modsave all**
wieder gespeichert werden.\
Anzeigen kann man die Datei mit dem Befehl **cat /var/tmp/passwd**.\
Nun melden wir uns noch mit folgendem Befehl von der Putty Konsole ab:\

``` {.wiki}
exit
```

### AVM-Firewall

#### Einstellungsseite

1.) Seite wechseln über den Pkt. Forwarding). 2.) FTP-Port freigegeben
siehe Bilder).
[[[![](/screenshots/85?width=817&format=raw&height=202)](/screenshots/85?format=raw)[]]]
Nach eingabe der Zahlen (siehe Oben) einfach auf **Hinzufügen** drücken
und das Ergenbins sollte wie Folgt aussehen:
[[[![](/screenshots/86?width=926&format=raw&height=253)](/screenshots/86?format=raw)[]]]
Um diese Einstellung nun endgültig zu speichern einfach den Haken
(Blinkendes Kästchen) setzen und den Reeboot der Box abwarten.\

Sonstige Fragen
---------------

### Wie muß ich meinen PC einstellen damit ich ein Image bauen kann

#### Linux

Bei Fragen zu Linux bitte
<a href="../install.html" class="wiki">hier</a> nachsehen

#### Windows

Für die Installation braucht ihr einen virtuellen PC (z.B. VirtualBox)
sowie ein Linux-System wie z.B.:Freetz-Linux:\
1.)
<a href="https://www.virtualbox.org/wiki/Downloads/" class="ext-link"><span class="icon">​</span>VirtualBox-Player</a>\
downloaden und über die Setup.exe installieren.\
2.)
<a href="http://sourceforge.net/projects/freetz-linux/files/freetz-linux-1.3.2/" class="ext-link"><span class="icon">​</span>Freetz-Linux</a>
herrunterladen und danach nach **C:\\Freetz-Linux** kopieren.\
3.) VirtualBox starten\
[[[![VirtualBox
starten](/screenshots/269?width=409&format=raw&height=325)](/screenshots/269?format=raw "VirtualBox starten")[VirtualBox
starten]]] 4.) VirtualBox-Image (freetz-linux-1.3.1.ova) einbinden über
Datei ⇒ Appliance für Import ⇒ freetz-linux-1.3.1.ova (einfach
durchklicken bis die Datei importiert wird.)\
[[[![Image
Importiert](/screenshots/270?width=409&format=raw&height=325)](/screenshots/270?format=raw "Image Importiert")[Image
Importiert]]] 5.) VM starten über doppelklick auf **freetz-linux**\
6.) Solltet ihr folgenden Fehler beim starten haben:\
[[[![Fehler beim
starten](/screenshots/271?width=409&format=raw&height=325)](/screenshots/271?format=raw "Fehler beim starten")[Fehler
beim starten]]] müßt ihr die VB noch auf Eure Netzwerkkarte einstellen:
[[[![Netzwerkkarte
ändern](/screenshots/272?width=409&format=raw&height=325)](/screenshots/272?format=raw "Netzwerkkarte ändern")[Netzwerkkarte
ändern]]]

### Image auf den PC kopieren

Es gibt mehere Arten das fertige Image auf den PC zu kopieren:\

> **a.) per FTP und !!TotalCommander:**\

Den aktuellen TotalComander findet ihr auf der Homepage vom
<a href="http://www.ghisler.com/ddownload.htm" class="ext-link"><span class="icon">​</span>TotalCommander</a>\
\
Als nächstes müssen wir die Ip-Adresse des Freetz-Linux ermitteln und
das machen wir über den Befehl **ifconfig** in der
Freetz-Linux-Umgebung:
[[[![](/screenshots/102?width=409&format=raw&height=325)](/screenshots/102?format=raw)[]]]
Als nächstes installieren wir den TotalCommander auf dem PC und starten
diesen dann. Die Freewaremeldung muss mit dem drücken der entsprechenden
Zahl (hier im Bsp. die 1.) bestätigt werden. Durch das drücken entstehen
keine weiteren Kosten!
[[[![](/screenshots/103?width=409&format=raw&height=325)](/screenshots/103?format=raw)[]]]
Nun richten wir die FTP-Verbindung im TC (TotalCommander) ein:\
[[[![](/screenshots/104?width=409&format=raw&height=325)](/screenshots/104?format=raw)[]]]
[[[![](/screenshots/105?width=409&format=raw&height=325)](/screenshots/105?format=raw)[]]]
[[[![](/screenshots/106?width=409&format=raw&height=325)](/screenshots/106?format=raw)[]]]
[[[![](/screenshots/107?width=409&format=raw&height=325)](/screenshots/107?format=raw)[]]]
[[[![](/screenshots/108?width=409&format=raw&height=325)](/screenshots/108?format=raw)[]]]

> **b.) per SFTP und WinSCP:**\

Hier nun der Weg per SFTP:\
Besorgt Euch einen SFTP-Client, z.B.
<a href="http://www.winscp.net/" class="ext-link"><span class="icon">​</span>WinSCP</a>.\
Ihr benötigt die IP-Adresse Eures virtuellen Freetz-Linux, diese erfährt
man durch

``` {.wiki}
ifconfig
```

Nach Start von WinSCP kann man im Ameldefenster die erforderlichen Daten
eingeben:\
Rechnername: eben ermittelte IP-Adresse\
Portnummer: 22\
Benutzername: freetz\
Kennwort: freetz\
Protokoll: SFTP\
\
Nach erfolgreicher Verbindung navigiert man in einer NC-artigen Ansicht
zum entsprechenden /images Verzeichnis und kopiert sich die Firmware mit
**F5 Kopieren**.\
\
Nach erfolgreicher Verbindung navigiert man in einer NC-artigen Ansicht
zum entsprechenden /images Verzeichnis und kopiert sich die Firmware mit
**F5 Kopieren**.\
\

> **c.) Using a mapped network drive:**\

Freetz-linux has samba configured by default, which allows you to map
the freetz-linux drive as a network drive in Windows. [[[![Map
freetz-linux as netwrok
drive](/screenshots/275?width=409&format=raw&height=325)](/screenshots/275?format=raw "Map freetz-linux as netwrok drive")[Map
freetz-linux as netwrok drive]]] For username and password:
freetz/freetz\

### Wie kann man eine gefreetzte Fritzbox updaten

Eine genaue Beschreibung und alles was ihr wissen müßt zu diesem Thema
steht in den <a href="../../../../FAQ.html" class="wiki">FAQ</a>'s

### Einige Programme haben ähnliche Funktionen, welche sind performanter?

> FTP: bftpd ist nicht zu empfehlen wenn Wert auf hohen Datendurchsatz
> gelegt wird da man damit nur in etwa die Hälft der möglichen Leistung
> erreicht. Vsftpd wird von sehr vielen benutzt und wird daher
> empfohlen\
> WWW: Wer Webseiten auf seiner Box hostet sollte vom Apache Abstand
> nehmen wenn es in Richtung Produktivsystem geht. Lighttpd stellt eine
> gute Alternative dar.\
> Webfilter: Oft wird gefragt ob man Privoxy zum Seitenfiltern nutzen
> kann. Die Antwort ist ja, die bisherige Empfehlung war das aber eher
> zu vermeiden und stattdessen Iptables zu nutzen weil sonst das gesamte
> Internet langsamer läuft.\

\
\

Linux-Befehle (Zielgruppe Newbies)
----------------------------------

### allgemeine Linux-Befehle

Einen Grundsatz an Linux-Befehlen findet Ihr:\
\
a.)<a href="http://www.linux-fuer-alle.de/doc_show.php?docid=33" class="ext-link"><span class="icon">​</span>Link 1</a>\
b.)<a href="http://www.larsrichter-online.de/lmember/linuxbefehle.php" class="ext-link"><span class="icon">​</span>Link 2</a>\

### Der vi Editor

\
**Vi** ist ein Texteditor in der Freetz/Linux-Umgebung. Mit diesem
können Dateien und Skripte bearbeitet werden.\
Dieses Möglichkeit sollte aber von Newbies **nur nach Anweisung oder in
Zusammenarbeit mit einem erfahrenen Freetz-Nutzer/Linux-Profi** genutzt
werden, da es sehr einfach ist die Box mit **vi nicht mehr erreichbar zu
machen**. Für die Konfigurationsdateien im Flash der FritzBox muss das
Skript nvi genutzt werden, da man diese Dateien nicht direkt mit vi
bearbeiten kann. Mit **nvi** geht es noch schneller die Box lahm zu
legen! **nvi** überschreibt auch, wenn man nichts geändert hat.\
\
a.)
<a href="http://www.my-space.li/schule/editor_VI.pdf" class="ext-link"><span class="icon">​</span>Kurzanleitung Editor &quot;vi&quot;</a>\
b.)
<a href="http://www.ip-phone-forum.de/showthread.php?p=313356" class="ext-link"><span class="icon">​</span>Hilfe aus dem IPPF</a>\
c.)
<a href="http://www.jux-net.info/jux2/docs/sys100/comm_13.html" class="ext-link"><span class="icon">​</span>weitere Homepage</a>\

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](other%3Faction=diff&version=44.html "Version 44 von gismotro")
<a href="/timeline?from=2014-07-06T16%3A32%3A39Z&amp;precision=second" class="timeline" title="Siehe Journal am 06.07.2014 16:32:39">vor 4 Jahren</a>]{}
[Zuletzt geändert am 06.07.2014 16:32:39]

</div>

</div>

<div id="attachments">

### Anhänge [(2)]

<div>

-   [user.sh](/attachment/wiki/help/howtos/common/newbie/other/user.sh "Anhang ansehen")<a href="/raw-attachment/wiki/help/howtos/common/newbie/other/user.sh" class="trac-rawlink" title="Download">​</a>
    ([392 Byte]) - hinzugefügt von *oliver*
    <a href="/timeline?from=2010-08-21T16%3A49%3A16Z&amp;precision=second" class="timeline" title="Siehe Journal am 21.08.2010 16:49:16">vor 8 Jahren</a>.
-   [vsftpd.zip](/attachment/wiki/help/howtos/common/newbie/other/vsftpd.zip "Anhang ansehen")<a href="/raw-attachment/wiki/help/howtos/common/newbie/other/vsftpd.zip" class="trac-rawlink" title="Download">​</a>
    ([1.0 KB]) - hinzugefügt von *gismotro*
    <a href="/timeline?from=2013-04-22T13%3A03%3A19Z&amp;precision=second" class="timeline" title="Siehe Journal am 22.04.2013 13:03:19">vor 5 Jahren</a>.
    “User Dateien für VSFTPD”

Alle Anhänge herunterladen als:
[.zip](/zip-attachment/wiki/help/howtos/common/newbie/other/)

</div>

</div>

</div>
