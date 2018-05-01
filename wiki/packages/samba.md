<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Package ins Image einbinden](samba.html#PackageinsImageeinbinden)
2.  [Verwandte Themen](samba.html#VerwandteThemen)
3.  [Konfigurieren des Pakets](samba.html#KonfigurierendesPakets)
    1.  [AVM Konfiguration](samba.html#AVMKonfiguration)
    2.  [Freetz Konfiguration](samba.html#FreetzKonfiguration)
        1.  [Pakete → Samba](samba.html#PaketeSamba)
        2.  [Einstellungen → Samba
            Freigaben](samba.html#EinstellungenSambaFreigaben)
        3.  [Einstellungen → Samba
            Erweitert](samba.html#EinstellungenSambaErweitert)

</div>

Samba
=====

[[[![Samba
Webinterface](/screenshots/204?width=381&format=raw&height=490)](/screenshots/204?format=raw "Samba Webinterface")[[Samba
Webinterface](/screenshots/204 "Samba Webinterface")]]] Dieses Paket
macht angeschlossen USB-Speicher oder das Dateisystem der FritzBox für
Windows als Dateifreigabe verfügbar (die Beschreibung basiert auf
freetz-1.2 mit Samba 3.0.37). Unter Linux kann dieser Speicher mittels
*smbmount*, *cifsmount*, etc. verfügbar gemacht werden. Natürlich ergibt
ein Samba-Server auf der FritzBox nur dann Sinn, wenn man einen
USB-Datenträger angeschlossen hat oder wenn man einen
<a href="davfs2.html" class="wiki">WebDav</a> im LAN bereitstellen
möchte - ein Samba-Client kann jedoch durchaus auch genutzt werden, um
der FritzBox externen Speicher zur Verfügung zu stellen - etwa von einem
<a href="http://de.wikipedia.org/wiki/Network_Attached_Storage" class="ext-link"><span class="icon">​</span>NAS</a>
Device.

Die Dateifreigabe ist zwar auch Bestandteil neuerer AVM Firmware, aber
das Freetz-Paket erweitert die Möglichkeiten:

  --------------------------------------------- ---------------------------------------------------- ---------------------------------------------------- ----------------------------------------------------
                                                AVM^1^                                               freetz^2^                                            Samba^3^
  Automatische Freigabe von USB-Speicher        ![(./)](../../chrome/wikiextras-icons-16/tick.png)   ![(./)](../../chrome/wikiextras-icons-16/tick.png)   ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  \* mit / ohne Passwort                        ![(./)](../../chrome/wikiextras-icons-16/tick.png)   ![(./)](../../chrome/wikiextras-icons-16/tick.png)   ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  \* nur lesen / lesen und schreiben            ![(./)](../../chrome/wikiextras-icons-16/tick.png)   ![(./)](../../chrome/wikiextras-icons-16/tick.png)   ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  \* für FAT, FAT32                             ![(./)](../../chrome/wikiextras-icons-16/tick.png)   ![(./)](../../chrome/wikiextras-icons-16/tick.png)   ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  \* für EXT2, EXT3, NTFS                       -^4^                                                 ![(./)](../../chrome/wikiextras-icons-16/tick.png)   ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  Arbeitsgruppe und Servername konfigurierbar   -                                                    -                                                    ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  Dateigröße über 2GB                           -                                                    -                                                    ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  In der Netzwerkumgebung sichtbar              -                                                    -                                                    ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  Manuell konfigurierte Freigaben               -                                                    -                                                    ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  Master Browser                                -                                                    -                                                    ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  Detailierte Konfiguration des Servers         -                                                    -                                                    ![(./)](../../chrome/wikiextras-icons-16/tick.png)
  --------------------------------------------- ---------------------------------------------------- ---------------------------------------------------- ----------------------------------------------------

^1^ wenn Dateifreigabe für das Modell vorgesehen ist\
^2^ Freetz mit AVM-Samba\
^3^ Freetz mit "eigenem" Samba\
^4^ NTFS/EXT2 bei Modellen ab Generation x2xx (EXT2 nicht bei 7270v1),
EXT3/4 bei Modellen ab Firmware 5.x

Package ins Image einbinden
---------------------------

Im menuconfig unter `Package selection -> Standard packages` befindet
sich

-   *Samba 3.0.37 smbd (Filesharing)*\
    Damit wird Dateifreigabe möglich.
-   *Samba 3.0.37 nmbd (Nameservices)*\
    Dies macht die FritzBox in der Netzwerkumgebung sichtbar. `nmbd`
    kann nur gewählt werden, wenn `smbd` ausgewählt ist.

Verwandte Themen
----------------

Unter `Patches` befindet sich

-   *Patch USB storage names* … mit zusätzlichen Unterpunkten.\
    Diese beeinflussen ebenfalls Details der Dateifreigabe.
-   *Remove smbd*
    ![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Diese
    Option sollte deselektiert sein und wird bei der Auswahl des
    Samba-Packages aus menuconfig entfernt.

Konfigurieren des Pakets
------------------------

### AVM Konfiguration

Die Optionen der original AVM Firmware sind unverändert verfügbar (unter
*Erweiterte Einstellungen → USB-Geräte → USB-Speicher*) . Dies sind:

-   aktivieren / deaktivieren des Dateiservers (Samba)
-   Zugriffsberechtigung für die automatischen Freigaben: nur lesen /
    lesen und schreiben
-   Kennwort

### Freetz Konfiguration

Im Freetz Webinterface werden die zusätzlichen Möglichkeiten des Pakets
konfiguriert.

#### Pakete → Samba

-   **Arbeitsgruppe**\
    unter dieser Arbeitsgruppe wird der Server in der Netzwerkumgebung
    von Windows sichtbar
-   **Name des Servers**\
    der Name des Server in seiner Arbeitsgruppe
-   **Beschreibung des Servers**\
    und seine zusätzliche Beschreibung
-   Optionen für den **Master Browser**\
    Wenn mehrere Windows Systeme im gleichen Netzwerksegment vorhanden
    sind, übernimmt eines die Aufgabe, eine Liste mit verfügbaren
    Systemen zu verwalten. Die folgenden Parameter bestimmen, ob die
    FritzBox diese Aufgabe übernimmt und *Master Browser* wird. Details
    unter
    <a href="http://us3.samba.org/samba/docs/using_samba/ch07.html#samba2-CHP-7-TABLE-2" class="ext-link"><span class="icon">​</span>http://us3.samba.org/samba/docs/using_samba/ch07.html#samba2-CHP-7-TABLE-2</a>
    -   OS Level für Election\
        Mit dem Standardwert von 20 wird die FritzBox fast immer *Master
        Browser*.
    -   Bevorzugter Master\
        Wenn dies gewählt ist, versucht die FritzBox nach dem Booten
        einen eventuell schon vorhanden Master Browser abzulösen.
-   Auswahl der **Netzwerkschnittstelle**\
    Hier wird das Netzwerksegment angegeben, für das die Box die
    Dateifreigabe bereit stellt. Es kann leer gelassen werden. Dann gilt
    die Dateifreigabe für alle Netzwerksegment, in der sich die Box
    befindet.\
    ![/!\\](../../chrome/wikiextras-icons-16/exclamation.png)
    **Achtung:** Wenn die Box direkt mit dem Internet verbunden ist,
    sollte man sicher sein der der interne Firewall in Ordnung ist.
    Sonst könnte das eine Angriffsmöglichkeit aus dem gesamten Internet
    eröffnen.
-   Startmodus\
    Hier kann entweder **automatisch** oder **manuell** ausgewählt
    werden. (*TODO: Wird smbd auch von den Hotplug-Skripten gestartet*?)

[]

#### Einstellungen → Samba Freigaben

Zusätzlich zum USB-Speicher, der beim Anschließen automatisch eine
Freigabe erzeugt, können hier statische Freigaben definiert werden. Z.
B. das Dateisystem der FritzBox oder ausgewählte Verzeichnisse des
USB-Speichers als selbständige Freigabe.\
Konfiguriert werden kann:

-   **Path**: Der FritzBox-interne Pfad des Verzeichnisses, das
    freigegeben wird.
-   **Name**: Unter diesem Namen ist die Freigabe für Windows sichtbar
-   **guest ok**: *1*: Legt fest, dass auf diese Freigabe auch ohne
    Kennwort zugegriffen werden kann. Das Kennwort wird in der
    Konfiguration der FritzBox festgelegt.
-   **read only**: *1*: Auf diese Freigabe kann nur lesend zugegriffen
    werden. *0*: Lese- und Schreibzugriff
-   **comment 1**: *-*: Beschreibung folgt
-   **comment 2**: Beschreibung / Kommentar, den Windows mit dieser
    Freigabe anzeigt.

**Beispiel:**

``` {.wiki}
/var/media/ftp/uStor01/Videos hdd1 1 0 - Videos 
/var/media/ftp/uStor01/Bilder hdd1 1 0 - Bilder 
/var/media/ftp/uStor01/Musik hdd1 1 0 - Musik 
```

Bei Nutzung eines USB-Speichers ist zu beachten, dass die Zugriffsrechte
entsprechend gesetzt sein müssen. Wurde der Speicher an einem
Fremdrechner z. B. mit ext2 oder ext3 formatiert, sind oft keine
Schreibrechte und auch nicht `ftpuser` als Eigentümer gesetzt. In der
FRITZBox kann das mit folgenden Kommandos korrigiert werden:

``` {.wiki}
chmod -R 777 uStor01
```

``` {.wiki}
chown ftpuser -R uStor01
```

[]

#### Einstellungen → Samba Erweitert

Hier können sich die Experten austoben und beliebige globale Optionen
für Samba definieren: Der eingegebene Text wird verbatim ans Ende der
`[global]` - Sektion in der Samba-Konfiguration eingefügt.\
Details unter
<a href="http://samba.org/samba/docs/using_samba/ch06.html" class="ext-link"><span class="icon">​</span>http://samba.org/samba/docs/using_samba/ch06.html</a>

Weitere Tuningmöglichkeiten gibt es hier:
<a href="http://lug.krems.cc/docu/samba/appb_02.html" class="ext-link"><span class="icon">​</span>http://lug.krems.cc/docu/samba/appb_02.html</a>

Für Performanceverbesserungen kann folgendes unter 'Erweitert'
eingetragen werden:\

``` {.wiki}
socket options = TCP_NODELAY IPTOS_LOWDELAY
read raw = yes
write raw = yes
oplocks = yes
max xmit = 65535
dead time = 15
getwd cache = yes
```

Nichtexperten können diese Einstellung einfach leer lassen.\
Falls bei Windows 7 64-bit ein BSOD auftritt "oplocks = no" setzen,
siehe
<a href="http://www.ip-phone-forum.de/showpost.php?p=1538911&amp;postcount=1" class="ext-link"><span class="icon">​</span>IPPF</a>.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](samba%3Faction=diff&version=25.html "Version 25 von colonia27: fixed link")
<a href="/timeline?from=2015-01-06T12%3A35%3A37Z&amp;precision=second" class="timeline" title="Siehe Journal am 06.01.2015 12:35:37">vor 3 Jahren</a>]{}
[Zuletzt geändert am 06.01.2015 12:35:37]

</div>

</div>

-   Tags
-   [daemons](/tags/daemons)
-   [filesystem](/tags/filesystem)
-   [packages](../packages.html)
-   [samba](/tags/samba)
-   [server](/tags/server)
-   [überarbeiten](/tags/%C3%BCberarbeiten)

</div>
