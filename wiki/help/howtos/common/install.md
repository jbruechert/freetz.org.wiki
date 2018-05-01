<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Index

1.  [Installation](install.en.html#Installation)
    1.  [Virtual LINUX: FriBoLi / StinkyLinux /
        Freetz-Linux](install.en.html#VirtualLINUX:FriBoLiStinkyLinuxFreetz-Linux)
        1.  [Preparation](install.en.html#Preparation)
        2.  [Execution](install.en.html#Execution)
    2.  [Linux](install.en.html#Linux)
        1.  [Notwendige Pakete](install.en.html#NotwendigePakete)
            1.  [freetz-1.0](install.en.html#freetz-1.0)
        2.  [freetz-1.3](install.en.html#freetz-1.3)
            1.  [aktuelle Entwicker Version und spezielle
                Pakete](install.en.html#aktuelleEntwickerVersionundspeziellePakete)
            2.  [alte Entwicker
                Versionen](install.en.html#alteEntwickerVersionen)
        3.  [Installation der benötigten
            Pakete](install.en.html#InstallationderbenötigtenPakete)
        4.  [Erstellung &
            Installation](install.en.html#ErstellungInstallation)
    3.  [coLinux / andLinux /
        speedLinux](install.en.html#coLinuxandLinuxspeedLinux)
    4.  [Cygwin](install.en.html#Cygwin)
    5.  [Mac OS X](install.en.html#MacOSX)
2.  [Aktualisierung](install.en.html#Aktualisierung)
3.  [Troubleshooting](install.en.html#Troubleshooting)
    1.  [AVM Firmware wird nicht
        gefunden](install.en.html#AVMFirmwarewirdnichtgefunden)
    2.  [Image too big](install.en.html#Imagetoobig)
    3.  [Sonstige Probleme oder
        Fehlermeldungen](install.en.html#SonstigeProblemeoderFehlermeldungen)
4.  [Weiterführende Links](install.en.html#WeiterführendeLinks)
5.  [Konfiguration](install/menuconfig.html#Konfiguration)
    1.  [General](install/menuconfig.html#General)
    2.  [Brandings](install/menuconfig.html#Brandings)
    3.  [Mod](install/menuconfig.html#Mod)

</div>

Installation
============

<a href="../../../freetz.html" class="wiki">Freetz</a> provides some
scripts for modifying an original firmware. Because of license issues
the distribution of original or modified firmware images is forbidden.

![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png) the
installation of a modified firmware invalidates the manufacturer's
warranty! In case of problems, do NOT contact AVM support.
![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png)

**Speedports**: (see
<a href="http://wiki.ip-phone-forum.de/skript:speedport2fritz#was_mach_ich_mit_dem_fertigen_kernel.image" class="ext-link"><span class="icon">​</span>sp2fritz</a>).
From scriptversion 2.2.2008 the use of speed2fritz is possible.

**Newbies**: Please read
'<a href="newbie.html" class="wiki">Freetz for Beginners</a>' first!

Virtual LINUX: FriBoLi / StinkyLinux / Freetz-Linux
---------------------------------------------------

<a href="http://www.ip-phone-forum.de/showthread.php?p=1019861" class="ext-link"><span class="icon">​</span>StinkyLinux</a>
(formerly FriBoLi) is a virtual Linux operating system for building
FritzBox firmware images on Windows. Unfortunately, support for
StinkyLinux was discontinued some time ago. This means it cannot be used
for freetz anymore without hassle with updates.

Because of that, a new build environment
<a href="http://www.ip-phone-forum.de/showthread.php?t=194433" class="ext-link"><span class="icon">​</span>Freetz-Linux</a>
was created by Silent-Tears (cinereous), who also maintains it. The use
of this environment is strongly recommended if no native linux can be
used.

The following instructions were initially adopted from
<a href="http://www.ip-phone-forum.de/member.php?u=118161" class="ext-link"><span class="icon">​</span>Saphir</a>
, but have grown over time and were completed and/or edited by many
different users. We try to keep these up-to-date and adapt it to the
current versions of VM and freetz. However, the steps below can (with
some minor limitations) be used for every freetz-VM.

### Preparation

See also:

<a href="http://www.ip-phone-forum.de/showthread.php?t=194433" class="ext-link"><span class="icon">​</span>Installing Freetz-Linux</a>

<a href="http://wiki.ip-phone-forum.de/skript:stinkylinux" class="ext-link"><span class="icon">​</span>Installing StinkyLinux</a>
(!!!obsolete!!!)

<a href="http://wiki.ip-phone-forum.de/skript:freetz_und_speed-to-fritz" class="ext-link"><span class="icon">​</span>Installing Freetz and Speed-to-Fritz</a>
(SpeedPort users only)

<a href="http://stinkylinux.slightlystinky.servebbs.net/" class="ext-link"><span class="icon">​</span>StinkyLinux Homepage</a>
(Attention! instructions and images there are out of date!)

### Execution

1.  Needed files:
    -   <a href="http://www.vmware.com/products/player/overview.html" class="ext-link"><span class="icon">​</span>VMware Player</a>
    -   <a href="http://www.ip-phone-forum.de/showthread.php?t=194433" class="ext-link"><span class="icon">​</span>Freetz-Linux</a>:
        Image for VMWare Player or StinkyLinux: Image for VMWare Player
        (StinkyLinux-v1.06.7z),
        (<a href="../../../Download.html" class="wiki">Download</a>-Source:
        <a href="http://www.ip-phone-forum.de/showthread.php?p=1019861" class="ext-link"><span class="icon">​</span>Mirrors</a>)
    -   Freetz,
        (<a href="../../../Download.html" class="wiki">Download</a>-Source:
        <a href="../../../Download.html" class="wiki">Downloadseite</a>)
    -   optional patches for freetz, (Quelle:
        <a href="http://www.ip-phone-forum.de/showthread.php?t=135258" class="ext-link"><span class="icon">​</span>Freetz Forum</a>)
2.  Unpack
    <a href="http://www.ip-phone-forum.de/showthread.php?t=194433" class="ext-link"><span class="icon">​</span>Freetz-Linux</a>
    under Windows using
    <a href="http://downloads.sourceforge.net/sevenzip/7z442.exe" class="ext-link"><span class="icon">​</span>7-Zip</a>
    or
    <a href="http://www.rarlab.com/rar/wrar380d.exe" class="ext-link"><span class="icon">​</span>WinRAR</a>
    .
3.  Run VMWare Player. Leave all settings as they are; the Player will
    be able to connect to the Internet by itself. If not, you can set up
    internet access manually like so:

    ``` {.wiki}
    ifconfig eth0 192.168.178.xx netmask 255.255.255.0 broadcast 192.168.178.255
    ```

    (where `eth0` might have to be replaced with your configured network
    interface. **"ifconfig -a"** will list all network interfaces
    available to your virtual machine.)

4.  In VMWare Player, log on as user **freetz** with password
    **freetz**.\
    \
    From here, there are several ways to work with Freetz-Linux and to
    exchange files between Freetz-Linux and the rest of the world. One
    might work on Freetz-Linux' console, for example.
    -   **SSH/SCP**: One might also connect to the VM using an SSH/SCP
        connection. Windows clients include
        <a href="http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html" class="ext-link"><span class="icon">​</span>putty</a>
        and
        <a href="http://winscp.net/eng/download.php#download2" class="ext-link"><span class="icon">​</span>WinSCP</a>.
        Enter the VM's hostname (or IP-Address) under "Server name". For
        "name" and "password" please use the credentials indicated
        above.
    -   **SAMBA**: It is also possible to exchange data between Windows
        and Freetz-Linux via SAMBA. To do that, enter "\
        Freetz-Linux" or "\
        Freetz-Linuxs-IP-Address" in Explorer's address bar and you get
        a listing of files and folders present in your VM. Then, you can
        move and copy them around as usual.\
        \
        All those connection options have been pre-set in Freetz-Linux
        and should work out-of-the-box. If problems occur, please verify
        your network connection(s), and your firewall settings (if
        applicable). Also, don't forget to verify VMWare Player's
        network connection settings. By default, VMWare Player uses
        **Bridged Mode**. To start with, run
        `ping <IP-Address-of-Freetz-Linux>` inside Command Prompt.\
5.  Depending on your preferred choice, you proceed with one of the
    following:
    -   **SSH/TELNET**: (the preferred method)

        ``` {.wiki}
        svn co http://svn.freetz.org/tags/freetz-1.1.x freetz-1.1.x
        ```

You can replace `freetz-1.1.x` with any other valid tag, or use the
development `/trunk` if you wish.

1.  *Optional*: Apply patch(es) (see
    <a href="../development/integrate_patches.html" class="wiki">Howto</a>)
2.  Change into the freetz directory you just checked out (or unpacked
    into):

    ``` {.wiki}
    cd freetz-*/
    ```

3.  Configure freetz. It is possible to do this using a
    <a href="http://de.wikipedia.org/wiki/Ncurses" class="ext-link"><span class="icon">​</span>ncurses</a>
    interface, the same one being used to configure the Linux kernel.
    For a detailed description, see
    <a href="install/menuconfig.html" class="wiki">menuconfig</a>.

    ``` {.wiki}
    make menuconfig
    ```

4.  Modify firmware. In this step, the original firmware and packages
    matching your configuration as well as the necessary build tools are
    being downloaded automatically and a new one is being built,
    according to your configuration, in three distinct steps. The first
    run through will take a little while, so you might want to have some
    coffee or tea in the meantime.

    ``` {.wiki}
    unset CFLAGS CXXCFLAGS
    make
    ```

<!-- -->

1.  In `~/freetz-*/images`, you'll find your newly built firmware (e.g.
    `7170_04.76freetz-devel-3790.de_20091021-180742.image`).
2.  Upload the image
    `<BOX_VERSION>_<ORIG_FIRMWARE_VERSION>freetz-devel-VVVV.<LANG>_YYYYMMDD-HHMMSS.image`
    as Firmware Update to your FritzBox. After successful Upload, you
    can access a secondary web interface on port 81 of your box,
    offering detailed instructions to finalize installation. Should your
    Box be unreachable even though INFO-LED stopped flashing several
    minutes ago - especially if, in **regular intervals**, all LEDs
    light up), you can recover your box' original firmware on most Box
    types. For details, see
    <a href="../troubleshoot/recover_firmware.html" class="wiki">this Howto</a>.

Linux
-----

### Notwendige Pakete

Für das Erstellen der Firmware kann auch Knoppix verwendet werden, wozu
keine Linux-Installation erforderlich ist. Wichtig ist, dass zum
Kompilieren des Mods unter Linux keine FAT oder NTFS Partition verwendet
wird. Die folgende Anleitung benötigt für

#### freetz-1.0

-   **gcc** - GNU C Compiler
-   **g++** - GNU C++ Compiler
-   **binutils** - GNU Assembler, Linker und Binary-Werkzeuge
-   **autoconf** - dem Make vorgeschalteter Generator für
    Konfigurationsskripten nach GNU-Standard; hilft dabei,
    plattformunabhängig programmierte Software letztendlich für einen
    plattformspezifischen Build vorzubereiten
-   **automake** ab Version 1.10 - Makefile-Generator nach GNU-Standard;
    wird nicht für alle DS-Mod-Pakete benötigt, aber z.B. für
    <a href="../../../packages/privoxy.html" class="wiki">privoxy</a>;
    Paketmanager installiert normalerweise *autoconf* als abhängiges
    Paket gleich mit
-   **automake-1.9** - Version, die zusätzlich speziell von `tar-1.15.1`
    aus *tools* benötigt wird
-   **libtool** - hilft beim Erstellen von statischen und dynamischen
    Bibliotheken; kann z.B. beim aufruf von *autoreconf* notwendig
    werden
-   **GNU make** ab Version 3.81 - skriptgesteuertes Build-System
-   **bzip2** - (Ent)packen von Software-Archiven
-   **libncurses5-dev** - Entwickler-Bibliothek für ncurses (Erzeugung
    komfortabler textbasierter Benutzerschnittstellen, vgl.
    `make menuconfig`)
-   **zlib1g-dev** - Entwickler-Bibliothek für gzip-Kompression
-   **flex** - lex-kompatibler Generator für lexikalische Analyse
-   **bison** - YACC-kompatibler Parser-Generator
-   **patch** - Programm, um Patches anzuwenden
-   **texinfo** - Online-/Druck-Doku aus gemeinsamer Quelle erzeugen
-   **tofrodos** - Dateiumwandlung DOS ↔ UNIX (für was wird das
    benötigt?)
-   **gettext** - Texte in Programmen internationalisieren
-   **pkg-config** - Hilfstool welche zum Bauen von Binaries und
    Libraries nötig ist; notwendig für Packages [ntfs?] und
    <a href="../../../packages/transmission.html" class="wiki">transmission</a>
-   **ecj-bootstrap** - Eclipse Java Compiler (evtl. auch libecj-java
    und ecj in neueren Distributionen); nur notwendig für Package
    *classpath* ab 0.95 bzw. ds26-14.5
-   **perl** - Perl-Interpreter; notwendig für `make recover`
-   **libstring-crc32-perl** - Perl-Modul zur Berechnung von
    CRC32-Prüfsummen; notwendig für `make recover`
-   **intltool** - `make menuconfig`

### freetz-1.3

-   **xz-utils** - (Ent)packen von Software-Archiven im xz-Format

#### aktuelle Entwicker Version und spezielle Pakete

Diese benötigen zusätzlich zu bereits unter *freetz-1.0* genanntem noch
folgende Pakete:

-   **svn** - Subversion zum Auschecken der aktuellen Freetz-Versionen
-   **ruby1.8** - objektorientierte Skriptsprache (Version 1.8.6); nur
    notwendig für Package *ruby* (ab freetz-devel) - seltsamerweise
    benötigt der Crosscompile für *ruby-1.8.6* eine installierte Version
    seiner selbst als Voraussetzung. Zu allem Überfluß könnte es sein,
    daß Sie im Paket zwar `/usr/bin/ruby1.8` o.ä. haben, aber nicht das
    vom Makefile benötigte Binary Namens *ruby*. Da hilft im o.g.
    Beispiel `sudo ln -s ruby1.8 /usr/bin/ruby` bzw. die Ausführung des
    `ln`-Befehls als Benutzer *root*.
-   **gawk** - GNU awk; notwendig für das Skript `tools/extract-images`
    (ab freetz-devel), wenn man z.B. ein Recover-EXE zerlegen, also
    *urlader.image* und *kernel.image* extrahieren möchte. Die in
    anderen *awk*-Varianten nicht vorhandene Funktion *strtonum* wird an
    einer Stelle verwendet.
-   **python** - Python-Interpreter; notwendig, um via `tools/mklibs.py`
    unbenutzte Symbole aus Bibliotheken zu entfernen, um Platz zu sparen
    (ab freetz-devel)
-   **libusb-dev** - Entwicklungs-Bibliothek für USB-Anwendungen im
    Userspace; nur notwendig für SANE, wenn bspw.
    Multifunktionsdrucker/-scanner an die FritzBox angebunden werden
    sollen. Siehe auch
    <a href="http://www.ip-phone-forum.de/showpost.php?p=1075181&amp;postcount=199" class="ext-link"><span class="icon">​</span>Forums-Beitrag</a>
    dazu.
-   **realpath** - wird nur von Entwicklern benötigt, die ab ds26-15
    innerhalb von *fwmod* beim Build das Patch-Auto-Fixing verwenden
    (AUTO\_FIX\_PATCHES im Environment). Wer nicht weiß, wovon die Rede
    ist, braucht es auch nicht.
-   **fastjar** - Implementation des Java jar utils; nur notwendig für
    Package *classpath*
-   **graphicsmagick** - enthält `composite` mit dem Bilder kombiniert
    werden können; nur notwendig wenn man das AVM-Webinterface "taggen"
    möchte

#### alte Entwicker Versionen

Hier wird zusätzlich folgendes benötigt:

-   **automake-1.8** - Version, die zusätzlich speziell von *libid3tag*
    benötigt wird. Nicht mehr erforderlich ab Freetz 1.0.
-   **jikes** - Java Byte Code Compiler; nur notwendig für Package
    *classpath* bis 0.93 bzw. ds26-14.4

### Installation der benötigten Pakete

Eine einfache Möglichkeit die benötigten Pakete zu installieren besteht
darin, diesen Code in der Konsole auszuführen:

<div class="code">

    sudo apt-get -y update
    sudo apt-get -y upgrade
    sudo apt-get -y dist-upgrade

    # Angepasst z.B. auf Ubuntu 9.04 (kein automake 1.8, "ecj" statt "ecj-bootstrap"):
    sudo apt-get -y install imagemagick subversion gcc g++ binutils autoconf automake automake1.9 libtool make bzip2 libncurses5-dev libreadline-dev zlib1g-dev flex bison patch texinfo tofrodos gettext pkg-config jikes ecj fastjar realpath perl libstring-crc32-perl ruby ruby1.8 gawk python libusb-dev unzip intltool libglib2.0-dev xz-utils git-core libacl1-dev libattr1-dev libcap-dev

    # Ubuntu 9.10, 10.xx, 11.xx und 12.04
    sudo apt-get -y install imagemagick subversion gcc g++ bzip2 binutils automake patch autoconf libtool pkg-config make libncurses5-dev libreadline-dev zlib1g-dev flex bison patch texinfo tofrodos gettext pkg-config ecj fastjar realpath perl libstring-crc32-perl ruby ruby1.8 gawk python libusb-dev unzip intltool libglib2.0-dev xz-utils git-core libacl1-dev libattr1-dev libcap-dev

    #Ubuntu 13.04 und 14.04
    sudo apt-get -y install graphicsmagick subversion gcc g++ binutils autoconf automake automake1.9 libtool make bzip2 libncurses5-dev libreadline-dev zlib1g-dev flex bison patch texinfo tofrodos gettext pkg-config ecj fastjar realpath perl libstring-crc32-perl ruby ruby1.8 gawk python libusb-dev unzip intltool libacl1-dev libcap-dev

    # Seit Debian Jessie bzw. Ubuntu 15.04 (vivid) wird zusätzlich das Paket libtool-bin benötigt:
    sudo apt-get -y install libtool-bin

    # Auf 64-Bit Systemen sind zusätzlich folgende Pakete zu installieren:
    sudo apt-get -y install libc6-dev-i386 lib32ncurses5-dev gcc-multilib lib32stdc++6

</div>

### Erstellung & Installation

1.  Shell öffnen, ins Verzeichnis von `freetz-//xxx//.tar.bz2` wechseln
    und diesen mit `tar -xvjf ds-x.y.z.tar.bz2` entpacken
2.  *Optional*: Patch einspielen (siehe
    <a href="../development/integrate_patches.html" class="wiki">Howto</a>)
3.  Mit `cd freetz-xxx/` in das Verzeichnis des entpackten Freetz
    wechseln
4.  Konfiguration wählen. Dies ist über ein ncurses Interface möglich,
    welches z.B. aus der Konfiguration des Linux Kernels bekannt ist.
    Details und Beschreibungen zu den Optionen gibt es in der
    Beschreibung zum
    <a href="install/menuconfig.html" class="wiki">make menuconfig</a>.
5.  Firmware modifizieren. In diesem Schritt werden die zu der gewählten
    Konfiguration passenden original Firmware und Pakete, sowie Sourcen
    für die benötigten Tools vollautomatisch heruntergeladen und die
    modifizierte Firmware in drei Schritten erzeugt. Dies erledigt ein
    simples `make`.
6.  `*.image` als Firmware Update auf die Box hochladen. Nach einem
    erfolgreichen Upload ist nun auf Port 81 ein weiteres Webinterface
    verfügbar, welches Instruktionen zum Abschluss der Installation
    enthält. Sollte die Box nach dem Hochladen der Firmware auch Minuten
    nachdem die Info LED aufgehört hat zu blinken nicht mehr erreichbar
    sein (typischerweise leuchten **periodisch** immer wieder alle LEDs
    auf), so kann die originale Firmware bei den meisten Box-Typen, wie
    in diesem
    <a href="../troubleshoot/recover_firmware.html" class="wiki">Howto</a>
    beschrieben, wiederhergestellt werden.

coLinux / andLinux / speedLinux
-------------------------------

Siehe auch:
<a href="http://wiki.ip-phone-forum.de/skript:andlinux" class="ext-link"><span class="icon">​</span>andlinux unter Vista installieren</a>

Alternativ kann auch
<a href="http://colinux.org" class="ext-link"><span class="icon">​</span>coLinux</a>
benutzt werden, ist etwas resourcenschonender als der vmware player. Mit
speedLinux ist alles vorbereitet für freetz oder speed-to-fritz. Mit
./freetz werden alle notwendigen Vorbereitungen und Installationen
durchgeführt. aktueller Stand 25.10.2009

Anmerkung von Alexander Kriegisch (kriegaex), 24.02.2008: Ja, das
benutze ich auch seit gestern, und zwar speziell die mit Ubuntu Gutsy
und XFCE (wahlweise auch KDE) vorkonfigurierte Variante
**<a href="http://www.andlinux.org" class="ext-link"><span class="icon">​</span>andLinux</a>**,
die man wahlweise als Dienst oder als Anwendung starten kann und mit
einem einfachen Installer ausgeliefert wird. Scheint etwas langsamer zu
sein als ein reines Linux, aber es ist schon cool, Linux-Fenster nativ
neben Windows-Fenstern zu haben.
*![:-)](../../../../chrome/wikiextras-icons-16/smiley.png)* Der
mitgelieferte X-Server Xming (für Windows) macht's möglich. Ich verwende
übrigens nicht mal ein X-Terminal, sondern logge mich sozusagen
"headless" über SSH ein (Putty). Ab und zu lasse ich mal Synaptic oder
als X-Editor SciTE laufen, den ich nachinstalliert habe. Ich baue gerade
sämtliche Freetz-Pakete "from scratch" inkl.
<a href="../../../Download.html" class="wiki">Download</a>, es geht
genauso wie in VMware oder nativem Linux, also Linux-Paketliste siehe
oben.

Nachteile von coLinux/andLinux/speedLinux:

-   bei Multicore-Prozessoren wird nur ein Kern benutzt
-   keine 64bit Unterstützung
-   gravierende Systemanpassungen (spezieller Kernel, etc) bei Updates
    des Systems notwendig.

Vorteile von coLinux/andLinux/speedLinux:

-   kommt mit weniger RAM aus als VMWare (geringerer Ressourcenbedarf)
-   native Windowsfenster

Cygwin
------

![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png) **Unter
Cygwin funktioniert Freetz definitiv *nicht*, und auch für ds-0.2.9
(Kernel 2.4) wird Linux empfohlen, weil es mit Cygwin Probleme geben
kann und es außerdem einen *riesigen* Geschwindigkeitsverlust beim Bauen
(mehrfache Build-Dauer) bedeutet, Cygwin zu verwenden.**
![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png)

Da Freetz sich unter Cygwin ohnehin nicht bauen lässt, folgt hier
lediglich die Beschreibung für ds-mod:

Ein Howto von dsl123 zum Kompilieren des ds-mod's unter Cygwin gibt es
<a href="http://www.ip-phone-forum.de/showthread.php?t=98657" class="ext-link"><span class="icon">​</span>hier</a>.
Zum Entpacken der Datei `ds-*.tar.bz2` unter Windows **ausschließlich**
das Cygwin-tar — wie in der Anleitung beschrieben — verwenden:

1.  Cygwin Installer von
    <a href="http://www.cygwin.com/" class="ext-link"><span class="icon">​</span>http://www.cygwin.com/</a>
    herunterladen und ausführen
2.  Cygwin mit den folgenden Paketen installieren:
    -   Archive &gt; unzip
    -   Devel &gt; gcc, libncurses-devel, make, patchutils
    -   Interpreters &gt; perl
    -   Web &gt; wget
3.  `ds-*.tar.bz2` in das Cygwin Home-Verzeichnis herunterladen (je nach
    Installation z.B. `C:/Cygwin/home/<Windows-Benutzername>/`)
4.  Cygwin Shell öffnen und den ds-mod entpacken
    `tar -xvjf ds-x.y.z.tar.bz2`
5.  *Optional*: Patch einspielen (siehe
    <a href="../development/integrate_patches.html" class="wiki">Howto</a>)
6.  In das Verzeichnis des entpackten ds-mod wechseln `cd ds-*/`
7.  Konfiguration wählen. Dies ist über ein
    <a href="http://de.wikipedia.org/wiki/Ncurses" class="ext-link"><span class="icon">​</span>ncurses</a>
    Interface möglich, welches z.B. aus der Konfiguration des Linux
    Kernels bekannt ist. Details und Beschreibungen zu den Optionen gibt
    es in der Beschreibung zum
    <a href="install/menuconfig.html" class="wiki">menuconfig</a>.
    `make menuconfig`
8.  Firmware modifizieren. In diesem Schritt werden die zu der gewählten
    Konfiguration passenden original Firmware und Pakete, sowie Sourcen
    für die benötigten Tools vollautomatisch heruntergeladen und die
    modifizierte Firmware in drei Schritten erzeugt. `make`
9.  `firmware_*.image` als Firmware Update auf die Box hochladen. Nach
    einem erfolgreichen Upload ist nun auf Port 81 ein weiteres
    Webinterface verfügbar, welches Instruktionen zum Abschluss der
    Installation enthält. Sollte die Box nach dem Hochladen der Firmware
    auch Minuten nachdem die Info LED aufgehört hat zu blinken nicht
    mehr erreichbar sein (typischerweise leuchten **periodisch** immer
    wieder alle LEDs auf), so kann die original Firmware mit Hilfe der
    `recover.exe` von AVM wiederhergestellt werden.

Mac OS X
--------

Im Prinzip und mit ein paar Patches funktioniert ein aktuelles ds-mod
auch unter Mac OS X. Zumindest ist mir gelungen, ds-0.2.9\_26-14.2 unter
Mac OS X zum Funktionieren zu überreden.

Zunächst sind folgende Voraussetzungen zu erfüllen:

1.  Datenpartition erstellen, bei der das HFS+ case sensitive
    konfiguriert ist.
2.  Xcode installieren. Dadurch erhält man geeignete Versionen von u. a.
    -   gcc
    -   g++
    -   autoconf
    -   automake
    -   make
    -   <a href="http://de.wikipedia.org/wiki/Ncurses" class="ext-link"><span class="icon">​</span>ncurses</a>
    -   zlib
    -   flex
    -   bison

Außerdem sind einige (GNU) Utilities nötig, die z.B. über Darwin Ports
installiert werden können:

-   gettext
-   texinfo
-   dos2unix
-   gawk
-   coreutils
-   findutils
-   gsed

Und vermutlich ein paar weitere, wenn man die entsprechenden Packages
anwählt.

Die zusätzlichen Utilities werden in der Regel unter Namen installiert,
die mit g beginnen, um nicht mit den nativen Utilities von Mac OS X in
Konflikt zu geraten. Manche Konfigurationsskripte setzen aber die
Eigenschaften von GNU-Utilities voraus, auch wenn sie unter dem
Standardnamen aufgerufen werden. Daher habe ich mir ein Verzeichnis
erstellt, in dem Symlinks der Standardnamen auf die GNU Utilities
zeigen. Zum Arbeiten mit ds-mod ist dieses Verzeichnis in den Suchpfad
aufzunehmen:

``` {.wiki}
~/gnubin $ ls -l
total 64
-rwxr-xr-x   1 enrik  enrik  106 20 Mär 17:23 as
lrwxr-xr-x   1 enrik  enrik   19 20 Mär 17:18 awk -> /opt/local/bin/gawk
lrwxr-xr-x   1 enrik  enrik   18 20 Mär 18:32 cp -> /opt/local/bin/gcp
lrwxr-xr-x   1 enrik  enrik   22 11 Apr 10:11 cpp -> /usr/local/bin/cpp-3.3
lrwxr-xr-x   1 enrik  enrik   20 11 Apr 10:11 find -> /opt/local/bin/gfind
lrwxr-xr-x   1 enrik  enrik   23 20 Mär 17:18 install -> /opt/local/bin/ginstall
-rwxr-xr-x   1 enrik  enrik  106 20 Mär 17:24 ld
lrwxr-xr-x   1 enrik  enrik   21 20 Mär 17:18 sed -> /opt/local/bin/gnused
```

Die Pseudebefehle `as` und `ld` dienen hier nur dazu, der glibc für den
Kernel-Compiler, die über crosstool erstellt wird, geeignete binutils
vorzugaukeln. Die beiden Dateien sehen so aus:

<div class="code">

    ~/gnubin $ cat as
    #! /bin/sh

    # fake as version for crosstool

    [ "$1" = -v ] && echo GNU assembler 2.13 || /usr/bin/as "$@"

</div>

<div class="code">

    ~/gnubin $ cat ld
    #! /bin/sh

    # fake ld version for crosstool

    [ "$1" = --version ] && echo GNU ld 2.13 || /usr/bin/ld "$@"

</div>

<div class="code">

    ~/gnubin $ PATH=$HOME/gnubin:$PATH

</div>

Außerdem wird ein Patch für ds-mod benötigt, den man hier herunterladen
kann:

-   <a href="http://www.akk.org/~enrik/fbox/ds-mod/ds-0.2.9_26-14.2-macosx.patch.gz" class="ext-link"><span class="icon">​</span>ds-0.2.9_26-14.2-macosx.patch.gz</a>

Das ganze ist wenig getestet, insbesondere habe ich noch kein so
erstelltes Image ausprobiert.

Aktualisierung
==============

*Freetz* läuft nun also super auf der Box, und das schon seit längerer
Zeit. Da kommt es unvermeidlich vor, dass AVM eine neue Firmware-Version
herausbringt, und auch die *Freetz*-Entwicklung ist weitergegangen.
Kurzum: Man möchte nun natürlich auch von den neuen Features und
Bugfixes profitieren. Wie bringt man also *Freetz* auf der Box auf den
neuesten Stand?

Die Antwort ist recht einfach: "Siehe oben". Eine Aktualisierung geht
genau so vonstatten, wie auch die Erst-Installation: Man baut sich ein
neues *Freetz*-Image und nutzt dann das "Firmware-Update" der Box.

Hat man für die Installation eine Repository-Version verwendet, bringt
man selbige zuvor auf den aktuellen Stand, indem man in das
Quellverzeichnis wechselt und…

<div class="code">

    # In das Verzeichnis wechseln, in dem sich das "ausgecheckte" Freetz befindet:
    cd freetz
    # Quelldateien aktualisieren
    svn up
    # ggf. die Paketauswahl überprüfen, verändern, neue Patches aktivieren, etc.
    make menuconfig
    # Image bauen
    make

</div>

Und jetzt das fertige Image auf die Box.

Troubleshooting
===============

AVM Firmware wird nicht gefunden
--------------------------------

19. <a href="../../../FAQ.html#NosuchfileFRITZ.Box_xxxxxxxxx.aa.bb.cc.image" class="wiki">FAQ</a>\

**Achtung:** Die <a href="../../../FAQ.html" class="wiki">FAQ</a>'s
sollten in Deutsch angezeigt werden. Sollte das nicht der Fall sein,
dann Bitte diesen
<a href="http://www.ip-phone-forum.de/showpost.php?p=1415087&amp;postcount=11" class="ext-link"><span class="icon">​</span>Tip</a>
beachten.

Image too big
-------------

19. <a href="../../../FAQ.html#Filesystemimagetoobig" class="wiki">FAQ</a>\

**Achtung:** Die <a href="../../../FAQ.html" class="wiki">FAQ</a>'s
sollten in Deutsch angezeigt werden. Sollte das nicht der Fall sein,
dann Bitte diesen
<a href="http://www.ip-phone-forum.de/showpost.php?p=1415087&amp;postcount=11" class="ext-link"><span class="icon">​</span>Tip</a>
beachten.

Sonstige Probleme oder Fehlermeldungen
--------------------------------------

19. <a href="../../../FAQ.html" class="wiki">FAQ</a>\

**Achtung:** Die <a href="../../../FAQ.html" class="wiki">FAQ</a>'s
sollten in Deutsch angezeigt werden. Sollte das nicht der Fall sein,
dann Bitte diesen
<a href="http://www.ip-phone-forum.de/showpost.php?p=1415087&amp;postcount=11" class="ext-link"><span class="icon">​</span>Tip</a>
beachten.

Weiterführende Links
====================

-   <a href="http://www.comprob.de/viewtopic.php?p=525" class="ext-link"><span class="icon">​</span>Alternatives HowTo für die Installation</a>
    ***Hinweis 20091025: Link existiert nicht (mehr ?)***
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=175564" class="ext-link"><span class="icon">​</span>IPPF Thread</a>
    zum Thema

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](install.en%3Faction=diff&version=14.html "Version 14 von er13: sync "required packages"-section with the German version")
<a href="/timeline?from=2015-11-24T18%3A20%3A21Z&amp;precision=second" class="timeline" title="Siehe Journal am 24.11.2015 18:20:21">vor 2 Jahren</a>]{}
[Zuletzt geändert am 24.11.2015 18:20:21]

</div>

</div>

-   Tags
-   [howto](/tags/howto)

</div>
