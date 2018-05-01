<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Rechner im Netz
    herunterfahren](common/shutdown#RechnerimNetzherunterfahren)
    1.  [Voraussetzungen](common/shutdown#Voraussetzungen)
    2.  [Konfiguration der
        Fritzbox](common/shutdown#KonfigurationderFritzbox)
        1.  [Keys erzeugen](common/shutdown#Keyserzeugen)
        2.  [Konfiguration der Fritzbox für herunterzufahrenden
            Linux-Rechner](common/shutdown#KonfigurationderFritzboxfürherunterzufahrendenLinux-Rechner)
        3.  [Konfiguration der Fritzbox für herunterzufahrenden
            Windows-Rechner](common/shutdown#KonfigurationderFritzboxfürherunterzufahrendenWindows-Rechner)
    3.  [Konfiguration des herunterzufahrenden
        Linux-Rechners](common/shutdown#KonfigurationdesherunterzufahrendenLinux-Rechners)
    4.  [Konfiguration des herunterzufahrenden Windows-Rechners
        (getestet unter
        …](common/shutdown#KonfigurationdesherunterzufahrendenWindows-RechnersgetestetunterWindowsXP)
    5.  [Bemerkungen](common/shutdown#Bemerkungen)
2.  [Sonstige Infos für
    Newbie's](common/newbie/other#SonstigeInfosfürNewbies)
    1.  [Wie könnte mein nächstes Image
        aussehen:](common/newbie/other#WiekönntemeinnächstesImageaussehen:)
        1.  [VirtualBox starten](common/newbie/other#VirtualBoxstarten)
        2.  [Einstellen des
            menuconfig](common/newbie/other#Einstellendesmenuconfig)
        3.  [Image auf den PC
            kopieren](common/newbie/other#ImageaufdenPCkopieren)
        4.  [Freetz-Linux
            beenden](common/newbie/other#Freetz-Linuxbeenden)
        5.  [Der Flashvorgang](common/newbie/other#DerFlashvorgang)
            1.  [Konfiguration der neuen
                Plugins](common/newbie/other#KonfigurationderneuenPlugins)
        6.  [Freetz-WebIF
            einstellen](common/newbie/other#Freetz-WebIFeinstellen)
        7.  [USB-Stick
            erstellen](common/newbie/other#USB-Stickerstellen)
        8.  [SWAP-File
            einrichten](common/newbie/other#SWAP-Fileeinrichten)
        9.  [Samba](common/newbie/other#Samba)
            1.  [Einstellungen](common/newbie/other#Einstellungen)
                1.  [Starttyp](common/newbie/other#Starttyp)
                2.  [Konfiguration:](common/newbie/other#Konfiguration:)
                3.  [Standardfreigaben](common/newbie/other#Standardfreigaben)
            2.  [Erweitert](common/newbie/other#Erweitert)
            3.  [Freigaben](common/newbie/other#Freigaben)
        10. [VSFTPD](common/newbie/other#VSFTPD)
            1.  [Einstellungen](common/newbie/other#Einstellungen1)
                1.  [Starttyp](common/newbie/other#Starttyp1)
                2.  [FTP Server](common/newbie/other#FTPServer)
                3.  [Zugriff](common/newbie/other#Zugriff)
                4.  [Erweiterte
                    Einstellungen](common/newbie/other#ErweiterteEinstellungen)
                5.  [Zusätzliche Konfigurationsoptionen (für
                    Experten)](common/newbie/other#ZusätzlicheKonfigurationsoptionenfürExperten)
                6.  [Logging](common/newbie/other#Logging)
                7.  [Änderungen am
                    USB-Stick](common/newbie/other#ÄnderungenamUSB-Stick)
            2.  [Rechtevergabe für FTP-User (wie ändere ich die
                Beispieldateien aus dem ZIP
                …](common/newbie/other#RechtevergabefürFTP-UserwieändereichdieBeispieldateienausdemZIPrichtig)
                1.  [Inhalt der Datei
                    :](common/newbie/other#InhaltderDatei:)
        11. [FTP-User erzeugen](common/newbie/other#FTP-Usererzeugen)
            1.  [Wie ist der
                adduser-Befehl:;](common/newbie/other#Wieistderadduser-Befehl:)
                1.  [FTP-User für unser Image
                    anlegen:](common/newbie/other#FTP-UserfürunserImageanlegen:)
                    1.  [admin](common/newbie/other#admin)
                    2.  [paul](common/newbie/other#paul)
                    3.  [mary](common/newbie/other#mary)
                    4.  [gast](common/newbie/other#gast)
        12. [AVM-Firewall](common/newbie/other#AVM-Firewall)
            1.  [Einstellungsseite](common/newbie/other#Einstellungsseite)
    2.  [Sonstige Fragen](common/newbie/other#SonstigeFragen)
        1.  [Wie muß ich meinen PC einstellen damit ich ein Image bauen
            kann](common/newbie/other#WiemußichmeinenPCeinstellendamiticheinImagebauenkann)
            1.  [Linux](common/newbie/other#Linux)
            2.  [Windows](common/newbie/other#Windows)
        2.  [Image auf den PC
            kopieren](common/newbie/other#ImageaufdenPCkopieren1)
        3.  [Wie kann man eine gefreetzte Fritzbox
            updaten](common/newbie/other#WiekannmaneinegefreetzteFritzboxupdaten)
        4.  [Einige Programme haben ähnliche Funktionen, welche sind
            performanter?](common/newbie/other#EinigeProgrammehabenähnlicheFunktionenwelchesindperformanter)
    3.  [Linux-Befehle (Zielgruppe
        Newbies)](common/newbie/other#Linux-BefehleZielgruppeNewbies)
        1.  [allgemeine
            Linux-Befehle](common/newbie/other#allgemeineLinux-Befehle)
        2.  [Der vi Editor](common/newbie/other#DerviEditor)
3.  [Was mache ich, wenn sich meine Box nicht Freetzen
    lässt](common/newbie/errors#WasmacheichwennsichmeineBoxnichtFreetzenlässt)
    1.  [FAQ's lesen und Tickets
        durchsuchen](common/newbie/errors#FAQslesenundTicketsdurchsuchen)
    2.  [Suchfunktion des IPPF
        benutzen](common/newbie/errors#SuchfunktiondesIPPFbenutzen)
    3.  [Einen neuen Thread im IPPF
        eröffnen](common/newbie/errors#EinenneuenThreadimIPPFeröffnen)
4.  [Wie baue ich meinen ersten trunk
    ?](common/first_trunk#Wiebaueichmeinenerstentrunk)
    1.  [Beschreibung für ein Trunk-Image inkl. Samba und
        VSFTP](common/first_trunk#BeschreibungfüreinTrunk-Imageinkl.SambaundVSFTP)
    2.  [Trunk-Image bauen](common/first_trunk#Trunk-Imagebauen)
        1.  [Samba einrichten](common/first_trunk#Sambaeinrichten)
        2.  [FTP-Freigaben einrichten
            (Freetz-Trunk)](common/first_trunk#FTP-FreigabeneinrichtenFreetz-Trunk)
        3.  [Einrichten von
            Benutzern](common/first_trunk#EinrichtenvonBenutzern)
        4.  [Rechtevergabe für
            FTP-User](common/first_trunk#RechtevergabefürFTP-User)
    3.  [Image für einen Speedport
        bauen](common/first_trunk#ImagefüreinenSpeedportbauen)
        1.  [Welche Speedports lassen sich mit Freetz
            modifizieren?](common/first_trunk#WelcheSpeedportslassensichmitFreetzmodifizieren)
        2.  [Umbau eines W701V](common/first_trunk#UmbaueinesW701V)
        3.  [Umbau eines W501V](common/first_trunk#UmbaueinesW501V)
        4.  [Umbau eines W920V](common/first_trunk#UmbaueinesW920V)
5.  [Wake on Lan (WoL) mit der
    Fritzbox](common/wol#WakeonLanWoLmitderFritzbox)
    1.  [Möglichkeiten der Nutzung von
        WoL](common/wol#MöglichkeitenderNutzungvonWoL)
    2.  [Callmonitor](common/wol#Callmonitor)
    3.  [Shellscripte](common/wol#Shellscripte)
        1.  [Wake on LAN-Skript](common/wol#WakeonLAN-Skript)
        2.  [Wake on LAN automatisieren (über
            SSH)](common/wol#WakeonLANautomatisierenüberSSH)
6.  [Swap-File anlegen](common/create_swap#Swap-Fileanlegen)
    1.  [Was ist ein Swap-File, und wofür brauche ich
        es?](common/create_swap#WasisteinSwap-Fileundwofürbraucheiches)
    2.  [Wie lege ich es an?](common/create_swap#Wielegeichesan)
7.  [Installation](common/install#Installation)
    1.  [Virtuelles Linux: Freetz-Linux für
        VMware-Player](common/install#VirtuellesLinux:Freetz-LinuxfürVMware-Player)
    2.  [Vorbereitung](common/install#Vorbereitung)
    3.  [Durchführung mit Windows
        OS](common/install#DurchführungmitWindowsOS)
    4.  [Durchführung mit Linux
        OS](common/install#DurchführungmitLinuxOS)
        1.  [Notwendige Pakete](common/install#NotwendigePakete)
            1.  [freetz-2.x (stabile
                Version)](common/install#freetz-2.xstabileVersion)
            2.  [aktuelle Entwicklerversion und spezielle
                Pakete](common/install#aktuelleEntwicklerversionundspeziellePakete)
            3.  [alte
                Entwicklerversionen](common/install#alteEntwicklerversionen)
        2.  [Installation der benötigten Pakete
            (Ubuntu)](common/install#InstallationderbenötigtenPaketeUbuntu)
        3.  [Installation der benötigten Pakete
            (Fedora)](common/install#InstallationderbenötigtenPaketeFedora)
        4.  [Erstellung &
            Installation](common/install#ErstellungInstallation)
    5.  [coLinux / andLinux /
        speedLinux](common/install#coLinuxandLinuxspeedLinux)
    6.  [Cygwin](common/install#Cygwin)
    7.  [Mac OS X](common/install#MacOSX)
8.  [Aktualisierung](common/install#Aktualisierung)
9.  [Fehlerbehebung](common/install#Fehlerbehebung)
10. [Manuelles einspielen des
    Images](common/install#ManuelleseinspielendesImages)
11. [Weiterführende Links](common/install#WeiterführendeLinks)
12. [Erste Schritte mit Freetz](common/newbie#ErsteSchrittemitFreetz)
    1.  [Fragen im Vorfeld](common/newbie#FragenimVorfeld)
        1.  [Was ist Freetz?](common/newbie#WasistFreetz)
        2.  [Was brauche ich um ein Freetz-Image erstellen zu
            können?](common/newbie#WasbraucheichumeinFreetz-Imageerstellenzukönnen)
        3.  [Was sollte ich
            bedenken?](common/newbie#Wassollteichbedenken)
        4.  [Was soll mein erstes Freetz-Image
            können?](common/newbie#WassollmeinerstesFreetz-Imagekönnen)
        5.  [Warum sollte ich mit einem Minimal-Image am Anfang
            starten?](common/newbie#WarumsollteichmiteinemMinimal-ImageamAnfangstarten)
    2.  [Wie muß ich meinen PC einstellen damit ich ein Image bauen
        kann?](common/newbie#WiemußichmeinenPCeinstellendamiticheinImagebauenkann)
    3.  [Wie baue ich mein erstes eigenes Image
        (Minimal-Image)](common/newbie#WiebaueichmeinersteseigenesImageMinimal-Image)
        1.  [Starten von Freetz](common/newbie#StartenvonFreetz)
        2.  [PuTTY starten](common/newbie#PuTTYstarten)
        3.  [Freetz Sourcen
            auschecken](common/newbie#FreetzSourcenauschecken)
        4.  [Einstellungen im
            menuconfig](common/newbie#Einstellungenimmenuconfig)
        5.  [Image auf den PC
            kopieren](common/newbie#ImageaufdenPCkopieren)
        6.  [Freetz-Linux beenden](common/newbie#Freetz-Linuxbeenden)
    4.  [Der Flashvorgang](common/newbie#DerFlashvorgang)
    5.  [Weiterführende Links](common/newbie#WeiterführendeLinks)
13. [External](common/external#External)
14. [Konfiguration](common/external#Konfiguration)
    1.  1.  [Prepare files for
            Downloader](common/external#PreparefilesforDownloader)
        2.  [Keep subdirectories](common/external#Keepsubdirectories)
        3.  [Create file for
            upload](common/external#Createfileforupload)
        4.  [own files](common/external#ownfiles)

15. [Auswahl](common/external#Auswahl)
    1.  1.  [packages](common/external#packages)
        2.  [services](common/external#services)
        3.  [libraries](common/external#libraries)

16. [Installation](common/external#Installation)
17. [Automatisches starten/stoppen von
    Diensten](common/external#AutomatischesstartenstoppenvonDiensten)
18. [Firmware-build-Prozess und
    Update](common/external#Firmware-build-ProzessundUpdate)
19. [Benutzer dauerhaft in der passwd
    speichern](common/user#Benutzerdauerhaftinderpasswdspeichern)
    1.  [Beschreibung
        (Freetz-1.2.x)](common/user#BeschreibungFreetz-1.2.x)
    2.  [Beschreibung
        (Freetz-1.1.x)](common/user#BeschreibungFreetz-1.1.x)
        1.  [Originalbeiträge zum
            HowTo](common/user#OriginalbeiträgezumHowTo)
        2.  [Vorgehen](common/user#Vorgehen)
        3.  [Alternative](common/user#Alternative)
20. [Kleiner Webserver mit
    BusyBox](common/busybox_httpd#KleinerWebservermitBusyBox)
    1.  [Weiterführende Links](common/busybox_httpd#WeiterführendeLinks)
21. [Konfiguration](common/install/menuconfig#Konfiguration)
    1.  [General](common/install/menuconfig#General)
    2.  [Brandings](common/install/menuconfig#Brandings)
    3.  [Mod](common/install/menuconfig#Mod)
22. [Freetz Linux](common/freetz_linux#FreetzLinux)
    1.  [Freetz Linux unter
        VirtualBox](common/freetz_linux#FreetzLinuxunterVirtualBox)
    2.  [Freetz Linux unter
        VMWare](common/freetz_linux#FreetzLinuxunterVMWare)
        1.  [Freetz Linux unter VMware ESXi V4.1 Hypervisor
            (funktioniert auch mit
            …](common/freetz_linux#FreetzLinuxunterVMwareESXiV4.1HypervisorfunktioniertauchmitvSphereHypervisor5.5)
        2.  [Freetz Linux unter VMware Player
            V2.5](common/freetz_linux#FreetzLinuxunterVMwarePlayerV2.5)
    3.  [Freetz Linux unter Virtual
        PC](common/freetz_linux#FreetzLinuxunterVirtualPC)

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
