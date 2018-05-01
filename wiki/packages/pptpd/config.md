<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Konfiguration
=============

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [PoPTop - PPTP-VPN-Server](../pptpd.html#PoPTop-PPTP-VPN-Server)
    1.  [What is PPTP?](../pptpd.html#WhatisPPTP)
    2.  [What is Poptop?](../pptpd.html#WhatisPoptop)
2.  [Installation](install.html#Installation)
    1.  [Kernel 2.6 (Freetz)](install.html#Kernel2.6Freetz)
    2.  [Kernel 2.4 (ds-mod)](install.html#Kernel2.4ds-mod)
        1.  1.  [Vorbereitungen](install.html#Vorbereitungen)

        2.  [Patch einspielen](install.html#Patcheinspielen)
        3.  [Kernel konfigurieren und
            kompilieren](install.html#Kernelkonfigurierenundkompilieren)
        4.  [Kompilieren des Images vorbereiten und
            durchführen](install.html#KompilierendesImagesvorbereitenunddurchführen)
3.  [Das Web-Frontend zum Paket](webif.html#DasWeb-FrontendzumPaket)
    1.  [Portweiterleitung](webif.html#Portweiterleitung)
4.  [Konfiguration](config.html#Konfiguration)
    1.  [pptpd.conf](config.html#pptpd.conf)
    2.  [options.pptpd](config.html#options.pptpd)
    3.  [chap-secrets](config.html#chap-secrets)
    4.  [Troubleshooting](config.html#Troubleshooting)
    5.  [Troubleshooting keine
        Fehlermeldung](config.html#TroubleshootingkeineFehlermeldung)

</div>

Die drei für Poptop relevanten Dateien können entweder über das
<a href="webif.html" class="wiki">Webinterface</a> oder auf der Shell
per vi editiert werden. Sie liegen im Verzeichnis `/tmp/flash/ppp`.

pptpd.conf
----------

In der mitgelieferten Konfiguration ist logwtmp standardmäßig aktiviert
(bezieht sich auf Version 1.1.2-stable. Ist im 'trunk' schon gefixed.).
Dies sollte deaktiviert werden, da wtmp auf der fritzbox nicht läuft und
somit eine vpn-Verbindung nicht zustande kommt.

``` {.wiki}
# TAG: logwtmp                                                          
#       Use wtmp(5) to record client connections and disconnections.    
#                                                                       
#logwtmp                                                             
```

Falls die Datenrate vom Wlan ins Internet mit pptpd sehr langsam ist,
sollte die Zeile `bcrelay` auskommentiert werden (siehe
<a href="http://www.ip-phone-forum.de/showthread.php?t=201539" class="ext-link"><span class="icon">​</span>IPPF</a>)

options.pptpd
-------------

In der Datei options.pptpd ist gegebenenfalls `require-mppe-128`
eingetragen (bezieht sich auf Version 1.1.2-stable. Ist im 'trunk' schon
gefixed.). Der pppd kennt diese Option aber nicht. Beim Aushandeln der
Verschlüsselung per 'Auto' Einstellung im Client kann es unter Umständen
zu Verbindungsproblemen kommen, wenn der Client erstmal verhandeln will
(negotiation), der pppd aber direkt verschlüsselt sprechen will. Man
kann die Verschlüsselung direkt auf 128 Bit fest einstellen. Mit dieser
Einstellung hat eine PPTP Verbindung mit dem iPhone VPN-Client geklappt:

``` {.wiki}
# Require the peer to authenticate itself using MS-CHAPv2 [Microsoft      
# Challenge Handshake Authentication Protocol, Version 2] authentication.
require-mschap-v2                                                        
# Require MPPE 128-bit encryption                                        
# (note that MPPE requires the use of MSCHAP-V2 during authentication)   
#require-mppe-128                                                        
                                                                      
mppe required,no40,no56,stateless        
```

chap-secrets
------------

In der `options.pptpd` ist der Name auf `fritzbox` eingestellt. Dies
sollte sich dann in einem Benutzereintrag in der `chap-secrets`
widerspiegeln:

``` {.wiki}
# client        server  secret                  IP addresses
username fritzbox password 192.168.x.y
EOF
```

In vielen Beispielen im Netz steht in der zweiten Spalte `pptpd`. Möchte
man das so haben, dann sollte man einfach den `name` Eintrag in
`options.pptpd` entsprechend anpassen.

Troubleshooting
---------------

Um die pptpd Meldungen zu sehen, muss man zunächst einen syslogd
starten:

``` {.wiki}
/var/tmp/flash/ppp # syslogd -L -C256 -l 7
```

Und kann sich danach die Meldungen des daemons im syslog per `logread`
anschauen:

``` {.wiki}
/var/tmp/flash/ppp # logread
```

Um mehr Meldungen zu bekommen, kann man in `options.pptpd` und/oder
`pptpd.conf` den Debug-Modus aktivieren:

options.pptpd:

``` {.wiki}
# Enable connection debugging facilities.             
# (see your syslog configuration for where pppd sends to)
debug 
```

pptpd.conf:

``` {.wiki}
# TAG: debug
#       Turns on (more) debugging to syslog
#
debug
```

Troubleshooting keine Fehlermeldung
-----------------------------------

Bei mir tauchte im log keine Fehlermeldung auf. Da hilft debuggen auf
der Box mit:

``` {.wiki}
./strace pptpd -d -f -c /etc/ppp/pptpd.conf 
```

Dabei kam heraus, dass es folgende Fehlermeldung gibt:

``` {.wiki}
can't resolve symbol 'bzero'
```

Dazu gibt es einen Thread im Forum, der letzte Post erklärt wie man die
Toolchain zum fixen neu bauen muss:
<a href="http://www.ip-phone-forum.de/showpost.php?p=1407147&amp;postcount=25" class="ext-link"><span class="icon">​</span>http://www.ip-phone-forum.de/showpost.php?p=1407147&amp;postcount=25</a>

Update\[18.07.11\]: Das Problem sollte mit Freetz-1.2 bzw. einem
aktuellen Trunk nicht mehr auftreten.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](config%3Faction=diff&version=9.html "Version 9 von oliver: Delete obsolete comments")
<a href="/timeline?from=2011-07-18T09%3A34%3A45Z&amp;precision=second" class="timeline" title="Siehe Journal am 18.07.2011 09:34:45">vor 7 Jahren</a>]{}
[Zuletzt geändert am 18.07.2011 09:34:45]

</div>

</div>

</div>
