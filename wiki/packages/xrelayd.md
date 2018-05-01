<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Konfiguration](xrelayd.html#Konfiguration)
2.  [Zertifikate auf der Box
    erzeugen](xrelayd.html#ZertifikateaufderBoxerzeugen)

</div>

xrelayd
=======

[[[![Xrelayd
Webinterface](/screenshots/203?width=385&format=raw&height=324)](/screenshots/203?format=raw "Xrelayd Webinterface")[[Xrelayd
Webinterface](/screenshots/203 "Xrelayd Webinterface")]]] *"xrelayd is
the successor to matrixtunnel, a lightweight stunnel replacement.
Xrelayd is a basic tcp proxy server which enables you to encrypt
arbitrary protocols without changing ssl unaware deamons and client
software."*
<a href="http://forum.openwrt.org/viewtopic.php?id=12338" class="ext-link"><span class="icon">​</span>xrelayd Thread im OpenWRT-Forum</a>

Obwohl es als Nachfolger von matrixtunnel betrachtet wird, ist auch
dieses Projekt ähnlich wie *matrixtunnel* seit Ende 2007 etwas
eingeschlafen. *xrelayd* benutzt eine andere SSL-Bibliothek als
*matrixtunnel* und ist auch nicht so kompakt wie dieses. Die Handhabung
und Syntax von *xrelayd* ist ähnlich dem *matrixtunnel*. *xrelayd* kann
im Unterschied zu *matrixtunnel* auch noch
<a href="http://en.wikipedia.org/wiki/Self-signed_certificate" class="ext-link"><span class="icon">​</span>selbstsignierte Zertifikate</a>
erstellen, sodass dies auf der Box selbst geschehen kann. Solche
Zertifikate werden allerdings von den Browsern wie Firefox 3 als korrupt
angesehen, weil sie "nicht vertrauenswürdig" sind (bei
"vertrauenswürdigen Zertifikaten" bürgt dafür eine
"<a href="http://de.wikipedia.org/wiki/Zertifizierungsstelle" class="ext-link"><span class="icon">​</span>Certificate Authority</a>"
wie z.B. Thawte oder VeriSign). AVM scheint für ihren HTTPS-Server eine
xrelayd-ähnliche-Lösung zu benutzen. Dafür sprechen bei jedem Reboot neu
erstellte selbst signierte Zertifikate des HTTPS-Servers von AVM.

Seit
Freetz-trunk-<a href="/changeset/3571" class="changeset" title="xrelayd: add web interface (by wonderdoc, refs #509)
">r3571</a> gibt es dazu auch ein WebGUI.

Konfiguration
-------------

1.  Erzeugen der Keys auf dem PC (unter Linux):

    ``` {.wiki}
    openssl genrsa 1024 > host.key
    openssl req -new -x509 -nodes -sha1 -days 365 -key host.key > host.cert
    ```

2.  Die Keys im Webinterface unter Einstellungen→XRelayd:
    Certificate/Private Key einfügen.

<!-- -->

3.  Die gewünschten Services hinzufügen. Zum Beispiel:

    ``` {.wiki}
    0.0.0.0:4433 127.0.0.1:81 Freetz-Webinterface
    ```

4.  Zugriff (intern) über
    <a href="https://fritz.box:4433" class="ext-link"><span class="icon">​</span>https://fritz.box:4433</a>.
    Für den externen Zugriff muss noch eine Port-Freigabe eingetragen
    werden.

Zertifikate auf der Box erzeugen
--------------------------------

``` {.wiki}
xrelayd -f -K 1024 -p host.key -U "CN=localhost" -p host.key -A host.cert
cat host.key > /tmp/flash/.xrelayd/key.pem
cat host.cert > /tmp/flash/.xrelayd/certs.pem
modsave flash
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](xrelayd%3Faction=diff&version=11.html "Version 11 von oliver: xrelayd: Add screenshot and cert generation hint")
<a href="/timeline?from=2011-03-16T21%3A29%3A55Z&amp;precision=second" class="timeline" title="Siehe Journal am 16.03.2011 21:29:55">vor 7 Jahren</a>]{}
[Zuletzt geändert am 16.03.2011 21:29:55]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [tunnel](/tags/tunnel)

</div>
