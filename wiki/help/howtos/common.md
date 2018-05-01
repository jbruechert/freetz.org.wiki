<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Rechner im Netz
    herunterfahren](common/shutdown.html#RechnerimNetzherunterfahren)
    1.  [Voraussetzungen](common/shutdown.html#Voraussetzungen)
    2.  [Konfiguration der
        Fritzbox](common/shutdown.html#KonfigurationderFritzbox)
        1.  [Keys erzeugen](common/shutdown.html#Keyserzeugen)
        2.  [Konfiguration der Fritzbox für herunterzufahrenden
            Linux-Rechner](common/shutdown.html#KonfigurationderFritzboxfürherunterzufahrendenLinux-Rechner)
        3.  [Konfiguration der Fritzbox für herunterzufahrenden
            Windows-Rechner](common/shutdown.html#KonfigurationderFritzboxfürherunterzufahrendenWindows-Rechner)
    3.  [Konfiguration des herunterzufahrenden
        Linux-Rechners](common/shutdown.html#KonfigurationdesherunterzufahrendenLinux-Rechners)
    4.  [Konfiguration des herunterzufahrenden Windows-Rechners
        (getestet unter
        …](common/shutdown.html#KonfigurationdesherunterzufahrendenWindows-RechnersgetestetunterWindowsXP)
    5.  [Bemerkungen](common/shutdown.html#Bemerkungen)
2.  [Sonstige Infos für
    Newbie's](common/newbie/other.html#SonstigeInfosfürNewbies)
    1.  [Wie könnte mein nächstes Image
        aussehen:](common/newbie/other.html#WiekönntemeinnächstesImageaussehen:)
        1.  [VirtualBox
            starten](common/newbie/other.html#VirtualBoxstarten)
        2.  [Einstellen des
            menuconfig](common/newbie/other.html#Einstellendesmenuconfig)
        3.  [Image auf den PC
            kopieren](common/newbie/other.html#ImageaufdenPCkopieren)
        4.  [Freetz-Linux
            beenden](common/newbie/other.html#Freetz-Linuxbeenden)
        5.  [Der Flashvorgang](common/newbie/other.html#DerFlashvorgang)
            1.  [Konfiguration der neuen
                Plugins](common/newbie/other.html#KonfigurationderneuenPlugins)
        6.  [Freetz-WebIF
            einstellen](common/newbie/other.html#Freetz-WebIFeinstellen)
        7.  [USB-Stick
            erstellen](common/newbie/other.html#USB-Stickerstellen)
        8.  [SWAP-File
            einrichten](common/newbie/other.html#SWAP-Fileeinrichten)
        9.  [Samba](common/newbie/other.html#Samba)
            1.  [Einstellungen](common/newbie/other.html#Einstellungen)
                1.  [Starttyp](common/newbie/other.html#Starttyp)
                2.  [Konfiguration:](common/newbie/other.html#Konfiguration:)
                3.  [Standardfreigaben](common/newbie/other.html#Standardfreigaben)
            2.  [Erweitert](common/newbie/other.html#Erweitert)
            3.  [Freigaben](common/newbie/other.html#Freigaben)
        10. [VSFTPD](common/newbie/other.html#VSFTPD)
            1.  [Einstellungen](common/newbie/other.html#Einstellungen1)
                1.  [Starttyp](common/newbie/other.html#Starttyp1)
                2.  [FTP Server](common/newbie/other.html#FTPServer)
                3.  [Zugriff](common/newbie/other.html#Zugriff)
                4.  [Erweiterte
                    Einstellungen](common/newbie/other.html#ErweiterteEinstellungen)
                5.  [Zusätzliche Konfigurationsoptionen (für
                    Experten)](common/newbie/other.html#ZusätzlicheKonfigurationsoptionenfürExperten)
                6.  [Logging](common/newbie/other.html#Logging)
                7.  [Änderungen am
                    USB-Stick](common/newbie/other.html#ÄnderungenamUSB-Stick)
            2.  [Rechtevergabe für FTP-User (wie ändere ich die
                Beispieldateien aus dem ZIP
                …](common/newbie/other.html#RechtevergabefürFTP-UserwieändereichdieBeispieldateienausdemZIPrichtig)
                1.  [Inhalt der Datei
                    :](common/newbie/other.html#InhaltderDatei:)
        11. [FTP-User
            erzeugen](common/newbie/other.html#FTP-Usererzeugen)
            1.  [Wie ist der
                adduser-Befehl:;](common/newbie/other.html#Wieistderadduser-Befehl:)
                1.  [FTP-User für unser Image
                    anlegen:](common/newbie/other.html#FTP-UserfürunserImageanlegen:)
                    1.  [admin](common/newbie/other.html#admin)
                    2.  [paul](common/newbie/other.html#paul)
                    3.  [mary](common/newbie/other.html#mary)
                    4.  [gast](common/newbie/other.html#gast)
        12. [AVM-Firewall](common/newbie/other.html#AVM-Firewall)
            1.  [Einstellungsseite](common/newbie/other.html#Einstellungsseite)
    2.  [Sonstige Fragen](common/newbie/other.html#SonstigeFragen)
        1.  [Wie muß ich meinen PC einstellen damit ich ein Image bauen
            kann](common/newbie/other.html#WiemußichmeinenPCeinstellendamiticheinImagebauenkann)
            1.  [Linux](common/newbie/other.html#Linux)
            2.  [Windows](common/newbie/other.html#Windows)
        2.  [Image auf den PC
            kopieren](common/newbie/other.html#ImageaufdenPCkopieren1)
        3.  [Wie kann man eine gefreetzte Fritzbox
            updaten](common/newbie/other.html#WiekannmaneinegefreetzteFritzboxupdaten)
        4.  [Einige Programme haben ähnliche Funktionen, welche sind
            performanter?](common/newbie/other.html#EinigeProgrammehabenähnlicheFunktionenwelchesindperformanter)
    3.  [Linux-Befehle (Zielgruppe
        Newbies)](common/newbie/other.html#Linux-BefehleZielgruppeNewbies)
        1.  [allgemeine
            Linux-Befehle](common/newbie/other.html#allgemeineLinux-Befehle)
        2.  [Der vi Editor](common/newbie/other.html#DerviEditor)
3.  [Was mache ich, wenn sich meine Box nicht Freetzen
    lässt](common/newbie/errors.html#WasmacheichwennsichmeineBoxnichtFreetzenlässt)
    1.  [FAQ's lesen und Tickets
        durchsuchen](common/newbie/errors.html#FAQslesenundTicketsdurchsuchen)
    2.  [Suchfunktion des IPPF
        benutzen](common/newbie/errors.html#SuchfunktiondesIPPFbenutzen)
    3.  [Einen neuen Thread im IPPF
        eröffnen](common/newbie/errors.html#EinenneuenThreadimIPPFeröffnen)
4.  [Wie baue ich meinen ersten trunk
    ?](common/first_trunk.html#Wiebaueichmeinenerstentrunk)
    1.  [Beschreibung für ein Trunk-Image inkl. Samba und
        VSFTP](common/first_trunk.html#BeschreibungfüreinTrunk-Imageinkl.SambaundVSFTP)
    2.  [Trunk-Image bauen](common/first_trunk.html#Trunk-Imagebauen)
        1.  [Samba einrichten](common/first_trunk.html#Sambaeinrichten)
        2.  [FTP-Freigaben einrichten
            (Freetz-Trunk)](common/first_trunk.html#FTP-FreigabeneinrichtenFreetz-Trunk)
        3.  [Einrichten von
            Benutzern](common/first_trunk.html#EinrichtenvonBenutzern)
        4.  [Rechtevergabe für
            FTP-User](common/first_trunk.html#RechtevergabefürFTP-User)
    3.  [Image für einen Speedport
        bauen](common/first_trunk.html#ImagefüreinenSpeedportbauen)
        1.  [Welche Speedports lassen sich mit Freetz
            modifizieren?](common/first_trunk.html#WelcheSpeedportslassensichmitFreetzmodifizieren)
        2.  [Umbau eines W701V](common/first_trunk.html#UmbaueinesW701V)
        3.  [Umbau eines W501V](common/first_trunk.html#UmbaueinesW501V)
        4.  [Umbau eines W920V](common/first_trunk.html#UmbaueinesW920V)
5.  [Wake on Lan (WoL) mit der
    Fritzbox](common/wol.html#WakeonLanWoLmitderFritzbox)
    1.  [Möglichkeiten der Nutzung von
        WoL](common/wol.html#MöglichkeitenderNutzungvonWoL)
    2.  [Callmonitor](common/wol.html#Callmonitor)
    3.  [Shellscripte](common/wol.html#Shellscripte)
        1.  [Wake on LAN-Skript](common/wol.html#WakeonLAN-Skript)
        2.  [Wake on LAN automatisieren (über
            SSH)](common/wol.html#WakeonLANautomatisierenüberSSH)
6.  [Swap-File anlegen](common/create_swap.html#Swap-Fileanlegen)
    1.  [Was ist ein Swap-File, und wofür brauche ich
        es?](common/create_swap.html#WasisteinSwap-Fileundwofürbraucheiches)
    2.  [Wie lege ich es an?](common/create_swap.html#Wielegeichesan)
7.  [Installation](common/install.html#Installation)
    1.  [Virtuelles Linux: Freetz-Linux für
        VMware-Player](common/install.html#VirtuellesLinux:Freetz-LinuxfürVMware-Player)
    2.  [Vorbereitung](common/install.html#Vorbereitung)
    3.  [Durchführung mit Windows
        OS](common/install.html#DurchführungmitWindowsOS)
    4.  [Durchführung mit Linux
        OS](common/install.html#DurchführungmitLinuxOS)
        1.  [Notwendige Pakete](common/install.html#NotwendigePakete)
            1.  [freetz-2.x (stabile
                Version)](common/install.html#freetz-2.xstabileVersion)
            2.  [aktuelle Entwicklerversion und spezielle
                Pakete](common/install.html#aktuelleEntwicklerversionundspeziellePakete)
            3.  [alte
                Entwicklerversionen](common/install.html#alteEntwicklerversionen)
        2.  [Installation der benötigten Pakete
            (Ubuntu)](common/install.html#InstallationderbenötigtenPaketeUbuntu)
        3.  [Installation der benötigten Pakete
            (Fedora)](common/install.html#InstallationderbenötigtenPaketeFedora)
        4.  [Erstellung &
            Installation](common/install.html#ErstellungInstallation)
    5.  [coLinux / andLinux /
        speedLinux](common/install.html#coLinuxandLinuxspeedLinux)
    6.  [Cygwin](common/install.html#Cygwin)
    7.  [Mac OS X](common/install.html#MacOSX)
8.  [Aktualisierung](common/install.html#Aktualisierung)
9.  [Fehlerbehebung](common/install.html#Fehlerbehebung)
10. [Manuelles einspielen des
    Images](common/install.html#ManuelleseinspielendesImages)
11. [Weiterführende Links](common/install.html#WeiterführendeLinks)
12. [Erste Schritte mit
    Freetz](common/newbie.html#ErsteSchrittemitFreetz)
    1.  [Fragen im Vorfeld](common/newbie.html#FragenimVorfeld)
        1.  [Was ist Freetz?](common/newbie.html#WasistFreetz)
        2.  [Was brauche ich um ein Freetz-Image erstellen zu
            können?](common/newbie.html#WasbraucheichumeinFreetz-Imageerstellenzukönnen)
        3.  [Was sollte ich
            bedenken?](common/newbie.html#Wassollteichbedenken)
        4.  [Was soll mein erstes Freetz-Image
            können?](common/newbie.html#WassollmeinerstesFreetz-Imagekönnen)
        5.  [Warum sollte ich mit einem Minimal-Image am Anfang
            starten?](common/newbie.html#WarumsollteichmiteinemMinimal-ImageamAnfangstarten)
    2.  [Wie muß ich meinen PC einstellen damit ich ein Image bauen
        kann?](common/newbie.html#WiemußichmeinenPCeinstellendamiticheinImagebauenkann)
    3.  [Wie baue ich mein erstes eigenes Image
        (Minimal-Image)](common/newbie.html#WiebaueichmeinersteseigenesImageMinimal-Image)
        1.  [Starten von Freetz](common/newbie.html#StartenvonFreetz)
        2.  [PuTTY starten](common/newbie.html#PuTTYstarten)
        3.  [Freetz Sourcen
            auschecken](common/newbie.html#FreetzSourcenauschecken)
        4.  [Einstellungen im
            menuconfig](common/newbie.html#Einstellungenimmenuconfig)
        5.  [Image auf den PC
            kopieren](common/newbie.html#ImageaufdenPCkopieren)
        6.  [Freetz-Linux
            beenden](common/newbie.html#Freetz-Linuxbeenden)
    4.  [Der Flashvorgang](common/newbie.html#DerFlashvorgang)
    5.  [Weiterführende Links](common/newbie.html#WeiterführendeLinks)
13. [External](common/external.html#External)
14. [Konfiguration](common/external.html#Konfiguration)
    1.  1.  [Prepare files for
            Downloader](common/external.html#PreparefilesforDownloader)
        2.  [Keep
            subdirectories](common/external.html#Keepsubdirectories)
        3.  [Create file for
            upload](common/external.html#Createfileforupload)
        4.  [own files](common/external.html#ownfiles)

15. [Auswahl](common/external.html#Auswahl)
    1.  1.  [packages](common/external.html#packages)
        2.  [services](common/external.html#services)
        3.  [libraries](common/external.html#libraries)

16. [Installation](common/external.html#Installation)
17. [Automatisches starten/stoppen von
    Diensten](common/external.html#AutomatischesstartenstoppenvonDiensten)
18. [Firmware-build-Prozess und
    Update](common/external.html#Firmware-build-ProzessundUpdate)
19. [Benutzer dauerhaft in der passwd
    speichern](common/user.html#Benutzerdauerhaftinderpasswdspeichern)
    1.  [Beschreibung
        (Freetz-1.2.x)](common/user.html#BeschreibungFreetz-1.2.x)
    2.  [Beschreibung
        (Freetz-1.1.x)](common/user.html#BeschreibungFreetz-1.1.x)
        1.  [Originalbeiträge zum
            HowTo](common/user.html#OriginalbeiträgezumHowTo)
        2.  [Vorgehen](common/user.html#Vorgehen)
        3.  [Alternative](common/user.html#Alternative)
20. [Kleiner Webserver mit
    BusyBox](common/busybox_httpd.html#KleinerWebservermitBusyBox)
    1.  [Weiterführende
        Links](common/busybox_httpd.html#WeiterführendeLinks)
21. [Konfiguration](common/install/menuconfig.html#Konfiguration)
    1.  [General](common/install/menuconfig.html#General)
    2.  [Brandings](common/install/menuconfig.html#Brandings)
    3.  [Mod](common/install/menuconfig.html#Mod)
22. [Freetz Linux](common/freetz_linux.html#FreetzLinux)
    1.  [Freetz Linux unter
        VirtualBox](common/freetz_linux.html#FreetzLinuxunterVirtualBox)
    2.  [Freetz Linux unter
        VMWare](common/freetz_linux.html#FreetzLinuxunterVMWare)
        1.  [Freetz Linux unter VMware ESXi V4.1 Hypervisor
            (funktioniert auch mit
            …](common/freetz_linux.html#FreetzLinuxunterVMwareESXiV4.1HypervisorfunktioniertauchmitvSphereHypervisor5.5)
        2.  [Freetz Linux unter VMware Player
            V2.5](common/freetz_linux.html#FreetzLinuxunterVMwarePlayerV2.5)
    3.  [Freetz Linux unter Virtual
        PC](common/freetz_linux.html#FreetzLinuxunterVirtualPC)

</div>

Allgemeines
===========

In dieser Rubrik finden sich allgemeine Themen - und vielleicht auch
das, was sich woanders nicht recht einsortieren ließ. Was das genau ist,
lässt sich dem Inhaltsverzeichnis zur Rechten übernehmen.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](common%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-22T11%3A29%3A10Z&amp;precision=second" class="timeline" title="Siehe Journal am 22.09.2008 11:29:10">vor 9 Jahren</a>]{}
[Zuletzt geändert am 22.09.2008 11:29:10]

</div>

</div>

</div>
