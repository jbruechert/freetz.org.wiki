<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Freetz Patches
==============

-   Die Größenabgaben (Platzeinsparung im komprimierten Dateisystem)
    sind nur ungefähre Richtwerte und können von Version zu Version
    variieren.
-   Es werden nur Patches angezeigt die für die ausgewählt FritzBox
    nutzbar sind
-   Die Auswirkungen eines Patches sind nicht unbedingt im
    AVM-Webinterface sichtbar

= Web menu patches =
Freetz **Funktionserweiterung-Patches** dienen dazu, das Verhalten der
FritzBox zu verbessern, indem einige Funktionen der Original-Firmware
verbessert oder erweitert werden. Neben diesem Überblick über die
**Patches** existiert noch
<a href="http://www.ip-phone-forum.de/showthread.php?t=180289" class="ext-link"><span class="icon">​</span>ein Thread in IPPF</a>,
wo jeder seine Lieblingskonfiguration posten kann. Diese
"Lieblingskonfigurationen" geben einen guten Richtwert dazu, welche
Patches in welcher Konfiguration sinnvoll und zu empfehlen sind. Denn
auch hier gilt auf keinen Fall die Regel "je mehr desto besser".
**Name**
**Beschreibung**
**Größe**
[Patch VCC?]
Es kann der 2. VCC bearbeitet werden
-
[Patch ATA?]
Es kann die ATA Konfiguration bearbeitet werden
-
<a href="patches/enum.html" class="wiki">Patch enum</a>
Fügt dem WebIF Konfigurationsseiten für ENum hinzu
-
[DSL settings?]
Es können mehr DSL Optionen bearbeitet werden
-
[external SIP?]
Es können externe SIP verbindungen konfiguriert werden
-
<a href="patches/alarmclock.html" class="wiki">Patch 3rd alarm-clock</a>
Fügt einen 3. Wecker zum AVM WebIF hinzu
-
<a href="patches/signed.html" class="wiki">Patch webmenu signed message</a>
Entfernt den Hinweis auf "nicht unterstützte Modifikationen" aus dem AVM
WebIF
-
= USB patches =
Patches die die Funktionalität von USB Geräten beeinflussen
**Name**
**Beschreibung**
**Größe**
~~<a href="patches/usb_names.html" class="wiki">Patch USB storage names</a>~~
Vergibt einheitliche Namen für USB-Speichermedien und verbessert
deutlich die Unterstützung der USB-Speichermedien
-
~~<a href="patches/exec_autorun.html" class="wiki">Execute autorun</a>~~
Ermöglicht autorun.sh nach Mounten eines USB Speichermediums auszuführen
-
<a href="patches/freetzmount.html" class="wiki">FREETZMOUNT</a>
Vergibt einheitliche Namen für USB-Speichermedien, verbessert deutlich
die Unterstützung der USB-Speichermedien, ermöglicht mounten nach LABEL.
FREETZMOUNT ist der Nachfolger vom USB-Storage-Patch und beinhaltet auch
autorun/autoend patch. Nach dem Umstieg zu FREETZMOUNT wird es empfohlen
das Paket fstyp manuell abzuwählen.
-
<a href="patches/maxdevcount.html" class="wiki">Raise the count of connectable usb devices</a>
Erhöht die Anzahl maximal anschließbarer USB-Devices auf 9
-
<a href="patches/multpile_printers.html" class="wiki">Multiple Printers</a>
Ermöglicht die Nutzung mehrere Drucker an der FritzBox
-
[Modify UMTSD?]
Der umtsd wird nur für bekannte Modems gestartet und blockiert so
/dev/ttyUSB? nicht.
-
<a href="patches/custom_udev_rules.html" class="wiki">Custom UDEV rules</a>
Es können eigene Regeln die UDEV auswertet hinterlegt werden.
-
= Removal patches =
Freetz **Remove-Patches** (auch Removes genannt) dienen dazu, Platz für
andere <a href="packages.html" class="wiki">Pakete</a> zu schaffen,
indem nicht benötigte Bestandteile der Original-Firmware entfernt
werden. Neben diesem Überblick über die **Remove-Patches** existiert
noch
<a href="http://www.ip-phone-forum.de/showthread.php?t=180289" class="ext-link"><span class="icon">​</span>ein Thread in IPPF</a>,
wo jeder seine Lieblingskonfiguration posten kann. Diese
"Lieblingskonfigurationen" geben einen guten Richtwert dazu, welche
Removes in welcher Konfiguration sinnvoll und zu empfehlen sind. Denn
auch hier gilt auf keinen Fall die Regel "je mehr desto besser". Wenn
ein Freetz-Package eine Funktionalität ersetzt kann automatisch ein
Remove-Patch ausgewählt werden
**Name**
**Beschreibung**
**Größe**
[Remove Annex X firmware file?]
Die entsprechende Annex Firmware wird entfernt. Es wird immer nur eine
benötigt, im ATA-Modus (z.B. Kabelanschlus) keine.
je 335-745kB
[Remove v1/v2 piglet file(s)?]
Es wird nur eine Version abhängig von der Hardversion benötigt.
?
<a href="patches/remove_assistant.html" class="wiki">Remove assistant</a>
Entfernt den Einrichtungs-Assistenten. Achtung! Dadurch ist die
automatische Einrichtung z.B. mit 1und1-Startcode nicht mehr möglich.
ca. 50kB
<a href="patches/remove_aura_usb.html" class="wiki">Remove aura usb</a>
Entfernt die Unterstützung für den AVM-USB-Fernanschluss (hierfür hat
FREETZ das Paket <a href="packages/usbip.html" class="wiki">USB-IP</a>
zu bieten)
ca. 16kB
[Remove avalanche\_usb.ko?]
???
ca. 60kB
[Remove AVM NAS Webinterface?]
Das AVM-NAS Webinterface wird entfernt und kann nicht mehr genutzt
werden. Entfernt auch den AVM-Media-Server (s. u.)
ca. 390kB
<a href="patches/remove_vpn.html" class="wiki">Remove AVM vpn</a>
Entfernt AVM-VPN-Server (FREETZ bietet OpenVPN als Alternative)
ca. 123kB
[Remove AVM web server?]
Der Webserver für das AVM-Webinterface wird entfernt und durch httpd
(immer in Freetz enthalten) ersetzt. (Zusammen mit UPnP kann auch die
libwebsrv.so library entfernt werden.)
5(+38)kB
[Remove branding?]
Es können verschieden Brandings entfernt werden. Das auf der Box aktive
Branding darf nicht entfernt werden||?
<a href="patches/remove_capi.html" class="wiki">Remove CapiOverTCP</a>
Entfernt CapiOverTCP-Schnittstelle der FritzBox. Achtung! CapiOverTCP
wird von mehreren nützlichen PC-Programmen für den Zugriff auf die Box
benutzt! FritzFax nutzt z.B. diese Schnittstelle, um Faxe von PC aus
über die FritzBox zu verschicken
ca. 10kB
[Remove chronyd?]
Der chronyd zur Zeitsynchronisation wird entfernt. Dessen Aufgabe
übernimmt dann multid.
165-215kB
[Remove cdrom.iso?]
Die cdrom.iso wird entfernt.
130-265kB
[Remove DECT files?]
Es können keine DECT Geräte mehr verbunden werden.
20-360kB
<a href="patches/remove_dsld.html" class="wiki">Remove dsld</a>
Entfernt den DSL-daemon - die Box kann dann nur noch als IP-Client
verwendet werden. Achtung! Ohne dsld kann die Box keine DSL-Verbindung
aufbauen und auch "Internet über LAN" geht nicht mehr, weil der dsld
auch Firewall und NAT übernimmt.
115-245kB
[Remove showdsldstat?]
Entfernt showdsldstat, ein Werkzeug mit dem der Status der
Internetverbindung (CPMAC-Modus, Verbindungszeit, DNS-Server und
Router), IPv6, VoIP und TR069 angezeigt werden kann.
10-30kB
[Remove dtrace?]
Entfernt trace Debugging-Utility für den D-Kanal von ISDN
85-225kB
<a href="patches/remove_ftpd.html" class="wiki">Remove ftpd</a>
Entfernt den AVM-FTP-Server (kann durch die Freetz-Pakete vsftpd oder
bftpd ersetzt werden)
ca. 30kB
<a href="patches/remove_help.html" class="wiki">Remove help</a>
Entfernt die Online-Hilfe zum AVM-WebIF
ca. 20kB
[Remove jffs2.ko?]
Entfernt das Kernelmodul für
<a href="http://en.wikipedia.org/wiki/JFFS2" class="ext-link"><span class="icon">​</span>JFFS2</a>.
Benötigt zur Nutzung des optionalen, internen Speichers */data*, wo z.B.
Anrufbeantworterdaten und AVM-Plugins (7270\_v1) gespeichert werden,
sofern die Firmware genügend Platz im Flash-Speicher frei gelassen hat
und kein USB-Speicher angeschlossen ist.
144-192kB
[Remove lsof?]
Entfernt lsof.
ca. 150kB
<a href="patches/remove_mediasrv.html" class="wiki">Remove mediasrv</a>
Entfernt den AVM-Media-Server
ca. 40kB
<a href="patches/remove_minid.html" class="wiki">Remove minid</a>
Entfernt die Unterstützung für FritzMini
ca. 215kB
<a href="patches/remove_myfritz.html" class="wiki">Remove MyFritz</a>
Entfernt das MyFritz Web Interface (AVM's DynDNS)
ca. 1.1MB
[Remove NTFS support?]
AVM's NTFS Unterstützung wird entfernt.
118-180kB
[Remove printserv?]
Die Fritzbox kann kein Druckserver mehr sein.
15-20 kB
[Remove run\_clock?]
Der Betriebsstundenzähler wird entfernt.
10-15kB
<a href="patches/remove_samba.html" class="wiki">Remove Samba</a>
Entfernt den AVM-Samba-Server
300-600kB
[Remove strace?]
Entfernt strace.
ca. 440kB
<a href="patches/remove_support.html" class="wiki">Remove the support-files</a>
Entfernt die support-files, welche man über die URL
<a href="http://fritz.box/html/support.html" class="ext-link"><span class="icon">​</span>http://fritz.box/html/support.html</a>
generieren und abspeichern kann.
ca. 8kB
<a href="patches/remove_tr069.html" class="wiki">Remove tr069 stuff</a>
Entfernt tr069 (Remote-Konfiguration durch den Provider). Ohne tr069 ist
keine Einrichtung mit 1und1-Startcode möglich.
ca. 70kB
[Remove UMTS support?]
Danach kann die FritzBox keine UMTS Verbindung mehr aufbauen.
ca. 12kB
<a href="patches/remove_upnp.html" class="wiki">Remove UPnP daemon</a>
Entfernt den UPnP-daemon. Achtung! Ohne UPnP-daemon ist keine
Einrichtung von FritzFax möglich.
ca. 10kB
<a href="patches/remove_usermand.html" class="wiki">Remove usermand</a>
Entfernt die ausschließlich für die Kindersicherung benötigten Dateien
(usermand, userman.ko).\
Für die FBox **WLAN 3170** bitte diesen Patch nicht auswählen**,
ansonsten gibt es Dauerreboot.**
ca. 40kB
[Remove AVM e2fsprogs binaries?]
Entfernt blkid, fsck, mkfs.
ca. 220kB
[Remove VoIP files?]
Entfernt Daten für VoIP-Betrieb.
ca. 250kB
[Remove VoIP & ISDN files?]
Entfernt vollständig neben dem VoIP-daemon noch die
Telefoniefunktionalität der Box. Achtung! Damit funktioniert die Box
dann **nicht** mehr als Telefonanlage.
?
[Remove webdav?]
Entfernt die Dateien die für Webdav benötigt werden.
10-510kB
[Remove WLAN files?]
Entfernt Daten für WLAN-Betrieb.
ca. 700kB
= Replacement patches =
**Name**
**Beschreibung**
**Größe**
[Replace AVM SSL Libs?]
Die SSL Libs von AVM werden ersetzt.
ca. 400kB
[Replace dtrace?]
Statt dtrace wird ein eigenes
<a href="packages/mod.html#dtrace" class="wiki">Script</a> (per
Telefoncode) ausgeführt.
85-225kB
<a href="patches/replace_onlinechanged.html" class="wiki">Replace onlinechanged</a>
Onlinechanged wird durch eigenen IP-Watchdog angestoßen (geht auch auf
IP-Clients).
-
= Additional patches =
**Name**
**Beschreibung**
**Größe**
[Add Annex firmware file?]
Fügt eine Annex firmware ins Image ein.
?
[Enforce urloader settings?]
Ändert das Environment des Urloaders.
-
= Misc patches =
**Name**
**Beschreibung**
**Größe**
[Change LED semantics to W920V?]
Passt die LEDs der Beschriftung vom Speedport an.
-
[Disable serial console?]
Deaktiviert die Konsole am internen seriellen Port.
-
= AVM daemons =
**Name**
**Beschreibung**
**Größe**
[Disable igd/upnp?]
Es werden immer die Parameter gesetzt um dsld's IGD & multid's
UPNP-device zu deaktivieren.
<a href="patches/remove_upnp.html" class="wiki">Remove UPnP daemon</a>
nutzt diese Option.
-
[Disable ntp client?]
Die Sytemzeit wird nicht von multid gesetzt. Ausgewählt wenn chrony
vorhanden ist oder ein eigener Zeitserver wie zB OpenNTPd.
-
[Disable IGMP?]
Der IGMP-Proxy von multid wird deaktiviert.
-
[Disable tr069?]
Das tr069discover von multid wird abgeschaltet. Wird vom Patch
<a href="patches/remove_tr069.html" class="wiki">Remove tr069 stuff</a>
automatisch ausgewählt.
-
[Disable DNS?]
Der DNS-Port wird (mit Hilfe von libmultid) nicht von multid belegt. So
kann ein anderer DNS-Server genutzt werden, das Dynamic-DNS Update sowie
die Zeitsysnchronisation funktionieren weiterhin.
-
= Invisible? patches =
**Name**
**Beschreibung**
**Größe**
<a href="patches/onlinechanged.html" class="wiki">Onlinechanged</a>
Ermöglicht das Ausführen von Skripten bei einer Änderung des
Online-Statuses der Box
-

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](patches%3Faction=diff&version=40.html "Version 40 von Izzy")
<a href="/timeline?from=2015-09-15T09%3A29%3A57Z&amp;precision=second" class="timeline" title="Siehe Journal am 15.09.2015 09:29:57">vor 2 Jahren</a>]{}
[Zuletzt geändert am 15.09.2015 09:29:57]

</div>

</div>

-   Tags
-   [patches](patches.html)

</div>
