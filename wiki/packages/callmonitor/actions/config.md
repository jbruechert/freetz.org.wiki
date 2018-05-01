<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Portforwarding](config.html#Portforwarding)
2.  [WLAN](config.html#WLAN)
3.  [DECT](config.html#DECT)
4.  [SIP](config.html#SIP)
5.  [Rufumleitung](config.html#Rufumleitung)
6.  [Abfragen von
    Konfigurationswerten](config.html#AbfragenvonKonfigurationswerten)

</div>

FritzBox-Konfiguration
======================

Mit der Aktion `config` aus der `config.sh` (seit Callmonitor 1.8)
lassen sich einige Funktionen in der Konfiguration der FritzBox
umstellen.

Portforwarding
--------------

Das Portforwarding kann aktiviert und deaktiviert werden.

``` {.wiki}
Syntax:
  config forward <NUMMER> <on|off|toggle>
    
    NUMMER                 Nummer des Portforwardings (beginnend bei 1)
    on|off|toggle          an- bzw. abschalten des Portforwardings: an, aus,
                           an-/abschalten des Forwardings abhängig der bereits
                           erfolgten Einstellung
```

Beispiele:

<div class="code">

    config forward 1 on     # 1. Portforwarding aktivieren
    config forward 3 off    # 3. Portforwarding deaktivieren
    config forward 5 toggle # 5. Portforwarding an-/abschalten

</div>

WLAN
----

Das WLAN kann aktiviert und deaktiviert werden.

``` {.wiki}
Syntax:
  config wlan [2.4|5|guest] <on|off>
    
    2.4|5                  gewünschtes Frequenzband: 2,4 oder 5 GHz
    guest                  Gast-WLAN schalten (seit Version 1.20.1)
    on|off                 an- bzw. abschalten des WLANs
```

Fehlt die Angabe des Frequenzbandes, werden beide geschaltet, aber nur
das 2,4er abgefragt.

Beispiele:

<div class="code">

    config wlan off      # WLAN aus
    config wlan on       # WLAN an
    config wlan 2.4 off  # WLAN im 2,4-GHz-Band aus
    config wlan 5 on     # 5-GHz-WLAN an

</div>

DECT
----

DECT kann aktiviert und deaktiviert werden.

``` {.wiki}
Syntax:
  config dect <on|off>
    
    on|off                 an- bzw. abschalten der DECT-Hardware
```

Beispiele:

<div class="code">

    config dect off      # DECT aus
    config dect on       # DECT an

</div>

SIP
---

Die SIP-Accounts können aktiviert und deaktiviert werden.

``` {.wiki}
Syntax:
  config sip <NUMMER> <on|off>
    
    NUMMER                 Nummer des SIP-Accounts (beginnend bei 1)
    on|off                 an- bzw. abschalten des SIP-Accounts
```

Beispiele:

<div class="code">

    config sip 4 on      # 4. SIP-Account aktivieren
    config sip 2 off     # 2. SIP-Account deaktivieren

</div>

Rufumleitung
------------

(De-)Aktivierung der Rufumleitungen. (Seit Version 1.8.2) Unterstützt
werden momentan nur Rufumleitungen des Typs "Anrufe von Rufnummer xy",
nicht aber "Alle Anrufe an Fon X".

``` {.wiki}
Syntax
  config diversion <NUMMER> <on|off>
    
    NUMMER                 Nummer der Rufumleitung (beginnend bei 1)
    on|off                 an- bzw. abschalten der Rufumleitung
```

Abfragen von Konfigurationswerten
---------------------------------

(seit Version 1.9.1)

Einfach beim config-Aufruf den Wert weglassen:

<div class="code">

    config sip 2
    config diversion 1
    config forward 3
    config wlan

</div>

Ausgabe ist einer der Werte "on", "off" oder "error" (wenn z.B. die
Wahlregel nicht existiert).

Alternative
===========

In neueren Firmware-Versionen ist der Callmonitor nicht unbedingt
erforderlich, um die Funktionen anzuzeigen oder zu ändern. Alternativ
lassen sich diese mit dem
<a href="http://wehavemorefun.de/fritzbox/index.php/Ctlmgr_ctl" class="ext-link"><span class="icon">​</span>ctlmgr_ctl</a>
von AVM bearbeiten.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](config%3Faction=diff&version=9.html "Version 9 von buehmann")
<a href="/timeline?from=2012-11-01T12%3A12%3A28Z&amp;precision=second" class="timeline" title="Siehe Journal am 01.11.2012 12:12:28">vor 5 Jahren</a>]{}
[Zuletzt geändert am 01.11.2012 12:12:28]

</div>

</div>

</div>
