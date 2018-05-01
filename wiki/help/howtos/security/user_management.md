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

Benutzerverwaltung
==================

Benutzer anlegen
----------------

Nehmen wir an, der neue Benutzer soll *picard* heißen. Benutzer *root*
macht dann Folgendes:

### Freetz

<div class="code">

    # Benutzer hinzufügen
    adduser picard
    # in buffer speichern ???
    # Persistent speichern
    modsave flash

</div>

### ds-mod

<div class="code">

    # Benutzer hinzufügen
    echo "picard:*" >> /tmp/flash/shadow.save
    # Persistent speichern
    modsave flash
    # Alle Benutzer neu laden, fehlende Heimverzeichnisse erzeugen
    modpasswd load
    # Paßwort vergeben (wird automatisch persistent gespeichert)
    modpasswd picard
    # Test
    login picard

</div>

Benutzer löschen
----------------

Jetzt der umgekehrte Weg - Benutzer *picard* soll wieder weg. Benutzer
*root* macht dann Folgendes:

### Freetz

<div class="code">

    # Benutzer löschen
    deluser picard
    # Persistent speichern
    modsave flash

</div>

### ds-mod

<div class="code">

    # Heimverzeichnis löschen
    rm -rf /mod/home/picard
    # Temporäre Datei mit gelöschtem Benutzer erzeugen
    grep -v '^picard:' /tmp/flash/shadow.save > /tmp/deleted-user
    # Benutzerdatei überschreiben
    mv /tmp/deleted-user /tmp/flash/shadow.save
    # Persistent speichern
    modsave flash
    # Alle Benutzer neu laden (jetzt einen weniger)
    modpasswd load
    # Test (schlägt mit "Login incorrect" bei PW-Eingabe fehl)
    login picard

</div>

Manuelle Anpassungen
--------------------

Um z.B. die UID anzupassen geht man nach dem erfolgreichen Anlegen wie
oben beschrieben, wie folgt vor:

-   Datei /tmp/passwd bearbeiten
-   modsave flash
-   modsave

Besonderheiten
--------------

### Dropbear

In Freetz akzeptiert Dropbear standardmäßig nur Logins des Benutzers
`root`. Wer auch Anmeldungen anderer Benutzer ermöglichen will, muss auf
der Freetz-Weboberfläche die Option "Login nur für root erlauben"
deaktivieren. Das Entfernen des Patches
`make/dropbear/patches/100-root-login-only.patch` ist - anders als in
früheren Versionen - nicht mehr nötig.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](user_management%3Faction=diff&version=6.html "Version 6 von Simon")
<a href="/timeline?from=2013-09-03T19%3A48%3A36Z&amp;precision=second" class="timeline" title="Siehe Journal am 03.09.2013 19:48:36">vor 4 Jahren</a>]{}
[Zuletzt geändert am 03.09.2013 19:48:36]

</div>

</div>

-   Tags
-   [howtos](/tags/howtos)
-   [security](/tags/security)
-   [user](/tags/user)

</div>
