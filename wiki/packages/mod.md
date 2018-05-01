<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

(Freetz-) MOD
=============

"mod" ist das sogenannte Base-Package. Es wird immer automatisch
installiert.\
Hiermit können grundlegende Dienste von Freetz wie Swap,
<a href="../patches/freetzmount.html" class="wiki">FREETZ-MOUNT</a>,
<a href="../help/howtos/common/external.html" class="wiki">external</a>
und das Freetz-Webinterface konfiguriert werden.\
\
![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Abhängig von
der Konfiguration sind nur bestimmte zu sehen.

### swap

Als Faustregel sollte man die Größe des RAMs als Größe der Swapdatei
nehmen.

Über den Parameter *swappiness* (seit
<a href="/changeset/6882" class="changeset" title=" * mod (swap): Add option to change swapiness (by M66B)
  * fixes #1316">r6882</a>) kann das Swapverhalten beeinflusst werden.
Je höher der eingetragene Wert ist desto früher fängt die Box an den
Auslagerungsspeicher zu nutzen
(<a href="http://lwn.net/Articles/83588/" class="ext-link"><span class="icon">​</span>Weiterlesen</a>).

Vor allem beim Betrieb speicher hungriger Pakete wie z.B.
<a href="php.html" class="wiki">PHP</a>, Tor
<a href="tor.html" class="wiki">packages/tor</a> oder
<a href="transmission.html" class="wiki">Transmission</a> ist die
Nutzung von Swap zu empfehlen.

### get\_ip

Das Skript *get\_ip* ermittelt die öffentliche IP, was an verschiedenen
Stellen in Freetz und dessen Packages benötigt wird.

Hier kann das standardmäßige Verhalten von *get\_ip* an die lokalen
Gegebenheiten angepasst werden. So funktioniert bei einer FritzBox, die
das Internet "mitbenutzt" (IP-Client) oder UMTS verwendet, nur die
`--extquery` Methode, da die Box keine öffentliche IP erhält (NAT). Die
Standardeinstellung `--all` deckt diesen Fall jedoch ab, weil sie
nacheinander mehrere Methoden durchprobiert, bis die externe IP
ermittelt wurde. Wer ca. 0,4 s pro Abfrage (also 90%) sparen möchte,
kann hier in diesem Fall aber die Methode von `-all` auf `--extquery`
ändern.

Konfigurationsdateien
---------------------

[]

### .profile

Dies wird beim Login ausgeführt. Es können zB Aliase für häuftig
genutzte Befehle definiert werden:\
\
Beispiel:

``` {.wiki}
alias nl="sed '=' | sed 'N;s/\n/\t/'"
alias tcpdump6="tcpdump ip6 or proto ipv6"
```

[]

### crontab

Der "cron" Daemon führt Befehle zu bestimmten Zeiten aus. Er wird durch
die crontab konfiguriert.\
\
Syntax:

``` {.wiki}
Minute | Stunde | Tag | Monat | Wochentag | Befehl
```

Beispiel:

``` {.wiki}
55  23  * * 7  logger "Es ist Sonntag, 5 Minuten vor 12"
*/10  * * * *  logger "Es sind wieder 10 Minuten vergangen"
* 6,18  * * *  logger "Es ist 6 Uhr"
```

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Im Gegensatz
zu "normalen" Linux Systemen fehlt die "Besitzer"-Spalte und alle
Befehle werden als root ausgeführt. []

[]

### dtrace

Die Befehle in dieser Datei werden durch die Tastenkombination `#97*3*`
am Telefon ausgeführt.\
\
Beispiel:

``` {.wiki}
#!/bin/sh
if [ "$(/etc/init.d/rc.lighttpd status)" != "stopped" ]; then
    /etc/init.d/rc.lighttpd stop
else
    /etc/init.d/rc.lighttpd start
fi
```

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Nur sichtbar
wenn der replace-dtrace Patch ausgewählt wurde!

### hosts

Hier können IP-Adressen, Hostnamen und MAC-Adressen für DNS und DHCP
zueinander zugeordnet werden. Siehe auch
<a href="dnsmasq.html#EinträgeinderHosts-Liste" class="wiki">dnsmasq: Einträge in der Hosts-Liste</a>\
\
Syntax:

``` {.wiki}
<ipaddr>|* <hwaddr>|[id:]<client_id>|* [net:]<netid>|* <hostname>|* [ignore]
```

Beispiel:

``` {.wiki}
192.168.178.20    *           * MeinPC-1
192.168.178.21  11:22:33:44:55:66   * MeinPC-2
```

[]

### modules

Die Kernel-Module die in dieser Datei aufgeführt sind werden während des
Bootvorgangs geladen.\
\
Beispiel:

``` {.wiki}
pl2303
ftdi_sio
```

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Die Namen der
Module sind ohne Pfad und die Endung `.ko` anzugeben.

[]

### rc.custom

Die Befehle in dieser Datei werden nach dem Bootvorgang ausgeführt.\
\
![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Es dürfen
keine Befehle eingetragen sein, die im Vordergrund bleiben oder sehr
lange brauchen. Dies könnte Probleme beim Starten der FritzBox
verursachen. Bei Befehlen in Verbindung mit einen USB-Stick, bitte die
Erweiterung rc.external verwenden. []

### rc.external

Diese Datei wird ausgeführt nachdem der Datenträger auf dem sich die
<a href="../help/howtos/common/external.html" class="wiki">external</a>-Dateien
befinden eingehängt wurde und bevor er ausgehängt wird.\
\
Beispiel:

``` {.wiki}
#!/bin/sh
case "$1" in
    load)
        logger "Datenträger eingehängt"
        ;;
    unload)
        logger "Datenträger ausgehängt"
        ;;
esac
```

\
![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Bitte
`Advanced Options` → `External` → `Enable external processing` für diese
Erweiterung aktivieren.

[]

### shutdown

Die Befehle in dieser Datei werden während des Herunterfahres
ausgeführt.\

[] []

### udev\_first / udev\_final

Regeln die von UDEV ausgeführt werden. Siehe
<a href="../patches/custom_udev_rules.html" class="wiki">Custom UDEV rules</a>.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](mod%3Faction=diff&version=20.html "Version 20 von cuma: udev added")
<a href="/timeline?from=2012-01-19T17%3A10%3A21Z&amp;precision=second" class="timeline" title="Siehe Journal am 19.01.2012 17:10:21">vor 6 Jahren</a>]{}
[Zuletzt geändert am 19.01.2012 17:10:21]

</div>

</div>

-   Tags
-   [packages](../packages.html)

</div>
