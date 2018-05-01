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

Eigene Dateien in die Firmware integrieren
==========================================

Die Fritzbox besitzt zwei Speicherbereiche:

1.  den <a href="flash.html" class="wiki">Flash</a>
2.  den Arbeitsspeicher (RAM)

Um im laufenden Betrieb Dateien anzulegen und zu verändern, lässt sich
das Verzeichnis `/tmp` nutzen. Es liegt im Arbeitsspeicher in einer
RAM-Disk und arbeitet wie ein normales beschreibbares Dateisystem.
Folgende Dinge sind jedoch zu beachten:

-   Es nutzt den vorhandenen Arbeitsspeicher mit, der je nach Box bis zu
    64MB gross ist. Wird die Menge der Daten im Arbeitsspeicher zu groß,
    startet die Box ohne Vorwarnung neu.
-   Alles, was im Arbeitsspeicher liegt, ist nach einem Reboot oder
    Stromausfall verloren.

Für die "feste Integration" gibt es mehrere Möglichkeiten:

+-----------------------+-----------------------+-----------------------+
| Variante              | Pros                  | Contras               |
+=======================+=======================+=======================+
| via Freetz Image      | -   einfaches         | -   die modifizierte  |
|                       |     Handling          |     Firmware muss     |
|                       | -   keine bestehende  |     geflasht werden   |
|                       |     Internetverbindun | -   der               |
|                       | g                     |     Flash-Speicher    |
|                       |     erforderlich      |     ist kleiner als   |
|                       |                       |     das RAM und oft   |
|                       |                       |     eh schon fast     |
|                       |                       |     voll              |
+-----------------------+-----------------------+-----------------------+
| via `debug.cfg`       | -   funktioniert auf  | -   funktioniert nur  |
|                       |     jeder Box         |     mit               |
|                       | -   keine bestehende  |     ASCII-Dateien,    |
|                       |     Internetverbindun |     wie z.B. mit      |
|                       | g                     |     Skripten oder     |
|                       |     erforderlich      |     Konfigurationsdat |
|                       |                       | eien                  |
|                       |                       | -   werden Änderungen |
|                       |                       |     an diesen Dateien |
|                       |                       |     vorgenommen,      |
|                       |                       |     müssen diese auch |
|                       |                       |     wieder in die     |
|                       |                       |     debug.cfg         |
|                       |                       |     übernommen werden |
+-----------------------+-----------------------+-----------------------+
| Nachladen von         | -   funktioniert mit  | -   bestehende        |
| Webserver             |     allen Dateien,    |     Internetverbindun |
|                       |     auch mit binären. | g                     |
|                       |     Notwendig z.B.    |     oder laufender    |
|                       |     für nachgeladene  |     interner          |
|                       |     Programme wie     |     Webserver         |
|                       |     z.B. bFTP,        |     erforderlich      |
|                       |     dropbear(SSH)     | -   private Dateien   |
|                       |     oder OpenVPN,     |     wie z.B. secret   |
|                       | -   funktioniert auf  |     keys für SSH oder |
|                       |     jeder Box         |     VPN dürfen        |
|                       | -   Umgeht die        |     keinesfalls im    |
|                       |     Probleme des      |     Web abgelegt      |
|                       |     knappen           |     werden! Wer dies  |
|                       |     Flash-Speichers   |     tut, kann sich    |
|                       | -   Änderungen lassen |     Verschlüsselung   |
|                       |     sich leicht am    |     gleich sparen.    |
|                       |     Rechner mit dem   |                       |
|                       |     eigenen Editor    |                       |
|                       |     (z.B. TextPad)    |                       |
|                       |     vornehmen         |                       |
|                       |     (Achtung: Auf     |                       |
|                       |     UNIX-Formatierung |                       |
|                       |     achten!) und dann |                       |
|                       |     auf den Webspace  |                       |
|                       |     hochladen.        |                       |
|                       | -   wer mehrere       |                       |
|                       |     Fritz!Boxen oder  |                       |
|                       |     Router hat, kann  |                       |
|                       |     so auf einmal die |                       |
|                       |     Konfiguration für |                       |
|                       |     alle gleichzeitig |                       |
|                       |     anpassen          |                       |
+-----------------------+-----------------------+-----------------------+
| Nachladen vom USB     | -   funktioniert mit  | -   funktioniert nur  |
| Stick                 |     allen Dateien,    |     bei vorhendenem   |
|                       |     auch mit binären. |     USB Slot mit      |
|                       |     Notwendig z.B.    |     einem USB Stick   |
|                       |     für nachgeladene  |     (bzw. anderem USB |
|                       |     Programme wie     |     Speichermedium)   |
|                       |     z.B. bFTP,        | -   Die USB devices   |
|                       |     dropbear(SSH)     |     werden, je nach   |
|                       |     oder OpenVPN,     |     Firmware, leider  |
|                       | -   Umgeht die        |     unter             |
|                       |     Probleme des      |     verschiedenen     |
|                       |     knappen           |     Namen             |
|                       |     Flash-Speichers   |     eingebunden,      |
|                       | -   Änderungen lassen |     sodaß in der      |
|                       |     sich leicht am    |     debug.cfg darau   |
|                       |     Rechner mit dem   |     eingegangen       |
|                       |     eigenen Editor    |     werden muß.       |
|                       |     (z.B.             |                       |
|                       |     Notepadplus)      |                       |
|                       |     vornehmen         |                       |
+-----------------------+-----------------------+-----------------------+
| WebDAV- bzw. NFS-     | -   RAM wird nicht    | -   bestehende        |
| Share mounten         |     mit lokalen       |     Internetverbindun |
|                       |     Kopien von        | g                     |
|                       |     Dateien gefüllt   |     und WebDAV-Server |
|                       |     (abgesehen von    |     (z.B. GMX/1&1     |
|                       |     der Ausführung)   |     MediaCenter)      |
|                       | -   funktioniert mit  |     erforderlich      |
|                       |     allen Dateien,    | -   private Dateien   |
|                       |     auch mit binären  |     wie z.B. secret   |
|                       | -   funktioniert auf  |     keys für SSH oder |
|                       |     jeder Box         |     VPN dürfen        |
|                       | -   umgeht die        |     keinesfalls im    |
|                       |     Probleme des      |     Web abgelegt      |
|                       |     knappen           |     werden! Wer dies  |
|                       |     Flash-Speichers   |     tut, kann sich    |
|                       | -   sehr komfortabel, |     Verschlüsselung   |
|                       |     da kein Nachladen |     gleich sparen.    |
|                       |     per debug.cfg     |                       |
|                       |     nötig ist         |                       |
|                       | -   Änderungen lassen |                       |
|                       |     sich leicht am    |                       |
|                       |     Rechner mit dem   |                       |
|                       |     eigenen Editor    |                       |
|                       |     (z.B. TextPad)    |                       |
|                       |     vornehmen         |                       |
|                       |     (Achtung: Auf     |                       |
|                       |     UNIX-Formatierung |                       |
|                       |     achten!) und dann |                       |
|                       |     auf den           |                       |
|                       |     WebDAV-Share      |                       |
|                       |     hochladen.        |                       |
|                       | -   wer mehrere       |                       |
|                       |     Fritz!Boxen oder  |                       |
|                       |     Router hat, kann  |                       |
|                       |     so auf einmal die |                       |
|                       |     Konfiguration für |                       |
|                       |     alle gleichzeitig |                       |
|                       |     anpassen          |                       |
+-----------------------+-----------------------+-----------------------+

Die "perfekte Lösung" gibt es natürlich nicht. Je nach Anwendungsfall
werden die Möglichkeiten kombiniert.

Feste Integration über das Freetz Image
---------------------------------------

-   Freetz-1.1.x: Die Datei kann unter `./root` an die gewünschte Stelle
    kopiert werden.
-   Ab Freetz-1.2: Dies kann ohne großen Aufwand über das Beispiel Addon
    `own-files-0.1` realisiert werden. Einfach das Kommentarzeichen vor
    `own-files-0.1` in addon/static.pkg entfernen und die gewünschten
    Dateien in das Verzeichnis `./addon/own-files-0.1/root/` an die
    Stelle kopieren, an der sie im root Dateisystem der Box landen
    sollen.\
    Beispiel: eine Datei `./addon/own-files-0.1/root/usr/bin/foo` wird
    auf der Box in `/usr/bin/foo` landen.

> Dateien und Verzeichnisse, die unterhalb von `/var` liegen sollen
> können nach `./addon/own-files-0.1/var.tar` kopiert werden. Änderungen
> an diesen Dateien gehen bei jedem Reboot verloren.

Erzeugen der Dateien aus der debug.cfg
--------------------------------------

Beim Booten werden die gewünschten Dateien im Verzeichnis `/tmp` neu
erstellt. Dazu wird das Script `debug.cfg` missbraucht, das beim Starten
der FritzBox automatisch ausgeführt wird. Da die `debug.cfg` selbst im
beschreibbaren TFFS des Flash (mtd3/4) liegt, gehen ihre Inhalte beim
Reboot nicht verloren.

Beispiel:

Der Code wird einfach in die `debug.cfg` eingefügt. Am einfachsten geht
es mit Putty:

-   Code in Zwischenablage kopieren
-   mit der Box via telnet / SSH verbinden
-   nvi /var/flash/debug.cfg
-   mit *: set paste RETURN* in den Einfügen/Paste Modus wechseln
-   an der passenden stelle "i" für insert drücken
-   rechte Maustaste auf Putty fügt den Text ein
-   nacheinander *ESC ESC : w q RETURN* drücken (Abbrechen wäre: *ESC
    ESC : q ! RETURN*)
-   Neustarten

Hier wird ein Skript erzeugt, das sich mit `/var/tmp/checkonline.sh`
aufrufen lässt. Es zeigt an, welcher der neun Rechner im FB-LAN online
ist. Wichtig ist, daß der "Endmarker" (hier 'ENDCHECK') **nicht
eingerückt** ist. Die letzte Zeile macht das Script ausführbar. Abbruch
mit STRG+C.

<div class="code">

    cat > /var/tmp/checkonline.sh << 'ENDCHECK'
    #!/bin/sh

    while [ 1 = 1 ]
    do
         clear
         echo Online:
         date
         echo ------------------------------------------------
         for a in "2 Desktop1" "3 Michael" "20 Christina" "21 -" "22 -" "23 -" "24 -" "25 -" "26 -" "27 -" "28 -"  "29 -" "45 FB WLAN SL(WDS)"

         do
                  ping -c 1 192.168.178.$a |grep "bytes from ">/dev/null && echo 192.168.178.$a &
         done
         sleep 1
         echo ------------------------------------------------
         sleep 9
    done

    ENDCHECK
    chmod +x /var/tmp/checkonline.sh

</div>

Nachladen vom Webserver
-----------------------

Beim Booten werden alle gewünschten Dateinen aus dem Internet oder von
einem Webserver im Intranet auf die Box geladen.

Nachladen vom USB-Stick
-----------------------

Beim Booten werden alle gewünschten Dateinen direkt vom USB Stick bzw.
via FTP vom internen FTP Server auf die Box geladen.

WebDAV Share mounten
--------------------

Für <a href="../../../WikiStart.html" class="wiki">Freetz</a> gibt es
das Paket
<a href="../../../packages/davfs2.html" class="wiki">WebDAV</a>, über
das man einen WebDAV-Share direkt mounten kann. Als Konsequenz werden
alle Remote-Dateien so behandelt, als wären sie lokal vorhanden, und
zwar ohne gesondertes Nachladen.

NFS-Share mounten
-----------------

Mit dem <a href="../../../packages/nfs.html" class="wiki">NFS Paket</a>
lässt sich gleiches erreichen wie mit WebDAV (s.o.), nur etwas stabiler
![:)](../../../../chrome/wikiextras-icons-16/smiley.png)

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](integrate_own_files%3Faction=diff&version=17.html "Version 17 von hippie2000")
<a href="/timeline?from=2015-01-04T17%3A46%3A43Z&amp;precision=second" class="timeline" title="Siehe Journal am 04.01.2015 17:46:43">vor 3 Jahren</a>]{}
[Zuletzt geändert am 04.01.2015 17:46:43]

</div>

</div>

-   Tags
-   [howtos](/tags/howtos)

</div>
