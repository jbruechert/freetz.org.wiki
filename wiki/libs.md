<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Pakete, Addons und
    CGI-Erweiterungen](packages#PaketeAddonsundCGI-Erweiterungen)
    1.  [Pakete](packages#Pakete)
    2.  [Addons](packages#Addons)
    3.  [CGI-Erweiterungen](packages#CGI-Erweiterungen)
    4.  [Apps](packages#Apps)
    5.  [Weiteres](packages#Weiteres)
2.  [Pakete nach
    Anwendungsgebieten](packages_tagged#PaketenachAnwendungsgebieten)
    1.  [Audio](packages_tagged#Audio)
    2.  [Home Automation](packages_tagged#HomeAutomation)
    3.  [Konsole](packages_tagged#Konsole)
    4.  [Monitoring](packages_tagged#Monitoring)
    5.  [Netzwerk](packages_tagged#Netzwerk)
        1.  [DynDNS](packages_tagged#DynDNS)
        2.  [File Transfer](packages_tagged#FileTransfer)
        3.  [Internet Messenging](packages_tagged#InternetMessenging)
        4.  [Konsole](packages_tagged#Konsole1)
        5.  [Proxies](packages_tagged#Proxies)
        6.  [Routing](packages_tagged#Routing)
        7.  [Security](packages_tagged#Security)
        8.  [Tunneling](packages_tagged#Tunneling)
        9.  [VPN](packages_tagged#VPN)
        10. [Web-Anwendungen](packages_tagged#Web-Anwendungen)
        11. [Sonstiges](packages_tagged#Sonstiges)
    6.  [Privacy](packages_tagged#Privacy)
    7.  [Programmiersprachen und
        -hilfen](packages_tagged#Programmiersprachenund-hilfen)
    8.  [Security](packages_tagged#Security1)
    9.  [System](packages_tagged#System)
        1.  [Dateisystem](packages_tagged#Dateisystem)
        2.  [Hardware an der Box](packages_tagged#HardwareanderBox)
        3.  [Verschiedenes](packages_tagged#Verschiedenes)
    10. [Telefonie](packages_tagged#Telefonie)
    11. [verschiedene Tools](packages_tagged#verschiedeneTools)
3.  [Bibliotheken (libraries)](libs#Bibliothekenlibraries)
    1.  [Abwählen von Bibliotheken](libs#AbwählenvonBibliotheken)
    2.  [Liste der Bibliotheken](libs#ListederBibliotheken)
4.  [Bibliotheken nach
    Anwendungsgebieten](libs_tagged#BibliothekennachAnwendungsgebieten)
    1.  [Hardware](libs_tagged#Hardware)
        1.  [USB](libs_tagged#USB)

</div>

Bibliotheken (libraries)
========================

Abwählen von Bibliotheken
-------------------------

Bibliotheken (im Nachfolgenden "libs" genannt") zu Paketen, die
abgewählt wurden, werden nicht automatisch mit abgewählt. Um nach der
Abwahl diverser Pakete auch die nicht mehr benötigten libs zu entfernen
(damit das Image nachher auch tatsächlich nicht zu groß wird) gibt es
folgende *make*-Targets:

``` {.wiki}
# Unnötige Libs und Busybox-Applets deselektieren
make config-clean-deps

# Oder nur unnötige Libs deselektieren, Busybox-Applets in Ruhe lassen
make config-clean-deps-keep-busybox
```

Liste der Bibliotheken
----------------------

Bibliotheken, die als "ex" (external) markiert sind, lassen sich
wahlweise direkt in das Firmware-Image einbauen - oder aber "nach extern
auslagern" (z.B. auf einen USB-Stick). "St" beschreibt den aktuellen
Stand (Status) der Einbindung in Freetz
(![{\*}](../chrome/wikiextras-icons-16/stable.png) stable,
![{o}](../chrome/wikiextras-icons-16/testing.png) testing,
![&lt;!&gt;](../chrome/wikiextras-icons-16/exclamation-red.png)
unstable), und ist nicht unbedingt immer aktuell (den aktuelleren Status
erkennt man daran, wo das Paket letztendlich in
<a href="help/howtos/common/install/menuconfig.html" class="wiki">menuconfig</a>
auftaucht.

  ------------------------------------------------ -------------------------------------- -------- --------------------------------------------------- -----------
  **Paketname**                                    **Beschreibung**                       **ex**   **St**                                              **Größe**
  <a href="libs/ftdi.html" class="wiki">ftdi</a>   ftdi drivers for RS-232-USB adapters            ![{o}](../chrome/wikiextras-icons-16/testing.png)   
  ------------------------------------------------ -------------------------------------- -------- --------------------------------------------------- -----------

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](libs%3Faction=diff&version=4.html "Version 4 von kriegaex: config-clean-deps-keep-busybox")
<a href="/timeline?from=2011-11-28T04%3A09%3A52Z&amp;precision=second" class="timeline" title="Siehe Journal am 28.11.2011 04:09:52">vor 6 Jahren</a>]{}
[Zuletzt geändert am 28.11.2011 04:09:52]

</div>

</div>

-   Tags
-   [libs](libs.html)

</div>
