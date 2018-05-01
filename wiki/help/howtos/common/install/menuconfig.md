<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Installation](../install#Installation)
    1.  [Virtuelles Linux: Freetz-Linux für
        VMware-Player](../install#VirtuellesLinux:Freetz-LinuxfürVMware-Player)
    2.  [Vorbereitung](../install#Vorbereitung)
    3.  [Durchführung mit Windows
        OS](../install#DurchführungmitWindowsOS)
    4.  [Durchführung mit Linux OS](../install#DurchführungmitLinuxOS)
        1.  [Notwendige Pakete](../install#NotwendigePakete)
            1.  [freetz-2.x (stabile
                Version)](../install#freetz-2.xstabileVersion)
            2.  [aktuelle Entwicklerversion und spezielle
                Pakete](../install#aktuelleEntwicklerversionundspeziellePakete)
            3.  [alte
                Entwicklerversionen](../install#alteEntwicklerversionen)
        2.  [Installation der benötigten Pakete
            (Ubuntu)](../install#InstallationderbenötigtenPaketeUbuntu)
        3.  [Installation der benötigten Pakete
            (Fedora)](../install#InstallationderbenötigtenPaketeFedora)
        4.  [Erstellung &
            Installation](../install#ErstellungInstallation)
    5.  [coLinux / andLinux /
        speedLinux](../install#coLinuxandLinuxspeedLinux)
    6.  [Cygwin](../install#Cygwin)
    7.  [Mac OS X](../install#MacOSX)
2.  [Aktualisierung](../install#Aktualisierung)
3.  [Fehlerbehebung](../install#Fehlerbehebung)
4.  [Manuelles einspielen des
    Images](../install#ManuelleseinspielendesImages)
5.  [Weiterführende Links](../install#WeiterführendeLinks)
6.  [Konfiguration](menuconfig#Konfiguration)
    1.  [General](menuconfig#General)
    2.  [Brandings](menuconfig#Brandings)
    3.  [Mod](menuconfig#Mod)

</div>

Konfiguration
=============

Zum Konfigurieren von Freetz kommt das Programm *conf/mconf* zum
Einsatz, welches dem ein oder anderen vielleicht von der Konfiguration
des Linux Kernels bekannt ist. Die
<a href="http://de.wikipedia.org/wiki/Ncurses" class="ext-link"><span class="icon">​</span>ncurses</a>
Variante *mconf* kann mit dem Kommando `make menuconfig` aufgerufen
werden.

Eine Hilfe zu den einzelnen Punkten kann übrigens direkt in *menuconfig*
durch Eingabe von "?" aufgerufen werden.

[[[![Freetz
menuconfig](/screenshots/53?width=200&format=raw&height=179)](/screenshots/53?format=raw "Freetz menuconfig")[Freetz
menuconfig]]]

General
-------

-   **Hardware Type**: Hier muss der Typ deiner Box gewählt werden.
    Standard ist "Fon WLAN 7170". Mit diesem Typ erstellte Images können
    nur auf die jeweilige Fritzbox hochgeladen werden. Abhängig vom Typ
    werden die
    <a href="../../../../Download.html" class="wiki">Download</a> URL
    der originalen Firmware auf dem
    <a href="ftp://ftp.avm.de/" class="ext-link"><span class="icon">​</span>AVM FTP Server</a>
    und Parameter zum Erstellen des modifizierten Images, wie größe des
    Flash etc., automatisch gesetzt. Der Typ "Custom" macht diese
    "Custom options" sichtbar, wobei man hier gut mit seiner Box
    vertraut sein sollte.
-   **Version**: Für manche Fritzboxen (Typen) stellt AVM auch
    internationale Versionen der Firmware bereit, die aber auch nur auf
    internationalen Fritzboxen laufen. Internationale Fritzboxen gibt es
    für den Österreichischen / Schweizer Markt "a-ch" und das Englisch
    sprachige Ausland "en". Standard ist die für den Deutschen Markt
    bestimmte Version "de".
-   **Beta/Labor/VPN**: Ist eine Beta Version für die gewählte Fritzbox
    (Typ) verfügbar, so kann diese mit dieser Option zum Testen
    ausgewählt werden. An die Betas sollten sich nur Profis wagen, da
    Freetz hiermit meist nicht reibungslos bzw. garnicht funktioniert.
-   **Compile image for "alien" hardware** : Zur Erstellung eines Images
    für andere Hardware, als oben ausgewählt. Wer damit nichts anfangen
    kann, wählt es einfach nicht aus
    ![:-)](../../../../../chrome/wikiextras-icons-16/smiley.png)
-   **Firmware language**: AVM stellt die Original-Firmware meist in
    mehreren Sprachen zur Verfügung - einfach die gewünschte auswählen.
    *Hat keinen Einfluss auf die von Freetz modifizierten Dinge (dazu
    siehe <a href="menuconfig#Mod" class="wiki">unten</a>), sondern nur
    auf die Original-Firmware.*
-   **Replace kernel**: Den AVM-Kernel durch einen "selbstgebauten"
    ersetzen. Wiederum eine Sache für Profis
    ![:-)](../../../../../chrome/wikiextras-icons-16/smiley.png)
-   **Show advanced options**: Ob die "erweiterten Optionen" (siehe
    unter <a href="menuconfig#Mod" class="wiki">Mod</a>) angezeigt
    werden sollen.
-   **Branding**: Siehe
    <a href="menuconfig#Brandings" class="wiki">unten</a>.
-   **Annex**: Bei einigen internationalen Firmwares von AVM gibt es
    verschiedene Firmware Versionen für Annex A und Annex B.

Brandings
---------

Brandings sind von bestimmten Providern vorgenommene Änderungen an der
Firmware. Das aktuelle Branding der Box ist unabhängig von der Firmware.
Die modifizierte Firmware muss mindestens das aktuelle Branding der Box
enthalten. Tipp für Anfänger: Zunächst keine Brandings entfernen. Der
Platzersparnis trägt es nur geringfühgig bei; Images ohne das aktuelle
Branding werden aber von der Box nicht akzeptiert.

-   **1und1**: Gibt an, ob das 1und1 Branding in der modifizierten
    Firmware erhalten bleiben soll.
-   **avm**: Gibt an, ob das avm Branding in der modifizierten Firmware
    erhalten bleiben soll.
-   **avme**: Gibt an, ob das avme Branding in der modifizierten
    Firmware erhalten bleiben soll. Dieses Branding existiert nur bei
    internationalen nicht-Deutschen Firmware Versionen.
-   **aol**: Gibt an, ob das aol Branding in der modifizierten Firmware
    erhalten bleiben soll.
-   **arcor**: Gibt an, ob das arcor Branding in der modifizierten
    Firmware erhalten bleiben soll.
-   **freenet**: Gibt an, ob das freenet Branding in der modifizierten
    Firmware erhalten bleiben soll.

![/!\\](../../../../../chrome/wikiextras-icons-16/exclamation.png) In
<a href="/changeset/2700" class="changeset" title=" * Brandings:
  * move menu to patches
  * rename to &quot;remove brandings&quot; ...">r2700</a> wurde die
Logik der Brandingauswahl umgekehrt. Ausgewählte Brandings werden ab
jetzt entfernt.
![/!\\](../../../../../chrome/wikiextras-icons-16/exclamation.png)

Mod
---

-   **Language**: Die Auswahl der Sprache bezieht sich nur auf die
    Konfigurations-Webseiten von Freetz, nicht auf die der originalen
    Firmware. Es sind noch nicht alle Pakete in Englischer Sprache
    verfügbar. Standard ist Deutsch.
-   **Patches**: Siehe
    <a href="../../../../patches.html" class="wiki">patches</a> für eine
    aktuelle Übersicht.
-   **Package selection**: Auswahl der für Freetz verfügbaren Pakete /
    CGI Erweiterungen. Siehe
    <a href="../../../../packages.html" class="wiki">Pakete</a> für
    Details.
-   **Advanced options**
    -   **Override firmware source**: Falls die in der Konfiguration von
        Freetz hinterlegte Firmware Version des gewählten Typs nicht
        mehr auf dem FTP Server existiert, kann die
        <a href="../../../../Download.html" class="wiki">Download</a>
        URL mit dieser Option angepasst werden:
        -   **Firmware site**: z.B.:
            `ftp://ftp.avm.de/fritz.box/fritzbox.fon_wlan_7050/firmware`
        -   **Firmware source**: z.B.:
            `fritz.box_fon_wlan_7050.14.04.01.image`
    -   **Default Security level**: Wertebereich von 0 bis 2. Legt den
        standardmäßigen Security Level fest, welcher aktiviert wird,
        sofern kein anderer Wert auf der Box gespeichert ist. Standard
        ist 2 (alle Restriktionen aktiviert)
    -   **Verbosity level**: Wertebereich von 0 bis 2. Je höher die
        Zahl, desto mehr Meldungen werden beim Erstellen der Firmware
        ausgegeben. Standard ist 0.
    -   **Favicon**: Auswahl von kleinen Icons, die im Browser neben der
        URL der Fritzbox dargestellt werden. "none" installiert keine
        Favicons.
    -   **Add Freetz version to subversion string**: Fügt der im
        Web-Interface angezeigten (AVM-) Firmware-Version die
        Freetz-Version hinzu
    -   **Squashfs blocksize**: Die Blockgröße beeinflußt die
        Kompression des Images und die Zugriffszeit auf Dateien. Je
        größer die Blockgröße, desto besser die Kompression, jedoch wird
        die Zugriffszeit auf Dateien des Squashfs Images möglicherweise
        schlechter.
    -   **BusyBox options**: Listenauswahl aller Tools welche in die
        BusyBox integriert werden sollen.
    -   **Kernel modules**: Zusätzliche Kernelmodule. Jegliche Auswahl
        ist optional.
    -   **Shared libraries**: Zusätzliche Laufzeitbibliotheken. Jegliche
        Auswahl ist optional.
    -   **Compiler options**: Wer hier etwas ändert muss wissen was er
        tut.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](menuconfig%3Faction=diff&version=8.html "Version 8 von oliver: s/Maßnahmen/Restriktionen/")
<a href="/timeline?from=2014-05-23T15%3A33%3A37Z&amp;precision=second" class="timeline" title="Siehe Journal am 23.05.2014 15:33:37">vor 4 Jahren</a>]{}
[Zuletzt geändert am 23.05.2014 15:33:37]

</div>

</div>

</div>
