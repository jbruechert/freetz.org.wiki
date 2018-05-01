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

Regeln (Listeners)
==================

Die Listeners-Datei enthält eine Liste von Regeln, die festlegen, welche
<a href="actions.html" class="wiki">Aktionen</a> unter welchen
Bedingungen ausgeführt werden sollen.

Leerzeilen werden ignoriert, ebenso Zeilen, die mit *\#* beginnen (das
sind Kommentare).

Jede Regel steht in einer Zeile und besteht aus vier Angaben, die durch
Leerraum getrennt in dieser Reihenfolge aufeinander folgen:

1.  Ereignis
2.  Quellrufnummer: Muster für SOURCE
3.  Zielrufnummer: Muster für DEST
4.  Aktion: Beliebiger Shell-Code

Die beiden Muster für *SOURCE* und *DEST* sind
<a href="http://www.selflinux.org/selflinux/html/regex.html" class="ext-link"><span class="icon">​</span>&quot;extended regular expressions&quot; (ERE)</a>,
wie sie von *egrep* verstanden werden. Das Ereignis (ein-/ausgehender
Anruf; Klingeln, Annahme, etc.) wird mit der unten angeführten Syntax
angegeben.

Man kann negative Muster bei den Listeners verwenden, indem man ein
Ausrufezeichen voranstellt: `!123` passt auf alle Nummern, die nicht
irgendwo 123 enthalten.

Beispiele:

  ---------------- ---------------------------------------------------------------------
  | Muster         | passt auf
  `^`              alle Nummern
  `^034`           Nummern, die mit 034 beginnen
  `4563$`          Nummern, die auf 4563 enden
  `!^(045|0164)`   Nummern, die **nicht** mit 045 oder 0164 beginnen
  `^0123456$`      nur genau die Nummer 0123456
  `^04553...$`     die Nummern, bei denen nach 04553 genau drei weitere Zeichen folgen
  ---------------- ---------------------------------------------------------------------

Alle Regeln werden parallel abgearbeitet; eine bestimmte Reihenfolge ist
nicht garantiert.

Damit die Listeners über das Webinterface von Freetz bearbeitet werden
können, muss dessen Sicherheitsstufe auf 0 gesetzt werden. Das ist
nötig, da über die Listeners beliebiger Code ausgeführt werden kann.

[[[![Callmonitor: Listener
Konfiguration](/screenshots/20?width=600&format=raw&height=342)](/screenshots/20?format=raw "Callmonitor: Listener Konfiguration")[[Callmonitor:
Listener
Konfiguration](/screenshots/20 "Callmonitor: Listener Konfiguration")]]]

Format
------

Seit Version 1.0 des Callmonitors gilt folgendes Format für die
Listeners, mit dem auf bis zu acht verschiedene Ereignisse
unterschiedlich reagiert werden kann:

-   **\*:request**: Anruf kommt an (es klingelt)
-   **\*:cancel**: Anruf wurde abgebrochen, bevor eine Verbindung
    zustande kam (so kann man direkt auf "verpasste Anrufe" reagieren)
-   **\*:connect**: Verbindung beginnt
-   **\*:disconnect**: Verbindung wurde beendet

Dazu kommt die Unterscheidung zwischen

-   **in:\***: eingehenden und
-   **out:\***: ausgehenden Anrufen.

Das ergibt folgende Menge von Ereignissen:

  ---------- -------------- ------------- -------------- -----------------
  |          | \*:request   | \*:cancel   | \*:connect   | \*:disconnect
  | in:\*    in:request     in:cancel     in:connect     in:disconnect
  | out:\*   out:request    out:cancel    out:connect    out:disconnect
  ---------- -------------- ------------- -------------- -----------------

Dazu passend haben die Listeners eine zusätzliche erste Spalte bekommen,
in der (mit Hilfe von Abkürzungen und Wildcards) das gewünschte Ereignis
angegeben werden kann, auf das die betreffende Regel reagieren soll:

``` {.wiki}
in:request  ^       ^1234$  xboxmessage xbox
in:cancel   ^       ^       mailmessage -t test@example.com
out:cancel  ^1234$  ^0123   dboxpopup dbox-a "${DEST} geht nicht ran"
*:dis       ^       ^       echo "Anruf beendet: ${DURATION} Sekunden" >> log
```

Es kann mehrere Regeln geben, die auf dasselbe Ereignis passen.

Die Präfixe "NT:", "E:" und "\*:" in der *SOURCE*-Spalte gibt es nicht
mehr. Eure bisherige Listeners-Datei (vor Version 1.0) könnt ihr nicht
einfach weiterverwenden. Der CallMonitor versucht aber, beim ersten
Start eine grobe Konvertierung vorzunehmen, um euch den Umstieg zu
erleichtern. Auf jeden Fall solltet ihr aber die Listeners nach der
Umstellung einmal kontrollieren.

Die Spalten 2 und 3 in den Listeners sind weiterhin Muster (reguläre
Ausdrücke) für Quell- und Zielrufnummer (*SOURCE* und *DEST*).\
Dabei ist jedoch zu beachten, dass in Spalte 2 bzw. 3 die MSNs, also die
Internet-Rufnummern, anzugeben sind und nicht wie früher bspw. *SIP0*
oder *SIP1*.

Ereignis-Informationen für Aktionen
-----------------------------------

Den Aktionen stehen Informationen über den auslösenden Anruf in
Umgebungsvariablen bereit. Sie werden in Shell-Scripten mit einem \$
referenziert, also z.B. `echo $SOURCE_NAME`.

  ----------------- ------------------------------------------------------------------------------------------------------------------------------------ ----------------
  | Variable        | Inhalt                                                                                                                             | seit Version
  EVENT             das auslösende Ereignis                                                                                                              1.0
  ID                die ID des Anrufs (direkt von der Callmonitor-Schnittstelle)                                                                         1.0
  UUID              Global eindeutige ID für diesen Anruf (nicht für dieses Ereignis!)                                                                   1.20
  TIMESTAMP         der Zeitpunkt des Ereignisses (im Format "DD.MM.YY HH:MM")                                                                           1.0
  SOURCE            Quellrufnummer                                                                                                                       —
  SOURCE\_DISP      "anzeigefreundlichere" Variante von SOURCE (Landesvorwahl weg, Call-by-Call-Vorwahlen weg, etc.)                                     1.8
  SOURCE\_NAME      Name der Quelle, falls dieser bestimmt werden konnte                                                                                 —
  SOURCE\_ADDRESS   Die Adresse (Straße, Stadt, Land) ist seit 1.12 separat verfügbar und nicht mehr in SOURCE\_NAME enthalten                           1.12
  SOURCE\_ENTRY     Der ganze Telefonbucheintrag (entspricht dem SOURCE\_NAME vor 1.12)                                                                  1.12
  DEST              Zielrufnummer                                                                                                                        —
  DEST\_DISP        "anzeigefreundlichere" Variante von DEST (Landesvorwahl weg, Call-by-Call-Vorwahlen weg, etc.)                                       1.8
  DEST\_NAME        Name des Ziels, falls dieses bestimmt werden konnte                                                                                  —
  DEST\_ADDRESS     Die Adresse (Straße, Stadt, Land) ist seit 1.12 separat verfügbar und nicht mehr in DEST\_NAME enthalten                             1.12
  DEST\_ENTRY       Der ganze Telefonbucheintrag (entspricht dem DEST\_NAME vor 1.12)                                                                    1.12
  EXT               die Nebenstelle, sofern bekannt (direkt von der Callmonitor-Schnittstelle)                                                           1.0
  DURATION          bei \*:disconnect die Dauer des Gesprächs in Sekunden                                                                                1.0
  PROVIDER          Dienstleister, über den der Anruf abgewickelt wird ("POTS" für Festnetz oder "SIP0", "SIP1", … für die verschiedenen SIP-Provider)   1.5
  ----------------- ------------------------------------------------------------------------------------------------------------------------------------ ----------------

EXT kann auf einer FritzBox 7050 folgende numerische Werte haben (bei
einem eingehenden Anruf liegt diese Information erst ab in:connect vor;
vorher ist die Zuordnung ja nicht klar):

  ------- ------------------
  |Wert   |Bedeutung
  0       FON 1
  1       FON 2
  2       FON 3
  3       Durchwahl
  4       Fon S0
  5       Fon/Fax PC
  6       Anrufbeantworter
  36      Data S0
  37      Data PC
  ------- ------------------

Formatierung der Ausgaben
-------------------------

Zur Formatierung der Ausgaben stehen folgende Funktionen bereit:

seit Version 1.8:

-   f\_duration: zur Darstellung von Zeitdauern als "hh:mm:ss"

    ``` {.wiki}
    f_duration <ZEIT_IN_SEKUNDEN>
        
      ZEIT_IN_SEKUNDEN:      Zeit in Sekunden, z.B. $DURATION
    ```

Beispiel:

<div class="code">

    echo "Der Anruf dauerte $(f_duration $DURATION)"

</div>

führt zu einer Ausgabe

``` {.wiki}
Der Anruf dauerte 1:05:03
```

falls DURATION den Wert 3903 hat.

Als nützlich kann sich auch die Konstante \$LF erweisen, die einen
Zeilenumbruch enthält (line feed):

<div class="code">

    dboxmessage foo.bar "Zeile 1${LF}Zeile 2"

</div>

Muster für Ereignisse
---------------------

Es gibt mehrere Möglichkeiten, in den Listeners die Ereignisse
anzugeben, bei der eine Regel auslösen soll:

-   Vollständige Ereignisnamen:

    ``` {.wiki}
    in:request
    out:disconnect
    ```

-   Abkürzungen des vorderen und/oder hinteren Teils:

    ``` {.wiki}
    in:req
    out:disc
    i:r
    o:d
    ```

-   Wildcards für den vorderen Teil (Richtung), den hinteren oder beide:

    ``` {.wiki}
    *:req
    ou:*
    *
    ```

-   Listen dieser Bestandteile (mit Komma getrennt (Vorsicht, kein
    Whitespace); die Regel passt, wenn einer der Teile passt):

    ``` {.wiki}
    in:req,out:*
    ```

Beispiele:
----------

Verpasster Anruf (in:cancel) mailmessage an mehrere Email Adressen
versenden:

``` {.wiki}
in:cancel ^ ^ mailmessage -t user1@example.com,user2@example.com
```

Von einer bestimmten Rufnummer (0401234567) eine festgelegte Rufnummer
(0401234568) anrufen und den PC über WOL (Wake on Lan) einschalten:

``` {.wiki}
in:request ^0401234567 ^0401234568 ether-wake -i eth0 00:13:DE:01:A4:DE
```

Benachrichtigungen über Dreambox mit Enigma2 auf Fernseher anzeigen:

``` {.wiki}
in:request ^ ^ dream2message --user=root --pass=dreambox 192.168.178.104
```

Benachrichtigung per Email bei Faxempfang:

``` {.wiki}
in:disconnect ^ 0401234567$ mailmessage -s "Faxeingang von $SOURCE"
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](listeners%3Faction=diff&version=13.html "Version 13 von webhilfe: Einige Beispiele")
<a href="/timeline?from=2013-12-14T23%3A14%3A59Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.12.2013 23:14:59">vor 4 Jahren</a>]{}
[Zuletzt geändert am 14.12.2013 23:14:59]

</div>

</div>

-   Tags
-   [callmonitor](/tags/callmonitor)

</div>
