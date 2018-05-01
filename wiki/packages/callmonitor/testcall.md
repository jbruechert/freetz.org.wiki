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

Testanruf
=========

Nachdem die <a href="listeners.html" class="wiki">Listeners</a>
definiert sind, empfiehlt es sich, sie auf korrekte Funktion zu testen.
Da man nicht immer jede Konfiguration mit echten Anrufen testen kann,
gibt es eine Seite im Web-Interface, die Anrufe simuliert. Dabei
klingeln keine Telefone, es wird lediglich dem CallMonitor ein Anruf
vorgetäuscht, den er wie einen echten Anruf behandelt.

[[[![Callmonitor:
Testanruf](/screenshots/22?width=588&format=raw&height=195)](/screenshots/22?format=raw "Callmonitor: Testanruf")[[Callmonitor:
Testanruf](/screenshots/22 "Callmonitor: Testanruf")]]]\

Die Maske sollte weitgehend selbsterklärend sein. Unter "Ereignis" kann
man einstellen, welches
<a href="listeners.html#Format" class="wiki">Ereignis</a> simuliert
werden soll. Die Quellrufnummer ist diejenige, von der dieses Ereignis
ausgeht und die Zielrufnummer diejenige, die das Ziel des Ereignisses
ist. Man gibt jeweils ein Ereignis mit Rufnummern ein, die zu einem in
den Listeners definierten Muster passen. Nach einem Klick auf
"Testanruf" sollte der Callmonitor nun die zu diesem Listener-Eintrag
gehörende Aktion ausführen. Im Webinterface werden die
Debug-Informationen des Callmonitors angezeigt, die bei einer
eventuellen Fehlersuche helfen.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](testcall%3Faction=diff&version=4.html "Version 4 von oliver")
<a href="/timeline?from=2011-05-05T07%3A39%3A33Z&amp;precision=second" class="timeline" title="Siehe Journal am 05.05.2011 07:39:33">vor 7 Jahren</a>]{}
[Zuletzt geändert am 05.05.2011 07:39:33]

</div>

</div>

-   Tags
-   [callmonitor](/tags/callmonitor)

</div>
