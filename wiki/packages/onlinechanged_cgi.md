<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Onlinechanged-CGI
=================

AVM-Firmwares beinhalten einen Mechanismus, welcher dafür sorgt, daß

-   beim Start der Box (Parameter \$1 hat den Wert "start"),
-   bei der Trennung der Internet-Verbindung (Parameter \$1 hat den Wert
    "offline") und auch
-   beim Neuaufbau der Internet-Verbindung (Parameter \$1 hat den Wert
    "online")

jeweils das Skript */bin/onlinechanged* aufgerufen wird, welches
wiederum weitere Skripten unterhalb der Verzeichnisse
*/etc/onlinechanged* und */var/tmp/onlinechanged*, sofern vorhanden,
aufruft. Diese Skripten (re-)initialisieren diverse Dienste, wie z.B.
WebDAV (Online-Speicher).

Auch diverse Freetz-Pakete benötigen die Möglichkeit, beim Wechsel des
Verbindungsstatus gewisse Aktionen durchzuführen, z.B. DynDNS-Hostnamen
mit neuer IP-Adresse zu registrieren, VPN-Verbindungen neu aufzubauen
etc. Das Paket Onlinechanged-CGI ermöglicht es dem Benutzer darüber
hinaus, eigene Aktionen anzustoßen, bspw. eine E-Mail mit der aktuellen
IP an den Benutzer zu senden.

**Hinweis:** AVM Onlinechanged funktioniert nur auf Geräten, die so
konfiguriert sind, daß sie die Internet-Verbindung selbst herstellen
(also i.d.R. via DSL oder via PPPoE), nicht auf Boxen hinter einem NAT
(z.B. bei "Internetverbindung mitbenutzen"). Falls auf solchen Geräten
auch Onlinechanged ausgeführt werden soll, geht das über den
<a href="../patches/replace_onlinechanged.html" class="wiki">Patch &quot;replace onlinechanged&quot;</a>,
der auch zur Anwendung kommt in Problemfällen bei Geräten, wo AVM
Onlinechanged nicht zuverlässig funktioniert (siehe entsprechendes
<a href="http://www.ip-phone-forum.de/showthread.php?t=231873" class="ext-link"><span class="icon">​</span>IPPF-Thema</a>).

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](onlinechanged_cgi%3Faction=diff&version=1.html "Version 1 von kriegaex: Initial version")
<a href="/timeline?from=2012-01-01T16%3A25%3A58Z&amp;precision=second" class="timeline" title="Siehe Journal am 01.01.2012 16:25:58">vor 6 Jahren</a>]{}
[Zuletzt geändert am 01.01.2012 16:25:58]

</div>

</div>

</div>
