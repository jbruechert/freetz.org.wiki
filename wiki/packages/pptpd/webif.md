<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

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

Das Web-Frontend zum Paket
==========================

Das Interface an sich ist leicht überschaubar
![;-)](../../../chrome/wikiextras-icons-16/smiley-wink.png).

Unter **Einstellungen** sind die Links zu den einzelnen
Konfigurationsdateien zu finden.

Ein Übersicht über die Einstellmöglichkeiten gibt die Dokumantation von
Poptop auf deren
<a href="http://poptop.sourceforge.net/dox/" class="ext-link"><span class="icon">​</span>Homepage</a>.

-   **"pptpd Einstellungen bearbeiten"** editiert die Datei
    <a href="http://poptop.sourceforge.net/dox/pptpd.conf.txt" class="ext-link"><span class="icon">​</span>pptpd.conf</a>
    -   Pfadangaben zum Binary sowie zur Konfigurations-Datei
    -   mögliche Debug-Infos einschalten
    -   Server-IP festlegen (Standard: localip 192.168.178.1)
    -   IP-Bereich angemeldeter Rechner festlegen (Standard: remoteip
        192.168.178.210-229 )
    -   Sonstiges
-   **"PPPD Einstellungen bearbeiten"** editiert die Datei
    <a href="http://poptop.sourceforge.net/dox/options.pptpd.txt" class="ext-link"><span class="icon">​</span>options.pptpd</a>
    -   Name des PPTP-Server (Standard: fritzbox)
    -   Angabe, welche Protokolle zugelassen sind
    -   DNS-Server für Clients festlegen (Standard: ms-dns
        192.168.178.1)
    -   Sonstiges
-   **"Password bearbeiten"** editiert die Datei
    <a href="http://poptop.sourceforge.net/dox/chap-secrets.txt" class="ext-link"><span class="icon">​</span>chap-secrets</a>
    -   verwaltet berechtigte Benutzer sowie deren Passwörter

[[[![pptpd
Einstellungen](/screenshots/38?width=800&format=raw&height=511)](/screenshots/38?format=raw "pptpd Einstellungen")[pptpd
Einstellungen]]]

Portweiterleitung
-----------------

Um sich schließlich von außen auf den PPTP-Server verbinden zu können,
muss natürlich eine Portweiterleitung auf die IP der FRITZBox
eingerichtet werden.

``` {.wiki}
Protokoll: TCP  Port: 1723
Protokoll: GRE  (keine Portangabe nötig)
```

Siehe dazu auch folgende Paketen:

-   <a href="../virtualip.html" class="wiki">Virtual IP</a>
-   <a href="../avm-firewall.html" class="wiki">AVM Firewall CGI</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](webif%3Faction=diff&version=6.html "Version 6 von oliver: Align screenshot")
<a href="/timeline?from=2011-07-18T09%3A33%3A05Z&amp;precision=second" class="timeline" title="Siehe Journal am 18.07.2011 09:33:05">vor 7 Jahren</a>]{}
[Zuletzt geändert am 18.07.2011 09:33:05]

</div>

</div>

</div>
