<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Howtos: Entwicklung

1.  [Entpacken und Packen von
    Firmware-Images](repack_fw#EntpackenundPackenvonFirmware-Images)
    1.  [Tools und Syntax](repack_fw#ToolsundSyntax)
    2.  [Vorgehensweise](repack_fw#Vorgehensweise)
    3.  [Verwendung von fwmod im "no
        freetz"-Modus](repack_fw#Verwendungvonfwmodimnofreetz-Modus)
2.  [Patches in Freetz
    einspielen](integrate_patches#PatchesinFreetzeinspielen)
3.  [Example 3:
    NZBGet](developer_information/package_development_start/example_3#Example3:NZBGet)
    1.  [Build
        manually](developer_information/package_development_start/example_3#Buildmanually)
    2.  [Add package to
        Freetz](developer_information/package_development_start/example_3#AddpackagetoFreetz)
    3.  [Create new image with added
        package](developer_information/package_development_start/example_3#Createnewimagewithaddedpackage)
    4.  [Testing](developer_information/package_development_start/example_3#Testing)
    5.  [Preparing New Package for Public Integration to Freetz
        Trunk](developer_information/package_development_start/example_3#PreparingNewPackageforPublicIntegrationtoFreetzTrunk)
4.  [Example 2:
    par2cmdline](developer_information/package_development_start/example_2#Example2:par2cmdline)
    1.  [Build
        manually](developer_information/package_development_start/example_2#Buildmanually)
    2.  [Add package to
        Freetz](developer_information/package_development_start/example_2#AddpackagetoFreetz)
    3.  [Create new image with added
        package](developer_information/package_development_start/example_2#Createnewimagewithaddedpackage)
    4.  [Testing](developer_information/package_development_start/example_2#Testing)
    5.  [Preparing New Package for Public Integration to Freetz
        Trunk](developer_information/package_development_start/example_2#PreparingNewPackageforPublicIntegrationtoFreetzTrunk)
5.  [Example 1:
    Httptunnel](developer_information/package_development_start/example_1#Example1:Httptunnel)
    1.  [Build
        manually](developer_information/package_development_start/example_1#Buildmanually)
    2.  [Add package to
        Freetz](developer_information/package_development_start/example_1#AddpackagetoFreetz)
    3.  [Call Procedures "make menuconfig" and
        "make"](developer_information/package_development_start/example_1#CallProceduresmakemenuconfigandmake)
    4.  [Testing](developer_information/package_development_start/example_1#Testing)
    5.  [Preparing New Package for Public Integration to Freetz
        Trunk](developer_information/package_development_start/example_1#PreparingNewPackageforPublicIntegrationtoFreetzTrunk)
6.  1.  [Signieren von Firmware](sign_image#SignierenvonFirmware)
    2.  [Konkrete Anwendung in
        Freetz](sign_image#KonkreteAnwendunginFreetz)

7.  [Ablauf eines
    Firmware-Updates](firmware_update_details#AblaufeinesFirmware-Updates)
8.  [Eigene Programme
    kompilieren](compile_own_progs#EigeneProgrammekompilieren)
9.  [Dynamische Bandbreitenanzeige per
    SVG](bandwidth_svg#DynamischeBandbreitenanzeigeperSVG)
    1.  [Anleitung zur
        Test-Installation](bandwidth_svg#AnleitungzurTest-Installation)
10. [Platz sparen im Dateisystem der
    FritzBox](make_room#PlatzsparenimDateisystemderFritzBox)
    1.  [Vorwort und Motivation](make_room#VorwortundMotivation)
    2.  [Bestandsaufnahme: Wo stecken die
        Platzfresser?](make_room#Bestandsaufnahme:WosteckendiePlatzfresser)
    3.  [Weitere Spartricks](make_room#WeitereSpartricks)
    4.  [Schlußwort](make_room#Schlußwort)
11. [Flash-Partitionen im laufenden Betrieb
    sichern](save_mtd_1#Flash-PartitionenimlaufendenBetriebsichern)
    1.  [Motivation](save_mtd_1#Motivation)
    2.  [Voraussetzungen](save_mtd_1#Voraussetzungen)
    3.  [Lösungsweg](save_mtd_1#Lösungsweg)
    4.  [Wege, sich schnell einen Überblick zu
        verschaffen](save_mtd_1#WegesichschnelleinenÜberblickzuverschaffen)
    5.  [Zusammenfassung](save_mtd_1#Zusammenfassung)
12. [Release Management](release_management#ReleaseManagement)
    1.  [Subversion Repository](release_management#SubversionRepository)
    2.  [Checklists](release_management#Checklists)
    3.  [GIT](release_management#GIT)
    4.  [Downloads](release_management#Downloads)
    5.  [References](release_management#References)
13. [First steps - How to start your first freetz
    package](developer_information/package_development_start#Firststeps-Howtostartyourfirstfreetzpackage)
    1.  [Info](developer_information/package_development_start#Info)
    2.  [Build
        Environment](developer_information/package_development_start#BuildEnvironment)
    3.  [File
        Structure](developer_information/package_development_start#FileStructure)
    4.  [Examples Binary
        Package](developer_information/package_development_start#ExamplesBinaryPackage)
    5.  [Configuration
        Handling](developer_information/package_development_start#ConfigurationHandling)
    6.  [Examples
        Web-Interface](developer_information/package_development_start#ExamplesWeb-Interface)
    7.  [Trouble
        shooting](developer_information/package_development_start#Troubleshooting)
14. [Kernel konfigurieren und
    kompilieren](make_kernel#Kernelkonfigurierenundkompilieren)
15. [Menükonfiguration pflegen](menuconfig#Menükonfigurationpflegen)
    1.  [Einstieg](menuconfig#Einstieg)
    2.  [Beispiel-Konfiguration für ein neues
        Paket](menuconfig#Beispiel-KonfigurationfüreinneuesPaket)
    3.  [Menuconfig-Warnungen
        beheben](menuconfig#Menuconfig-Warnungenbeheben)
    4.  [Erklärung und Anwendung der erweiterten
        MK-Targets](menuconfig#ErklärungundAnwendungdererweitertenMK-Targets)
    5.  [Syntax-Fehler in MK-Dateien
        finden](menuconfig#Syntax-FehlerinMK-Dateienfinden)
    6.  [Syntax-Hervorhebung für
        MK-Dateien](menuconfig#Syntax-HervorhebungfürMK-Dateien)
16. [ADAM2-Bootloader](adam2#ADAM2-Bootloader)
    1.  [Bootloader-Backup anlegen](adam2#Bootloader-Backupanlegen)
    2.  [Bootloader überschreiben](adam2#Bootloaderüberschreiben)
    3.  [Bootloader-Befehle](adam2#Bootloader-Befehle)
    4.  [Bootloader-Quelltext](adam2#Bootloader-Quelltext)
    5.  [Aufbau des Bootloaders](adam2#AufbaudesBootloaders)
    6.  [Bootloader und Freetz](adam2#BootloaderundFreetz)
17. [Einstellungen speichern im
    Urlader-Environment](urlader_flags#EinstellungenspeichernimUrlader-Environment)
    1.  [Vorwort und Motivation](urlader_flags#VorwortundMotivation)
    2.  [Lösungsmöglichkeiten](urlader_flags#Lösungsmöglichkeiten)
    3.  [Bootloader Environment](urlader_flags#BootloaderEnvironment)
    4.  [Variable "kernel\_args"](urlader_flags#Variablekernel_args)
    5.  [Kernel\_Args-API](urlader_flags#Kernel_Args-API)
    6.  [Mögliche
        Anwendungsfälle](urlader_flags#MöglicheAnwendungsfälle)
18. [Busybox konfigurieren und
    kompilieren](make_busybox#Busyboxkonfigurierenundkompilieren)
19. [Wie baue ich ein eigenes Paket für
    Freetz?](package_creation#WiebaueicheineigenesPaketfürFreetz)
20. [Firmware-Image-Namen analysieren und
    interpretieren](analyse_image_names#Firmware-Image-Namenanalysierenundinterpretieren)
    1.  [Einleitung](analyse_image_names#Einleitung)
    2.  [Skript-Code](analyse_image_names#Skript-Code)
    3.  [Daten im Rohformat](analyse_image_names#DatenimRohformat)
    4.  [Ausgabe grundlegender
        Informationen](analyse_image_names#AusgabegrundlegenderInformationen)
    5.  [Ausgabe erweiterter
        Informationen](analyse_image_names#AusgabeerweiterterInformationen)
21. 1.  [Web-interface
        HTTPTunnel](developer_information/package_development_start/webinterface_example_1#Web-interfaceHTTPTunnel)

22. [Developer Information](developer_information#DeveloperInformation)
23. [Addon Paket installieren](install_addon#AddonPaketinstallieren)
24. [Paketverwaltung für
    Freetz](developer_information/package_development_dynamic#PaketverwaltungfürFreetz)
    1.  [Erweiterung des
        Dateisystems](developer_information/package_development_dynamic#ErweiterungdesDateisystems)
    2.  [Paketverwaltung](developer_information/package_development_dynamic#Paketverwaltung)
    3.  [Links](developer_information/package_development_dynamic#Links)
    4.  [Kommentare](developer_information/package_development_dynamic#Kommentare)
25. [Wie die FritzBox Manipulationen
    erkennt](manipulation_detection#WiedieFritzBoxManipulationenerkennt)
    1.  [Ursachen](manipulation_detection#Ursachen)
    2.  [Diagnose](manipulation_detection#Diagnose)
    3.  [Lösungen](manipulation_detection#Lösungen)
    4.  [Schlußwort und
        Ausblick](manipulation_detection#SchlußwortundAusblick)
26. [Shell Coding
    Conventions](developer_information/shell_coding_conventions#ShellCodingConventions)
    1.  [Shell
        Language](developer_information/shell_coding_conventions#ShellLanguage)
    2.  [Basic
        Format](developer_information/shell_coding_conventions#BasicFormat)
    3.  [If, For, and
        While](developer_information/shell_coding_conventions#IfForandWhile)
    4.  [Test
        Built-in](developer_information/shell_coding_conventions#TestBuilt-in)
    5.  [Single-line conditional
        statements](developer_information/shell_coding_conventions#Single-lineconditionalstatements)
    6.  [Infinite
        Loops](developer_information/shell_coding_conventions#InfiniteLoops)
    7.  [Exit Status and If/While
        Statements](developer_information/shell_coding_conventions#ExitStatusandIfWhileStatements)
    8.  [Variable
        References](developer_information/shell_coding_conventions#VariableReferences)
    9.  [Variable
        Naming](developer_information/shell_coding_conventions#VariableNaming)
    10. [Quoting](developer_information/shell_coding_conventions#Quoting)
    11. [Variable
        Assignments](developer_information/shell_coding_conventions#VariableAssignments)
    12. [Testing for (Non-)Empty
        Strings](developer_information/shell_coding_conventions#TestingforNon-EmptyStrings)
    13. [Commenting](developer_information/shell_coding_conventions#Commenting)
    14. [Pathnames](developer_information/shell_coding_conventions#Pathnames)
    15. [Interpreter
        Magic](developer_information/shell_coding_conventions#InterpreterMagic)
27. [Package
    Development](developer_information/package_development#PackageDevelopment)
    1.  [Persistent Package
        Settings](developer_information/package_development#PersistentPackageSettings)
28. [Erstellen einer GUI für Pakete in
    Freetz](create_gui#ErstelleneinerGUIfürPaketeinFreetz)
    1.  [Motivation](create_gui#Motivation)
    2.  [Grundlagen](create_gui#Grundlagen)
    3.  [Wie funktioniert das mit der
        GUI?](create_gui#WiefunktioniertdasmitderGUI)
29. [Flash Partitionierung](flash#FlashPartitionierung)
    1.  [Hidden SquashFS](flash#HiddenSquashFS)
    2.  [Contiguous SquashFS](flash#ContiguousSquashFS)
    3.  [Hidden Root](flash#HiddenRoot)
    4.  [NAND Root](flash#NANDRoot)
    5.  [Dateisystem](flash#Dateisystem)
    6.  [Kernel](flash#Kernel)
    7.  [Weblinks](flash#Weblinks)
30. [Trac Hooks](developer_information/post_commit_hook#TracHooks)
    1.  [trac-post-commit-hook](developer_information/post_commit_hook#trac-post-commit-hook)
    2.  [trac-post-revprop-change-hook](developer_information/post_commit_hook#trac-post-revprop-change-hook)
31. [Package Developing - Advanced
    Topics](developer_information/package_development_advanced#PackageDeveloping-AdvancedTopics)
    1.  [Adding conditional
        patches](developer_information/package_development_advanced#Addingconditionalpatches)
    2.  [Adding multi-binary
        packages](developer_information/package_development_advanced#Addingmulti-binarypackages)
32. [Eigene Dateien in die Firmware
    integrieren](integrate_own_files#EigeneDateienindieFirmwareintegrieren)
    1.  [Feste Integration über das Freetz
        Image](integrate_own_files#FesteIntegrationüberdasFreetzImage)
    2.  [Erzeugen der Dateien aus der
        debug.cfg](integrate_own_files#ErzeugenderDateienausderdebug.cfg)
    3.  [Nachladen vom
        Webserver](integrate_own_files#NachladenvomWebserver)
    4.  [Nachladen vom
        USB-Stick](integrate_own_files#NachladenvomUSB-Stick)
    5.  [WebDAV Share mounten](integrate_own_files#WebDAVSharemounten)
    6.  [NFS-Share mounten](integrate_own_files#NFS-Sharemounten)
33. [Freetz Build-Prozeß](freetz_make#FreetzBuild-Prozeß)
    1.  [Vorwort und Motivation](freetz_make#VorwortundMotivation)
    2.  [Grundsätzliches](freetz_make#Grundsätzliches)
34. [Flash-Partitionen von außen mit FTP
    sichern](save_mtd_2#Flash-PartitionenvonaußenmitFTPsichern)
    1.  [Motivation](save_mtd_2#Motivation)
    2.  [Voraussetzungen](save_mtd_2#Voraussetzungen)
    3.  [Allgemeine Informationen zur
        Datensicherung](save_mtd_2#AllgemeineInformationenzurDatensicherung)
    4.  [Sicherung mit Linux-Standard-FTP
        (ftp)](save_mtd_2#SicherungmitLinux-Standard-FTPftp)
    5.  [Sicherung mit Linux-NcFTP
        (ncftpget)](save_mtd_2#SicherungmitLinux-NcFTPncftpget)
    6.  [Sicherung mit Cygwin-NcFTP
        (ncftpget)](save_mtd_2#SicherungmitCygwin-NcFTPncftpget)
    7.  [Uploads via FTP](save_mtd_2#UploadsviaFTP)
35. [libmodcgi.sh](developer_information/webif/libmodcgi#libmodcgi.sh)
    1.  [cgi](developer_information/webif/libmodcgi#cgi)
    2.  [cgi\_begin](developer_information/webif/libmodcgi#cgi_begin)
    3.  [cgi\_end](developer_information/webif/libmodcgi#cgi_end)
    4.  [sec\_begin](developer_information/webif/libmodcgi#sec_begin)
    5.  [sec\_end](developer_information/webif/libmodcgi#sec_end)
    6.  [html](developer_information/webif/libmodcgi#html)
    7.  [check,
        select](developer_information/webif/libmodcgi#checkselect)
    8.  [href](developer_information/webif/libmodcgi#href)
    9.  [back\_button](developer_information/webif/libmodcgi#back_button)
    10. [sec\_level](developer_information/webif/libmodcgi#sec_level)
    11. [stat\_bar](developer_information/webif/libmodcgi#stat_bar)
    12. [cgi\_param](developer_information/webif/libmodcgi#cgi_param)
    13. [cgi\_error,
        print\_error](developer_information/webif/libmodcgi#cgi_errorprint_error)
    14. [path\_info](developer_information/webif/libmodcgi#path_info)
    15. [valid](developer_information/webif/libmodcgi#valid)
36. [Cross-Compiler / Toolchain
    erstellen](create_cross-compiler_toolchain#Cross-CompilerToolchainerstellen)
37. [Eigene Download-Toolchain
    erstellen](create_cross-compiler_toolchain#EigeneDownload-Toolchainerstellen)
38. [Target/Native-Compiler-Toolchain
    erstellen](create_cross-compiler_toolchain#TargetNative-Compiler-Toolchainerstellen)
    1.  [Using the dev-tools package to install compiler and
        tools](create_cross-compiler_toolchain#Usingthedev-toolspackagetoinstallcompilerandtools)

</div>

Ablauf eines Firmware-Updates
=============================

Bei einem Firmware-Update über das AVM-Web-Interface passiert in etwa
Folgendes (kein Anspruch auf Vollständigkeit):

-   Die Steuerung des gesamten Vorgangs übernimmt das Binary
    `/usr/www/cgi-bin/firmwarecfg`. Es wird vom Webserver aufgerufen.
-   `firmwarecfg` ruft zunächst das Shell-Skript
    `/bin/prepare_fwupgrade` auf, um diverse Dienste zu stoppen und
    somit Platz im RAM für das Firmware-Archiv zu schaffen. Auch Spuren
    von evtl. früheren Updates in der RAM-Disk (`/var`) werden gelöscht.
    `prepare_fwupgrade` wird entweder mit dem Parameter *start* oder mit
    *start\_from\_internet* aufgerufen, je nachdem, ob ein Update von
    der AVM-Seite geladen werden soll oder von Festplatte. Der
    Unterschied besteht v.a. darin, daß der DSL-Daemon `dsld` im zweiten
    Fall zunächst nicht gestoppt wird.
-   Nachdem nun ein Großteil der Aktivitäten der FritzBox stillgelegt
    ist, wird das Firmware-Image in die RAM-Disk übertragen und dort
    mittels tar entpackt. Dabei wird die digitale Signatur des Pakets
    geprüft. Falls sie nicht korrekt verifiziert werden kann oder fehlt,
    wird später die bekannte Meldung über eine nicht freigegebene
    Firmware im Web-Interface angezeigt. Zunächst wird der Benutzer des
    Web-Interfaces via Rückmeldung von `firmwarecfg` aber einfach nur
    gefragt, ob er trotzdem die Firmware installieren möchte. Nehmen wir
    an, er bejaht das.
-   Die wichtigsten Dateien des entpackten Firmware-Archivs liegen nun
    unter
    -   `/var/install`
    -   `/var/tmp/kernel.image`
    -   `/var/tmp/filesystem.image`
-   Die letzten beiden Dateien liegen nur vor, wenn es sich um ein
    "echtes" Update und nicht um ein Pseudo-Update, z.B. zum Aktivieren
    von Telnet oder zur Installation einer Software wie dem *LCR
    Updater* handelt. `filesystem.image` hat in vielen Fällen die Länge
    null, weil in `kernel.image` alle benötigten Daten fürs Flashen
    enthalten sind.
-   Ein zweites Mal wird `/bin/prepare_fwupgrade` aufgerufen, dieses Mal
    mit dem Parameter *end*. Jetzt werden endgültig die verbleibenden
    Dienste gestoppt, die noch während des Updates stören könnten, indem
    sie z.B. auf den Flash-Speicher zugreifen.
-   Jetzt wird das mit dem Firmware-Image entpackte Shell-Skript
    `/var/install` aufgerufen. Darin passiert eine ganze Menge, z.B.:
-   Es werden diverse Prüfungen durchgeführt, die bestimmen, auf welchem
    Stand die Box momentan ist, wie der Flash-Bereich partitioniert ist
    und was zu tun ist in Vorbereitung aufs Update. Je nachdem, was das
    Skript herausfindet über die Situation, gibt es am Ende einen der
    folgenden Werte zurück:
    -   *INSTALL\_SUCCESS\_NO\_REBOOT (0)* - alles okay, Neustart der
        Box nicht erforderlich. Dieser Wert sollte nur zurückgegeben
        werden, wenn an Dateisystem und Kernel im Flash nichts geändert
        wird.
    -   *INSTALL\_SUCCESS\_REBOOT = 1* - der Standardwert bei
        "richtigen" Firmware-Updates. Alles okay, Box neu starten.
    -   *INSTALL\_WRONG\_HARDWARE = 2* - Installation zurückweisen, weil
        etwas an der Hardware nicht zum Firmware-Image paßt (Problem mit
        dem Annex, falscher OEM).
    -   *INSTALL\_KERNEL\_CHECKSUM = 3* - fehlerhafte Kernel-Checksumme.
        Falls die beiden Image-Dateien (Kernel und Filesystem)
        existieren, werden ihre CRC-Checksummen durch Aufruf des
        ebenfalls in AVM-Paketen enthaltenen `/var/chksum` geprüft. Sind
        die Checksummen - nicht Verwechseln mit der o.g. Signatur -
        nicht in Ordnung, findet kein Update statt.
    -   *INSTALL\_FILESYSTEM\_CHECKSUM = 4* - siehe voriger Punkt.
    -   *INSTALL\_URLADER\_CHECKSUM = 5* - würde bedeuten, dass der zu
        installierende neue Urlader eine falsche Checksumme hat.
        Meistens enthalten Firmware-Updates jedoch keinen neuen Urlader.
    -   *INSTALL\_OTHER\_ERROR = 6* - sonstiger Fehler.
    -   *INSTALL\_FIRMWARE\_VERSION = 7* - Problem mit der aktuellen
        Firmware-Version. Entweder kann die aktuelle Version aus
        irgendeinem Grund nicht festgestellt werden oder der
        Versionssprung ist zu groß, weil noch jemand eine Uralt-Version
        installiert hat und zunächst ein Zwischen-Update auf eine andere
        Version ebötigt, um anschließend die neue einspielen zu können.
    -   *INSTALL\_DOWNGRADE\_NEEDED = 8* - es wird versucht, eine
        Firmware mit niedrigerer Versionsnummer zu installieren.
        Normalerweise blockieren aktuelle Firmwares das, weswegen man
        den Umweg über ein Recover bzw. einen manuellen Downgrade machen
        muss, um diese Hürde zu nehmen. (Man könnte auch einfach die
        Prüfung in diesem Skript auskommentieren.)
-   Das Skript hat auch einen Schalter *-f*, welcher es dazu veranlaßt,
    eine beliebige Firmware-Versionsnummer zu akzeptieren und somit ggf.
    auch einen Downgrade durchzuführen. Allerdings lässt sich der
    Schalter übers Web-Interface meines Wissens nicht setzen. Vermutlich
    wird er von den AVM-Recovery-Tools benutzt. Verbunden mit dem Setzen
    dieses Schalters ist, dass das gerade besprochene Install-Skript
    auch die Einstellungen im Flash löscht und somit die Box auf die
    Werkseinstellungen zurücksetzt. Grundsätzlich könnte man Letzteres
    durch Auskommentieren im Skript verhindern, aber es macht oft genug
    Sinn, es so zu lassen. Ein Downgrade bedeutet nun einmal, dass evtl.
    vorhandene Einstellungen für Features einer neuen Firmware-Version
    von einer älteren nicht richtig interpretiert werden könnten und
    somit schlimmstenfalls die Box schon beim Starten hängen bleiben und
    endgültig zum Recover-Fall werden würde.
-   Zum Schluß werden ggf. noch einige Spezialitäten abgehandelt, z.B.
    Entfernen veralteter Einstellungen oder Konvertierung alter
    Wahlregeln.
-   Das Skript schreibt während des Ablaufs parallel auch noch ein
    weiteres Skript nach `/var/post_install`, welches anschließend über
    `init reboot` indirekt vom führenden Prozeß `firmwarecfg` aufgerufen
    wird, sofern nicht einer der Fehler-Rückgabewerte dies verhindert.
    `post_install` wiederum setzt für den Flash-Vorgang notwendige
    Umgebungsvariablen und lädt das im Firmware-Image enthaltene Modul
    `/var/flash_update.o` (Kernel 2.4) bzw. `/var/flash_update.ko`
    (Kernel 2.6).
-   Übrigens gibt es auch standardmäßig ein `/var/post_install`, das
    beim Systemstart aus `/var.tar` extrahiert wird und vor jedem Reboot
    aufgerufen wird. Der Aufruf-Mechanismus über `/etc/inittab` ist der
    gleiche, der Inhalt des Skripts jedoch völlig anders als in der
    Spezialversion vor dem Flashen.
-   Jetzt erfolgt der eigentliche Flash-Vorgang (falls notwendig).

Nach dem eventuellen Reboot hat man ggf. eine nagelneue Firmware auf der
Box, andernfalls die gewünschte nachinstallierte Funktionalität. Was
`/var/install` macht und welchen Return-Wert es liefert, ist
grundsätzlich für jeden Firmware-Bastler frei entscheidbar. Die anderen
Rahmenbedingungen sind so, wie ich es eben beschrieben habe.

<a href="http://www.ip-phone-forum.de/member.php?u=117253" class="ext-link"><span class="icon">​</span>Alexander Kriegisch (kriegaex)</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](firmware_update_details%3Faction=diff&version=2.html "Version 2 von Izzy")
<a href="/timeline?from=2008-09-22T08%3A38%3A41Z&amp;precision=second" class="timeline" title="Siehe Journal am 22.09.2008 08:38:41">vor 9 Jahren</a>]{}
[Zuletzt geändert am 22.09.2008 08:38:41]

</div>

</div>

</div>
