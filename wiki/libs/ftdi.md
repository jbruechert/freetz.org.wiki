<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

ftdi
====

Das Paket
**<a href="http://www.ip-phone-forum.de/showthread.php?p=1193103#post1193103" class="ext-link"><span class="icon">​</span>ftdi</a>**
stellt entsprechende Treiber für
<a href="http://de.wikipedia.org/wiki/Rs232" class="ext-link"><span class="icon">​</span>RS-232</a>-<a href="http://de.wikipedia.org/wiki/USB" class="ext-link"><span class="icon">​</span>USB</a>-Adapter
auf der Box zur Verfügung, so dass man mit einem solchen Adapter mit
<a href="http://www.ftdichip.com" class="ext-link"><span class="icon">​</span>FTDI</a>-Chipsatz
ein serielles Gerät (Relais-Karten, Temperaturfühler, Wetterstationen,
ggf. ganze Heizanlagen uvm.) an die Box anschließen und darüber mit
diesen Geräten kommunizieren kann.

Benutzung
---------

### Beispiel-Parameter

``` {.wiki}
T: Bus=01 Lev=01 Prnt=01 Port=00 Cnt=01 Dev#= 3 Spd=12 MxCh= 0
D: Ver= 1.10 Cls=00(>ifc ) Sub=00 Prot=00 MxPS= 8 #Cfgs= 1
P: Vendor=0403 ProdID=6001 Rev= 4.00
S: Manufacturer=ftdi
S: Product=usb serial converter
S: SerialNumber=ftBNKG1I
C:* #Ifs= 1 Cfg#= 1 Atr=a0 MxPwr= 44mA
I: If#= 0 Alt= 0 #EPs= 2 Cls=ff(vend.) Sub=ff Prot=ff Driver=ftdi_sio
E: Ad=81(I) Atr=02(Bulk) MxPS= 64 Ivl=0ms
E: Ad=02(O) Atr=02(Bulk) MxPS= 64 Ivl=0ms
```

### Anpassen der Baudrate

Eine ggf. erforderliche Anpassung der Baudrate wird in
<a href="http://www.mikrocontroller.net/topic/92022" class="ext-link"><span class="icon">​</span>diesem Forum</a>
diskutiert.

### Verbindung zum Testen

-   Verkabelung herstellen:\
    Fritzbox ⇔ USB-RS-232-Adapter ⇔
    <a href="http://de.wikipedia.org/wiki/Nullmodem" class="ext-link"><span class="icon">​</span>Null-Modem</a>-Kabel
    ⇔ Kontrollgerät (PC/Laptop/Macbook o.ä.)

<!-- -->

-   Auf dem Kontrollgerät ein
    <a href="http://de.wikipedia.org/wiki/HyperTerminal" class="ext-link"><span class="icon">​</span>Hyperterminal</a>
    öffnen
-   Auf der Fritzbox:

    ``` {.wiki}
    echo "Hallo" > /var/ttyUSB0
    ```

> > Statt *ttyUSB0* ist ggf. etwas anderes zu wählen, je nach dem, ob
> > man den Adapter direkt an der Fritzbox angeschlossen hat, oder über
> > einen USB-Hub mit mehreren USB-Ports.

-   Ergebnis im Hyperterminal auf dem Kontrollgerät:

    ``` {.wiki}
    Hallo
    ```

Und das sollte auch anders herum funktionieren, also von der Fritzbox
aus.

USB-Fernanschluss
-----------------

Da es von AVM (leider nur für Windows) den sog.
<a href="http://www.avm.de/de/Service/FAQs/FAQ_Sammlung/14300.php3?portal=FRITZ!Box_Fon_WLAN_7170&amp;weitere=weitere" class="ext-link"><span class="icon">​</span>USB-Fernanschluss</a>
gibt, lässt sich das Ganze auch bequem vom Wohnzimmer aus steuern, auch
wenn die Fritzbox woanders steht (LAN/WLAN-Anschluss reicht aus).\
Voraussetzung ist, dass das Tool USB-Fernanschluss den Chipsatz
unterstützt, wie es z.B. für den
<a href="http://www.ip-phone-forum.de/showthread.php?p=1021916#post1021916" class="ext-link"><span class="icon">​</span>PL2303</a>
der Fall ist.\
Sollte das Tool "Keine FRITZBox gefunden!" melden, wird von AVM
<a href="http://www.avm.de/de/Service/FAQs/FAQ_Sammlung/14564.php3?sessionid=g0q1vnu8m6d0rsjbped1svk8e7&amp;kodo_KostenstellenProdukt=FRITZ!Box_Fon_WLAN_7170&amp;kodo_OS=Windows%20XP&amp;kodo_Anwendungsbereich=USB-Host&amp;entryPoint=FAQs&amp;URL=FAQs/FAQ_Sammlung/14564.php3" class="ext-link"><span class="icon">​</span>hier</a>
eine mögliche Lösung beschrieben.

Liste mit unterstützen Adaptern
-------------------------------

Hier folgt eine Liste mit unterstützen Adaptern. Auch dazu gibt es einen
<a href="http://www.ip-phone-forum.de/showthread.php?t=165042" class="ext-link"><span class="icon">​</span>Diskussions-Thread im IP-Phone-Forum</a>.

-   …
-   …
-   …

Anregungen
----------

Hier folgt eine Liste mit Anregungen und Links zu Projekten, welche
Geräte man ggf. an eine Fritzbox anschließen und darüber steuern kann:

-   <a href="http://www.tecalor.de/Kunden-Portal/THZ-403303-SOL.html" class="ext-link"><span class="icon">​</span>Tecalor THZ 303 SOL</a>
    (Luftwärmepumpe/Heizung mit integrierter Wärmerückgewinnung) - siehe
    auch in
    <a href="http://www.haustechnikdialog.de/Forum/Default.aspx?t=85548&amp;headline=Software+zum+Auslesen+der+Tecalor+THZ+303+SOL+%c3%bcber+RS232+o.a.+Schnittstelle" class="ext-link"><span class="icon">​</span>diesem</a>
    Forum\
    (Falls Links zu kommerziellen Seiten hier unerwünscht sind, kann man
    den Link gerne wieder rausnehmen.)
-   <a href="http://www.obdev.at/products/avrusb/powerswitch.html" class="ext-link"><span class="icon">​</span>Powerswitch</a>
    von Objective Development mit Atmel AVR Microcontroller (AVR-USB)
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=175015" class="ext-link"><span class="icon">​</span>USB-Relaisschalter</a>
-   …

Weiterführende Links
--------------------

-   <a href="http://www.ip-phone-forum.de/showthread.php?t=159126" class="ext-link"><span class="icon">​</span>FTDI Treiber im Freetz-Mod?</a>
    (Haupt-Diskussionsthread)
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=165042" class="ext-link"><span class="icon">​</span>RS232-USB-Adapter an Fritzbox</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=137606" class="ext-link"><span class="icon">​</span>Hilfe!! PL2303 Adapter</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=164738" class="ext-link"><span class="icon">​</span>USB-Seriell-Adapter an 7170?</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=101712" class="ext-link"><span class="icon">​</span>USB - Seriell Treiber in DS-Mod</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=105490" class="ext-link"><span class="icon">​</span>Frage Steckdosenleiste mit FB steuern?</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=151020" class="ext-link"><span class="icon">​</span>ARK3116 USB zu Seriell Adapter an FB7150</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=146800" class="ext-link"><span class="icon">​</span>Wie Konsole an serieller Schnittstelle? FB 3170</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=164738" class="ext-link"><span class="icon">​</span>ftdi_sio crasht unter Last (bug: CVE-2006-2936)</a>
-   <a href="http://energie-effizientes-haus.de/Daten/Niedrigstenergietechnik/THZ%20303%20SOL%20-%20Gebrauchs-%20und%20Montageanweisung.pdf" class="ext-link"><span class="icon">​</span>Montageanweisung Tecalor THZ 303 SOL Luftwärmepumpe</a>\
    (Schaltbilder mit RS232-Schnittstelle auf Seiten 17+18)
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=143186" class="ext-link"><span class="icon">​</span>Seriellen / V24 Port der FB als virtuellen Port auf Windows PC nutzen</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?p=1137643#post1137643" class="ext-link"><span class="icon">​</span>Mikrocontroller an AVM. Frage zu: Mögliche fritzboxinterne Kommunikation</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](ftdi%3Faction=diff&version=5.html "Version 5 von Izzy: Name changed from packages/ftdi to libs/ftdi")
<a href="/timeline?from=2008-11-10T17%3A09%3A46Z&amp;precision=second" class="timeline" title="Siehe Journal am 10.11.2008 17:09:46">vor 9 Jahren</a>]{}
[Zuletzt geändert am 10.11.2008 17:09:46]

</div>

</div>

</div>
