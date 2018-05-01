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
    Development](developer_information/package_development.html#PackageDevelopment)
    1.  [Persistent Package
        Settings](developer_information/package_development.html#PersistentPackageSettings)
2.  [Package Developing - Advanced
    Topics](developer_information/package_development_advanced.html#PackageDeveloping-AdvancedTopics)
    1.  [Adding conditional
        patches](developer_information/package_development_advanced.html#Addingconditionalpatches)
    2.  [Adding multi-binary
        packages](developer_information/package_development_advanced.html#Addingmulti-binarypackages)
3.  [Paketverwaltung für
    Freetz](developer_information/package_development_dynamic.html#PaketverwaltungfürFreetz)
    1.  [Erweiterung des
        Dateisystems](developer_information/package_development_dynamic.html#ErweiterungdesDateisystems)
    2.  [Paketverwaltung](developer_information/package_development_dynamic.html#Paketverwaltung)
    3.  [Links](developer_information/package_development_dynamic.html#Links)
    4.  [Kommentare](developer_information/package_development_dynamic.html#Kommentare)
4.  [First steps - How to start your first freetz
    package](developer_information/package_development_start.html#Firststeps-Howtostartyourfirstfreetzpackage)
    1.  [Info](developer_information/package_development_start.html#Info)
    2.  [Build
        Environment](developer_information/package_development_start.html#BuildEnvironment)
    3.  [File
        Structure](developer_information/package_development_start.html#FileStructure)
    4.  [Examples Binary
        Package](developer_information/package_development_start.html#ExamplesBinaryPackage)
    5.  [Configuration
        Handling](developer_information/package_development_start.html#ConfigurationHandling)
    6.  [Examples
        Web-Interface](developer_information/package_development_start.html#ExamplesWeb-Interface)
    7.  [Trouble
        shooting](developer_information/package_development_start.html#Troubleshooting)
5.  [Example 1:
    Httptunnel](developer_information/package_development_start/example_1.html#Example1:Httptunnel)
    1.  [Build
        manually](developer_information/package_development_start/example_1.html#Buildmanually)
    2.  [Add package to
        Freetz](developer_information/package_development_start/example_1.html#AddpackagetoFreetz)
    3.  [Call Procedures "make menuconfig" and
        "make"](developer_information/package_development_start/example_1.html#CallProceduresmakemenuconfigandmake)
    4.  [Testing](developer_information/package_development_start/example_1.html#Testing)
    5.  [Preparing New Package for Public Integration to Freetz
        Trunk](developer_information/package_development_start/example_1.html#PreparingNewPackageforPublicIntegrationtoFreetzTrunk)
6.  [Example 2:
    par2cmdline](developer_information/package_development_start/example_2.html#Example2:par2cmdline)
    1.  [Build
        manually](developer_information/package_development_start/example_2.html#Buildmanually)
    2.  [Add package to
        Freetz](developer_information/package_development_start/example_2.html#AddpackagetoFreetz)
    3.  [Create new image with added
        package](developer_information/package_development_start/example_2.html#Createnewimagewithaddedpackage)
    4.  [Testing](developer_information/package_development_start/example_2.html#Testing)
    5.  [Preparing New Package for Public Integration to Freetz
        Trunk](developer_information/package_development_start/example_2.html#PreparingNewPackageforPublicIntegrationtoFreetzTrunk)
7.  [Example 3:
    NZBGet](developer_information/package_development_start/example_3.html#Example3:NZBGet)
    1.  [Build
        manually](developer_information/package_development_start/example_3.html#Buildmanually)
    2.  [Add package to
        Freetz](developer_information/package_development_start/example_3.html#AddpackagetoFreetz)
    3.  [Create new image with added
        package](developer_information/package_development_start/example_3.html#Createnewimagewithaddedpackage)
    4.  [Testing](developer_information/package_development_start/example_3.html#Testing)
    5.  [Preparing New Package for Public Integration to Freetz
        Trunk](developer_information/package_development_start/example_3.html#PreparingNewPackageforPublicIntegrationtoFreetzTrunk)
8.  1.  [Web-interface
        HTTPTunnel](developer_information/package_development_start/webinterface_example_1.html#Web-interfaceHTTPTunnel)

9.  [Trac Hooks](developer_information/post_commit_hook.html#TracHooks)
    1.  [trac-post-commit-hook](developer_information/post_commit_hook.html#trac-post-commit-hook)
    2.  [trac-post-revprop-change-hook](developer_information/post_commit_hook.html#trac-post-revprop-change-hook)
10. [Shell Coding
    Conventions](developer_information/shell_coding_conventions.html#ShellCodingConventions)
    1.  [Shell
        Language](developer_information/shell_coding_conventions.html#ShellLanguage)
    2.  [Basic
        Format](developer_information/shell_coding_conventions.html#BasicFormat)
    3.  [If, For, and
        While](developer_information/shell_coding_conventions.html#IfForandWhile)
    4.  [Test
        Built-in](developer_information/shell_coding_conventions.html#TestBuilt-in)
    5.  [Single-line conditional
        statements](developer_information/shell_coding_conventions.html#Single-lineconditionalstatements)
    6.  [Infinite
        Loops](developer_information/shell_coding_conventions.html#InfiniteLoops)
    7.  [Exit Status and If/While
        Statements](developer_information/shell_coding_conventions.html#ExitStatusandIfWhileStatements)
    8.  [Variable
        References](developer_information/shell_coding_conventions.html#VariableReferences)
    9.  [Variable
        Naming](developer_information/shell_coding_conventions.html#VariableNaming)
    10. [Quoting](developer_information/shell_coding_conventions.html#Quoting)
    11. [Variable
        Assignments](developer_information/shell_coding_conventions.html#VariableAssignments)
    12. [Testing for (Non-)Empty
        Strings](developer_information/shell_coding_conventions.html#TestingforNon-EmptyStrings)
    13. [Commenting](developer_information/shell_coding_conventions.html#Commenting)
    14. [Pathnames](developer_information/shell_coding_conventions.html#Pathnames)
    15. [Interpreter
        Magic](developer_information/shell_coding_conventions.html#InterpreterMagic)
11. [libmodcgi.sh](developer_information/webif/libmodcgi.html#libmodcgi.sh)
    1.  [cgi](developer_information/webif/libmodcgi.html#cgi)
    2.  [cgi\_begin](developer_information/webif/libmodcgi.html#cgi_begin)
    3.  [cgi\_end](developer_information/webif/libmodcgi.html#cgi_end)
    4.  [sec\_begin](developer_information/webif/libmodcgi.html#sec_begin)
    5.  [sec\_end](developer_information/webif/libmodcgi.html#sec_end)
    6.  [html](developer_information/webif/libmodcgi.html#html)
    7.  [check,
        select](developer_information/webif/libmodcgi.html#checkselect)
    8.  [href](developer_information/webif/libmodcgi.html#href)
    9.  [back\_button](developer_information/webif/libmodcgi.html#back_button)
    10. [sec\_level](developer_information/webif/libmodcgi.html#sec_level)
    11. [stat\_bar](developer_information/webif/libmodcgi.html#stat_bar)
    12. [cgi\_param](developer_information/webif/libmodcgi.html#cgi_param)
    13. [cgi\_error,
        print\_error](developer_information/webif/libmodcgi.html#cgi_errorprint_error)
    14. [path\_info](developer_information/webif/libmodcgi.html#path_info)
    15. [valid](developer_information/webif/libmodcgi.html#valid)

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
