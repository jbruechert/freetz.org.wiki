<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Apache Webserver mit PHP CGI
============================

*Mit diesem Paket ist es möglich, den Apache Webserver entweder allein
oder mit zusätzlichem PHP CGI Binary zu erstellen.*

Apache ist unter Testing zu finden, PHP unter Standard packages.

Das Paket enthält die minimale Verzeichnisstruktur für Apache + PHP. Die
Konfigurationsdateien bedürfen wahrscheinlich noch einiger Anpassungen
an die jeweiligen Bedürfnisse, bevor das ganze dann entweder manuell auf
ein an die Box angeschlossenes USB-Gerät (USB-Stick, Festplatte) - oder
aber ins Verzeichnis `root` (zur Integration ins Firmware-Image) kopiert
werden kann.

Man kann PHP auch ohne den Apache erstellen; das CGI Binary
(`sapi/cgi/php`) ist anschließend unter packages/php-x.y.z zu finden
(php-cgi) Wer hingegen das CLI Binary (`sapi/cli/php`) benötigt, muss es
sich leider selbst besorgen.

Beide Pakete, Apache sowohl auch PHP werden standardmäßig dynamisch
gegen die benötigten Bibliotheken gelinkt. Wer statische Binaries
bevorzugt, kann dies jedoch mit entsprechenden Einstellungen anpassen.

Werden spezielle Features (etwa SSL für Apache, XML Handling in PHP,
etc.) benötigt, müssen die Makefiles entsprechend angepasst werden.
Entsprechende Tipps und Tricks finden sich im
<a href="http://www.ip-phone-forum.de/showthread.php?t=127089" class="ext-link"><span class="icon">​</span>Forum</a>.

Das Apache Paket befindet sich nach dem Build in
*packages/apache-x.y.z,* ebenso ist dort die Config für PHP zu finden.
Das PHP Binary wird automatisch in das Firmware Image gepackt, dies ist
auf Grund der Größe nicht zu empfehlen. Besser ist folgende
Vorgehensweise:

1.  Freetz Image ohne Apache und Php erstellen und auf die Box spielen
2.  Apache und ev. PHP als [statisch gelinkte] binaries auswählen und
    erneut make ausführen
3.  Die Binaries aus *packages/apache-x.y.z* und *packages/php-x.y.z*
    auf einen externen Stick packen (das php-cgi sollte in den cgi-bin
    Ordner des apache gelegt werden
4.  apache.conf bzw httpd.conf im apache binary anpassen, ev. ist es
    nötig, dass zwei symlinks erstellt werden dies kann z.B so gelöst
    werden\

``` {.wiki}
  ln -s /var/media/ftp/uStor01/apache/logs /var/logs
```

Danach kann man die Apache Befehle direkt verwenden (z.B. apachectl
start|stop|restart):

``` {.wiki}
/var/media/ftp/uStor01/apache/bin/apachectl start
```

**Verwendet man kein selbsterstelltes Binary, so sollte (muss) man
Apache mittels folgendem Befehl starten:**

``` {.wiki}
httpd-2.2.4/bin/apachectl -f /Pfad/zur/Apache/Config/httpd.conf -k start
```

-   Sollte die Website nicht direkt erreichbar sein, bitte unter
    apache/logs nachsehen, welche Fehlermeldungen dort ausgegeben werden
-   Lässt sich Apache gar nicht erst starten ein chmod -R 777
    /var/media/ftp/uStor01/apache durchführen (evtl. reicht auch nur
    chmod -R +x /var/media/ftp/uStor01/apache)
-   Wichtig: damit PHP funktioniert müssen folgende Zeilen in die
    Apache-Konfiguration eingefügt werden:

``` {.wiki}
Action       php-script /cgi-bin/php-cgi 
AddHandler      php-script .php
```

Für CGI's muss folgende Zeile hinzugefügt/auskommentiert werden:

``` {.wiki}
AddHandler    cgi-script .cgi
```

Es kann auch eine bereits fertiger Apache2 Binary mit dem oben
beschriebenem PHP Binary verwendet werden.

Wird z.B. mod\_proxy bzw. sogar mod\_proxy\_html benötigt empfehle ich
das fertige Binary aus diesem
<a href="http://www.ip-phone-forum.de/showthread.php?t=103110&amp;p=1730858&amp;viewfull=1#post1730858" class="ext-link"><span class="icon">​</span>Thread</a>.

apache.conf
-----------

Der User muss auf einen vorhandenen User abgeändert werden (der User
root ist nur bei speziellen Binaries möglich).

Derzeit (Stand Juli 2011) kann folgendes verwendet werden:

``` {.wiki}
User boxusr80
Group root
```

Sollen die .htaccess Dateien verwendet werden, so muss für das
entsprechende Verzeichnis AllowOverride entsprechend angepasst werden
(man kann auch einfach "AllowOverride All" verwenden)

Hier eine entsprechende Config für ein Verzeichnis (diese ermöglicht
[jedem] den Zugriff!):

``` {.wiki}
<Directory "/var/media/ftp/uStor01/apache/htdocs">
Options All
AllowOverride    All
Order allow,deny
Allowfrom all
</Directory>

<Directory "/var/media/ftp/uStor01/apache/cgi-bin">
AllowOverride    None
Options ExecCGI
Order allow,deny
Allow from all</Directory>
```

Passwortschutz mit .htaccess
----------------------------

> Soll ein Verzeichnis mittels *.htaccess* vor autorisiertem Zugriff
> geschützt werden kann folgendes hinzugefügt werden:

``` {.wiki}
AuthType
Basic AuthUserFile    /path/to/.ht.password !AuthName    "Die Website erfordert Zugangsdaten" require valid-user
```

> **Wichtig** : im apache Ordner befindet sich htpasswd, mit dem man die
> Passwortdatei erstellen kann.

``` {.wiki}
htpasswd -c/path/to/.ht.password username
```

(Dies erstellt eine neue oder [überschreibt] die vorhandene
Passwortdatei mit dem angegebenem Usernamen)

Um Benutzer zur Passwortdatei hinzuzufügen folgendes benutzen:

``` {.wiki}
 htpasswd/path/to/.ht.password username
```

Es ist generell empfehlenswert vor zu schützenden Daten das Kürzel .ht
anzugeben, dadurch bekommt der Benutzer die Datei nicht zu sehen.

Apache als Proxy
----------------

Ein guter Einsatzzweck des Apaches ist es, ihn als Proxy zu verwenden.

Dies kann wie folgt aussehen: Nach extern ist nur der Port 80
freigegeben. Gibt der user z.B. freetz.meinedomain.at ein, so kommt er
auf das Freetz-Interface bei fritzbox.meinedomain.at auf das
AVM-Interface usw.

Der Vorteil besteht dabei, dass man nur einen Port nach außen freigeben
muss, und zusätzlich kann man die einzelnen Seiten auch mit einem
Passwort sichern. (Die Fritzbox kann z.B. nicht mehr zurückgesetzt
werden, wenn vorher ein Passwort eingegeben werden muss.

**Umsetzung:** Nötig ist dafür ein Apache mit dem Modul Proxy. Ich
verwende hierfür das von MaxMuster erstellte
<a href="http://www.ip-phone-forum.de/showthread.php?t=103110&amp;p=1737217&amp;viewfull=1#post1737217" class="ext-link"><span class="icon">​</span>Binary</a>.

Die Einrichtung erfolgt wie weiter oben beschrieben. Für jede
zusätzliche Website, welche angezeigt werden soll, muss ein VirtualHost
erstellt werden. Hier eine Beispielkonfiguration um das Freetz-Interface
über freetz.meinedomain.at anzeigen zu lassen:

``` {.wiki}
<VirtualHost *:80>
ProxyPreserveHost On
ProxyPass / http://localhost:81/
ProxyPassReverse / http://localhost:81/
ServerName freetz.meinedomain.at
    <Proxy *>
        Order Deny,Allow
        Allow from all
    </Proxy> 
    <Location />
        Require valid-user
        AuthType basic
        AuthName "Passwortgeschuetzt - Login"
        AuthUserFile /Pfad/zur/Datei/.htpasswd
    </Location>
</VirtualHost> 
```

Das Location Element bewirkt, dass der Benutzer sich vor dem
Seitenaufbau anmelden muss.

Sonstiges
---------

Sollte jemand auf die Idee kommen, ein CMS auf der Fritzbox laufen zu
lassen, so empfehle ich
<a href="http://phpsqlitecms.net/" class="ext-link"><span class="icon">​</span>phpSqliteCms</a>
dies ist ein sehr smartes und schnelles CMS welches problemlos auf der
Box läuft (nur die Bildkomprimierung sollte man nicht nutzen).Andere CMS
wie Joomla!, Kajona, oder gar Drupal sollte man aufgrund der geringen
Systemleistung der [FritzBox](/search/opensearch?q=wiki%3AFritzBox)
vergessen. Außer man kann mit Seitenaufbauzeiten von 1-3 Minuten leben
(dafür muss die php.ini angepasst werden).

Weiterführende Links
--------------------

-   <a href="http://www.ip-phone-forum.de/showthread.php?t=127089" class="ext-link"><span class="icon">​</span>Forumsdiskussion</a>
    mit Tipps und Tricks zu diesem Paket
-   <a href="http://httpd.apache.org/" class="ext-link"><span class="icon">​</span>Homepage</a>
    des Apache Webservers
-   <a href="http://de.wikipedia.org/wiki/Apache_HTTP_Server" class="ext-link"><span class="icon">​</span>Wikipedia Artikel</a>
    zum Apache Webserver
-   <a href="http://www.apache.org/" class="ext-link"><span class="icon">​</span>Homepage</a>
    der Apache Software Foundation
-   <a href="http://de.wikipedia.org/wiki/Apache_Software_Foundation" class="ext-link"><span class="icon">​</span>Wikipedia Artikel</a>
    zur Apache Software Foundation
-   <a href="http://wiki.apache.org/general/" class="ext-link"><span class="icon">​</span>Apache Wiki</a>
-   <a href="http://de.php.net" class="ext-link"><span class="icon">​</span>PHP Homepage</a>
-   <a href="http://de.wikipedia.org/wiki/Php" class="ext-link"><span class="icon">​</span>Wikipedia Artikel</a>
    zu PHP
-   <a href="http://www.xobztirf.de/selfsite.php?aktion=Apache%20und%20PHP" class="ext-link"><span class="icon">​</span>Apache 1.3.37 und PHP 5.2.0 CGI auf der FritzBox</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](apache%3Faction=diff&version=13.html "Version 13 von shooter3406: Ergänzung, Erweiterung")
<a href="/timeline?from=2012-02-07T19%3A11%3A52Z&amp;precision=second" class="timeline" title="Siehe Journal am 07.02.2012 19:11:52">vor 6 Jahren</a>]{}
[Zuletzt geändert am 07.02.2012 19:11:52]

</div>

</div>

-   Tags
-   [daemons](/tags/daemons)
-   [packages](../packages.html)
-   [server](/tags/server)
-   [web](/tags/web)

</div>
