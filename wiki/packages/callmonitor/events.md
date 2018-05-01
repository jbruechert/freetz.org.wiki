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

Ereignisse
==========

Ein erfolgreicher eingehender Anruf erzeugt nacheinander folgende
Ereignisse (analog für ausgehende Anrufe mit `out:*`):

1.  in:request
2.  in:connect
3.  in:disconnect

Ein Anruf, der abgebrochen wird, bevor die Gegenseite ihn annimmt,
erzeugt folgende Ereignisse:

1.  in:request
2.  in:cancel

Die Ereignisse sind nicht direkt die Rohereignisse, wie sie an der
JFritz-Schnittstelle (Port 1012) sichtbar sind, sondern entstehen aus
diesen (bei gleicher ID) mit Hilfe eines endlichen Automaten (an den
Kanten sind oben die Eingangsereignisse angegeben, unten die
Ausgangsereignisse; das Ereignis `in:accept` wird nur intern benutzt):

[[[![CallMonitor:
Ereignisse](/screenshots/36?width=490&format=raw&height=465)](/screenshots/36?format=raw "CallMonitor: Ereignisse")[CallMonitor:
Ereignisse]]]

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](events%3Faction=diff&version=2.html "Version 2 von buehmann")
<a href="/timeline?from=2010-05-27T15%3A00%3A13Z&amp;precision=second" class="timeline" title="Siehe Journal am 27.05.2010 15:00:13">vor 8 Jahren</a>]{}
[Zuletzt geändert am 27.05.2010 15:00:13]

</div>

</div>

-   Tags
-   [callmonitor](/tags/callmonitor)

</div>
