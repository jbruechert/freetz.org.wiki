<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Howtos: Allgemeines

1.  [Rechner im Netz
    herunterfahren](shutdown#RechnerimNetzherunterfahren)
    1.  [Voraussetzungen](shutdown#Voraussetzungen)
    2.  [Konfiguration der Fritzbox](shutdown#KonfigurationderFritzbox)
    3.  [Konfiguration des herunterzufahrenden
        Linux-Rechners](shutdown#KonfigurationdesherunterzufahrendenLinux-Rechners)
    4.  [Konfiguration des herunterzufahrenden Windows-Rechners
        (getestet unter
        …](shutdown#KonfigurationdesherunterzufahrendenWindows-RechnersgetestetunterWindowsXP)
    5.  [Bemerkungen](shutdown#Bemerkungen)
2.  [Sonstige Infos für Newbie's](newbie/other#SonstigeInfosfürNewbies)
    1.  [Wie könnte mein nächstes Image
        aussehen:](newbie/other#WiekönntemeinnächstesImageaussehen:)
    2.  [Sonstige Fragen](newbie/other#SonstigeFragen)
    3.  [Linux-Befehle (Zielgruppe
        Newbies)](newbie/other#Linux-BefehleZielgruppeNewbies)
3.  [Was mache ich, wenn sich meine Box nicht Freetzen
    lässt](newbie/errors#WasmacheichwennsichmeineBoxnichtFreetzenlässt)
    1.  [FAQ's lesen und Tickets
        durchsuchen](newbie/errors#FAQslesenundTicketsdurchsuchen)
    2.  [Suchfunktion des IPPF
        benutzen](newbie/errors#SuchfunktiondesIPPFbenutzen)
    3.  [Einen neuen Thread im IPPF
        eröffnen](newbie/errors#EinenneuenThreadimIPPFeröffnen)
4.  [Wie baue ich meinen ersten trunk
    ?](first_trunk#Wiebaueichmeinenerstentrunk)
    1.  [Beschreibung für ein Trunk-Image inkl. Samba und
        VSFTP](first_trunk#BeschreibungfüreinTrunk-Imageinkl.SambaundVSFTP)
    2.  [Trunk-Image bauen](first_trunk#Trunk-Imagebauen)
    3.  [Image für einen Speedport
        bauen](first_trunk#ImagefüreinenSpeedportbauen)
5.  [Wake on Lan (WoL) mit der Fritzbox](wol#WakeonLanWoLmitderFritzbox)
    1.  [Möglichkeiten der Nutzung von
        WoL](wol#MöglichkeitenderNutzungvonWoL)
    2.  [Callmonitor](wol#Callmonitor)
    3.  [Shellscripte](wol#Shellscripte)
6.  [Swap-File anlegen](create_swap#Swap-Fileanlegen)
    1.  [Was ist ein Swap-File, und wofür brauche ich
        es?](create_swap#WasisteinSwap-Fileundwofürbraucheiches)
    2.  [Wie lege ich es an?](create_swap#Wielegeichesan)
7.  [Installation](install#Installation)
    1.  [Virtuelles Linux: Freetz-Linux für
        VMware-Player](install#VirtuellesLinux:Freetz-LinuxfürVMware-Player)
    2.  [Vorbereitung](install#Vorbereitung)
    3.  [Durchführung mit Windows OS](install#DurchführungmitWindowsOS)
    4.  [Durchführung mit Linux OS](install#DurchführungmitLinuxOS)
    5.  [coLinux / andLinux /
        speedLinux](install#coLinuxandLinuxspeedLinux)
    6.  [Cygwin](install#Cygwin)
    7.  [Mac OS X](install#MacOSX)
8.  [Aktualisierung](install#Aktualisierung)
9.  [Fehlerbehebung](install#Fehlerbehebung)
10. [Manuelles einspielen des
    Images](install#ManuelleseinspielendesImages)
11. [Weiterführende Links](install#WeiterführendeLinks)
12. [Erste Schritte mit Freetz](newbie#ErsteSchrittemitFreetz)
    1.  [Fragen im Vorfeld](newbie#FragenimVorfeld)
    2.  [Wie muß ich meinen PC einstellen damit ich ein Image bauen
        kann?](newbie#WiemußichmeinenPCeinstellendamiticheinImagebauenkann)
    3.  [Wie baue ich mein erstes eigenes Image
        (Minimal-Image)](newbie#WiebaueichmeinersteseigenesImageMinimal-Image)
    4.  [Der Flashvorgang](newbie#DerFlashvorgang)
    5.  [Weiterführende Links](newbie#WeiterführendeLinks)
13. [External](external#External)
14. [Konfiguration](external#Konfiguration)
15. [Auswahl](external#Auswahl)
16. [Installation](external#Installation)
17. [Automatisches starten/stoppen von
    Diensten](external#AutomatischesstartenstoppenvonDiensten)
18. [Firmware-build-Prozess und
    Update](external#Firmware-build-ProzessundUpdate)
19. [Benutzer dauerhaft in der passwd
    speichern](user#Benutzerdauerhaftinderpasswdspeichern)
    1.  [Beschreibung (Freetz-1.2.x)](user#BeschreibungFreetz-1.2.x)
    2.  [Beschreibung (Freetz-1.1.x)](user#BeschreibungFreetz-1.1.x)
20. [Kleiner Webserver mit
    BusyBox](busybox_httpd#KleinerWebservermitBusyBox)
    1.  [Weiterführende Links](busybox_httpd#WeiterführendeLinks)
21. [Konfiguration](install/menuconfig#Konfiguration)
    1.  [General](install/menuconfig#General)
    2.  [Brandings](install/menuconfig#Brandings)
    3.  [Mod](install/menuconfig#Mod)
22. [Freetz Linux](freetz_linux#FreetzLinux)
    1.  [Freetz Linux unter
        VirtualBox](freetz_linux#FreetzLinuxunterVirtualBox)
    2.  [Freetz Linux unter VMWare](freetz_linux#FreetzLinuxunterVMWare)
    3.  [Freetz Linux unter Virtual
        PC](freetz_linux#FreetzLinuxunterVirtualPC)

</div>

Kleiner Webserver mit BusyBox
=============================

BusyBox enthält einen kleinen Webserver, den man z.B. so starten kann:

``` {.wiki}
httpd -P /var/run/port90.pid -p 90 -c /mod/etc/webcfg.conf -h /var/media/ftp/irgendwo/htdocs/ -r "Port 90"
```

Diese Zeile startet den Webserver auf Port 90, d.h. um ihn zu erreichen,
benutzt man
<a href="http://fritz.box:90" class="ext-link"><span class="icon">​</span>http://fritz.box:90</a>.
Wenn man in /var/media/ftp/irgendwo/htdocs/ eine Datei namens index.html
abgelegt hat, wird diese angezeigt.

Der Inhalt von Verzeichnissen wird nicht automatisch angezeigt. Dafür
kann man ein CGI-Skript mit dem Namen index.cgi im Unterverzeichnis
cgi-bin anlegen, im Beispiel also
/var/media/ftp/irgendwo/htdocs/cgi-bin/index.cgi.

``` {.wiki}
#!/bin/sh

# standardkonformen HTTP-Header erzeugen
echo -en "Content-Type: text/html\r\n\r\n"
cat << EOF
<html>
  <head>
    <title>Index of ${QUERY_STRING}</title>
  </head>
  <body>
    <h2>Index of ${QUERY_STRING}</h2>
    <table cellspacing="2" border="0">
      <tr align="left"><th>Name</th><th>&nbsp;&nbsp;Last modified</th><th>&nbsp;&nbsp;Size</th></tr>
      <tr><td colspan="3"><hr></td></tr>
      <tr><td>$([ "$QUERY_STRING" == "/" ] || echo '<a href="..">..</a>')</td></tr>
      $(
        # alle Fehler ins Nirvana umleiten
        exec 2>/dev/null
        # Datumsformat 1 zum Finden in der Verzeichnisliste
        date_format1="[A-Z][a-z]{2} [A-Z][a-z]{2} [ 123][0-9] [0-9]{2}:[0-9]{2}:[0-9]{2} [0-9]{4}"
        # langer Ersetzungsausdruck (daher separat), der eine Tabellenzeile
        # generiert
        replace="<tr><td><tt><a href=\"\3\">\3<\/a><\/tt><\/td><td><tt>\&nbsp;\&nbsp;\2<\/tt><\/td><td align=right><tt>\&nbsp;\&nbsp;\1<\/tt><\/td><\/tr>"
        # Datumsformat 2 zum Separieren eines führenden Leerzeichens bei der
        # Tageszahl (muß durch festes HTML-Leerzeichen &nbsp; ersetzt werden)
        date_format2="([A-Z][a-z]{2} [A-Z][a-z]{2} ) ([0-9] [0-9]{2}:[0-9]{2}:[0-9]{2} [0-9]{4})"
        busybox ls -lLep ../${QUERY_STRING} |
          # im Wurzelverzeichnis "cgi-bin" herausfiltern
          ([ "$QUERY_STRING" == "/" ] && grep -v 'cgi-bin' || cat) |
          # Zeilen numerieren, damit Reihenfolge innerhalb der beiden Gruppen
          # (Verzeichnisse und der Rest) später erhalten bleibt beim Sortieren
          awk '{printf("%5d %s\n", NR,$0)}' |
          # "X" vor Verzeichnisse setzen, "Y" vor den Rest ("X" < "Y")
          sed -r 's/^([0-9 ]+ d)/X \1/' |
          sed -r 's/^([0-9 ]+)/Y \1/' |
          # Sortieren bewirkt Gruppierung der Einträge
          sort |
          # Sortierhilfen + nicht benötigte Spalten löschen
          sed -r 's/^([^ ]+ +){6}(.*)/\2/' |
          # Dateigrößen für Verzeichnisse durch "---" ersetzen
          sed -r 's/^[0-9]+(.*)\/$/---\1/' |
          # eine Tabellenzeile je Verzeichniseintrag erzeugen
          sed -r "s/^([-0-9, ]+) ($date_format1) +(.*)$/$replace/" |
          # Sonderfall führendes Leerzeichen bei Tageszahl im Datum
          sed -r "s/$date_format2/\1\&nbsp;\2/"
      )
    </table>
  </body>
</html>
EOF
```

Der BusyBox-httpd kann auch PHP-Skripte ausführen, wenn man das
<a href="../../../packages/php.html" class="wiki">PHP-Package</a>
installiert hat. Dazu muss man in /mod/etc/webcfg.conf eine neue Zeile
einfügen:

``` {.wiki}
*.php:/usr/bin/php-cgi
```

Damit index.php-Dateien verarbeitet werden, kann man beim
index.cgi-Skript nach der ersten Zeile folgende Zeilen einfügen:

``` {.wiki}
if test -s "../${QUERY_STRING}/index.php" ; then
  echo -e "Status: 302 Found\r"
  echo -e "Location: index.php\r"
  exit 0
fi
```

Weiterführende Links
--------------------

-   <a href="http://www.ip-phone-forum.de/showthread.php?p=1211135" class="ext-link"><span class="icon">​</span>IPPF Artikel</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](busybox_httpd%3Faction=diff&version=2.html "Version 2 von elmicha")
<a href="/timeline?from=2010-10-03T15%3A12%3A55Z&amp;precision=second" class="timeline" title="Siehe Journal am 03.10.2010 15:12:55">vor 7 Jahren</a>]{}
[Zuletzt geändert am 03.10.2010 15:12:55]

</div>

</div>

</div>
