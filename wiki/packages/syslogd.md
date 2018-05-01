<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Syslogd
=======

[[[![Bild der Oberfläche von
Syslogd](/screenshots/199?width=447&format=raw&height=443)](/screenshots/199?format=raw "Bild der Oberfläche von Syslogd")[[Bild
der Oberfläche von
Syslogd](/screenshots/199 "Bild der Oberfläche von Syslogd")]]] Das
Syslogd-CGI Package stellt die Konfiguration des syslog über das
Webinterface bereit. Es kann lokal in eine Datei oder einen Ringpuffer
oder über Netzwerk geloggt werden.

Der Inhalt des Logs lässt sich über das Webinterface (Status→Syslog)
anzeigen.

Es kann entweder über **Netzwerk** oder **lokal** geloggt werden.

-   Lokal gibt es die Möglichkeit in ein **Ringpuffer** zu schreiben
    oder in eine **Datei**. Beim Ringpuffer wird, sobald der Puffer voll
    ist, der älteste Eintrag gelöscht. Wenn lokal in eine Datei geloggt
    wird, dann sollte sich diese auf einem USB-Medium befinden, sonst
    kann es passieren, dass das RAM der Box voll läuft und die Box neu
    startet.
-   Um mit Windows Meldungen von Syslog über das Netzwerk zu empfangen
    kann zB die Freeware
    <a href="http://tftpd32.jounin.net/tftpd32.html" class="ext-link"><span class="icon">​</span>Tftpd32</a>
    genutzt werden.\

Wer zusätzlich die Kernelmessages im Syslog haben will kann die Option
**Kernel-Log-Dämon aktivieren** auswählen (funktioniert auf den Boxen
3270, 7240, 7270, 7320 und 7390 womöglich aufgrund von AVM-Änderungen
nicht).\
\

Optionen
--------

``` {.wiki}
Usage: syslogd [OPTIONS]

System logging utility.
This version of syslogd ignores /etc/syslog.conf

Options:
        -n              Run in foreground
        -O FILE         Log to given file (default:/var/log/messages)
        -l N            Set local log level
        -S              Smaller logging output
        -s SIZE         Max size (KB) before rotate (default:200KB, 0=off)
        -b N            N rotated logs to keep (default:1, max=99, 0=purge)
        -R HOST[:PORT]  Log to IP or hostname on PORT (default PORT=514/UDP)
        -L              Log locally and via network (default is network only if -R)
        -C[size(KiB)]   Log to shared mem buffer (read it using logread)

Usage: klogd [-c N] [-n]

Kernel logger

Options:
        -c N    Only messages with level < N are printed to console
        -n      Run in foreground
```

Siehe auch
----------

-   <a href="../costumscript_dublesyslog.html" class="wiki">costumscript_dublesyslog</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](syslogd%3Faction=diff&version=13.html "Version 13 von hippie2000")
<a href="/timeline?from=2014-12-23T13%3A01%3A11Z&amp;precision=second" class="timeline" title="Siehe Journal am 23.12.2014 13:01:11">vor 3 Jahren</a>]{}
[Zuletzt geändert am 23.12.2014 13:01:11]

</div>

</div>

-   Tags
-   [cgi](/tags/cgi)
-   [debug](/tags/debug)
-   [packages](../packages.html)
-   [system](/tags/system)

</div>
