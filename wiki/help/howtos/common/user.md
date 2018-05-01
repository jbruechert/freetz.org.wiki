<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Benutzer dauerhaft in der passwd speichern
==========================================

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Beschreibung (Freetz-1.2.x)](user.html#BeschreibungFreetz-1.2.x)
2.  [Beschreibung (Freetz-1.1.x)](user.html#BeschreibungFreetz-1.1.x)
    1.  [Originalbeiträge zum HowTo](user.html#OriginalbeiträgezumHowTo)
    2.  [Vorgehen](user.html#Vorgehen)
    3.  [Alternative](user.html#Alternative)

</div>

Beschreibung (Freetz-1.2.x)
---------------------------

Benutzer können mit dem Busybox-Applet
<a href="http://busybox.net/downloads/BusyBox.html" class="ext-link"><span class="icon">​</span>adduser</a>
angelegt werden. Beispielhaft werden wir jetzt einen Benutzer
"freetzuser" erstellen. Er wird der Gruppe *users* zugeordnet. Sein
Heimverzeichnis soll */var/media/ftp sein*. Falls es dem Benutzer
möglich sein soll sich auf der Box via telnet/ssh anzumelden, muss ihm
eine Login-Shell zugewiesen werden. Dies geschieht durch den Parameter
`-s /bin/sh`. Der Parameter -g (GECOS field) ist eine Beschreibung des
Benutzers.

![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png) Dieses
Feld darf nicht auf *box user* oder *ftp user* gesetzt werden, da der
Benutzer sonst beim Neustart verloren geht.

``` {.wiki}
adduser freetzuser -G users -h "/var/media/ftp" -g "freetzuser" [-s /bin/sh]
```

Anschließend kann ein Password für den Benutzer gesetzt werden:

``` {.wiki}
root@fritz:/var/mod/root# adduser freetzuser -G users -h "/var/media/ftp" -g "freetzuser"
Changing password for freetzuser
New password:
Retype password:
Password for freetzuser changed by root
```

Dieses Verfahren ist für jeden weiteren Benutzer zu wiederholen. Nachdem
die gewünschten Benutzer angelegt wurden sind die Änderungen noch
rebootfest abzuspeichern. Dies geschieht durch die folgenden Befehle:

``` {.wiki}
modusers save
modsave flash
```

Die Benutzer können wie folgt überprüft werden:

``` {.wiki}
root@fritz:/var/mod/root# cat /etc/passwd
root:x:0:0:root:/mod/root:/bin/sh
nobody:x:100:1000:nobody:/home/nobody:/bin/false
ftpuser:any:1001:0:ftp user:/var/media/ftp:/bin/sh
freetzuser:x:1002:100:freetzuser:/var/media/ftp:/bin/sh
```

Beschreibung (Freetz-1.1.x)
---------------------------

Erzeugen einer User.sh auf der USB-Platte und diese beim Systemstart per
rc.custom (/var/media/ftp/uStor01/user.sh) einlesen lassen.

### Originalbeiträge zum HowTo

1.)
<a href="http://www.ip-phone-forum.de/showpost.php?p=1248433&amp;postcount=47" class="ext-link"><span class="icon">​</span>Original Post aus dem IPPF</a>\
2.)
<a href="http://www.ip-phone-forum.de/showpost.php?p=1246909&amp;postcount=11" class="ext-link"><span class="icon">​</span>Original Post aus dem IPPF</a>\

### Vorgehen

1.) Man speichert den Inhalt des Nachfolgenden Textes als User.sh auf
seinen PC\

``` {.wiki}
cat > /var/tmp/passwd << 'EOF'
root:x:0:0:root:/mod/root:/bin/sh
ftpuser:any:1000:0:ftp user:/var/media/ftp:/bin/sh
ftp:x:1:1:FTP account:/home/ftp:/bin/sh
User1:x:1001:1001:Linux User,,,:/var/media/ftp/uStor01/User1:/bin/sh
User2:x:1002:1002:Linux User,,,:/var/media/ftp/uStor01/User2:/bin/sh
User3:x:1003:1003:Linux User,,,:/var/media/ftp/uStor01/User3:/bin/sh
EOF
chmod 644 /var/tmp/passwd
```

2.) Man ruft die passwd seiner Box im Rudi-Shell-Menu auf (cat
/var/tmp/passwd)

[<img src="/raw-attachment/wiki/help/howtos/common/user/Rudi.JPG" width="500" height="500" />](/attachment/wiki/help/howtos/common/user/Rudi.JPG)

3.) man öffnet die User.sh und ersetzt den user1 bis user3 durch seine
Einträge aus der Rudi-Shell\
(einfach copy & paste).

4.) Datei speichern und auf den USB-Datenträger kopieren.

[<img src="/raw-attachment/wiki/help/howtos/common/user/usb.JPG" width="500" height="500" />](/attachment/wiki/help/howtos/common/user/usb.JPG)

5.) Folgenden Eintrag in der rc.custom erzeugen (Pfad und Dateiname
entpsrechend anpassen):

``` {.wiki}
/var/media/ftp/uStor01/user.sh
```

[<img src="/raw-attachment/wiki/help/howtos/common/user/rc.coustom.JPG" width="500" height="300" />](/attachment/wiki/help/howtos/common/user/rc.coustom.JPG)

6.) Eintrag mit übernehmen sichern und FritzBox neu starten.

Wenn Ihr alles Richtig gemacht habt und ich in diesem HowTo nichts
vergessen habe sollten Eure\
User nun in der passwd erhalten bleiben.

### Alternative

Man kann die Einträge aus 1.) auch direkt in die rc.custom schreiben.
Die Benutzer und Passwörter müssen natürlich auch in diesem Fall
angepasst werden.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](user%3Faction=diff&version=48.html "Version 48 von Spalanzani")
<a href="/timeline?from=2011-10-09T22%3A16%3A35Z&amp;precision=second" class="timeline" title="Siehe Journal am 09.10.2011 22:16:35">vor 6 Jahren</a>]{}
[Zuletzt geändert am 09.10.2011 22:16:35]

</div>

</div>

<div id="attachments">

### Anhänge [(4)]

<div>

-   [Editor.JPG](/attachment/wiki/help/howtos/common/user/Editor.JPG "Anhang ansehen")<a href="/raw-attachment/wiki/help/howtos/common/user/Editor.JPG" class="trac-rawlink" title="Download">​</a>
    ([36.1 KB]) - hinzugefügt von *gismotro*
    <a href="/timeline?from=2009-06-14T17%3A44%3A53Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.06.2009 17:44:53">vor 9 Jahren</a>.
-   [rc.coustom.JPG](/attachment/wiki/help/howtos/common/user/rc.coustom.JPG "Anhang ansehen")<a href="/raw-attachment/wiki/help/howtos/common/user/rc.coustom.JPG" class="trac-rawlink" title="Download">​</a>
    ([50.8 KB]) - hinzugefügt von *gismotro*
    <a href="/timeline?from=2009-06-14T17%3A45%3A03Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.06.2009 17:45:03">vor 9 Jahren</a>.
-   [Rudi.JPG](/attachment/wiki/help/howtos/common/user/Rudi.JPG "Anhang ansehen")<a href="/raw-attachment/wiki/help/howtos/common/user/Rudi.JPG" class="trac-rawlink" title="Download">​</a>
    ([96.1 KB]) - hinzugefügt von *gismotro*
    <a href="/timeline?from=2009-06-14T17%3A45%3A14Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.06.2009 17:45:14">vor 9 Jahren</a>.
-   [usb.JPG](/attachment/wiki/help/howtos/common/user/usb.JPG "Anhang ansehen")<a href="/raw-attachment/wiki/help/howtos/common/user/usb.JPG" class="trac-rawlink" title="Download">​</a>
    ([79.8 KB]) - hinzugefügt von *gismotro*
    <a href="/timeline?from=2009-06-14T17%3A45%3A25Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.06.2009 17:45:25">vor 9 Jahren</a>.

Alle Anhänge herunterladen als:
[.zip](/zip-attachment/wiki/help/howtos/common/user/)

</div>

</div>

</div>
