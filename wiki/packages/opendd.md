<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

OpenDD
======

[[[![Konfigurationsseite
OpenDD](/screenshots/177?width=200&format=raw&height=145)](/screenshots/177?format=raw "Konfigurationsseite OpenDD")[[OpenDD](/screenshots/177 "Konfigurationsseite OpenDD")]]]
OpenDD ist ein Client um dynamische DNS Einträge zu aktualisieren.
Vorteil gegenüber <a href="inadyn-mt.html" class="wiki">inadyn</a> ist,
dass sich OpenDD nicht ständig im Arbeitsspeicher befindet sondern nur
nach einem Reconnect gestartet wird. Es kann eine eMail bei IP-Wechsel
versendet werden. Ausgaben werden über Syslog ausgegeben

nach 25 Tagen Updaten
---------------------

Diese Option sollte man wählen, wenn sich die IP längere Zeit nicht
ändert, wie es bei Kabelinternet Anbietern üblich ist. Dadurch wird
vermieden, dass nach 1 Monat der Hostname deaktiviert wird. Sollte die
Box länger nicht neu gestartet werden bitte noch "cron" einschalten,
damit die Überprüfung erfolgt. Der Eintrag für cron wird von OpenDD
automatisch erstellt.\
Nach solch einem erzwungenen Update wird die Datei
`/tmp/flash/opendd/opendd.onforcedupdate` ausgeführt. Damit kann zB ein
Skript zum Einloggen auf der DynDns-Webseite ausgeführt werden, um eine
Sperre des Domainnamens zu verhindern. Dies Skript muss aber zusätzlich
von <a href="onlinechanged.html" class="wiki">onlinechanged</a>
ausgeführt werden! Beispielskripte:
<a href="http://forum.mbremer.de/viewtopic.php?f=62&amp;t=1756&amp;p=24340#p24340" class="ext-link"><span class="icon">​</span>http://forum.mbremer.de/viewtopic.php?f=62&amp;t=1756&amp;p=24340#p24340</a>

get\_ip Parameter
-----------------

Hiermit wird konfiguriert wie die externe IP ermittelt wird. Ab
Trunk-Version
<a href="/changeset/7376" class="changeset" title="get_ip: default method could be set via webif
opendd, vsftpd &amp; box_info: ...">r7376</a> wird get\_ip an
<a href="mod.html#get_ip" class="wiki">zentraler Stelle</a>
konfiguriert, wodurch diese Option bei opendd entfällt.

Account
-------

Hier werden die Daten des DNS-Kontos eingetragen:

  -------------- ------------------------------------------------------------------------------
  Server         Angabe des genutzten DNS-Providers (z.B. Dyndns: members.dyndns.org)
  Hostname       Der DNS-Name, für den man sich registriert hat (z.B. Musterman.heimnetz.org)
  Benutzername   Der Benutzername des Accounts
  Passwort       Das Passwort des Accounts
  SSL nutzen     Wenn der Account verschlüsselt aktualisiert werden soll (Port 443)
  -------------- ------------------------------------------------------------------------------

Das SSL-Zertifikat findet sich in der Buildumgebung unter:\
`.../freetz-trunk/packages/target-mipsel_uClibc-0.9.29/opendd-0.7.9/root/etc/default.opendd/opendd.pem`

E-Mail
------

In diesem Abschnitt kann eine E-Mail-Benachrichtigung eingerichtet
werden:

  ------------------- --------------------------------------------------------------------------------------------------
  eMail verschicken   Mit dieser Option wird das Versenden des Statusreports aktiviert/ deaktiviert
  Absender            E-Mail-Adresse, mit welcher der Report versendet werden soll (z.B. Musterman@internet.de)
  Empfänger           E-Mail-Adresse, an die der Report gesendet werden soll (kann die gleiche wie Absender sein)
  E-Mail-Server       Postausgangs-Server des Absender-Accounts (z.B. für Freenet: mx.freenet.de)
  Benutzername        Benutzername des Absender-Accounts
  Passwort            Passwort des Absender-Accounts
  Timeout             Wie lange auf eine Antwort des E-Mail Servers gewartet wird (nur Freetz, [\#2132](/ticket/2132))
  max. Versuche       Maximale Anzahl an Versuchen den E-Mail Server zu erreichen (nur Freetz, [\#2132](/ticket/2132))
  ------------------- --------------------------------------------------------------------------------------------------

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](opendd%3Faction=diff&version=10.html "Version 10 von cuma: timeout & retry")
<a href="/timeline?from=2013-09-11T21%3A06%3A06Z&amp;precision=second" class="timeline" title="Siehe Journal am 11.09.2013 21:06:06">vor 4 Jahren</a>]{}
[Zuletzt geändert am 11.09.2013 21:06:06]

</div>

</div>

-   Tags
-   [dyndns](/tags/dyndns)
-   [network](/tags/network)
-   [packages](../packages.html)

</div>
