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

Flash Partitionierung
=====================

Im Flash der Fritzbox befinden sich bei jedem Modell folgende
funktionale Einheiten:

-   Bootloader: <a href="adam2.html" class="wiki">ADAM2</a> / EVA (+
    Werkseinstellungen)
-   Kernel: Linux 2.4.17\_mvl21-malta-mips\_fp\_le, 2.6.13.1-ar7/ohio
    oder höher *(gzip oder lzma komprimiert)*
-   Dateisystem:
    <a href="http://de.wikipedia.org/wiki/Squashfs" class="ext-link"><span class="icon">​</span>SquashFS</a>
    *(gzip oder lzma)* oder
    <a href="http://de.wikipedia.org/wiki/YAFFS2" class="ext-link"><span class="icon">​</span>YAFFS2</a>
-   Konfigurations-Dateien + Environment: TFFS

Bei der Flash Einteilung der Fritzboxen entstanden über die Jahre einige
"Geschmacksrichtungen". Das Grundkonzept entspringt TI und deren ADAM2
Bootloader, der die Partitionstabellen verwaltet. Unabhängig von der
Reihenfolge im Speicher wurde festgelegt dass `mtd0` das root
Dateisystem enthalten soll, `mtd1` das Kernel, `mtd2` ADAM2 selbst und
`mtd3` die Konfiguration. Letztere muss häufig geschrieben werden und
trotzdem fehlerfrei sein und nutzt dabei das Flash ab. Um dies sicherer
zu gestalten entwickelte AVM das TFFS, das durch doppelte "Pufferung"
zwei gleich grosse Partitionen `mtd3` und `mtd4` benötigt.

ADAM2 bzw später AVM's funktionsgleicher Ersatz EVA wird ab Werk
installiert und wurde nur in eher seltenen Sonderfällen aktualisiert.
Ein Firmware Update aktualisiert dagegen immer Kernel und root
Dateisystem, beim ursprünglichen Konzept mit den enthaltenen Dateien
`filesystem.image` für `mtd0` und `kernel.image` für `mtd1`.

Uber die Jahre stellte sich heraus dass der Platzbedarf für Kernel und
Dateisystem kaum dauerhaft vorhersagbar ist und dass die Partitionierung
gar eine Hürde wurde da beide Komponenten verschieden stark wuchsen. Es
entstanden einige trickreiche Abwandelungen die diese Barriere
aushebelten. Ab Kernel 2.6 verzichtete man dann ganz auf die Trennung um
die Problematik zu umgehen. Bei neuen Modellen mit im Vergleich fast
unbegrenztem NAND-Flash führte man die Trennung wieder ein.

**Achtung:** Alle in diesem Artikel genannten mtd Nummern beziehen sich
auf die im Environment gespeicherten Partitionstabellen. Die Nummern der
im Linux erreichbaren mtd Devices werden vom Kernel vergeben und weichen
oft von den ADAM2/EVA Numerierung ab!

Um aus dem Linux heraus auf das Environment zugreifen zu können gibt es
die ADAM2 API, die je nach Kernel Version an verschiedenen Stellen in
/proc erreichbar ist.

Um die Environment mtd Tabelle unter Kernel 2.4 zu lesen kann

``` {.wiki}
cat /proc/sys/dev/adam2/environment | grep mtd
```

abgerufen werden. Ab Kernel 2.6 muss es so aussehen:

``` {.wiki}
cat /proc/sys/urlader/environment | grep mtd
```

Die Liste aller Linux mtd Devices erhält man mit:

``` {.wiki}
cat /proc/mtd
```

Da die Linux Partitionen von den MTD Treibern im Kernel ermittelt werden
weichen Nummerierung und Größen teilweise erheblich von der
Partitionierung im Environment ab.

Im Folgenden werden alle verwendeten Partitionsschemata einzeln
beleuchtet.

Hidden SquashFS
---------------

[[[![Flash
Legende](/screenshots/55?width=160&format=raw&height=101)](/screenshots/55?format=raw "Flash Legende")[Flash
Legende]]] Folgende Firmware verwendet Hidden SquashFS im NOR-Flash mit
Kernel 2.4:

-   2 MB Flash
    -   Fritzbox SL (03.48 bis 03.73)
    -   Fritzbox 2030 (03.73 bis 03.80)
-   4 MB Flash
    -   Eumex 300 IP (alte)
    -   Fritzbox (03.29 bis 4.02, auch int)
    -   Fritzbox SL WLAN (03.65 bis 04.15)
    -   Fritzbox WLAN 3030 (03.65 bis 04.15)
    -   Fritzbox WLAN 3050 (03.63 bis 04.07)
    -   Fritzbox Fon (03.37 bis 04.27, auch int)
    -   Fritzbox Fon 5050 (03.69 bis 04.26)
    -   Fritzbox Fon ATA (03.64 bis 04.28-Beta, auch int)
    -   Fritzbox Fon WLAN (03.42 bis 04.27, auch int)
    -   Fritzbox Fon WLAN 7050 (03.58 bis 4.01)

Das Hidden SquashFS beginnt direkt hinter dem Kernel (256 Byte Padding)
und enthält vor allem Treiber. Es wird während des Bootvorgangs im
Startskript `rc.S` gemounted. Der Kernel und das Hidden SquashFS
befinden sich in `kernel.image`, das root Dateisystem in
`filesystem.image`. Diese Technik wurde verwendet um proprietäre
Binär-Module von TI vom root Dateisystem zu separieren. Das Hidden
SquashFS enthält Dateien wie `avalanche_cpmac.o`, `avalanche_usb.o`,
`tiatm.o` ohne jegliche Unterverzeichnisse und wird nach
`/lib/modules/2.4.17_mvl21-malta-mips_fp_le/kernel/hidden` gemountet.

[[[![Flash Hidden
Squashfs](/screenshots/56?width=803&format=raw&height=145)](/screenshots/56?format=raw "Flash Hidden Squashfs")[Flash
Hidden Squashfs]]]

Contiguous SquashFS
-------------------

[[[![Flash
Legende](/screenshots/55?width=160&format=raw&height=101)](/screenshots/55?format=raw "Flash Legende")[Flash
Legende]]] Folgende Firmware verwendet Contiguous SquashFS im NOR-Flash
mit Kernel 2.4:

-   2 MB Flash
    -   Fritzbox SL (03.92 bis 03.94)
    -   Fritzbox 2030 (03.92 bis 03.93)
-   4 MB Flash
    -   Fritzbox Fon WLAN 7050 (04.03-Beta bis 04.26, auch int)

Beim Contiguous SquashFS fängt das root Dateisystem direkt nach dem
Kernel an (256 Byte Padding). Da das root Dateisystem nun über `mtd0`
und `mtd1` verteilt liegt, muss es im Firmware Update auch
dementsprechend auf die Dateien `kernel.image` (Kernel + Anfang des root
Dateisystems) und `filesystem.image` (Rest des root Dateisystems)
aufgeteilt werden. Diese Technik wurde verwendet um ohne
Umpartitionierung Platz für das wachsende root Dateisystem aus der
Kernel Partition zu borgen.

[[[![Flash
Contiguous](/screenshots/57?width=809&format=raw&height=150)](/screenshots/57?format=raw "Flash Contiguous")[Flash
Contiguous]]]

Hidden Root
-----------

[[[![Flash
Legende](/screenshots/55?width=160&format=raw&height=101)](/screenshots/55?format=raw "Flash Legende")[Flash
Legende]]] Folgende Firmware verwendet Hidden Root im NOR- oder
Serial-Flash mit Kernel 2.6:

-   alle Firmware ab Kernel 2.6.13.1 die kein NAND Root nutzt

Bei Hidden Root befindet sich das root Dateisystem — ähnlich wie bei
<a href="flash#ContiguousSquashFS" class="wiki">Contiguous SquashFS</a>
— direkt hinter dem Kernel (256 Byte Padding). Diese Boxen kann man
daran erkennen, dass die Start- und End-Adresse von `mtd0` in der mtd
Tabelle gleich 0 und die Datei `filesystem.image` im Firmware Update
leer ist. `kernel.image` enthält sowohl den Kernel als auch das root
Dateisystem. Diese Technik wurde verwendet um ohne Behinderung durch
Partitionsgrenzen den vorhandenen Platz dynamisch zwischen Kernel und
root Dateisystem aufzuteilen.

[[[![Flash Hidden
Root](/screenshots/58?width=806&format=raw&height=136)](/screenshots/58?format=raw "Flash Hidden Root")[Flash
Hidden Root]]]

NAND Root
---------

[[[![Flash
Legende](/screenshots/55?width=160&format=raw&height=101)](/screenshots/55?format=raw "Flash Legende")[Flash
Legende]]] Folgende Modelle verwenden NAND Root mit Kernel 2.6:

-   Fritzbox 3272
-   Fritzbox 3370
-   Fritzbox 3390
-   Fritzbox 6840 LTE
-   Fritzbox 7272
-   Fritzbox 7362 SL
-   Fritzbox 7490

Alle bisher genannten Partitionsschemata basieren auf parallelem oder
seriellem NOR-Flash mit vorhersagbarem Speicherplatz.
<a href="https://de.wikipedia.org/wiki/NAND-Flash" class="ext-link"><span class="icon">​</span>NAND-Flash</a>
kann dagegen bereits ab Werk Fehler aufweisen und daher nur mit
Fehlererkennungsmechanismen zuverlässig genutzt werden. Dies erfordert
spezielle Controller oder Dateisysteme die Listen defekter Blöcke
verwalten. Der Speicherplatz ist also nicht mehr zwingend durchgehend
nutzbar und kann nicht mehr ohne Intelligenz geschrieben werden ohne die
Liste defekter Blöcke zu zerstören (was sehr dumm wäre).

Bei Modellen die NAND nur als Datenspeicher für den NAS nutzen (z.B. die
7390) ist das kein Problem. Dieser Speicher wird nur intelligent aus
Linux heraus angesprochen und enthält normalerweise keine Systemteile.
Alle Partitionen die über den Bootloader recovered werden liegen im
NOR-Flash.

Modelle bei denen auch das System im NAND-Flash liegt haben nur noch ein
kleines serielles NOR-Flash für den Bootloader `mtd2` und zwei TFFS
Partitionen `mtd3` und `mtd4`. Alle weiteren Partitionen befinden sich
im NAND-Flash. Da es bei NAND keinen Platzmangel gibt wurden je 2
Partitionen für Kernel und Dateisystem vorhesehen. Dies hat den Vorteil
aus dem kaufenden System heraus aktualisieren zu können (hot flashable).
Dabei werden die beiden jeweils nicht in Betrieb befindlichen
Partitionen geschrieben, als aktiv markiert, und das System
neugestartet. Beim nächsten Update wechselt der Vorgang wieder die
aktiven Partitionen. Das Kernel befindet sich auf `mtd1`, das
Dateisystem wieder getrennt auf `mtd0`. Welche beiden Partitionen damit
gemeint sind definiert die EVA Variable `linux_fs_start`.

[[[![](/screenshots/277?width=950&format=raw&height=184)](/screenshots/277?format=raw)[]]]

Um unabhängig vom verwendeten Dateisystem die Vorteile des effizient
komprimierbaren SquashFS weiter nutzen zu können entschied sich AVM für
ein interessantes Konzept. Auf die Filesystem-Partition wird ein
minimales Wrapper-System installiert, das nur aus 190 inodes und dem
eigentlichen System `filesystem_core.squashfs` besteht. Letzteres wird
als Loop-Device als / gemountet. Dies benötigt natürlich mehr
RAM-Speicher, hat aber zusätzlich den Vorteil schneller zu sein und das
NAND-Flash erheblich weniger zu beanspruchen.

Die beiden (sehr spartanischen) TFFS Partitionen im NOR-Flash dienen nur
der Werkseinrichtung, EVA und der Recovery. Im Betrieb wird eine neue
Config-Partition im NAND-Flash verwendet, die YAFFS2 zur Speicherung der
Konfiguration nutzt.

Diese "NAND Root" Modelle erforderten auch einen komplett überdachten
Mechanismus zur Aktualisierung und zur Recovery.

WIP

Dateisystem
-----------

Grundsätzlich enthält jedes FRITZ!OS basierte Firmware-Image mindestens
ein
<a href="http://de.wikipedia.org/wiki/Squashfs" class="ext-link"><span class="icon">​</span>SquashFS</a>
Dateisystem. Dieses ist nahezu immer lzma oder gzip komprimiert, selten
auch unkomprimiert. Modelle mit Hidden SquashFS enthalten 2 Dateisysteme
nebeneinander in der Firmware, bei Modellen mit NAND Root sind es 2
ineinander verschachtelte Dateisysteme.

Ein SquashFS Image enthält einen immer unkomprimierten Superblock, der
mit der Signatur `sqsh` für Big Endian oder `hsqs` für Little Endian
anfängt. Diese Unterscheidung ist sehr wichtig, da alle weiteren Daten
den jeweiligen Endian nutzen. Der Superblock kann mit jeder Variante mit
`unsquashfs -s` gelesen werden. Leider gibt es viele Varianten von
SquashFS, keinen globalen Standard und kein Werkzeug das für alle
Varianten funktioniert. Auf der FRITZBox 3 SquashFS Generationen
verwendet, Version 1 bis 3. Diese Versionsnummer wird im Superblock als
`versionmajor` gespeichert. `versionminor` dient als Ersatz für das
vergessene Feld zur Angabe der Kompressionsart. 0 und 1 bedeutet gzip
Kompression die jedes Standard `unsquashfs` unterstützt - 76 ist bei der
FRITZBox der häufigste Wert, der lzma Kompression symbolisiert. Da dies
kein Standard ist baut Freetz `tools/unsquashfs3-lzma`. Um es nicht mit
einer reinen Versionsnummer zu verwechseln hat sich sie Schreibweise mit
':' zur Trennumg von major/minor eingebürgert - z.B. `3:76`.

Bei der Analyse von 1800 verschiedenen unmodifizierten Firmware-, Labor-
und Recovery-Images ergab sich folgende Verteilung:

-   1:0 - SquashFS 1, gzip komprimiert - ca. 0,1%
-   2:0 - SquashFS 2, gzip komprimiert - ca. 0,5%
-   2:1 - SquashFS 2, gzip komprimiert - ca. 8%
-   2:76 - SquashFS 2, lzma komprimiert - ca. 23%
-   3:0 - SquashFS 3, gzip komprimiert - ca. 12,2%
-   3:76 - SquashFS 3, lzma komprimiert - ca. 56,5%

Die als 3:0 genannten Images sind die `filesystem.image` und die darin
enthaltenen `filesystem_core.squashfs` der NAND-Root Modelle, die beide
gzip komprimiert sind. Es gibt auch neuere SquashFS 4 Varianten die auch
`xz` Kompression unterstützen. Auf der FRITZBox kamen diese jedoch
bisher nicht zum Einsatz.

Auch Recoveries enthalten das SquashFS in binärer Form, in der `.data`
Sektion die leicht mit 7zip isolierbar ist. Darin kann man nach den
beiden Signaturen suchen und Fehlfunde mit nicht plausiblen major/minor
Werten ausmaskieren. Die Grösse des SquashFS steht normalerweise im
Superblock als `bytesused`, der Wert kann jedoch auch 0 sein. Dies ist
nicht wirklich ein Problem, da ein SquashFS nicht durch überflüssige
Daten am Ende gestört wird.

Es gibt einen (ca 5%) Anteil (leider auch 3 neuerer) Recoveries die eine
Extraktion nicht ermöglichen. So wurden runlength encoded Firmwareteile
entdeckt die auf überoptimierende Compiler hindeuten. In einigen älteren
Recoveries mit Contiguous SquashFS befindet sich die SquashFS Signatur
am Ende des `.data` Segments, das beschnittene SquashFS befindet sich
also nicht automatisch auffindbar vor dem Kernel. In beiden Fällen ist
das extrahierte Datenmaterial dann unbrauchbar.

Recoveries mit Contiguous SquashFS (bisher sind 10 bekannt) lassen sich
mit Kenntnis von Position und Länge des größeren SquashFS-Teils
extrahieren, runlength encoded Recoveries nur mit `bsdiff` generierten
Binärpatches des extrahierten Datenmaterials. Letztere sind recht klein
(1,5-3,5KB), lassen sich aber nur erstellen wenn eine Firmware oder ein
Partitionsdump der selben Version existiert. Dumps sehr alter Versionen
sind nur schwer erstellbar, da sie zum Einspielen meist einen älteren
Bootloader benötigen.

Kernel
------

Das FRITZ!OS Kernel ist immer komprimiert. Hierbei kommen 3 Techniken
zum Einsatz, die vom installierten Bootloader abhängen.

Alle Kernels die auf ADAM2 lauffähig sind fangen mit der Hexfolge
`42 FA ED FE` an (0xFEEDFA42), die ADAM2 Signatur für MIPS-LE. Da ADAM2
noch keine eingebaute Unterstützung für komprimierte Kernels hatte
enthalten diese einen `zimage` Dekompressor
(<a href="http://gpl.back2roots.org/source/fritzbox/ALL_4.06/GPL-release_kernel/linux/arch/mips/mips-boards/ti_avalanche/inflater/" class="ext-link"><span class="icon">​</span>TI Avalanche Inflater</a>,
8,5-12,5 KB) vor dem eigentlichen gzip komprimierten Kernel. Man erkennt
diesen auch am String `zimage` innerhalb der ersten 13 KB des Kernels.
Der Anfang der Kerneldaten ist durch die gzip Signatur `1F 8B 08`
auffindbar. ADAM2-Kernels sind auch auf EVA lauffähig.

Alle Kernels die EVA benötigen fangen mit der Hexfolge `81 12 ED FE` an,
unabhängig vom Endian. Eine zweite Signatur ab Offset 12 (0x0C)
signalisiert die Art der Kompression der folgenden Kerneldaten. Die
Hexfolge `01 02 5A 07` bedeutet `lzma`, die Folge `10 20 5A 70` bedeutet
`zlib` Kompression, auch hier unabhängig vom Endian.

Bei der Analyse von 1800 verschiedenen unmodifizierten Firmware-, Labor-
und Recovery-Images ergab sich folgende Verteilung:

-   zimage - gzip komprimiertes Kernel 2.4 für ADAM2 oder EVA - ca.
    10,2%
-   zlib - roher zlib Stream mit Kernel 2.6 für EVA - ca. 0,1%
-   lzma - lzma Stream mit Kernel 2.4 oder 2.6 für EVA - ca. 89,5%

EVA wurde also bereits unter Kernel 2.4 eingeführt. Von allen
untersuchten Kernel 2.4 Proben waren etwa 75% zimage komprimiert, der
Rest benötigt bereits EVA wegen lzma. Alle Kernel 2.6 Firmware benötigt
EVA.

Mit den beiden Signaturen lassen sich ADAM2- und EVA-Kernels in
Recoveries finden. Durch Prüfen der 3 Kompressions-Signaturen können
Fehlfunde ausmaskiert werden. Wie beim SquashFS funktioniert dies bei
runlength encoded Recoveries (bisher sind 11 bekannt) nur mit `bsdiff`
generierten Binärpatches des extrahierten Datenmaterials. Interessant
ist, dass die Patches für das Kernel 3x grösser sind als die Patches für
das sehr viel umfangreichere SquashFS. Hier besteht offensichtlich noch
Forschungsbedarf.

Weblinks
--------

-   <a href="http://gpl.back2roots.org/source/fritzbox/ALL_4.06/GPL-release_kernel/linux/drivers/mtd/maps/avalanche-flash.c" class="ext-link"><span class="icon">​</span>Avalanche MTD Treiber, Kernel 2.4</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](flash%3Faction=diff&version=37.html "Version 37 von hippie2000: Fortsetzung NAND Root")
<a href="/timeline?from=2014-01-10T15%3A57%3A49Z&amp;precision=second" class="timeline" title="Siehe Journal am 10.01.2014 15:57:49">vor 4 Jahren</a>]{}
[Zuletzt geändert am 10.01.2014 15:57:49]

</div>

</div>

</div>
