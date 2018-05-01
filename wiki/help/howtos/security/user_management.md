<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Konfiguration des eingebauten
    Switches](switch_config#KonfigurationdeseingebautenSwitches)
    1.  [Vorwort](switch_config#Vorwort)
    2.  [Vordefinierte
        Switch-Konfigurationen](switch_config#VordefinierteSwitch-Konfigurationen)
    3.  [Anpassungen in der
        ar7.cfg](switch_config#Anpassungeninderar7.cfg)
    4.  [Beispiel](switch_config#Beispiel)
    5.  [Sicherheits-Warnung](switch_config#Sicherheits-Warnung)
    6.  [Kompatibilität](switch_config#Kompatibilität)
2.  [Benutzerverwaltung](user_management#Benutzerverwaltung)
    1.  [Benutzer anlegen](user_management#Benutzeranlegen)
    2.  [Benutzer löschen](user_management#Benutzerlöschen)
    3.  [Manuelle Anpassungen](user_management#ManuelleAnpassungen)
    4.  [Besonderheiten](user_management#Besonderheiten)
3.  [WLAN von LAN trennen mit
    iptables](split_wlan_lan#WLANvonLANtrennenmitiptables)
    1.  [FRITZBox Einstellung](split_wlan_lan#FRITZBoxEinstellung)
    2.  [iptables](split_wlan_lan#iptables)
4.  [Freetz als interner Router mit
    Firewall](router_and_firewall#FreetzalsinternerRoutermitFirewall)
    1.  [Zielgruppe](router_and_firewall#Zielgruppe)
    2.  [Beispielszenario](router_and_firewall#Beispielszenario)
    3.  [Die Fritzbox modden](router_and_firewall#DieFritzboxmodden)
    4.  [Die Fritzbox auf getrennte Netze
        umstellen](router_and_firewall#DieFritzboxaufgetrennteNetzeumstellen)
    5.  [Erstellen der Routen](router_and_firewall#ErstellenderRouten)
    6.  [Die Rückrouten](router_and_firewall#DieRückrouten)
    7.  [Firewall](router_and_firewall#Firewall)
    8.  [FIXME kopierter Post](router_and_firewall#FIXMEkopierterPost)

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
