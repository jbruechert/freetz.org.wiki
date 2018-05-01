<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Virtual IP
==========

[[[![VirtualIP:
Einstellungen](/screenshots/61?width=319&format=raw&height=234)](/screenshots/61?format=raw "VirtualIP: Einstellungen")[[VirtualIP:
Einstellungen](/screenshots/61 "VirtualIP: Einstellungen")]]] **Virtual
IP** ist eine Erweiterung für Freetz, die es ermöglicht, eine virtuelle
IP auf der Box anzulegen. Das Paket ist über das Freetz Webinterface
konfigurierbar. Anfangs wurde diese virtuelle IP genutzt um
Portfreigaben auf die Box im AVM Webinterface anlegen zu können.

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) VORSICHT ![/!\\](../../chrome/wikiextras-icons-16/exclamation.png)
----------------------------------------------------------------------------------------------------------------------------

Dieses Package wird nicht mehr supported und es sollte stattdessen
"<a href="avm-firewall.html" class="wiki">AVM-Firewall</a>" verwendet
werden.

Portfreigaben auf virtuelle IPs mit Firmwares (&gt; 04.57) funktinieren
nicht mehr zuverlässig. Bei manchen Firmwares (&gt; 04.80) ist die Box
teilweise nicht mehr per Netzwerk erreichbar sobald eine virtuelle IP
eingerichtet wurde. Der ATA-Modus macht weniger Probleme wie der
DSL-Modus.

Weitereführende Links dazu:

-   <a href="http://www.ip-phone-forum.de/showthread.php?t=174245" class="ext-link"><span class="icon">​</span>IPPF: Bei welchen Boxen funktioniert Virtual IP (nicht mehr)?</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=159266" class="ext-link"><span class="icon">​</span>IPPF: Port-Freigabe auf die Box ist so möglich! Virtual-IP überflüssig?!?</a>

Einrichtung
-----------

-   **Starttyp**: "Automatisch", wenn *VirtualIP* nach einem Reboot auch
    automatisch aktiv werden soll.
-   **Virtuelle IP-Adresse**: Die zusätzliche IP, unter der die Box
    erreichbar sein soll.
-   **Subnetzmaske**: Die dazu passende
    <a href="http://de.wikipedia.org/wiki/Subnetz" class="ext-link"><span class="icon">​</span>Subnetz</a>-Maske
    (ggf. auch den
    <a href="http://en.wikipedia.org/wiki/Subnet_mask" class="ext-link"><span class="icon">​</span>englischen</a>
    bzw.
    <a href="http://de.wikipedia.org/wiki/Subnetz" class="ext-link"><span class="icon">​</span>deutschen</a>
    Wikipedia-Artikel konsultieren)
-   **Interface**: Normalerweise "eth0:1" wenn die Box auch die
    DSL-Einwahl vornimmt, bzw. "dsl:0" im ATA-Modus. Im Zweifelsfall ein
    wenig probieren.

Fragen und Diskussionen zu diesem Package kann man auch
<a href="http://www.ip-phone-forum.de/showthread.php?t=111623" class="ext-link"><span class="icon">​</span>hier</a>
stellen/führen.

Bekannte Probleme und Bugs
--------------------------

### dsld-Syslogmeldung

Fehlermeldung im Syslog:

``` {.wiki}
user.err dsld[1243]: internet: 192.168.178.253 not an intern host, forwardrule "tcp 0.0.0.0:85 192.168.178.253:85 0 # Test" ignored
```

AVM hat im **dsld**, der sich um DSL und die Portweiterleitungen
kümmert, einen Schutz eingebaut, der eine Weiterleitung auf die FritzBox
eigenen IPs verhindert.

### Probleme mit OpenVPN / UDP

Eine Weiterleitung für OpenVPN bzw. für einen UDP-Port scheint Probleme
zu machen. Bei einigen funktioniert es jedenfalls nicht.

### Probleme mit IPTV

Bei aktiver Virtual IP wird das TV Signal nicht mehr an den
Mediareceiver weitergeleitet.

### Probleme mit dem SIP-Registrar Modus

Nutzt man eine Fritzbox auf der virtual-ip läuft als Registrar scheitern
VoIP Telefonate am SIP Client. Ausgehende Pakete werden korrekt an den
Registrar übertragen, jedoch wartet der Client auf Pakete von der
virtuellen IP - vergebens. Deaktiviert man virtual-ip und ruft
'voipcfgchanged' auf funktioniert alles korrekt. Getestet mit Firmware
4.80 und Freetz 1.1.3.

------------------------------------------------------------------------

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](virtualip%3Faction=diff&version=16.html "Version 16 von cuma: closes #1575")
<a href="/timeline?from=2012-11-11T04%3A30%3A17Z&amp;precision=second" class="timeline" title="Siehe Journal am 11.11.2012 04:30:17">vor 5 Jahren</a>]{}
[Zuletzt geändert am 11.11.2012 04:30:17]

</div>

</div>

-   Tags
-   [cgi](/tags/cgi)
-   [network](/tags/network)
-   [packages](../packages.html)
-   [routing](/tags/routing)
-   [überarbeiten](/tags/%C3%BCberarbeiten)

</div>
