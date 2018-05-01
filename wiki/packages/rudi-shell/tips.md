<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Rudi-Shell](../rudi-shell.html#Rudi-Shell)
    1.  [Feature-Übersicht](../rudi-shell.html#Feature-Übersicht)
    2.  [Systemvoraussetzungen](../rudi-shell.html#Systemvoraussetzungen)
        1.  [Server](../rudi-shell.html#Server)
        2.  [Client](../rudi-shell.html#Client)
        3.  [Was NICHT gebraucht
            wird](../rudi-shell.html#WasNICHTgebrauchtwird)
        4.  [Platzbedarf der
            Rudi-Shell](../rudi-shell.html#PlatzbedarfderRudi-Shell)
2.  [Installation](install.html#Installation)
3.  [Funktionsweise](functions.html#Funktionsweise)
4.  [Illustrierte
    Anwendungsfälle](usage.html#IllustrierteAnwendungsfälle)
    1.  [Shell-Skript ausführen](usage.html#Shell-Skriptausführen)
    2.  [Historie verwenden](usage.html#Historieverwenden)
    3.  [Download Tar-Archiv](usage.html#DownloadTar-Archiv)
    4.  [Download langer
        Konsolenausgabe](usage.html#DownloadlangerKonsolenausgabe)
    5.  [Datei-Upload](usage.html#Datei-Upload)
5.  [Grenzen & Einschränkungen](limits.html#GrenzenEinschränkungen)
6.  [Tips & Tricks](tips.html#TipsTricks)
    1.  [Sicherer Zugriff via HTTPS](tips.html#SichererZugriffviaHTTPS)
    2.  [HTTPS-Zugriff reloaded &
        improved](tips.html#HTTPS-Zugriffreloadedimproved)
    3.  [Firmware remote flashen](tips.html#Firmwareremoteflashen)

</div>

Tips & Tricks
=============

Sicherer Zugriff via HTTPS
--------------------------

![/!\\](../../../chrome/wikiextras-icons-16/exclamation.png) Achtung:
Diese Anleitung wurde geschrieben bevor AVM eine eigene
Fernzugrifffunktion integriert hat, weshalb die hier auch nicht erwähnt
wird.

Jetzt haben wir endlich eine Shell, die über ein reines Web-Interface
läuft, sind also unabhängig von *Telnet,
<a href="../dropbear.html" class="wiki">SSH</a>* & Co. Was jetzt noch
schön wäre: sicherer Zugriff auf die Rudi-Shell oder am besten gleich
die ganze Freetz-Konfiguration von außen über eine
<a href="http://de.wikipedia.org/wiki/Transport_Layer_Security" class="ext-link"><span class="icon">​</span>SSL</a>-gesicherte
Verbindung. Wir könnten dann aus dem Büro oder von jedem Internet-Café
der Welt aus unseren Router konfigurieren, ohne auf Proxies oder
Portbeschränkungen Rücksicht nehmen zu müssen. Port 443 für
<a href="http://de.wikipedia.org/wiki/Hypertext_Transfer_Protocol_Secure" class="ext-link"><span class="icon">​</span>HTTPS</a>
ist bei 99% aller Proxies freigeschaltet. Wir bräuchten keinen
SSH-Client und hätten trotzdem eine sicher verschlüsselte Verbindung vom
Browser zum Router.

Genau das konfigurieren wir uns jetzt! Zunächst brauchen wir eine
Firmware mit dem Paket
**<a href="../stunnel.html" class="wiki">stunnel</a>**. Das Paket
aktiviert übrigens automatisch die beiden Shared Libraries für
<a href="http://de.wikipedia.org/wiki/OpenSSL" class="ext-link"><span class="icon">​</span>OpenSSL</a>,
nämlich `libcrypto.so` und `libssl.so`. Außerdem wird die
<a href="http://de.wikipedia.org/wiki/Zlib" class="ext-link"><span class="icon">​</span>zlib</a>
(`libz.so`) benötigt. Weitere Tips und Infos hierzu:

-   Der Platzbedarf dieser Pakete ist nicht zu unterschätzen, somit
    nichts für kleine Boxen: 90 KB für
    <a href="../stunnel.html" class="wiki">stunnel</a>, 70 KB für die
    *zlib* und sage und schreibe 1.150 KB für *OpenSSL*. Das sind fast
    1,3 MB und somit eine Menge. Aber wenn die Box es verkraftet (meine
    7170 tut es), werden wir gleich noch viel Spaß haben.
-   Wer eine Firmware mit OpenSSL-Bibliotheken von AVM einsetzt, z.B.
    die aktuelle 29.04.59 für die 7170, muß aufpassen, daß er in
    `/var/flash/tr069.cfg` - so vorhanden - die Option *enabled = no*
    setzt, bevor die Firmware mit den eigenen Bibliotheken installiert
    wird (oder aber beim Erstellen des Images gleich den ganzen
    <a href="../../patches/remove_tr069.html" class="wiki">TR-069 Kram rauspatchen</a>
    lassen). Ansonsten würde es mit Boxen von 1&1 Probleme beim Aufrufen
    der durch Freetz ersetzten *OpenSSL*-Bibliotheken geben. *Einige
    Provider wie z.B. 1&1 verlangen bei Support-Anfragen, dass TR-069 in
    der Box aktiviert ist!*

Als nächstes brauchen wir für den HTTPS-Server ein Serverzertifikat und
ein Schlüsselpaar. Das bauen wir uns selbst mit *OpenSSL*. Das geht
unter Linux prinzipiell genauso wie unter Windows, man sollte nur
vorsichtshalber darauf achten, daß die Schlüsseldatei, welche am Ende
auf der Box landet, UNIX-Zeilenenden hat. Ich erkläre im Folgenden, wie
die Generierung eines
<a href="http://en.wikipedia.org/wiki/Self-signed_certificate" class="ext-link"><span class="icon">​</span>Self-Signed Key</a>
unter Linux abläuft. Es genügt, folgendes Skript auszuführen:

<div class="code">

    #!/bin/bash

    # Paßwortgeschützten Server Key erzeugen
    openssl genrsa -des3 -out server.key 1024

    # Ungeschützte Version extrahieren (der SSL-Server kann ja nicht
    # vor der Benutzung selbst ein Paßwort eingeben)
    openssl rsa -in server.key -out server.key.unsecure

    # Certificate Signing Request (CSR) mit persönlichen Daten erzeugen
    openssl req -new -key server.key -out server.csr

    # Ein Jahr gültiges, selbst signiertes Zertifikat anfordern
    openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

    # CSR wird nicht mehr benötigt
    rm server.csr

    # Schlüssel + Zertifikat (in dieser Reihenfolge!)



    # in einer Datei zusammenführen
    cat server.key.unsecure server.crt > stunnel-key.pem

    # Nachschauen, ob auch alles da ist
    ls -l

</div>

Der gesamte Vorgang erfordert zwischendurch die Eingabe einer Passphrase
für den Serverschlüssel sowie von persönlichen Daten für das Zertifikat.
Das sieht dann inkl. Ein- und Ausgaben beispielsweise so aus:

``` {.wiki}
$ openssl genrsa -des3 -out server.key 1024
Generating RSA private key, 1024 bit long modulus
..................++++++
.......++++++
e is 65537 (0x10001)
Enter pass phrase for server.key:
Verifying - Enter pass phrase for server.key:

$ openssl rsa -in server.key -out server.key.unsecure
Enter pass phrase for server.key:
writing RSA key

$ openssl req -new -key server.key -out server.csr
Enter pass phrase for server.key:
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:DE
State or Province Name (full name) [Some-State]:Bavaria
Locality Name (eg, city) []:Munich
Organization Name (eg, company) [Internet Widgits Pty Ltd]:ACME Ltd.
Organizational Unit Name (eg, section) []:
Common Name (eg, YOUR name) []:Manni Muster
Email Address []:manni@acme.de

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:

$ openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
Signature ok
subject=/C=DE/ST=Bavaria/L=Munich/O=ACME Ltd./CN=Manni Muster/emailAddress=manni@acme.de
Getting Private key
Enter pass phrase for server.key:

$ rm server.csr 

$ cat server.key.unsecure server.crt > stunnel-key.pem

$ ls -l
insgesamt 16
-rw-r--r-- 1 ubuntu ubuntu  895 2007-02-26 21:50 server.crt
-rw-r--r-- 1 ubuntu ubuntu  963 2007-02-26 21:41 server.key
-rw-r--r-- 1 ubuntu ubuntu  887 2007-02-26 21:42 server.key.unsecure
-rw-r--r-- 1 ubuntu ubuntu 1782 2007-02-26 22:00 stunnel-key.pem
```

Anschließend haben wir in Form der Datei `stunnel-key.pem`, was wir
wollten: ein selbst signiertes Schlüsselpaar für unseren HTTPS-Server.
Das muß jetzt nur noch irgendwie auf die Box. Dafür gibt es zwei Wege:

-   Einbau in die Firmware: Einfach an den gewünschten Ort unter
    `<Mod-Verzeichnis>/root` kopieren, z.B. nach
    `/usr/share/stunnel-key.pem`.
-   Einbau in `/var/flash/debug.cfg` oder `/tmp/flash/rc.custom` in der
    üblichen Form eines Hier-Dokuments, welchen beim Booten der Box
    entpackt wird, z.B. nach `/tmp/stunnel-key.pem` oder nach
    `/mod/usr/share/stunnel-key.pem`. Das
    <a href="http://en.wikipedia.org/wiki/Here-document" class="ext-link"><span class="icon">​</span>Here-Dokument</a>
    kann so aussehen:
    <div class="code">

        cat << EOF_CERT > /tmp/stunnel-key.pem
        -----BEGIN RSA PRIVATE KEY-----
        # Server-Schlüssel ...
        -----END RSA PRIVATE KEY-----
        -----BEGIN CERTIFICATE-----
        # Zertifikat ...
        -----END CERTIFICATE-----
        EOF_CERT

    </div>

Wo auch immer die Schlüsseldatei liegt, wir müssen uns in der
*stunnel*-Konfiguration lediglich auf den richtigen Ablageort beziehen.
Weiter geht's:

Über die Freetz-Oberfläche sorgen wir dafür, daß *stunnel* als Dienst
automatisch gestartet wird und geben unter *Einstellungen → stunnel
services* folgende Konfiguration ein, um eben diese Web-Oberfläche, in
der wir uns gerade aufhalten, zukünftig HTTPS-gesichert verfügbar zu
machen:

``` {.wiki}
[freetz_web]
cert = /tmp/stunnel-key.pem
client = no
accept = 443
connect = 81
```

D.h. nichts anderes, als daß wir einen von uns
<a href="../../WikiStart.html" class="wiki">Freetz</a> getauften Service
verfügbar machen, welcher eingehende SSL-Verbindungen auf dem HTTPS-Port
443 akzeptiert und diese nach dem Entschlüsseln an den Port 81 des
Freetz-Webservers weiterleitet. Wichtig: Das Ganze läuft nicht im
Client-, sondern im Server-Modus.

Das war's schon! Jetzt können wir ausprobieren, was passiert, wenn wir
<a href="https://fritz.box" class="ext-link"><span class="icon">​</span>https://fritz.box</a>
aufrufen. Es sollten zunächst der Passwort-Dialog von Freetz und
anschließend die Web-Oberfläche erscheinen.

Wenn wir jetzt noch Services für Port 80 (AVM-Oberfläche) und/oder Port
82 ([WoL?]-Oberfläche) haben wollen, fügen wir einfach entsprechende
Abschnitte in die Konfiguration ein nach obigem Muster.

![/!\\](../../../chrome/wikiextras-icons-16/exclamation.png)
**Achtung:** Um den oder die HTTPS-Ports nach außen verfügbar zu machen,
müssen entweder die üblichen Einstellungen in `/var/flash/ar7.cfg`
vorgenommen werden, also z.B. folgender Abschnitt unter *forwardrules*

``` {.wiki}
        "tcp 0.0.0.0:443 0.0.0.0:443",
```

oder aber über die AVM-Oberfläche ein entsprechendes
<a href="http://de.wikipedia.org/wiki/Portweiterleitung" class="ext-link"><span class="icon">​</span>Port Forwarding</a>
auf ein virtuelles Interface konfiguriert werden. Das Ganze benötigen
wir pro Service, d.h. wir müssen uns entscheiden, welcher Service den
"Premium Port" 443 bekommt, der von überall her erreichbar sein sollte.
Ich schlage vor, der Freetz-Oberfläche diesen Port zu geben, denn
dadurch gelangen wir an die Rudi-Shell und können somit alles mit der
Box anstellen, was wir wollen.

![/!\\](../../../chrome/wikiextras-icons-16/exclamation.png)
**Wichtig:** Es muß wohl nicht weiter erklärt werden, weshalb bei diesem
Szenario einem sicheren Passwort für die Web-Oberfläche besondere
Bedeutung zukommt…

HTTPS-Zugriff reloaded & improved
---------------------------------

Die Aussicht auf ein Paket von (bei mir) 1.310 KB für die oben
beschriebene Lösung ist natürlich ein K.O.-Kriterium für kleine Boxen,
die sowieso schon mit dem Speicherplatz für einen Firmware-Mod
haushalten müssen. Wer sowieso OpenSSL auf der Box für etwas anderes
braucht, dem werden die 160 KB für **stunnel + zlib** zusätzlich nicht
mehr viel ausmachen. Aber wer SSL nur für den HTTPS-Server benötigt,
würde sich sicher über eine schlankere Variante freuen. Das Schöne ist:
es gibt eine.

Es gibt eine für Embedded-Systeme optimierte Open-Source-SSL-Bibliothek
Namens
<a href="http://www.matrixssl.org" class="ext-link"><span class="icon">​</span>matrixssl</a>.
Außerdem hat jemand für
<a href="http://openwrt.org" class="ext-link"><span class="icon">​</span>OpenWRT</a>
den kleinen Wrapper
<a href="http://znerol.ch/svn/matrixtunnel/trunk" class="ext-link"><span class="icon">​</span>matrixtunnel</a>
geschrieben, welcher unsere Alternative zu
<a href="../stunnel.html" class="wiki">stunnel</a> sein wird. Und es
gibt das Ganze auch bereits als
<a href="../matrixtunnel.html" class="wiki">Paket für Freetz</a>. Es
handelt sich um ein Paket und eine Bibliothek mit der Gesamtgröße von
110 KB(!). Das entspricht einer Platzersparnis von ca. 92% gegenüber der
ersten Lösung und funktioniert genauso gut nach meinen bisherigen
Erfahrungen. So schnell wie ohne Verschlüsselung ist das Browsen
subjektiv mit beiden HTTPS-Varianten nicht, aber absolut in Ordnung zum
Arbeiten.

*Inzwischen wurde auch
<a href="../xrelayd.html" class="wiki">xrelayd</a> der Nachfolger von
<a href="../matrixtunnel.html" class="wiki">matrixtunnel</a> in Freetz
aufgenommen. Hier wird <a href="../xyssl.html" class="wiki">xyssl</a>
(inzwischen polarssl) als Crypt-Lib eingesetzt.*

Der Aufruf, den man am besten in einer der beim Start ausgeführten
Dateien (siehe Beschreibung der **stunnel**-Variante) unterbringt, sieht
beispielhaft so aus:

<div class="code">

    matrixtunnel -A cert.pem  -p server_key.pem -d 443 -r 81 -P /tmp/matrixssl.pid

</div>

Ich verwende übrigens für `-A` und `-p` denselben Dateinamen und
dieselbe kombinierte Datei mit Serverschlüssel und Zertifikat wie für
*stunnel* (Bauanleitung s.o.). Gibt man zusätzlich `-f` an, startet der
Server im Vordergrund und man kann die Ausgaben beobachten. Einen
Debug-Schalter gibt es auch - einfach mal mit `-?` aufrufen und schauen.

Übrigens: <a href="../matrixtunnel.html" class="wiki">matrixtunnel</a>
kann auch für jede Schnitstelle (IP-Adresse) eine andere Regel nutzen.
Einfach die IP-Addresse vor dem Port (ip:port) angeben wie z.B.

<div class="code">

    # ds_mod web über SSL auf LAN
    matrixtunnel -A mycert.pem -p mycert.pem -d 192.168.1.1:443 -r 192.168.1.1:81 -P /tmp/matrixssl.pid
    # eigene Internetseite über SSL auf Virtual IP für externen Zugang
    matrixtunnel -A mycert.pem -p mycert.pem -d 192.168.1.253:443 -r 192.168.1.253:82 -P /tmp/matrixssl.pid 

</div>

Firmware remote flashen
-----------------------

Auch das geht mit Rudi wunderbar, wie ich seit längerer Zeit in einem
<a href="http://www.ip-phone-forum.de/showthread.php?p=846233" class="ext-link"><span class="icon">​</span>Beitrag im Forum</a>
beschrieben habe. Hier nochmals der Code, den man in der Rudi-Shell auf
einmal ausführen kann. Vorher stoppen wir am besten noch einige
Freetz-Dienste, welche dem im Code aufgerufenen AVM-Skript nicht bekannt
sind und die deshalb weiter laufen und Speicher verbrauchen würden.

<div class="code">

    # Bevor wir anfangen, ein Hintergrundbefehl: notfalls in 10 min die Box
    # zwangsweise neu starten, das müßte für Download + FW-Update reichen.
    { sleep 600 ; reboot -f; } &

    {
    # Unnötige Dienste stoppen, aber websrv und dsld weiter laufen lassen
    prepare_fwupgrade start_from_internet
    # FW-Image herunterladen und direkt nach "/" entpacken
    wget -q -O - http://mein.server.xy/mein.image 2> /dev/null | tar -C / -x
    # Restliche Dienste stoppen
    prepare_fwupgrade end
    # Installation vorbereiten
    /var/install
    # Installation initialisieren
    /var/post_install
    # Box neu starten
    reboot
    }

</div>

Dieser Code funktioniert übrigens nicht nur in der Rudi-Shell, sondern
grundsätzlich auch innerhalb einer Telnet- oder SSH-Sitzung.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](tips%3Faction=diff&version=6.html "Version 6 von oliver: Update")
<a href="/timeline?from=2011-03-16T21%3A36%3A28Z&amp;precision=second" class="timeline" title="Siehe Journal am 16.03.2011 21:36:28">vor 7 Jahren</a>]{}
[Zuletzt geändert am 16.03.2011 21:36:28]

</div>

</div>

-   Tags
-   [https](/tags/https)
-   [remote](/tags/remote)

</div>
