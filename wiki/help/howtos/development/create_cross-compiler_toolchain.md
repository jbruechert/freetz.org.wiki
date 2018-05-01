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

Cross-Compiler / Toolchain erstellen
====================================

Das Erstellen eines Cross-Compilers ist mit Freetz denkbar einfach:

1.  `make menuconfig` Hier unter *Advanced options → Compiler options*
    die Optionen für den Cross-Compiler wählen. Soll der Compiler
    Programme für eine mit Freetz erzeugte Firmware kompilieren, so ist
    in der Regel nichts zu ändern. Soll der Compiler hingegen für eine
    originale Firmware kompilieren können, so solltest du bei "uClibc
    config" die entsprechende Konfiguration auswählen.\
    ![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png)
    **ACHTUNG:** Im zweiten Fall sollte diese entpackte Instanz von
    Freetz nicht mehr zum Erstellen von Images verwendet werden, sondern
    nur noch der Cross-Compiler selbst.
2.  Benötigt wird
    <a href="http://de.wikipedia.org/wiki/GNU_Compiler_Collection" class="ext-link"><span class="icon">​</span>gcc</a>,
    <a href="http://de.wikipedia.org/wiki/GNU_Binutils" class="ext-link"><span class="icon">​</span>binutils</a>,
    <a href="http://de.wikipedia.org/wiki/Make" class="ext-link"><span class="icon">​</span>make</a>,
    <a href="http://en.wikipedia.org/wiki/GNU_bison" class="ext-link"><span class="icon">​</span>bison</a>,
    <a href="http://en.wikipedia.org/wiki/Flex_lexical_analyser" class="ext-link"><span class="icon">​</span>flex</a>
    und
    <a href="http://de.wikipedia.org/wiki/Texinfo" class="ext-link"><span class="icon">​</span>texinfo</a>:
    `make toolchain`\
    Eine ganze Weile und ca 2 GB später wurden zwei Cross-Compiler
    erstellt:
    -   `./toolchain/kernel/bin/*-unknown-linux-gnu-gcc` :
        Cross-Compiler für die Kernel Sourcen
    -   `./toolchain/target/bin/*-linux-uclibc-gcc` : Cross-Compiler für
        Userspace Programme
3.  `make libs` Erstellt alle im menuconfig ausgewählten Libraries und
    installiert deren Header.

Eigene Download-Toolchain erstellen
===================================

Aus und seit
<a href="/changeset/9983" class="changeset" title="menuconfig:
 * add support for override options for download toolchains
 * ...">r9983</a>:

From now on one can build his own toolchains and use them as download
toolchains by overriding the corresponding options under "Override
options/Override precompiled toolchain options":

1.  activate "Toolchain options/Build own toolchains"
2.  set toolchain related options to the desired ones under "Toolchain
    options"
3.  (optional) make your own modifications under
    \$(freetz\_root)/toolchain
4.  call "make KTV=freetz-\${MY\_VERSION}-\${MY\_SUFFIX}
    TTV=freetz-\${MY\_VERSION}-\${MY\_SUFFIX} toolchain"
5.  wait the build to complete
6.  (optional) upload created download toolchain files to some site

The toolchains created in steps above can then be reused:

7.  activate "Toolchain options/Download and use precompiled toolchains"
8.  activate "Override options/Override precompiled toolchain options"
9.  set version/suffix/md5/download-site values to the values used in
    the steps above
10. adjust gcc/uClibc versions under "Toolchain options", set them to
    the same values as in step 2

Target/Native-Compiler-Toolchain erstellen
==========================================

Some times it is easier to use a native development tools and compiler
on the FritzBox directly by calling ./configure and build dependent
libraries, test the according binaries directly on the box and find out
configure options for packages which do not work for cross-compiling.
Compiling can already be done for an 7270 box, performance-wise.

### There are some general pre-requisite to meet:

-   connect an external USB-drive with an additional swap and ext3
    partition
-   add a directory/mountpoint /usr/local , easy creatable with the
    addon package to point to your writeable USB drive achievable with a
    mount command which is executed with the autorun.sh script using the
    Freetzmount mechanism, e.g.\
    `mount -o /var/InternerSpecher/uStor03/local /usr/local`

### Now you have only to create the according target compiler and libraries

-   select Level of user (Expert), select Toolchain options → Build
    binutils and gcc for target and select needed libraries in Shared
    libraries
-   select Busybox applets → developer tools and the make binaries
-   build freetz image and copy some necessary libs to the addon package
    and re-build the image\
    `cp -R toolchain/target/target-utils/lib addon/own-files-0.1/root`
-   now you have only to archive the cross compiled native binaries and
    unpack this binaries on your box to /usr/local and to correct some
    links:\
    `tar -cf ~/compiler.tar -C toolchain/target/target-utils/usr .`\
    `tar -cf ~/libsincs.tar -C toolchain/target/ bin lib include share`\
    `rm /usr/local/lib/libc.so /usr/local/lib/libpthread.so && (cd /usr/local/lib; ln -s /lib/libc.so.0 libc.so; ln -s /lib/libpthread.so.0 libpthread.so)`

This is already enough for writing and testing hello world programs.

### Using the linux configure mechanism on the box needs some further things to do

-   adapting the paths in pkgconfig files (\*.pc), config files and
    library linker files (\*.la)\
    `for i in /usr/local/lib/pkgconfig/*.pc; do sed 's~/home.*uclibc/usr~/usr/local~' $i > $i.tmp; mv $i.tmp $i; done`\
    `for i in /usr/local/bin/*-config; do sed 's~/home.*uclibc/usr~/usr/local~' $i > $i.tmp; mv $i.tmp $i; chmod a+x $i; done`\
    `for i in /usr/local/lib/*.la; do sed 's~/home.*uclibc/usr~/usr/local~' $i > $i.tmp; mv $i.tmp $i; done`
-   the tools m4, autoconf, automake, bison and flex have to be
    downloaded and installed, whereas the sources should be unpacked to
    /usr/local/src\
    `./configure --prefix=/usr/local --disable-nls && make install`

There you are, now configuring and making perl or other complex linux
packages from source should be fine.

Using the dev-tools package to install compiler and tools
---------------------------------------------------------

-   add dev-tools patch from
    <a href="/ticket/2722" class="closed ticket" title="enhancement: NATIVE COMPILER: add target compiler and target tools as m4, automake, ... (closed: wontfix)">#2722</a>
    and toolchain.patch from
    <a href="/ticket/2650" class="new ticket" title="defect: FREETZ_PACKAGE_PYTHON_MOD_CTYPES: can not load shared libs (new)">#2650</a>
    using similar commands as:\
    `for f in $(svn --dry-run patch dev-tools_v4.patch  | grep target | tr -d "'" | cut -d' ' -f4); do mkdir -p $(dirname $f); touch $f; svn add $(dirname $f) 2> /dev/null; rm $f; done`\
    `svn patch dev-tools_v4.patch`\
    `svn patch toolchain.patch`
-   use your <a href="../../../Download.html" class="wiki">Download</a>
    toolchain and select Dev-Tools package and choose Amount of tools →
    compiler (fully functional ..), select External processing →
    Dev-Tools
-   create image and external file, the external file can be uploaded
    via the Freetz web interface\
    (only if the external file becomes too big, you have to split it
    into several files package-wise with acccording option or you have
    to copy it manually to your box and to untar into the external
    directory\
    `tar -xf *.external -C /usr/local`
-   before building you have to set the environment by sourcing the
    compiler settings /usr/local/bin/CFLAGS.sh\
    `. /usr/local/bin/CFLAGS.sh`

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](create_cross-compiler_toolchain%3Faction=diff&version=10.html "Version 10 von dirkh")
<a href="/timeline?from=2015-04-12T00%3A16%3A32Z&amp;precision=second" class="timeline" title="Siehe Journal am 12.04.2015 00:16:32">vor 3 Jahren</a>]{}
[Zuletzt geändert am 12.04.2015 00:16:32]

</div>

</div>

-   Tags
-   [howtos](/tags/howtos)

</div>
