<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Developer Information
=====================

Most of the information for developers is still only available in the
<a href="http://wiki.ip-phone-forum.de/software:ds-mod:start" class="ext-link"><span class="icon">​</span>IPPF wiki</a>,
but it is partly outdated and quite disarranged. This shall be a
starting point for writing current developer information regarding
freetz.

<div class="wiki-toc-inline">

#### Table of Contents

1.  [Package
    Development](developer_information/package_development#PackageDevelopment)
    1.  [Persistent Package
        Settings](developer_information/package_development#PersistentPackageSettings)
2.  [Package Developing - Advanced
    Topics](developer_information/package_development_advanced#PackageDeveloping-AdvancedTopics)
    1.  [Adding conditional
        patches](developer_information/package_development_advanced#Addingconditionalpatches)
    2.  [Adding multi-binary
        packages](developer_information/package_development_advanced#Addingmulti-binarypackages)
3.  [Paketverwaltung für
    Freetz](developer_information/package_development_dynamic#PaketverwaltungfürFreetz)
    1.  [Erweiterung des
        Dateisystems](developer_information/package_development_dynamic#ErweiterungdesDateisystems)
    2.  [Paketverwaltung](developer_information/package_development_dynamic#Paketverwaltung)
    3.  [Links](developer_information/package_development_dynamic#Links)
    4.  [Kommentare](developer_information/package_development_dynamic#Kommentare)
4.  [First steps - How to start your first freetz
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
6.  [Example 2:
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
7.  [Example 3:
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
8.  1.  [Web-interface
        HTTPTunnel](developer_information/package_development_start/webinterface_example_1#Web-interfaceHTTPTunnel)

9.  [Trac Hooks](developer_information/post_commit_hook#TracHooks)
    1.  [trac-post-commit-hook](developer_information/post_commit_hook#trac-post-commit-hook)
    2.  [trac-post-revprop-change-hook](developer_information/post_commit_hook#trac-post-revprop-change-hook)
10. [Shell Coding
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
11. [libmodcgi.sh](developer_information/webif/libmodcgi#libmodcgi.sh)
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

</div>

-   <a href="../../wikiedit.html" class="wiki">Writing Wiki Articles</a>

<!-- -->

-   [Interner Entwicklerbereich]: Nur für Entwickler: Interner Bereich
    zur Abstimmung.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](developer_information%3Faction=diff&version=17.html "Version 17 von McNetic: Link auf Entwicklerbereich wieder eingefügt")
<a href="/timeline?from=2011-09-23T18%3A52%3A05Z&amp;precision=second" class="timeline" title="Siehe Journal am 23.09.2011 18:52:05">vor 6 Jahren</a>]{}
[Zuletzt geändert am 23.09.2011 18:52:05]

</div>

</div>

</div>
