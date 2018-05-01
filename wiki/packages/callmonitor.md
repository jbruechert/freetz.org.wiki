<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Callmonitor](callmonitor.html#Callmonitor)
    1.  [Installation](callmonitor.html#Installation)
        1.  [Installation neuer
            Versionen](callmonitor.html#InstallationneuerVersionen)
    2.  [Konfiguration](callmonitor.html#Konfiguration)
    3.  [Weiterführende Links](callmonitor.html#WeiterführendeLinks)
2.  [Konfiguration](callmonitor/config.html#Konfiguration)
    1.  [Basiskonfiguration](callmonitor/config.html#Basiskonfiguration)
    2.  [Listeners
        definieren](callmonitor/config.html#Listenersdefinieren)
    3.  [Testanruf](callmonitor/config.html#Testanruf)
    4.  [Fehlersuche](callmonitor/config.html#Fehlersuche)
3.  [Regeln (Listeners)](callmonitor/listeners.html#RegelnListeners)
    1.  [Format](callmonitor/listeners.html#Format)
    2.  [Ereignis-Informationen für
        Aktionen](callmonitor/listeners.html#Ereignis-InformationenfürAktionen)
    3.  [Formatierung der
        Ausgaben](callmonitor/listeners.html#FormatierungderAusgaben)
    4.  [Muster für
        Ereignisse](callmonitor/listeners.html#MusterfürEreignisse)
    5.  [Beispiele:](callmonitor/listeners.html#Beispiele:)
4.  [Ereignisse](callmonitor/events.html#Ereignisse)
5.  [Aktionen](callmonitor/actions.html#Aktionen)
    1.  [Benachrichtigen](callmonitor/actions.html#Benachrichtigen)
    2.  [Wählen, Wecken,
        Konfigurieren](callmonitor/actions.html#WählenWeckenKonfigurieren)
    3.  [Eigene Aktionen](callmonitor/actions.html#EigeneAktionen)
    4.  [Liste verfügbarer
        Aktionen](callmonitor/actions.html#ListeverfügbarerAktionen)
    5.  [Third-Party
        Software](callmonitor/actions.html#Third-PartySoftware)
6.  [Telefonbuch
    (Callers)](callmonitor/phonebook.html#TelefonbuchCallers)
7.  [Wartung](callmonitor/maintenance.html#Wartung)
8.  [Rückwärtssuche](callmonitor/reverse_search.html#Rückwärtssuche)
9.  [Testanruf](callmonitor/testcall.html#Testanruf)

</div>

Callmonitor
===========

Der Callmonitor ermöglicht es, bei eingehenden Anrufen auf einer
FritzBox beliebige
<a href="callmonitor/actions.html" class="wiki">Aktionen</a>
auszuführen, abhängig davon, wer wen anruft. Beliebt sind das Senden von
Benachrichtigungen an verschiedenste Arten von "Boxen" (TV/Sat-Receiver,
Spielekonsolen, PCs) oder das Aufwecken von Geräten (Wake on LAN).

Dabei kann über eine Rückwärtssuche in Internet-Telefonbüchern oft auch
der Name des Anrufers angezeigt werden.

Das Besondere an diesem Callmonitor (leider gibt es viele Projekte mit
ähnlichem Namen) ist, dass er komplett auf der Fritzbox läuft; es ist
also nicht nötig, weitere Rechner eingeschaltet zu haben.

Installation
------------

[[[![Callmonitor
WebInterface](/screenshots/6?width=200&format=raw&height=145)](/screenshots/6?format=raw "Callmonitor WebInterface")[[Callmonitor
WebInterface](/screenshots/6 "Callmonitor WebInterface")]]] Der
Callmonitor ist als Paket im Rahmen von
<a href="../WikiStart.html" class="wiki">Freetz</a>
(<a href="http://www.ip-phone-forum.de/showthread.php?t=85371" class="ext-link"><span class="icon">​</span>Forum</a>)
realisiert, und kann bei dessen Installation einfach ausgewählt werden.

Das Callmonitor-Paket kann nicht als
<a href="../help/howtos/development/install_addon.html" class="wiki">Addon-Paket installiert</a>
werden.

### Installation neuer Versionen

Bitte beachtet: Mit Freetz 1.1 können nur Callmonitor-Version bis 1.15
eingesetzt werden. Callmonitor 1.15.1 und höher benötigen Änderungen,
die in Freetz 1.2 oder der Freetz-Entwicklerversion enthalten sind.

Zum Einbinden der aktuellsten Version aus der Entwicklerversion in
Freetz 1.2 kann man so vorgehen (im Wurzelverzeichnis von Freetz):

``` {.wiki}
svn switch http://svn.freetz.org/trunk/make/callmonitor/callmonitor.mk make/callmonitor/callmonitor.mk
```

Konfiguration
-------------

Zur Konfiguration gibt es im Web-Interface von Freetz mehrere neue
Seiten, darunter:

-   <a href="callmonitor/config.html" class="wiki">Pakete/Callmonitor</a>:
    Optionen zum Startverhalten, zur
    <a href="callmonitor/reverse_search.html" class="wiki">Rückwärtssuche</a>
    etc.
-   <a href="callmonitor/listeners.html" class="wiki">Einstellungen/Regeln</a>:
    Die <a href="callmonitor/actions.html" class="wiki">Aktionen</a>,
    die bei bestimmten Mustern von Quell- und Zielrufnummer ausgeführt
    werden sollen.
-   <a href="callmonitor/phonebook.html" class="wiki">Einstellungen/Telefonbuch</a>:
    Das dauerhaft (im Flash) gespeicherte Telefonbuch. Dies kann
    zusätzlich zum AVM-Telefonbuch verwendet werden.

Außerdem lässt sich über das Web-Interface die Regelmenge mit
vorgetäuschten
<a href="callmonitor/testcall.html" class="wiki">Testanrufen</a> testen
(es wird bei euch nicht klingeln; die Testanrufe sieht nur der
Callmonitor). Das ist recht praktisch bei der Fehlersuche. Es existiert
außerdem noch eine Seite zur
<a href="callmonitor/maintenance.html" class="wiki">Wartung</a> des
Telefonbuchs.

Weiterführende Links
--------------------

-   <a href="callmonitor/faq.html" class="wiki">FAQ</a>
-   <a href="http://sourceforge.net/projects/callmonitor/" class="ext-link"><span class="icon">​</span>Entwicklungsseite bei Sourceforge</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=191723" class="ext-link"><span class="icon">​</span>Forumsseite für Fragen und Diskussionen</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](callmonitor%3Faction=diff&version=16.html "Version 16 von buehmann")
<a href="/timeline?from=2013-02-04T08%3A53%3A25Z&amp;precision=second" class="timeline" title="Siehe Journal am 04.02.2013 08:53:25">vor 5 Jahren</a>]{}
[Zuletzt geändert am 04.02.2013 08:53:25]

</div>

</div>

-   Tags
-   [packages](../packages.html)
-   [phone](/tags/phone)

</div>
