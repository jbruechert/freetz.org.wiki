<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

USB/IP
======

Das Ziel von
**<a href="http://usbip.sourceforge.net/" class="ext-link"><span class="icon">​</span>USB/IP</a>**
ist es, die an einem Rechner angeschlossenen USB-Geräte von anderen
Rechnern benutzbar zu machen - und zwar im vollen Funktionsumfang. Dazu
werden "USB I/O messages" in IP-Pakete gepackt, um über das Netzwerk
übertragen zu werden. Jeder einzelne Rechner kann die betreffenden
USB-Geräte nun so benutzen, als seien sie direkt bei ihm angeschlossen.
Damit lassen sich folgende Dinge tun:

-   **USB Storage Devices**: `fdisk`, `mkfs`, `mount`/`umount`, diverse
    Dateioperationen, Filme von einer DVD abspielen, eine DVD brennen…
-   **USB Tastaturen und USB Mäuse**: Benutzung selbiger sowohl von der
    Konsole als auch aus dem X Window System.
-   **USB Webcams und USB Lautsprecher**: Durch die Webcam schauen,
    Bilddaten "capturen" (aufzeichnen), Musik abspielen.
-   **USB Drucker**: Wie die AVM-Druckerfreigabe, zusätzlich kann zB der
    Füllstand ermittelt werden.
-   **USB Scanner, USB Serial Converter und USB Netzwerk Interfaces**:
    Naja - halt benutzen eben.

In Hardware gegossen, findet man über Google auch schon etliche
sogenannte "USB Extender" (und zwar stellen diese bei weitem die größte
Treffermenge dar) - mit diesem Paket bringen wir das jedoch einfach
vorhandener Hardware, nämlich unserer Freetz-Box, bei.

Im IPPF ist beschrieben wie man es nutzt:
<a href="http://www.ip-phone-forum.de/showpost.php?p=1392146&amp;postcount=45" class="ext-link"><span class="icon">​</span>Teil 1</a>
<a href="http://www.ip-phone-forum.de/showpost.php?p=1609255&amp;postcount=50" class="ext-link"><span class="icon">​</span>Teil 2</a>

Verwendete Bibliotheken
-----------------------

-   libglib2
-   libsysfs

Weiterführende Links
--------------------

-   <a href="http://usbip.sourceforge.net/" class="ext-link"><span class="icon">​</span>USB/IP Projektseite</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=131278" class="ext-link"><span class="icon">​</span>IPPF Thread: Wie kam USB/IP auf die Freetz-Box</a>
-   Windows-Client:
    <a href="https://sourceforge.net/projects/usbip/files/usbip_windows/" class="ext-link"><span class="icon">​</span>usbip_windows_v0.1.0.0_signed.zip</a>

------------------------------------------------------------------------

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](usbip%3Faction=diff&version=8.html "Version 8 von cuma")
<a href="/timeline?from=2011-02-22T23%3A38%3A45Z&amp;precision=second" class="timeline" title="Siehe Journal am 22.02.2011 23:38:45">vor 7 Jahren</a>]{}
[Zuletzt geändert am 22.02.2011 23:38:45]

</div>

</div>

-   Tags
-   [hardware](/tags/hardware)
-   [packages](../packages.html)
-   [usb](/tags/usb)

</div>
