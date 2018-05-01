<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Callmonitor](../callmonitor.html#Callmonitor)
    1.  [Installation](../callmonitor.html#Installation)
        1.  [Installation neuer
            Versionen](../callmonitor.html#InstallationneuerVersionen)
    2.  [Konfiguration](../callmonitor.html#Konfiguration)
    3.  [Weiterführende Links](../callmonitor.html#WeiterführendeLinks)
2.  [Konfiguration](config.html#Konfiguration)
    1.  [Basiskonfiguration](config.html#Basiskonfiguration)
    2.  [Listeners definieren](config.html#Listenersdefinieren)
    3.  [Testanruf](config.html#Testanruf)
    4.  [Fehlersuche](config.html#Fehlersuche)
3.  [Regeln (Listeners)](listeners.html#RegelnListeners)
    1.  [Format](listeners.html#Format)
    2.  [Ereignis-Informationen für
        Aktionen](listeners.html#Ereignis-InformationenfürAktionen)
    3.  [Formatierung der
        Ausgaben](listeners.html#FormatierungderAusgaben)
    4.  [Muster für Ereignisse](listeners.html#MusterfürEreignisse)
    5.  [Beispiele:](listeners.html#Beispiele:)
4.  [Ereignisse](events.html#Ereignisse)
5.  [Aktionen](actions.html#Aktionen)
    1.  [Benachrichtigen](actions.html#Benachrichtigen)
    2.  [Wählen, Wecken,
        Konfigurieren](actions.html#WählenWeckenKonfigurieren)
    3.  [Eigene Aktionen](actions.html#EigeneAktionen)
    4.  [Liste verfügbarer
        Aktionen](actions.html#ListeverfügbarerAktionen)
    5.  [Third-Party Software](actions.html#Third-PartySoftware)
6.  [Telefonbuch (Callers)](phonebook.html#TelefonbuchCallers)
7.  [Wartung](maintenance.html#Wartung)
8.  [Rückwärtssuche](reverse_search.html#Rückwärtssuche)
9.  [Testanruf](testcall.html#Testanruf)

</div>

Rückwärtssuche
==============

Die Rückwärtssuche wird in der
<a href="config.html" class="wiki">Basiskonfiguration</a> des
Callmonitors eingestellt. Sie wird bei einem der folgenden Dienste
durchgeführt:

-   <a href="http://telefonbuch.de/" class="ext-link"><span class="icon">​</span>http://telefonbuch.de/</a>
-   <a href="http://inverssuche.de/" class="ext-link"><span class="icon">​</span>http://inverssuche.de/</a>
-   <a href="http://goyellow.de/" class="ext-link"><span class="icon">​</span>http://goyellow.de/</a>
-   <a href="http://11880.com/" class="ext-link"><span class="icon">​</span>http://11880.com/</a>
-   <a href="http://www.dasoertliche.de/" class="ext-link"><span class="icon">​</span>http://www.dasoertliche.de/</a>
-   <a href="http://tel.search.ch/" class="ext-link"><span class="icon">​</span>http://tel.search.ch/</a>
-   <a href="http://www.das-telefonbuch.at/" class="ext-link"><span class="icon">​</span>http://www.das-telefonbuch.at/</a>
-   <a href="http://www.anywho.com/" class="ext-link"><span class="icon">​</span>http://www.anywho.com/</a>

Optional kann eine zusätzliche Suche bei Google nach dem Ortsnetz des
Anrufers durchgeführt werden. Das Ergebnis dieser Suche wird nur
verwendet, wenn die volle Rückwärtssuche kein Ergebnis liefert.

-   Bei ausgehenden Anrufen wird für die angerufene Nummer ggf. eine
    Anfrage durchgeführt, nicht für die eigene.
-   Rückwärtssuche mit dauerhaftem (im Flash), flüchtigen (im RAM) oder
    ohne Caching möglich

[[[![Callmonitor:
Rückwärtssuche](/screenshots/23?width=500&format=raw&height=295)](/screenshots/23?format=raw "Callmonitor: Rückwärtssuche")[[Callmonitor:
Rückwärtssuche](/screenshots/23 "Callmonitor: Rückwärtssuche")]]]\

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](reverse_search%3Faction=diff&version=7.html "Version 7 von oliver")
<a href="/timeline?from=2011-05-05T07%3A39%3A13Z&amp;precision=second" class="timeline" title="Siehe Journal am 05.05.2011 07:39:13">vor 7 Jahren</a>]{}
[Zuletzt geändert am 05.05.2011 07:39:13]

</div>

</div>

-   Tags
-   [callmonitor](/tags/callmonitor)

</div>
