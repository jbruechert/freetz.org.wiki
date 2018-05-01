<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Voraussetzungen](shutdown.html#Voraussetzungen)
2.  [Konfiguration der Fritzbox](shutdown.html#KonfigurationderFritzbox)
    1.  [Keys erzeugen](shutdown.html#Keyserzeugen)
    2.  [Konfiguration der Fritzbox für herunterzufahrenden
        Linux-Rechner](shutdown.html#KonfigurationderFritzboxfürherunterzufahrendenLinux-Rechner)
    3.  [Konfiguration der Fritzbox für herunterzufahrenden
        Windows-Rechner](shutdown.html#KonfigurationderFritzboxfürherunterzufahrendenWindows-Rechner)
3.  [Konfiguration des herunterzufahrenden
    Linux-Rechners](shutdown.html#KonfigurationdesherunterzufahrendenLinux-Rechners)
4.  [Konfiguration des herunterzufahrenden Windows-Rechners (getestet
    unter
    …](shutdown.html#KonfigurationdesherunterzufahrendenWindows-RechnersgetestetunterWindowsXP)
5.  [Bemerkungen](shutdown.html#Bemerkungen)

</div>

Rechner im Netz herunterfahren
==============================

Mit den Freetz-Paketen wol und callmonitor existieren einfach zu
konfigurierende Möglichkeiten, einen Rechner im Netz mittels
Mobiltelefon oder Freetz-Webinterface zu starten. Ebenso einfach
bedienbar ist das Herunterfahren eines Rechners hinter einer Fritzbox.
Die Konfiguration ist keine Hexerei, es funktioniert sowohl für Linux-
als auch Windows-Rechner.

Voraussetzungen
---------------

-   Fritzbox mit den Paketen "dropbear" (inklusive ssh-client) und
    "callmonitor"

Konfiguration der Fritzbox
--------------------------

### Keys erzeugen

-   Auf Fritzbox einloggen, Ordner erstellen und Public Keys erzeugen:
    <div class="code">

        mkdir /var/tmp/flash/ssh
        cd /var/tmp/flash/ssh
        dropbearkey -t rsa -f rsakey_box

    </div>

<!-- -->

-   Public Key extrahieren:
    <div class="code">

        dropbearkey -y -f rsakey_box | grep ssh > rsakey_box.pub

    </div>

### Konfiguration der Fritzbox für herunterzufahrenden Linux-Rechner

-   Auf Fritzbox Datei (etwa
    /var/tmp/flash/ssh/shutdown\_linuxrechner.sh) mit folgendem Inhalt
    erzeugen (Manche Distributionen verhindern in der
    Standardeinstellung, dass der Benutzer "root" sich einloggen kann.
    Ändere dies oder, ersetze "root" am besten durch einen Benutzer, der
    aus Sicherheitsgründen nur die Rechte zum Herunterfahren des
    Rechners hat):

<div class="code">

    ssh -i /var/tmp/flash/ssh/rsakey_box root@<ip_rechner> "shutdown -h now"

</div>

-   Füge als abschließende Konfigurationsmaßnahme auf der Fritzbox
    folgende Zeile zu den Listenern des Callmonitors hinzu:

``` {.wiki}
in:request ^<abgangsrufnummer> ^<eingangsrufnummer> HOME=/mod/root && /var/tmp/flash/ssh/shutdown_linuxrechner.sh
```

### Konfiguration der Fritzbox für herunterzufahrenden Windows-Rechner

-   Auf Fritzbox Datei (etwa
    /var/tmp/flash/ssh/shutdown\_windowsrechner.sh) mit folgendem Inhalt
    erzeugen, &lt;benutzername&gt; durch den Windows-Benutzernamen
    ersetzen:
    <div class="code">

        ssh -i /var/tmp/flash/ssh/rsakey_box <benutzername>@<ip_rechner> "shutdown -s"

    </div>

<!-- -->

-   Folgende Zeile zu den Listenern des Callmonitors hinzufügen:

    ``` {.wiki}
    in:request ^<abgangsrufnummer> ^<eingangsrufnummer> HOME=/mod/root && /var/tmp/flash/ssh/shutdown_windowsrechner.sh
    ```

Konfiguration des herunterzufahrenden Linux-Rechners
----------------------------------------------------

-   Public-Key (ja genau, jenen den wir vorhin extrahiert haben) von
    Fritzbox auf Zielrechner kopieren und authorisieren (evt. root durch
    /home/&lt;benutzername&gt; ersetzen, dann auch dafür sorgen, dass
    dieser Benutzer die Rechte hat, den Rechner runterzufahren):
    <div class="code">

        cat rsakey_box.pub >> /root/.ssh/authorized_keys

    </div>

<!-- -->

-   OpenSSH-Server installieren und starten.

Konfiguration des herunterzufahrenden Windows-Rechners (getestet unter Windows XP)
----------------------------------------------------------------------------------

-   Public-Key von Fritzbox auf Zielrechner kopieren, in
    "authorized\_keys" umbenennen und im Ordner c:\\Dokumente und
    Einstellungen\\benutzername\\.ssh\\ ablegen. Auf dem Rechner des
    Autors musste der Ordner (des vorangestellten Punktes wegen) im
    Terminal angelegt werden (mkdir .ssh).

<!-- -->

-   <a href="http://sshwindows.sourceforge.net/" class="ext-link"><span class="icon">​</span>Openssh</a>
    installieren.

<!-- -->

-   Konfigurationsdatei c:\\programme\\openssh\\etc\\sshd\_config
    anpassen. Folgende Werte korrigieren:

    ``` {.wiki}
    StrictModes no
    RSAAuthentication yes
    PubkeyAuthentication yes
    AuthorizedKeysFile  .ssh/authorized_keys
    ```

Nun kann der Rechner mittels Anrufen der im Listener des Callmonitors
eingegebenen Rufnummer gestartet werden. Es funktioniert auch über das
Freetz-Webinterface, Extras, Testanruf.

Bemerkungen
-----------

-   Der herunterzufahrende Rechner muss in /mod/root/.ssh/known\_hosts
    eingetragen sein. Am einfachsten erreichst du das dadurch, dass du
    dich einmal von der Fritzbox aus mit dem Rechner über ssh
    verbindest.

<!-- -->

-   Damit die erstellten Dateien nicht durch einen Neustart der Fritzbox
    verlorengehen, muss noch der Befehl "modsave flash" ausgeführt
    werden.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](shutdown%3Faction=diff&version=16.html "Version 16 von franzb")
<a href="/timeline?from=2009-08-27T13%3A32%3A25Z&amp;precision=second" class="timeline" title="Siehe Journal am 27.08.2009 13:32:25">vor 9 Jahren</a>]{}
[Zuletzt geändert am 27.08.2009 13:32:25]

</div>

</div>

</div>
