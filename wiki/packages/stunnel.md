<div id="wikipage" class="trac-content">

Stunnel
=======

[[[![Stunnel
Webinterface](/screenshots/202?width=360&format=raw&height=350)](/screenshots/202?format=raw "Stunnel Webinterface")[[Stunnel
Webinterface](/screenshots/202 "Stunnel Webinterface")]]]

*"Stunnel is a program that allows you to encrypt arbitrary TCP
connections inside SSL (Secure Sockets Layer) available on both Unix and
Windows. Stunnel can allow you to secure non-SSL aware daemons and
protocols (like POP, IMAP, LDAP, etc) by having Stunnel provide the
encryption, requiring no changes to the daemon's code. "*
<a href="http://www.stunnel.org/" class="ext-link"><span class="icon">​</span>http://www.stunnel.org/</a>

**Stunnel** könnte man auf Deutsch mit "Sicherer Tunnel" wiedergeben.
Hinter dem Begriff verbirgt sich die Möglichkeit, beliebige TCP
Verbindungen per SSL zu verschlüsseln - auch bzw. gerade wenn die
Anwendung selbst dies nicht unterstützt, und somit dem
"Man-in-the-Middle" das Schnüffeln zu verderben. Zahlreiche gute
Anwendungsbeispiele finden sich auf der
<a href="http://www.stunnel.org/examples/" class="ext-link"><span class="icon">​</span>Stunnel Homepage</a>.

Konfiguration
-------------

1.  Erzeugen der Keys auf dem PC (unter Linux):

    ``` {.wiki}
    openssl genrsa 1024 > host.key
    openssl req -new -x509 -nodes -sha1 -days 365 -key host.key > host.cert
    ```

2.  Das Zertifikat und den Schlüssel im Webinterface unter Einstellungen
    → Stunnel: "Certificate Chain" (host.cert) und "Private Key"
    (host.key) einfügen.

<!-- -->

3.  Die gewünschten Services hinzufügen. Zum Beispiel:

    ``` {.wiki}
    [freetz https Web-Interface]
    client = no
    cert = /tmp/flash/stunnel/certs.pem
    key = /tmp/flash/stunnel/key.pem
    accept = 4433
    connect = 81
    ```

    Die Angabe des Pfads zum Zertifikat und zum Schlüssel sind optional.
    Ohne ausdrückliche Angabe wird das Zertifikat
    */tmp/flash/stunnel/certs.pem* und der Schlüssel
    */tmp/flash/stunnel/key.pem* verwendet, welche vom Webinterface aus
    verwaltet werden (Punkt 2).

<!-- -->

4.  Zugriff (intern) über
    <a href="https://fritz.box:4433" class="ext-link"><span class="icon">​</span>https://fritz.box:4433</a>.
    Für den externen Zugriff muss noch eine Port-Freigabe eingetragen
    werden.

Weiterführende Links
--------------------

-   <a href="http://en.wikipedia.org/wiki/Stunnel" class="ext-link"><span class="icon">​</span>Wikipedia</a>
    (EN) Article
-   <a href="http://www.stunnel.org/" class="ext-link"><span class="icon">​</span>Stunnel.ORG</a>
    — Stunnel Homepage
-   <a href="matrixtunnel.html" class="wiki">matrixtunnel</a> — kleiner
    Stunnel Ersatz
-   <a href="xrelayd.html" class="wiki">xrelayd</a> — Nachfolger von
    Matrixtunnel
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=123174" class="ext-link"><span class="icon">​</span>Artikel im Forum</a>

</div>
