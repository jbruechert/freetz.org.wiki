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

**Diese Beschreibung ist höchstwahrscheinlich nicht das Gesuchte,
Verwendung auf eigene Gefahr!\
<a href="developer_information/package_development_start.html" class="wiki">Hier gibt es eine Beschreibung zur Erstellung eines Pakets für ein fertiges Programm</a>**

Wie baue ich ein eigenes Paket für Freetz?
==========================================

Anmerkung: Dieser Beitrag Beitrag vermischt zwei verschiedenen
Fragestellungen:

-   Wie schreibe ich mein erstes Programm?
-   Wie integriere ich ein vorhandenes Programm als Package in Freetz?

Die zweite Frage wird schon an anderer Stelle behandelt. Wenn Interesse
an der ersten Frage besteht, sollte man das entsprechend aufteilen.
Normalerweise werden eher fertige Programme in Freetz integriert und
nicht welche, die komplett neu geschrieben werden. Als Grundlage für ein
komplexeres Programm ist möglicherweise
<a href="http://ftp.gnu.org/gnu/hello/hello-2.3.tar.gz" class="ext-link"><span class="icon">​</span>GNU Hello</a>
besser geeignet, da hier auch mit automake eine cofigure-Datei erstellt
wird. (ralf)

Da dies mein erster Wiki-Eintrag ist, möchte ich Euch um Nachsicht
bitten, wenn nicht gleich alles so aussieht wie es sein sollte.

Um für Freetz ein Paket selbst zu erstellen, musste ich erst einmal ein
geeignetes "Projekt" finden, für das es auch Sourcecode gibt, der sich
für die Fritzbox überhaupt kompilieren lässt.

Bei der Suche stieß ich auf den
<a href="http://www.nocrew.org/software/httptunnel.html" class="ext-link"><span class="icon">​</span>HTTP Tunnel Server</a>.
Mit *httptunnel* kann man TCP-Verbindungen über das http-Protokoll
tunneln und damit von überall sogar durch sehr restriktive Proxies
Zugriff zu seiner Fritzbox bekommen. Näheres dazu ist
<a href="http://linuxwiki.de/HttpTunnel" class="ext-link"><span class="icon">​</span>hier</a>
nachzulesen.

Die Evolution meiner Erfahrungen, bereichert um zahlreiche hilfreiche
Tipps und Hinweise der Linux-Gurus und Entwickler hier im Forum könnt
Ihr in
<a href="http://www.ip-phone-forum.de/showthread.php?t=167980" class="ext-link"><span class="icon">​</span>diesem Thread</a>
nachlesen, wo auch der richtige Platz für weitere Fragen und Diskussion
ist.

Folgende Umgebung habe ich zum Bau des Pakets verwendet:

-   Fritzbox 7170 mit Freetz-1.0
-   StinkyLinux 1.06 in einer VM auf einem Macbook

Es gibt aber auch noch andere Umgebungen, um FW bzw. Freetz-Pakete zu
bauen, welche <a href="../common/install.html" class="wiki">hier</a>
nachzulesen sind.

In den <a href="../../howtos.html" class="wiki">HowTos</a> gibt es
einige wichtige Informationen darüber, was man mit *Make*-Targets wie
<a href="../common/install/menuconfig.html" class="wiki">menuconfig</a>,
*toolchain*, *precompiled*, *recover* usw. erreichen kann beim Bau einer
<a href="../../../freetz.html" class="wiki">Freetz</a>-Firmware. Die
Infos dort sind durchaus lesenswert, wenn man besser verstehen will, was
genau beim Bau einer FW bzw. eines neuen Pakets für Freetz abläuft,
wenngleich ich diese Infos auch erst hinterher gelesen habe (mea culpa).

Eine sehr gute Anleitung ist
<a href="developer_information/package_development_start.html" class="wiki">hier</a>
zu finden.

Es gibt ein kleines [Demo Package (demopackagea)]. Weiteres dazu hier:

<a href="../../../packages/DemoPackageA.html" class="wiki">DemoPackageA</a>
Ein Demo-Package "Hello World" —-
<a href="http://www.ip-phone-forum.de/showthread.php?t=177052" class="ext-link"><span class="icon">​</span>Forum-Beitrag incl. Download</a>

[Kurz-Anleitung um ein bestehendes Package anzupassen]

-   Annahme es ist ein Build-System vorhanden. Dies kann das oben
    genannte StinkyLinux, in dem Freetz ausgecheckt wurde, sein. Alle
    hier genannten Verzeichnisse sind im Freetz-Ordner, dieser wird im
    folgenden Kurz-Anleitung mit "/" Symbolisiert.
-   Es gibt ein kompaktes Package mit dem Namen: "Empty". Hierbei
    handelt es sich um ein konkretes Package, das man als Vorlage nutzen
    kann. Dies einfach mal ansehen. ("freetz.ordner"/make/empty/\* ).
-   Einen kurzen prägnanten Namen für das eigene Package ausdenken.
-   In dem Verzeichnis "make" einen Ordner erstellen. Dieser Ordner
    sollte so heißen wie das Package, dieser wird im folgenden
    Package-Ordner genannt.
-   Von dem "Empty-Package" die Datei "empty.mk" in den Package-Ordner
    übernehmen (und natürlich umbenennen. Der Name dieser Datei bestimmt
    den Namen des Packages).
-   Die Datei "package.mk" muss auch Inhaltlich angepasst werden. (In
    der Datei sollte kein "empty" (CASE-LESS) mehr stehen). Die Version
    sollte man auf "0.0.01" ändern. Der SITE-Eintrag ist nicht relevant,
    solange sich die Datei im Verzeichnis /dl befindet. Wenn man später
    die Datei zum
    <a href="../../../Download.html" class="wiki">Download</a> anbietet,
    muß hier der entsprechende Wert eingetragen werden.
-   Die Dateien "Config.in" und "Makefile.in" anpassen, aber nicht
    umbenennen.
-   Damit das Package über "make menuconfig" gefunden werden kann muss
    in der Datei /make/Config.in das eigene Package eingetragen werden
    (Wie z.B. das Package empty eingetragen ist). Für ein neues Package
    ist erstmal der Bereich "Testing" angemessen.
-   make menuconfig aufrufen und das Package auswählen.
-   Jetzt kennt Freetz das Package, es muss aber noch erstellt werden.
    Dieses Mini-Package besteht aus zwei Dateien (pluginName.c und
    Makefile)
-   Erstelle einen Ordner (egal wo wird gleich wieder gelöscht) der Name
    des Orders muss "pluginName-Version" lauten. (Version=0.0.01)
-   Erstelle in diesem Ordner die Datei "pluginName.c" mit dem Inhalt:
    <div class="code">

        /*  "plugin_name".c Version:0.0.01  */
        #include <stdio.h>

        main(){
         printf("Hello World \n");
        }

    </div>

-   Erstelle in diesem Ordner die Date Makefile mit dem Inhalt:

    ``` {.wiki}
    BINARY=plugin_name
    OBJS=plugin_name.o

    all: $(BINARY)

    $(BINARY): $(OBJS)

    clean:
        $(RM) $(BINARY) $(OBJS)
    ```

-   wechsle eine Verzeichnisebende runter
-   erstelle ein tgz Archiv (der Ordner kann danach gelöscht werden)(tar
    cfz plugin-0.0.01.tgz plugin-0.0.01)
-   kopiere das tgz Archiv in das Verzeichnis /dl
-   Jetzt kann das Package mittels make Packagename-precompiled das
    erste Mal erzeugt werden (aus: "/")

to be continued…

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](package_creation%3Faction=diff&version=22.html "Version 22 von badmaxx: schreibfehler behoben")
<a href="/timeline?from=2012-08-30T19%3A19%3A58Z&amp;precision=second" class="timeline" title="Siehe Journal am 30.08.2012 19:19:58">vor 6 Jahren</a>]{}
[Zuletzt geändert am 30.08.2012 19:19:58]

</div>

</div>

</div>
