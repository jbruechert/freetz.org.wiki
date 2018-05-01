<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

First steps - How to start your first freetz package
====================================================

Info
----

In this howto you will find a number of examples for building packages,
each with their own parameters.\
The first part will describe the build environment, and preparing the
Toolchain.\
Than the
<a href="package_development_start/example_1.html" class="wiki">first example package</a>
is the
<a href="http://www.nocrew.org/software/httptunnel.html" class="ext-link"><span class="icon">​</span>HTTP tunnel server</a>.
This package is an easy to compile, and a good choice for your first
freetz package.
*<a href="../../../../packages/httptunnel.html" class="wiki">Httptunnel</a>*
is already included in freetz nowadays.\
\

The
<a href="package_development_start/example_2.html" class="wiki">second example</a>
will show the package
<a href="http://parchive.sourceforge.net/" class="ext-link"><span class="icon">​</span>par2cmdline</a>.
Par2cmdline doesn’t require much additional parameters, but does require
a patch. This package require a lot of CPU and memory resources so that
makes this package less interesting for inclusion into Freetz.\
\

The
<a href="package_development_start/example_3.html" class="wiki">third example</a>
is for package
<a href="http://nzbget.sourceforge.net/" class="ext-link"><span class="icon">​</span>nzbget</a>.
NZBget needs a few additional parameters, a small patch, and a library
that is already part of Freetz. Also this package requires a lot of CPU
and memory resources, and maybe only useful on the most powerful
FritzBox models.

Build Environment
-----------------

There are
<a href="../../common/install.html" class="wiki">different platforms</a>
which you may use to build your package, but usually all involve Linux
in some way. Currently Freetz-Linux looks to be the most updated choice.

Just use the latest
<a href="http://sourceforge.net/projects/freetz-linux/files/?source=navbar" class="ext-link"><span class="icon">​</span>freetz-linux</a>
availble. I used:

-   <a href="http://www.ip-phone-forum.de/showthread.php?t=199449&amp;page=28" class="ext-link"><span class="icon">​</span>freetz-linux 1.2.1</a>
    (with xz added with: sudo apt-get install xz-utils)\
    (from [revision 11347](/changeset/11347) the following is needed:
    sudo apt-get install libacl1-dev libattr1-dev libcap-dev)\
    (from revision ??? the following is also needed: sudo apt-get
    install imagemagick)

Very helpful information on *make*-targets such as
*<a href="../../common/install/menuconfig.html" class="wiki">menuconfig</a>*,
*toolchain*, *precompiled*, *recover* etc. may be retrieved in the
<a href="../../../howtos.html" class="wiki">HowTos</a> section of the
Freetz wiki.

### Toolchain

The toolchain is built automatically with "make" (see below).

If you want to have your toolchain ready at an earlier stage, you can
create it now:\
Go to your build environment and change to your freetz directory,
usually `~/freetz-trunk`.

In make menuconfig, select your hardware type (e.g. 7170), and after
setting the Level of user competence to Expert you can look around in
'Toolchain options', but no changes are normally needed.

``` {.wiki}
$ make menuconfig
       Level of user competence (Expert)  --->
       Hardware type (7170)  --->
       Firmware language (en - international)  --->
       Toolchain options  --->
                 No changes needed
```

Then create your toolchain:

``` {.wiki}
$ make toolchain

(for older revisions:)
FINISHED: toolchain/kernel/ - glibc compiler for the kernel
          toolchain/target/ - uClibc compiler for the userspace
(for later revisions:)
FINISHED: new download toolchains can be found in dl/
```

In order to build your new package manually (without integration in the
freetz build system), you should see that your toolchain is also
included in the search path.

File Structure
--------------

Below the file structure used in the build environment (cross-compile
environment) e.g. Freetz-linux mentioned earlier.

\`--make\
   \`--&lt;package&gt;\
     |-- Config.in\
     |-- external.in\
     |-- external.files\
     |-- external.services\
     |-- files\
     |    \`-- .language\
     |    \`-- root\
     |          \`-- etc\
     |           |    \`-- default.&lt;package&gt;\
     |           |     |   \`--&lt;package&gt;.cfg\
     |           |     |   \`--&lt;package&gt;\_conf\
     |           |     |   \`--&lt;package&gt;.save\
     |           |     \`-- init.d\
     |           |          \`--rc.&lt;package&gt;\
     |            \`-- usr\
     |                 \`-- lib\
     |                      \`--cgi-bin\
     |                          \`--&lt;package&gt;.cgi\
     |                          \`--&lt;package&gt;\
     \`--patches\
     |    \`--&lt;numbered-patch\_file\_name&gt;.patch\
     \`-- &lt;package&gt;.mk

Font Green = executable\
Font Blue = directory

The following files are required for compiling the package, e.g. for
entries in `make menuconfig` and cross-compile steps.\
The patches are optional, and only needed if the downloadable source
needs some changes.\

> make/&lt;package&gt;/Config.in\
> make/&lt;package&gt;/patches/\*\
> make/&lt;package&gt;/&lt;package&gt;.mk\

The following group of files are applicable if you plan to build a
web-interface.\
The
<a href="package_development_start/%3Cpackage%3E.cfg.html" class="wiki">&lt;package&gt;.cfg</a>
contains the default configuration parameters.\
The
<a href="package_development_start/%3Cpackage%3E_conf.html" class="wiki">&lt;package&gt;_conf</a>
is an optional script for generating a config file if the deamon
(binary) needs it.\
The
<a href="package_development_start/rc.%3Cpackage%3E.html" class="wiki">rc.&lt;package&gt;</a>
is responsible to start/stop the deamon with the proper parameters, and
having the package included in the menu of the web-interface.\
The
<a href="package_development_start/%3Cpackage%3E.cgi.html" class="wiki">&lt;package&gt;.cgi</a>
is used to create the body of the web-interface, where you can find the
more HTML like statements.\
The
<a href="package_development_start/.language.html" class="wiki">.language</a>
is used to translate the
<a href="package_development_start/%3Cpackage%3E.cgi.html" class="wiki">&lt;package&gt;.cgi</a>
web-interface to the selected language. The file should highlight the
files with `lang` statements, to translate/select the target language.\
The directory `usr/lib/cgi-bin/<package>/` is used for optional extra
cgi scripts.

> make/files/root/etc/default.&lt;package&gt;/<a href="package_development_start/%3Cpackage%3E.cfg.html" class="wiki">&lt;package&gt;.cfg</a>\
> make/files/root/etc/default.&lt;package&gt;/<a href="package_development_start/%3Cpackage%3E_conf.html" class="wiki">&lt;package&gt;_conf</a>\
> make/files/root/etc/default.&lt;package&gt;/&lt;package&gt;.save\
> make/files/root/etc/init.d/<a href="package_development_start/rc.%3Cpackage%3E.html" class="wiki">rc.&lt;package&gt;</a>\
> make/files/root/usr/lib/cgi-bin/<a href="package_development_start/%3Cpackage%3E.cgi.html" class="wiki">&lt;package&gt;.cgi</a>\
> make/files/root/usr/lib/cgi-bin/&lt;package&gt;/\*\

Examples Binary Package
-----------------------

-   <a href="package_development_start/example_1.html" class="wiki">Example 1 - httptunnel</a>
-   <a href="package_development_start/example_2.html" class="wiki">Example 2 - par2cmdline</a>
-   <a href="package_development_start/example_3.html" class="wiki">Example 3 - NZBget</a>

Configuration Handling
----------------------

The configuration is saved in the non-volatile memory (tffs) via a
character device `/var/flash/freetz/`.\
This is done by saving (writing) a tar file containing all config data
to this character device.\
You can test this with:\

> `cat /var/flash/freetz > /var/tmp/config.tar`\
> `tar tf /var/tmp/config.tar`\

Freetz has a number of tools for handling configuration data and ‘saving
them to’ / ’reading them from’ tffs.\
The data from the character device is taken-from / saved-to
`/var/tmp/flash`.\
`/tmp` is a symbolic-link (symlink) to `/var/tmp`, so this makes
`/tmp/flash/` is the same as `/var/tmp/flash`\

> `# ls -al /tmp`\
> `lrwxrwxrwx    1 root     root             7 Jan 12 01:56 /tmp -> var/tmp`

`/tmp/flash` is the location where all configuration data is gathered. A
look into this directory should let you recognize the files also seen
with the previous `tar tf` command.\
The default configuration file (e.g. the file you need to create for the
package) is located at `/mod/etc/default.<package>/<package>.cfg`.\
This is a static file containing a pre-defined value (can be empty) for
each variable (config parameter) in the following format:\

``` {.wiki}
export <PACKAGE>_<VARIABLE1>=’<value1>’
export <PACKAGE>_<VARIABLE2>=’<value2>’
export <PACKAGE>_<VARIABLE3>=’<value3>’
.
.
.
export < PACKAGE>_<VARIABLEn>=’<valuen>’
```

These are also the values that will be used if you revert back to the
default parameters via the web-interface using the ‘default’ button.\
This config file is using Shell syntax which makes it possible to use
the file as command lines.\
\
After changes are made via the web-interface, and saved with the ‘Apply’
button they are written to `/mod/etc/conf/<package>.cfg`\
This file contains all the variables, so some changed, others still
default, depending on the changes made (so the actual config values).\
So the file `/mod/etc/conf/<package>.cfg` containing the actual values,
and `/mod/etc/default.<package>/<package>.cfg` with the default values
contain the same parameters, but not necessarily in the same order.\
Again using the Shell syntax and the variables can be exported using:
`. /mod/etc/conf/<package>.cfg`\
\
To preserve space in the non-volatile memory (tffs) only the difference
with the default parameters
(/mod/etc/default.&lt;package&gt;/&lt;package&gt;.cfg) and the actual
changed parameters (/mod/etc/conf/&lt;package&gt;.cfg) are saved to
`/tmp/flash`. This can be seen from the ‘.diff’ extension e.g.
`/tmp/flash/<package>.diff`.\
\
The main package for controlling all package config is mod. Mod contains
a number of tools for handling package config:

+-----------------------------------+-----------------------------------+
| modconf load &lt;package&gt;\     | Create the data                   |
| modconf save &lt;package&gt;\     | /mod/etc/conf/&lt;package&gt;.cfg |
| modsave\                          | from the default conf file        |
| modsave flash                     | /mod/etc/default.&lt;package&gt;/ |
|                                   | &lt;package&gt;.cfg               |
|                                   | and                               |
|                                   | /tmp/flash/&lt;package&gt;.diff\  |
|                                   | Create the data                   |
|                                   | /tmp/flash/&lt;package&gt;.diff   |
|                                   | from the default conf file        |
|                                   | /mod/etc/default.&lt;package&gt;/ |
|                                   | &lt;package&gt;.cfg               |
|                                   | and                               |
|                                   | /mod/etc/conf/&lt;package&gt;.cfg |
|                                   | \                                 |
|                                   | Initiate for each package         |
|                                   | 'modconf save' and saves the      |
|                                   | results located in ‘/tmp/flash’   |
|                                   | to tffs (non-volatile memory)\    |
|                                   | Saves the content of              |
|                                   | ‘/tmp/flash/’ to tffs             |
|                                   | (non-volatile memory)             |
+-----------------------------------+-----------------------------------+

-   <a href="package_development_start/example_config_handling.html" class="wiki">Examples explaining these commands</a>.

Examples Web-Interface
----------------------

-   <a href="package_development_start/webinterface_example_1.html" class="wiki">Example 1 - httptunnel</a>

Trouble shooting
----------------

-   If you see during `make` or `make menuconfig` only dots appear you
    probably started creating a new package stucture, which is still
    unfinished.\
    Just remove the unfinshed directory.

<!-- -->

-   A failure like *checking whether the C compiler (mipsel-linux-gcc
    -O2 -Wall -fomit-frame-pointer ) works… no*\
    *configure: error: installation or configuration problem: C compiler
    cannot create executables.* most likely point to a wrong PATH
    environment setting.\
    Use `echo $PATH` for trouble shooting.\
    This can be expected if you first manually compiled the package, and
    than add the package to Freetz and try to create an image, with the
    previous exports still present.\
    A reboot might be the savest option.

### References

-   [/wiki/help/howtos/development/create\_gui](../create_gui.html)
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=90425" class="ext-link"><span class="icon">​</span>http://www.ip-phone-forum.de/showthread.php?t=90425</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](package_development_start%3Faction=diff&version=64.html "Version 64 von RomMon")
<a href="/timeline?from=2014-11-22T17%3A38%3A03Z&amp;precision=second" class="timeline" title="Siehe Journal am 22.11.2014 17:38:03">vor 3 Jahren</a>]{}
[Zuletzt geändert am 22.11.2014 17:38:03]

</div>

</div>

-   Tags
-   [development](/tags/development)
-   [howto](/tags/howto)
-   [howtos](/tags/howtos)
-   [packages](../../../../packages.html)

</div>
