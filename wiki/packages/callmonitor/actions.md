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
4.  [Aktionen](actions#Aktionen)
    1.  [Benachrichtigen](actions#Benachrichtigen)
    2.  [Wählen, Wecken,
        Konfigurieren](actions#WählenWeckenKonfigurieren)
    3.  [Eigene Aktionen](actions#EigeneAktionen)
    4.  [Liste verfügbarer Aktionen](actions#ListeverfügbarerAktionen)
    5.  [Third-Party Software](actions#Third-PartySoftware)
5.  [Telefonbuch (Callers)](phonebook#TelefonbuchCallers)
6.  [Wartung](maintenance#Wartung)
7.  [Rückwärtssuche](reverse_search#Rückwärtssuche)
8.  [Testanruf](testcall#Testanruf)

</div>

Aktionen
========

Aktionen werden anhand von Regeln ausgeführt, die in den sogenannten
<a href="listeners.html" class="wiki">Listeners</a> definiert sind.
Dabei kann beliebiger der FritzBox bekannter Shell-Code
(Programme/Befehle) ausgeführt werden. Die Aktionen müssen im Listener
als Parameter &lt;action&gt; übergeben werden (siehe Beispielbild unten
für die Aktion *dboxpopup*), wobei
<a href="listeners#ereignis-informationen_fuer_aktionen" class="wiki">Umgebungsvariablen</a>
mit Informationen über den auslösenden Anruf verwendet werden können.

Einige Standardfunktionen werden direkt vom callmonitor bereitgestellt
und sind im Folgenden beschrieben. Mit dem Script *callaction* lassen
sich alle Callmonitor-Aktionen von außerhalb (z.B. von der Kommandozeile
zum Testen) aus aufrufen.

Wenn man in Verbindung mit *checkmaild* neu eingetroffene Emails auf
einem VDR ausgeben will, kann man das machen, indem man die Datei
`/var/mod/etc/maillog.cfg` z.B. wie folgt anlegt:

<div class="code">

    #!/bin/sh
    # neue Email empfangen
    if [ "$1" = "0" ];
    then
       callaction vdr m741 "Am $6 um $7 Uhr schrieb $8: $9"
    fi

</div>

Hintergrundinfos zur Datei `maillog.cfg` und dem checkmaild Paket kann
man auch hier im Wiki unter
<a href="../checkmaild.html" class="wiki">checkmaild</a> nachlesen.

Benachrichtigen
---------------

Benachrichtigungen sind dafür da, eingehende und/oder verpasste Anrufe
über verschiedene Kommunikationswege und auf verschiedenen Geräten zu
signalisieren.

Die vorgegebenen Standardtexte der Funktionen können an die
<a href="adapt_messages.html" class="wiki">eigenen Bedürfnisse angepasst</a>
werden.

Funktionen, die auf
<a href="actions/getmsg.html" class="wiki">getmsg</a> basieren:

-   <a href="actions/relook.html" class="wiki">DGStation Relook 400S</a>
-   <a href="actions/dbox.html" class="wiki">DBox</a>
-   <a href="actions/dreambox.html" class="wiki">DreamBox</a>
-   <a href="actions/xbox.html" class="wiki">XBox</a>
-   <a href="actions/musicpal.html" class="wiki">Freecom MusicPal</a>

Falls nötig, können beim Aufruf auch
<a href="actions/password.html" class="wiki">Passwörter und Benutzernamen</a>
angegeben werden.

Funktionen, die auf
<a href="actions/rawmsg.html" class="wiki">rawmsg</a> basieren:

-   <a href="actions/soundbridge.html" class="wiki">SoundBridge</a> von
    Roku
-   <a href="actions/vdr.html" class="wiki">VDR</a>
-   <a href="actions/yac.html" class="wiki">YAC</a>: Yet Another Caller
    ID Program

Benachrichtung auf ganz anderem Wege:

-   <a href="actions/mail.html" class="wiki">mailmessage</a>:
    Benachrichtigung per Mail
-   <a href="actions/samsung.html" class="wiki">Samsung TV</a>:
    Benachrichtigung SOAP-Nachricht
-   <a href="actions/snarl.html" class="wiki">Snarl</a>:
    Benachrichtigung für Snarl

Wählen, Wecken, Konfigurieren
-----------------------------

-   <a href="actions/dial.html" class="wiki">Wählhilfe</a>: Ansprechen
    der Wählhilfe der FritzBox
-   <a href="actions/wol.html" class="wiki">WOL</a>: Wake on LAN
-   <a href="actions/config.html" class="wiki">Fritz!Box-Konfiguration</a>:
    WLAN, SIP, Portforwarding ein- und ausschalten

Eigene Aktionen
---------------

Mit den beiden Basisfunktionen *getmsg* und *rawmsg* können auf den
Zielmaschinen nahezu beliebige Funktionen ausgeführt werden — sofern sie
dort entsprechend realisiert sind (Start über den Webserver oder
Lauschen an einem TCP-Port).

-   <a href="actions/getmsg.html" class="wiki">getmsg</a>:
    HTTP-GET-Requests
-   <a href="actions/rawmsg.html" class="wiki">rawmsg</a>: Nachrichten
    über "rohe" TCP-Verbindungen
-   <a href="actions/call.html" class="wiki">Aufruf</a>: Hinweise zu
    Funktionsaufrufen

Auch andere, selbst-definierte Aktionen sind möglich:

-   <a href="actions/self-defined.html" class="wiki">Selbst-definierte Aktionen</a>

Liste verfügbarer Aktionen
--------------------------

(generiert)

<div class="wiki-toc-inline">

1.  [HTTP-Requests (getmsg)](actions/getmsg#HTTP-Requestsgetmsg)
    1.  [Syntax:](actions/getmsg#Syntax:)
    2.  [Beispiel:](actions/getmsg#Beispiel:)
2.  [DBox2](actions/dbox#DBox2)
    1.  [DBox2 mit Neutrino Image](actions/dbox#DBox2mitNeutrinoImage)
    2.  [DBox2 mit Enigma Image](actions/dbox#DBox2mitEnigmaImage)
3.  [Wählhilfe](actions/dial#Wählhilfe)
4.  1.  [Listener-Eintrag:](actions/snarl#Listener-Eintrag:)
    2.  [Screenshots:](actions/snarl#Screenshots:)

5.  [Selbstdefinierte
    Aktionen](actions/self-defined#SelbstdefinierteAktionen)
6.  [Benutzernamen und
    Passwörter](actions/password#BenutzernamenundPasswörter)
    1.  [Beispiel](actions/password#Beispiel)
7.  [Freecom MusicPal](actions/musicpal#FreecomMusicPal)
8.  [Roku SoundBridge](actions/soundbridge#RokuSoundBridge)
9.  [VDR](actions/vdr#VDR)
10. [Benachrichtigung auf einem Samsung
    TV](actions/samsung#BenachrichtigungaufeinemSamsungTV)
11. [XBox](actions/xbox#XBox)
    1.  [Anpassungen auf der XBox](actions/xbox#AnpassungenaufderXBox)
    2.  [Weitere Möglichkeiten](actions/xbox#WeitereMöglichkeiten)
12. [YAC](actions/yac#YAC)
13. [Allgemeine Hinweise zu
    Funktionsaufrufen](actions/call#AllgemeineHinweisezuFunktionsaufrufen)
14. [FritzBox-Konfiguration](actions/config#FritzBox-Konfiguration)
    1.  [Portforwarding](actions/config#Portforwarding)
    2.  [WLAN](actions/config#WLAN)
    3.  [DECT](actions/config#DECT)
    4.  [SIP](actions/config#SIP)
    5.  [Rufumleitung](actions/config#Rufumleitung)
    6.  [Abfragen von
        Konfigurationswerten](actions/config#AbfragenvonKonfigurationswerten)
15. [Alternative](actions/config#Alternative)
16. [DreamBox](actions/dreambox#DreamBox)
    1.  [Dreambox mit Enigma 1](actions/dreambox#DreamboxmitEnigma1)
        1.  [StandBy Check](actions/dreambox#StandByCheck)
    2.  [DreamBox mit Enigma 2](actions/dreambox#DreamBoxmitEnigma2)
17. [E-Mail-Benachrichtigung](actions/mail#E-Mail-Benachrichtigung)
    1.  [mail](actions/mail#mail)
    2.  [Ersatz für
        mail\_missed\_call](actions/mail#Ersatzfürmail_missed_call)
18. [DGStation Relook 400S](actions/relook#DGStationRelook400S)
19. [Einfache TCP-Verbindungen
    (rawmsg)](actions/rawmsg#EinfacheTCP-Verbindungenrawmsg)
20. [Wake on LAN](actions/wol#WakeonLAN)

</div>

Third-Party Software
--------------------

CallMon2: auf Windows und Linux laufendes Perl-Skript,
<a href="http://zephyrsoftware.sourceforge.net/?q=fritzbox/callmon2" class="ext-link"><span class="icon">​</span>http://zephyrsoftware.sf.net/</a>
(dort genaue Informationen zum Einrichten des ganzen!)

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](actions%3Faction=diff&version=14.html "Version 14 von humfri")
<a href="/timeline?from=2010-06-09T09%3A54%3A00Z&amp;precision=second" class="timeline" title="Siehe Journal am 09.06.2010 09:54:00">vor 8 Jahren</a>]{}
[Zuletzt geändert am 09.06.2010 09:54:00]

</div>

</div>

-   Tags
-   [callmonitor](/tags/callmonitor)

</div>
