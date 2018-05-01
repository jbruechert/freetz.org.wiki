<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

authorized\_keys
================

Mit dem authorized\_keys Package können diese für SSH benötigte Dateien
bearbeitet werden. Es ist im Webinterface unter "SSH" zu finden

-   authorized\_keys - enthält öffentliche Schlüssel zur
    Authentifizierung
-   known\_hosts - öffentliche Schlüssel zum Prüfen bekannter Server
-   id\_dsa - private Schlüssel im DSA Format
-   id\_rsa - private Schlüssel im RSA Format

Erläuterung zu den privaten Schlüsseln: Die Benutzer-Keys
\~/.ssh/id\_dsa und \~/.ssh/id\_rsa sind nicht notwendig. Wenn sie
vorhanden sind, kann sich damit der Client gegenüber dem Server
ausweisen. Dies ist eine Alternative zur Eingabe eines Paßwortes zur
Anmeldung. Diese beiden Dateien haben nichts mit den Host-Keys zu tun.
Diese sind für den SSH-Server notwendig, und sie werden automatisch
erstellt, wenn sie noch nicht vorhanden sind. Damit weist sich der
Server gegenüber dem Client aus.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](authorized-keys%3Faction=diff&version=5.html "Version 5 von oliver")
<a href="/timeline?from=2011-02-17T20%3A49%3A34Z&amp;precision=second" class="timeline" title="Siehe Journal am 17.02.2011 20:49:34">vor 7 Jahren</a>]{}
[Zuletzt geändert am 17.02.2011 20:49:34]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [security](/tags/security)

</div>
