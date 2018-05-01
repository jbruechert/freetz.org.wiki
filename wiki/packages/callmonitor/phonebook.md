<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Callmonitor](../callmonitor#Callmonitor)
    1.  [Installation](../callmonitor#Installation)
        1.  [Installation neuer
            Versionen](../callmonitor#InstallationneuerVersionen)
    2.  [Konfiguration](../callmonitor#Konfiguration)
    3.  [Weiterführende Links](../callmonitor#WeiterführendeLinks)
2.  [Konfiguration](config#Konfiguration)
    1.  [Basiskonfiguration](config#Basiskonfiguration)
    2.  [Listeners definieren](config#Listenersdefinieren)
    3.  [Testanruf](config#Testanruf)
    4.  [Fehlersuche](config#Fehlersuche)
3.  [Regeln (Listeners)](listeners#RegelnListeners)
    1.  [Format](listeners#Format)
    2.  [Ereignis-Informationen für
        Aktionen](listeners#Ereignis-InformationenfürAktionen)
    3.  [Formatierung der Ausgaben](listeners#FormatierungderAusgaben)
    4.  [Muster für Ereignisse](listeners#MusterfürEreignisse)
    5.  [Beispiele:](listeners#Beispiele:)
4.  [Ereignisse](events#Ereignisse)
5.  [Aktionen](actions#Aktionen)
    1.  [Benachrichtigen](actions#Benachrichtigen)
    2.  [Wählen, Wecken,
        Konfigurieren](actions#WählenWeckenKonfigurieren)
    3.  [Eigene Aktionen](actions#EigeneAktionen)
    4.  [Liste verfügbarer Aktionen](actions#ListeverfügbarerAktionen)
    5.  [Third-Party Software](actions#Third-PartySoftware)
6.  [Telefonbuch (Callers)](phonebook#TelefonbuchCallers)
7.  [Wartung](maintenance#Wartung)
8.  [Rückwärtssuche](reverse_search#Rückwärtssuche)
9.  [Testanruf](testcall#Testanruf)

</div>

Telefonbuch (Callers)
=====================

Format:

> &lt;Rufnummer mit Vorwahl&gt;` `&lt;Name&gt;(`;` &lt;Adresse&gt;)

Ergebnisse der
<a href="reverse_search.html" class="wiki">Rückwärtssuche</a> können
hier gespeichert werden für schnelleren Zugriff in der Zukunft;
natürlich können auch von Hand Nummer-Name-Paare eingetragen oder
geändert werden

-   49er-Rufnummern (ohne 00, länger als 10 Zeichen) werden erkannt
-   Name des Angerufenen steht zur Verfügung (vor allem für SIP0 bis
    SIP9); man kann die Zuordnung zu Namen im Telefonbuch (Callers)
    vornehmen, entweder direkt für SIP0 bis SIP9 oder für Adressen der
    Form "username@registrar" (das zweite hat den Vorteil, dass man im
    Telefonbuch nichts anpassen muss, wenn man seine SIP-Accounts in
    anderer Reihenfolge einträgt). Beim Start werden Kurznamen für alle
    Accounts generiert und als Vorgabe in die Callers eingetragen.
-   Suchstrategie: Erst Nummer unverändert in den lokalen Telefonbüchern
    (Callers, AVM-Telefonbuch) nachschlagen, dann normalisieren (evtl.
    Orts- /Landesvorwahl davor; SIP\[0-9\] wird zu username@registrar)
    und noch einmal lokal probieren. Dann erst über Rückwärtssuche im
    Internet probieren.

[[[![Callmonitor
Callers](/screenshots/216?width=677&format=raw&height=472)](/screenshots/216?format=raw "Callmonitor Callers")[[Callmonitor
Callers](/screenshots/216 "Callmonitor Callers")]]]\

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](phonebook%3Faction=diff&version=5.html "Version 5 von oliver: Update screenshot link")
<a href="/timeline?from=2011-05-05T07%3A35%3A48Z&amp;precision=second" class="timeline" title="Siehe Journal am 05.05.2011 07:35:48">vor 7 Jahren</a>]{}
[Zuletzt geändert am 05.05.2011 07:35:48]

</div>

</div>

-   Tags
-   [callmonitor](/tags/callmonitor)

</div>
