<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Pakete, Addons und
    CGI-Erweiterungen](packages.html#PaketeAddonsundCGI-Erweiterungen)
    1.  [Pakete](packages.html#Pakete)
    2.  [Addons](packages.html#Addons)
    3.  [CGI-Erweiterungen](packages.html#CGI-Erweiterungen)
    4.  [Apps](packages.html#Apps)
    5.  [Weiteres](packages.html#Weiteres)
2.  [Pakete nach
    Anwendungsgebieten](packages_tagged.html#PaketenachAnwendungsgebieten)
    1.  [Audio](packages_tagged.html#Audio)
    2.  [Home Automation](packages_tagged.html#HomeAutomation)
    3.  [Konsole](packages_tagged.html#Konsole)
    4.  [Monitoring](packages_tagged.html#Monitoring)
    5.  [Netzwerk](packages_tagged.html#Netzwerk)
        1.  [DynDNS](packages_tagged.html#DynDNS)
        2.  [File Transfer](packages_tagged.html#FileTransfer)
        3.  [Internet
            Messenging](packages_tagged.html#InternetMessenging)
        4.  [Konsole](packages_tagged.html#Konsole1)
        5.  [Proxies](packages_tagged.html#Proxies)
        6.  [Routing](packages_tagged.html#Routing)
        7.  [Security](packages_tagged.html#Security)
        8.  [Tunneling](packages_tagged.html#Tunneling)
        9.  [VPN](packages_tagged.html#VPN)
        10. [Web-Anwendungen](packages_tagged.html#Web-Anwendungen)
        11. [Sonstiges](packages_tagged.html#Sonstiges)
    6.  [Privacy](packages_tagged.html#Privacy)
    7.  [Programmiersprachen und
        -hilfen](packages_tagged.html#Programmiersprachenund-hilfen)
    8.  [Security](packages_tagged.html#Security1)
    9.  [System](packages_tagged.html#System)
        1.  [Dateisystem](packages_tagged.html#Dateisystem)
        2.  [Hardware an der Box](packages_tagged.html#HardwareanderBox)
        3.  [Verschiedenes](packages_tagged.html#Verschiedenes)
    10. [Telefonie](packages_tagged.html#Telefonie)
    11. [verschiedene Tools](packages_tagged.html#verschiedeneTools)
3.  [Bibliotheken (libraries)](libs.html#Bibliothekenlibraries)
    1.  [Abwählen von Bibliotheken](libs.html#AbwählenvonBibliotheken)
    2.  [Liste der Bibliotheken](libs.html#ListederBibliotheken)
4.  [Bibliotheken nach
    Anwendungsgebieten](libs_tagged.html#BibliothekennachAnwendungsgebieten)
    1.  [Hardware](libs_tagged.html#Hardware)
        1.  [USB](libs_tagged.html#USB)

</div>

Pakete, Addons und CGI-Erweiterungen
====================================

Diese WIKI-Seite dient als Überblick und sollte helfen sich für das eine
oder für das andere Paket zu entscheiden. Neben diesem Überblick
existiert noch
<a href="http://www.ip-phone-forum.de/showthread.php?t=180289" class="ext-link"><span class="icon">​</span>ein Thread in IPPF</a>,
wo jeder seine Lieblingskonfiguration posten kann. Diese
"Lieblingskonfigurationen" geben einen guten Richtwert dazu, wie viele
Pakete auf einmal die Box gerade noch ertragen kann, um noch stabil zu
funktionieren. Die Größenangaben (Platzbedarf/-einsparung im
komprimierten Dateisystem) sind nur ungefähre Richtwerte und können von
Version zu Version variieren.

Pakete
------

Pakete, die als "ex"
(<a href="help/howtos/common/external.html" class="wiki">external</a>)
markiert sind, lassen sich wahlweise "nach extern auslagern" (z.B. auf
einen USB-Stick). "St" beschreibt den aktuellen Stand (Status) der
Einbindung in Freetz (![{\*}](../chrome/wikiextras-icons-16/stable.png)
stable, ![{o}](../chrome/wikiextras-icons-16/testing.png) testing,
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
unstable), und ist nicht unbedingt immer aktuell (den aktuelleren Status
erkennt man daran, wo das Paket letztendlich in
<a href="help/howtos/common/install/menuconfig.html" class="wiki">menuconfig</a>
auftaucht. Das Paket ist ab "Version" in Freetz enthalten.

**Paketname**
**Beschreibung**
**ex**
**St**
**Größe**
**Version**
<a href="packages/aiccu.html" class="wiki">aiccu</a>
SixXS IPv6 tunnel
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.2
<a href="packages/apache.html" class="wiki">Apache + PHP</a>
Apache Webserver mit PHP
![{o}](../chrome/wikiextras-icons-16/testing.png)
550kb+
1.0
<a href="packages/asterisk.html" class="wiki">Asterisk</a>
PBX-Telefonanlage
![(./)](../chrome/wikiextras-icons-16/tick.png)
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
<a href="packages/autofs.html" class="wiki">autofs</a>
bindet Dateisysteme bei Bedarf ein
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/bash.html" class="wiki">Bash</a>
die **B**ourne **A**gain **Sh**ell
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
540kb+
1.0
[bfusb?]
Unterstützung für den AVM BlueFRITZ! USB Stick
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/bind.html" class="wiki">bind</a>
DNS-Server
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1,7mb+
1.2
<a href="packages/bip.html" class="wiki">BIP</a>
IRC Proxy
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/bluez.html" class="wiki">BlueZ</a>
Official Linux Bluetooth protocol stack
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~1mb\
(incl. libs)
2.0
<a href="packages/bluez-utils.html" class="wiki">Bluez-Utils</a>
Bluetooth Utilities
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/bftpd.html" class="wiki">bftpd</a>
kleiner FTP-Server
![{\*}](../chrome/wikiextras-icons-16/stable.png)
\~ 62kb
1.0
<a href="packages/bird.html" class="wiki">bird</a>
Internet Routing-Daemon
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/br2684ctl.html" class="wiki">br2684ctl</a>
Konfigurationstool für ATM Ethernet Bridging
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/bridge-utils.html" class="wiki">bridge-utils</a>
Kein Kartenspiel, sondern TCP bridging Utilities
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/callmonitor.html" class="wiki">Callmonitor</a>
ermöglicht Konfiguration von Aktionen bei eingehenden Anrufen
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/checkmaild.html" class="wiki">checkmaild</a>
POP3/ IMAP-Mailkonten regelmäßig auf neue Mails überprüfen lassen
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
16kb
1.0
<a href="packages/cifsmount.html" class="wiki">cifsmount</a>
Netzwerklaufwerke einbinden
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
[Collectd?]
Sammeln von Systeminformationen
![(./)](../chrome/wikiextras-icons-16/tick.png)
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
1.0
[classpath?]
Java Classpath
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/cpmaccfg.html" class="wiki">cpmaccfg</a>
internen Switch konfigurieren
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
[CryptSetup?]
Disk Encryption
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/ctorrent.html" class="wiki">CTorrent</a>
ein BitTorrent Client
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/curl.html" class="wiki">CURL</a>
ein Tool ähnlich wget mit SSL-Unterstützung
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/davfs2.html" class="wiki">davfs2</a>
WebDAV Share mounten
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/debootstrap.html" class="wiki">Debootstrap</a>
Debian Bootstrap
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/deco.html" class="wiki">deco</a>
Demos Commander - Dateimanager
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
\~ 60kb
1.0
<a href="packages/DemoPackageA.html" class="wiki">DemoPackageA</a>
Ein Demo-Plugin "Hello World"
![{o}](../chrome/wikiextras-icons-16/testing.png)
2.0
<a href="packages/digitemp.html" class="wiki">DigiTemp</a>
Werte von 1-wire devices auslesen
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/dns2tcp.html" class="wiki">Dns2TCP</a>
noch ein TCP Tunneler
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/dnsmasq.html" class="wiki">dnsmasq</a>
DNS-, DHCP- und TFTP-Server
![{\*}](../chrome/wikiextras-icons-16/stable.png)
\~100kb
1.0
[dosfstools?]
Utilities für das FAT Dateisystem
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/dropbear.html" class="wiki">dropbear</a>
kleiner SSH2-Server und Client
![{\*}](../chrome/wikiextras-icons-16/stable.png)
\~85kb
1.0
<a href="packages/dtach.html" class="wiki">dtach</a>
detaches a program from the terminal (similar to screen, but a lot
smaller)
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/dtmfbox.html" class="wiki">DTMFBox</a>
Softswitch-Applikation für SIP und CAPI (VoIP/ISDN)
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/e2fsprogs.html" class="wiki">e2fsprogs</a>
Utilities für das EXT2 Dateisystem
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~312kb
1.0
<a href="packages/emailrelay.html" class="wiki">E-MailRelay</a>
E-Mail Proxy/Forwarder
![{o}](../chrome/wikiextras-icons-16/testing.png)
<a href="packages/empty.html" class="wiki">Empty</a>
PTY Utility
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/espeak.html" class="wiki">eSpeak</a>
TTS-Sprachsynthesizer für Englisch und andere Sprachen
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/fortune.html" class="wiki">fortune</a>
Anzeige von Glückskeksen und anderen humorvollen Aphorismen
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~4kb
1.2
<a href="packages/fstyp.html" class="wiki">fstyp</a>
Erkennung von Dateisystemen
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/fuse.html" class="wiki">FUSE</a>
Filesystem in Userspace
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
[git?]
verteilte Versionsverwaltung von Dateien
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/gw6.html" class="wiki">gw6</a>
gogo6/freenet6 IPv6 tunnel
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/haserl.html" class="wiki">Haserl</a>
Haserl is a small program that uses shell or Lua script to create cgi
web scripts
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~37kb
1.0
<a href="packages/hiawatha.html" class="wiki">hiawatha</a>
Hiawatha is a webserver for Unix and has been build with security in
mind
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~105kb
2.0
<a href="packages/hd-idle.html" class="wiki">hd-idle</a>
Tool zum Abschalten inaktiver Festplatten
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/hol.html" class="wiki">hol</a>
Tool zum Abschalten von PCs über das Netzwerk
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/hp-utils.html" class="wiki">hp-utils</a>
Tools für HP-Drucker
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
\~104kB
1.2
<a href="packages/hplip.html" class="wiki">HPLIP</a>
HP Linux Imaging and Printing: Scannen und Tools für HP-Geräte
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
\~330kB
1.2
<a href="packages/htpdate.html" class="wiki">htpdate</a>
Zeitsynchronisierung über HTTP
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/httptunnel.html" class="wiki">httptunnel</a>
HTTP Tunnel Server
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
[iftop?]
'top' für's Netzwerk
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
52kB
1.2
<a href="packages/igmpproxy.html" class="wiki">igmpproxy</a>
Einfacher multicast routing daemon
![{o}](../chrome/wikiextras-icons-16/testing.png)
35kB
1.2
[ImapProxy?]
ImapProxy is a caching IMAP proxy server
![{o}](../chrome/wikiextras-icons-16/testing.png)
2.0
<a href="packages/inadyn-mt.html" class="wiki">inadyn</a>
kleiner dynamic DNS Client
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/inetd.html" class="wiki">inetd</a>
'Virtual' inetd package
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/inotify-tools.html" class="wiki">inotify Tools</a>
Protokollierung von bzw. Ereignissteuerung durch Dateisystem-Vorgänge(n)
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/iodine.html" class="wiki">iodine</a>
TCP over DNS Tunnel
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~55kb
1.0
<a href="packages/iptables.html" class="wiki">iptables</a>
Netfilter/IpTables (Linux Firewall)
![(./)](../chrome/wikiextras-icons-16/tick.png)
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
\~ 30kb
1.0
<a href="packages/irssi.html" class="wiki">Irssi</a>
IRC Client
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~780kb
1.0
<a href="packages/jamvm.html" class="wiki">JamVM</a>
eine kleine, doch vollständige Java VM
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~160kb
1.0
<a href="packages/knock.html" class="wiki">knockd</a>
Ermöglicht Port Knocking
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
\~ 60kb
1.0
<a href="packages/ldd.html" class="wiki">ldd</a>
List Dynamic Dependencies (wovon hängt was ab)
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/lighttpd.html" class="wiki">lighttpd</a>
freier kompakter Webserver
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/lsof.html" class="wiki">lsof</a>
kleines Programm, um alle offenen Dateien anzuzeigen
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/ltrace.html" class="wiki">ltrace</a>
wie <a href="packages/strace.html" class="wiki">strace</a>, nur halt für
Libraries
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/lua.html" class="wiki">Lua</a>
Lua Scripting Language
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~190kb
1.0
<a href="packages/lynx.html" class="wiki">Lynx</a>
Text-Modus Web-Browser
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/madplay.html" class="wiki">madplay</a>
MPeg Audio Decoder
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/matrixtunnel.html" class="wiki">matrixtunnel</a>
Matrixtunnel - SSL-Tunnel für abhörsicheren Zugang zur Box oder Systemen
dahinter
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~100kB
1.0
<a href="packages/mc.html" class="wiki">mc</a>
Midnight Commander - ein Unix-Dateimanager
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
400kb+
1.0
<a href="packages/mcabber.html" class="wiki">mcabber</a>
Jabber Console Client
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
~~<a href="packages/mediaserver.html" class="wiki">mediaserver</a>~~
Mediaserver aus der AVM Labor Version ( USB )
2.0
<a href="packages/mediatomb.html" class="wiki">MediaTomb</a>
MediaTomb UPnP MediaServer
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2MB+\
+\~2.5MB Libs
1.2?
<a href="packages/microperl.html" class="wiki">microperl</a>
Perl without operating-specific functions
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/minidlna.html" class="wiki">minidlna</a>
DLNA/UPnP-AV Server
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/mini_fo.html" class="wiki">minifo</a>
Overlay Filesystem - schreibgeschütztes Gerät beschreibbar machen
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/m-i-t.html" class="wiki">module-init-tools</a>
Utilities zum Verwalten von Kernelmodulen
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/mod.html" class="wiki">mod</a>
Base-Package. Es wird immer automatisch installiert
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.2
<a href="packages/mtr.html" class="wiki">mtr</a>
Netzwerkdiagnose - Ping und Traceroute in einem
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/nagios.html" class="wiki">Nagios</a>
Monitoring Programm
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/nano.html" class="wiki">nano</a>
Texteditor
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.1
<a href="packages/ncftp.html" class="wiki">ncftp</a>
NcFTP Client
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
233kb+
1.2
<a href="packages/ndas.html" class="wiki">ndas</a>
Network Direct Attached Storage
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/netcat.html" class="wiki">netcat</a>
Ermöglicht Ein- und Ausgaben über das Netzwerk (TCP und UDP)
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/nmap.html" class="wiki">nmap</a>
Utility for network exploration or security auditing
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
694kb
1.2
<a href="packages/netsnmp.html" class="wiki">Net-SNMP</a>
Simple Network Management Protocol Server
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/netatalk.html" class="wiki">netatalk</a>
AFP (Apple Filing Protocol) fileserver
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
\~750kB
1.2
<a href="packages/nfs-utils.html" class="wiki">nfs-utils</a>
NFS Utilities
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.1
[noip?]
dynamic DNS Update Client for noip
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/nfs.html" class="wiki">nfs</a>
Fritzbox als NFS-Client nutzen, um mehr Speicherplatz zu erhalten
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.1
<a href="packages/ntfs-3g.html" class="wiki">NTFS-3G</a>
NTFS Support
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/obexftp.html" class="wiki">ObexFTP</a>
ObexFTP Server
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
[OpenConnect?]
Cisco AnyConnect VPN Client
![{o}](../chrome/wikiextras-icons-16/testing.png)
2.0
<a href="packages/opendd.html" class="wiki">OpenDD</a>
Dynamic DNS Client
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/openntpd.html" class="wiki">openntpd</a>
Abgleich und Bereitstellung der Uhrzeit
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
[OpenSSH?]
SSH2-Server und Client, SFTP-Server
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
440kb+
1.1
<a href="packages/openvpn.html" class="wiki">openvpn</a>
ermöglicht Aufbau eines virtuellen privaten Netzwerks (VPN)
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/owfs.html" class="wiki">OWFS</a>
Unterstütztung für viele 1-wire devices
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/pciutils.html" class="wiki">pciutils</a>
Utilities für PCI Geräte
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.1
<a href="packages/php.html" class="wiki">PHP</a>
Server-side HTML embedded scripting language
![{\*}](../chrome/wikiextras-icons-16/stable.png)
\~5mb\
(without libs)
1.0
<a href="packages/pingtunnel.html" class="wiki">pingtunnel</a>
TCP mit ICMP Echo Anfragen und Antworten (ping) tunneln
![{\*}](../chrome/wikiextras-icons-16/stable.png)
\~40kb
1.0
[Polipo?]
Small and fast caching web proxy
![{\*}](../chrome/wikiextras-icons-16/stable.png)
\~220kB
1.2
<a href="packages/portmap.html" class="wiki">portmap</a>
portmap Utility
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.1
<a href="packages/pptp.html" class="wiki">pptp</a>
PPTP-Client
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
95kb
1.0
<a href="packages/pptpd.html" class="wiki">pptpd</a>
Poptop - Ein PPTP-Server
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
79kb
1.0
<a href="packages/privoxy.html" class="wiki">privoxy</a>
HTTP Proxy mit umfangreichen Filtermöglichkeiten
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/prosody.html" class="wiki">Prosody IM</a>
Prosody is a flexible communications server for Jabber/XMPP written in
Lua
![{o}](../chrome/wikiextras-icons-16/testing.png)
2.0
<a href="packages/quagga.html" class="wiki">Quagga</a>
The Quagga Software Routing Suite
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/radvd.html" class="wiki">radvd</a>
IPv6 router advertisement daemon
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
386kb
1.2
[rcapid?]
CAPI-Server
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/rrdtool.html" class="wiki">rrdtool</a>
Data logging and graphing system
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
424kb
1.0
[rsync?]
Effizientes Kopieren von Dateien über Netzwerk
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
410kb
1.2
<a href="packages/ruby.html" class="wiki">Ruby</a>
Ruby Scripting Language
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~1.3MB
1.0
<a href="packages/s3fslite.html" class="wiki">s3fslite</a>
FUSE file system for Amazon S3
![{o}](../chrome/wikiextras-icons-16/testing.png)
2.0
[SableVM?]
alternative Java VM
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
[Shell in a Box?]
Terminal im Webbrowser
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/samba.html" class="wiki">samba/nmbd</a>
Freigabe von Dateien über das SMB/CIFS-Protokoll (auch für Windows)
sowie Namensauflösung der Box im Netzwerk
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/sane-backends.html" class="wiki">SANE</a>
**S**canner **A**ccess **N**ow **E**asy (Scanner-Support, Scan-Server)
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
\~90-700kB
1.1
<a href="packages/screen.html" class="wiki">screen</a>
Fenstermanager zur Verwendung mit textbasierten Eingabefenstern
(Textkonsole)
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/ser2net.html" class="wiki">ser2net</a>
Serial to Network Proxy, COM-Ports über telnet und TCP nutzen
![{o}](../chrome/wikiextras-icons-16/testing.png)
2.0
<a href="packages/sispmctl.html" class="wiki">sispmctl</a>
GEMBIRD SiS-PM (sispm) USB-controlled power-outlet device (AKA
IntelliPlug) Support
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/smartmontools.html" class="wiki">SMARTmontools</a>
Zeigt S.M.A.R.T. Werte von Festplatten an
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/smstools3.html" class="wiki">smstools3</a>
Senden/Empfangen von SMS mit UMTS-Stick
![{o}](../chrome/wikiextras-icons-16/testing.png)
2.0
<a href="packages/socat.html" class="wiki">socat</a>
eine Art erweitertes
<a href="packages/netcat.html" class="wiki">netcat</a> (inkl. SSL
Support)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
[squid?]
Web Proxy Server
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/strace.html" class="wiki">strace</a>
Tool zum "Tracen" von Programmen
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/streamripper.html" class="wiki">Streamripper</a>
Record mp3 streams
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/stunnel.html" class="wiki">stunnel</a>
SSL-Tunnel für TCP-Verbindungen
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/subversion.html" class="wiki">subversion (svn)</a>
Software zur Versionsverwaltung von Dateien und Verzeichnissen
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/sundtek.html" class="wiki">Sundtek Treiber</a>
Treiber für Sundtek DVB Sticks
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/tcpdump.html" class="wiki">tcpdump</a>
Überwachung und Auswertung des Netzwerkverkehrs
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
full: \~680kb\
mini: \~350kb
1.0
<a href="packages/tcp_wrappers.html" class="wiki">tcp_wrappers</a>
Host-basiertes Networking ACL System
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/tinc.html" class="wiki">Tinc</a>
VPN Daemon
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
1.1
<a href="packages/tinyproxy.html" class="wiki">tinyproxy</a>
HTTP and HTTPS Proxy
![{\*}](../chrome/wikiextras-icons-16/stable.png)
\~ 70kB
1.0
<a href="packages/tor.html" class="wiki">tor</a>
SOCKS Proxy mit Anonymisierungsfunktion
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/transmission.html" class="wiki">transmission</a>
kleiner BitTorrent Client
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
[tree?]
rekursives Auflisten von Verzeichnissen in Baum-Struktur
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/unbound.html" class="wiki">unbound</a>
Unbound is a validating, recursive, and caching DNS resolver
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
2.0
[umurmur?]
kleiner Mumble Server
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
[unrar?]
rar-Archive auf der Box entpacken
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
174kb
1.2
<a href="packages/usbip.html" class="wiki">USB-IP</a>
USB Device Sharing über IP
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
1.0
<a href="packages/usbroot.html" class="wiki">USB-root</a>
Auslagerung von / auf ein USB-Laufwerk
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
<a href="packages/usbutils.html" class="wiki">usbutils</a>
USB Geräte und Informationen auflisten
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.1
<a href="packages/vim.html" class="wiki">vim</a>
"vi improved": Text-Editor
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.0
[vnstat?]
Network traffic monitor
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.2
<a href="packages/vpnc.html" class="wiki">vpnc</a>
Client für den Cisco VPN-Konzentrator
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/vsftpd.html" class="wiki">vsftp</a>
Schneller, frei konfigurierbarer und sicherer FTP Server
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.0
<a href="packages/vtund.html" class="wiki">vtun</a>
virtueller Tunnel (VPN) über TCP/IP Netzwerke
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.2
<a href="packages/wget.html" class="wiki">wget</a>
WGet Utility (Dateien aus dem Internet von Kommandozeile downloaden)
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~150kb
1.0
<a href="packages/wol.html" class="wiki">WOL</a>
Wake on LAN (Ersatz für ether-wake)
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/wput.html" class="wiki">wput</a>
Das Gegenstück zu "wget": Dateien per HTTP hochladen
![(./)](../chrome/wikiextras-icons-16/tick.png)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/xmail.html" class="wiki">xmail</a>
Mail server
![{\*}](../chrome/wikiextras-icons-16/stable.png)
1.2
[Xpdf?]
PDF-Tools: Konvertierung nach PostScript/Text + Informationen (nicht der
Viewer!)
![{o}](../chrome/wikiextras-icons-16/testing.png)
1.1
<a href="packages/xrelayd.html" class="wiki">xrelayd</a>
kleiner stunnel Ersatz (Nachfolger von matrixtunnel)
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~200kb
1.0
<a href="packages/ziproxy.html" class="wiki">ziproxy</a>
Forwarding, non-caching, HTTP proxy targeted for traffic optimization
![{o}](../chrome/wikiextras-icons-16/testing.png)
\~113kb\
libs: \~312kb
2.0
Addons
------

Addons sind Pakete, die (noch) nicht direkt in Freetz eingebunden sind
(für diese existiert noch kein Eintrag in der
<a href="help/howtos/common/install/menuconfig.html" class="wiki">menuconfig</a>),
und daher zur Einbindung noch ein wenig
<a href="help/howtos/development/install_addon.html" class="wiki">Handarbeit</a>
erfordern.

  -------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------
  **Paketname**                                                  **Beschreibung**

  <a href="packages/nhipt.html" class="wiki">nhipt</a>\          Leistungsfähige Web-Oberfläche zur Konfiguration der Iptables Firewall\
  \                                                              Unterstützt alle iptables / ip6tables Module (IPv4 & IPv6) als dynamisches freetz Paket direkt von USB Stick (NEW)

  <a href="packages/fritzload.html" class="wiki">FritzLoad</a>   FritzLoad kann automatisiert Dateien von bzw. zu Sharehostern herunter- und hochladen

  <a href="packages/fhem.html" class="wiki">FHEM</a>             Überwachung und Steuerung von Home Automation Systemen, u.a. FS20 (mächtige Variante)

  <a href="packages/fhzctrl.html" class="wiki">fhzctrl</a>       Überwachung und Steuerung von Home Automation Systemen, u.a. FS20 (einfache Variante)
  -------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------

CGI-Erweiterungen
-----------------

  ------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------ ------------------- -------------
  **Paketname**                                                                  **Beschreibung**                                                                                             **Größe**           **Version**
  <a href="packages/authorized-keys.html" class="wiki">authorized_keys</a>       Web-Oberfläche für root's authorized\_keys von Dropbear & OpenSSH                                                                1.2
  <a href="packages/avm-firewall.html" class="wiki">AVM firewall CGI</a>         Web-Oberfläche um die von AVM dem User vorenthaltene integrierte Firewall zu administrieren                  \~ 17kb             1.0
  <a href="packages/dnsd.html" class="wiki">dnsd</a>                             Small static DNS server daemon (busybox)                                                                     \~483kb             2.0
  <a href="packages/downloader.html" class="wiki">downloader-cgi</a>             Web-Oberfläche zum Nachladen von Dateien ins RAM beim Hochfahren der Box                                     \~ 2kB              1.0
  <a href="packages/iptables-cgi.html" class="wiki">iptables-cgi</a>             Web-Oberfläche für Iptables                                                                                  &gt; 70kb           1.0
  <a href="packages/nano-shell.html" class="wiki">Nano-Shell</a>                 Minimal-Shell für komplette Befehlseingabe via Web-URL                                                                           1.0
  <a href="packages/nfsd.html" class="wiki">nfsd-cgi</a>                         Web-Oberfläche zur Konfiguration des NFS-Servers                                                                                 1.1
  <a href="packages/nhipt.html" class="wiki">nhipt</a>                           Leistungsfähige Web-Oberfläche zur Konfiguration der Iptables Firewall (IPv4 & IPv6) (NEW)                   63kb                1.2
  <a href="packages/rrdstats.html" class="wiki">RRDstats</a>                     Web-Oberfläche zur Konfiguration des RRDtools (Round Robin Database Tool)                                                        1.0
  <a href="packages/onlinechanged_cgi.html" class="wiki">Onlinechanged-CGI</a>   Web-Oberfläche zur Definition eigener Onlinechanged-Skripten, die bei Verbindungswechsel ausgeführt werden                       2.0
  <a href="packages/rudi-shell.html" class="wiki">Rudi-Shell</a>                 Rudi(mentär)-Shell für komplette Systemkontrolle via Web                                                                         1.0
  <a href="packages/phpxmail.html" class="wiki">PHPXMail</a>                     PhpXmail is a web based management software for the Xmail mail server written in php                         \~90kb (ohne PHP)   1.2
  <a href="packages/ppp.html" class="wiki">ppp-cgi</a>                           Web-Oberfläche zur Konfiguration des pppd                                                                                        1.2
  <a href="packages/spindown.html" class="wiki">spindown-cgi</a>                 Web-Oberfläche für sg3\_utils (Sleep-Modus für angeschlossene Festplatten)                                   28kb                1.0
  <a href="packages/syslogd.html" class="wiki">syslogd-cgi</a>                   Web-Oberfläche für den Syslogd                                                                                                   1.0
  <a href="packages/virtualip.html" class="wiki">virtualip-cgi</a>               ermöglicht das Anlegen virtueller IPs auf der Box                                                                                1.0
  <a href="packages/wol.html" class="wiki">wol-cgi</a>                           Web-Oberfläche für Wake on LAN                                                                                                   1.0
  ------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------ ------------------- -------------

Apps
----

Externe Apps die für Freetz entwickelt worden sind, um Freetz funktionen
über ein Mobile Device zu steuern (Android, IOS, etc):

Freetz Manager (IOS / iPhone / iPad)
<a href="https://itunes.apple.com/us/app/freetz-manager/id658333400?l=de&amp;ls=1&amp;mt=8" class="ext-link"><span class="icon">​</span>https://itunes.apple.com/us/app/freetz-manager/id658333400?l=de&amp;ls=1&amp;mt=8</a>

-   Services Start/Stop/Restater
-   Fritzbox Shutdown/Restart
-   Fritzbox/Freetz Status (Hardware, Netzwerk, Ram, Packete, Log, etc)
-   Preis: \$1,99

Weiteres
--------

Seit 18.09.2009 gibt es \[in der Entwicklerversion\] drei optionale
Erweiterungen zum WebIF, die einen informativen Charakter haben:

1.  .config kann nun in einer gefilterten Version optional auf die Box
    "mitgenommen" werden. Dadurch ist es möglich, die
    FREETZ-Konfiguration auch dann auszulesen, wenn die Image-Datei
    längst verloren ist.

<!-- -->

2.  BOX-INFO: Hardware- und Firmwarespezifische Informationen über die
    Box (AVM-Teil). Auch Umgebungsvariablen der Box können angesehen
    werden.

<!-- -->

3.  FREETZ-INFO: Versteckte Informationen über FREETZ. Hier kann z.B.
    .config oder
    <a href="help/howtos/common/external.html" class="wiki">externalisierte</a>
    Dateien angezeigt werden. Auch Erstellungsdatum vom FREETZ-Image und
    Benutzerdefinierte Informationen können durch FREETZ-INFO im WebIF
    dargestellt werden.

BOX-INFO- und FREETZ-INFO-Seiten können sowohl im menuconfig (zum
Platzsparen), als auch im FREETZ-WebIF deaktiviert werden. Beide Seiten
sind zwar eigenständige CGIs, bilden aber in dem Sinne kein Paket und
gehören zum mod selbst als optionale Teile. Standardmäßig sind alle drei
INFO-Komponenten aktiviert und können im menuconfig bei aktiviertem
"Expertenansicht" unter "Advanced Settings" abgewählt werden.

Für die <a href="patches.html" class="wiki">Patches</a> gibt es eine
eigene Sektion.

If you get the message */var/flash/freetz too big* or similar after
trying out several packages then:

1.  Login using telnet (or SSH)
2.  Goto the directory */var/tmp/flash*
3.  Remove the files of packages you don't use anymore
4.  *modsave*

Another trick is to move configuration files of external packages also
to external storage and to make symbolic links to them, for example:

1.  *mv /var/tmp/flash/php.ini /var/media/ftp/uStor01/config/php.ini*
2.  *ln -s /var/media/ftp/uStor01/config/php.ini /var/tmp/flash/php.ini*
3.  *Modsave*

Note that these configuration files don't get backed up using the Freetz
menu!

Yet another option is to integrate static data, like certificates, into
the flash image, see
<a href="help/howtos/development/integrate_own_files.html#FesteIntegrationüberdasFreetzImage" class="wiki">here</a>
for details.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](packages%3Faction=diff&version=188.html "Version 188 von Izzy")
<a href="/timeline?from=2015-09-14T21%3A03%3A20Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.09.2015 21:03:20">vor 2 Jahren</a>]{}
[Zuletzt geändert am 14.09.2015 21:03:20]

</div>

</div>

</div>
