<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Konfiguration des eingebauten
    Switches](switch_config.html#KonfigurationdeseingebautenSwitches)
    1.  [Vorwort](switch_config.html#Vorwort)
    2.  [Vordefinierte
        Switch-Konfigurationen](switch_config.html#VordefinierteSwitch-Konfigurationen)
    3.  [Anpassungen in der
        ar7.cfg](switch_config.html#Anpassungeninderar7.cfg)
    4.  [Beispiel](switch_config.html#Beispiel)
    5.  [Sicherheits-Warnung](switch_config.html#Sicherheits-Warnung)
    6.  [Kompatibilität](switch_config.html#Kompatibilität)
2.  [Benutzerverwaltung](user_management.html#Benutzerverwaltung)
    1.  [Benutzer anlegen](user_management.html#Benutzeranlegen)
    2.  [Benutzer löschen](user_management.html#Benutzerlöschen)
    3.  [Manuelle Anpassungen](user_management.html#ManuelleAnpassungen)
    4.  [Besonderheiten](user_management.html#Besonderheiten)
3.  [WLAN von LAN trennen mit
    iptables](split_wlan_lan.html#WLANvonLANtrennenmitiptables)
    1.  [FRITZBox Einstellung](split_wlan_lan.html#FRITZBoxEinstellung)
    2.  [iptables](split_wlan_lan.html#iptables)
4.  [Freetz als interner Router mit
    Firewall](router_and_firewall.html#FreetzalsinternerRoutermitFirewall)
    1.  [Zielgruppe](router_and_firewall.html#Zielgruppe)
    2.  [Beispielszenario](router_and_firewall.html#Beispielszenario)
    3.  [Die Fritzbox
        modden](router_and_firewall.html#DieFritzboxmodden)
    4.  [Die Fritzbox auf getrennte Netze
        umstellen](router_and_firewall.html#DieFritzboxaufgetrennteNetzeumstellen)
    5.  [Erstellen der
        Routen](router_and_firewall.html#ErstellenderRouten)
    6.  [Die Rückrouten](router_and_firewall.html#DieRückrouten)
    7.  [Firewall](router_and_firewall.html#Firewall)
    8.  [FIXME kopierter
        Post](router_and_firewall.html#FIXMEkopierterPost)

</div>

WLAN von LAN trennen mit iptables
=================================

Diese Anleitung erklärt, wie man den Zugriff vom WLAN der FRZITZBox
beschränken kann, um z. B. das WLAN für jeden zugänglich zu machen, ohne
das interne LAN oder die FRITZBox selbst zu gefährden.

FRITZBox Einstellung
--------------------

Zuerst muss im FRITZBox-Webinterface unter *System →
Netzwerkeinstellungen → IP-Adressen* die Option *"Alle Computer befinden
sich im selben IP-Netzwerk"* deaktiviert sein (siehe auch
[Screenshot](/screenshots/48 "Einstellungen für separate Netzwerke (Fritz!Box 7050)")).
Dabei werden nicht nur die Netze getrennt, es entsteht auch ein neues
Interface *wlan*.

iptables
--------

Jetzt können die Regeln für iptables gesetzt werden. Dies sind einfache
Befehle, die auf der Kommandozeile per *telnet* oder *ssh* ausgeführt
werden. Sollen sie dauerhaft bestehen bleiben, kann man sie z.B. einfach
in die `/var/flash/debug.cfg` schreiben.

### Netzwerk sichern

<div class="code">

    iptables -A FORWARD -i wlan -o dsl -j ACCEPT
    iptables -A FORWARD -i wlan -j DROP

</div>

Damit wird das interne Netz geschützt, die Box selbst jedoch nicht.

<div class="code">

    iptables -A INPUT -i wlan -p tcp -j DROP
    iptables -A INPUT -i wlan -p udp -j DROP

</div>

Jetzt ist auch der Zugriff per TCP/UDP auf die Box blockiert, sie
antwortet dennoch auf Pings.

### Zugriffe erlauben

Allerdings ist jetzt auch der DNS-Server nicht mehr erreichbar und die
Computer im WLAN können keine Domainnamen (z. B. *www.wikipedia.org*
anstatt 145.97.39.155) mehr aufrufen.

Die Regeln werden von iptables der Reihe nach abgearbeitet. Die Option
**-A** in den vorigen Befehlen steht für *append*, d. h. die Regeln
wurden am *Ende der Liste* eingefügt.

Mit **-I** (für *insert*) kann man nun Regeln an den *Beginn der Liste*
setzen, um Ausnahmen für bestimmte Dienste einzurichten, z. B. für den
DNS-Server via TCP und UDP.

<div class="code">

    iptables -I INPUT -i wlan -p tcp --dport 53 -j ACCEPT
    iptables -I INPUT -i wlan -p udp --dport 53 -j ACCEPT

</div>

Danach können Computer im WLAN wie gewohnt die Internetverbindung
benutzen ohne Zugriff auf das Webinterface der Box oder Computer im LAN
zu haben.

Der Zugriff auf die Box lässt sich beliebig nach dem Schema

<div class="code">

    iptables -I INPUT -i wlan -p <Protokoll> --dport <Port> -j ACCEPT

</div>

erweitern.

### Beispiele

<div class="code">

    # ssh
    iptables -I INPUT -i wlan -p tcp --dport 22 -j ACCEPT
    # OpenVPN
    iptables -I INPUT -i wlan -p udp --dport 1194 -j ACCEPT

</div>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](split_wlan_lan%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-22T14%3A44%3A19Z&amp;precision=second" class="timeline" title="Siehe Journal am 22.09.2008 14:44:19">vor 9 Jahren</a>]{}
[Zuletzt geändert am 22.09.2008 14:44:19]

</div>

</div>

</div>
