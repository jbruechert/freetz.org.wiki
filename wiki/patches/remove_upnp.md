<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Was wird entfernt?](remove_upnp.html#Waswirdentfernt)
2.  [Was ist zu beachten?](remove_upnp.html#Wasistzubeachten)
3.  [Weiterführende Links](remove_upnp.html#WeiterführendeLinks)

</div>

Remove uPnP daemon
==================

**uPnP** steht für "**u**niversal **P**lug**'n'P**lay". Hiermit lassen
sich, sofern aktiviert und freigegeben, von Clients auf Verlangen Ports
an der Box freischalten. Dies ist einerseits sicher ganz praktisch, da
man dies dann nicht mehr manuell in der Web-Oberfläche erledigen muss -
birgt aber auch seine Risiken: Auch ein Trojaner könnte auf diese Weise
seine "Autobahn-nach-Hause" schalten - siehe dazu auch den Artikel
<a href="http://forum.ubuntuusers.de/topic/router-hacken-mit-hilfe-von-upnp/" class="ext-link"><span class="icon">​</span>Router hacken per uPnP</a>.
Bei aktiviertem uPnP auf der Box gibt man quasi die Kontrolle zumindest
ein gutes Stück ab.

Einige AVM Software benötigt diese Funktionalität (u.a. FritzFax) -
andere Programme u.U. auch. Wer es hingegen nicht braucht, kann es hier
entfernen. Und wer sich dessen nicht ganz sicher ist, kann es ja
zunächst in der Web-Oberfläche deaktivieren und schauen, ob irgend ein
Programm schreit - passiert dies bis zum nächsten Firmware-Update nicht,
kann man den Kram dann rauswerfen
![;)](../../chrome/wikiextras-icons-16/smiley-wink.png)

Was wird entfernt?
------------------

Mit dem Patch wird der uPnP Daemon (igdd) aus dem Image entfernt.
Außerdem werden die Init-Skripte angepasst, damit sie nicht über dessen
Fehlen stolpern.

Was ist zu beachten?
--------------------

Zum einen, wie schon oben erwähnt: Einige Software ist auf den uPnP
Server hier angewiesen - diese funktioniert dann mit großer
Wahrscheinlichkeit maximal noch eingeschränkt.

Desweiteren sollte man vor Einspielen eines Images mit entferntem uPnP
Server sicherstellen, dass alle uPnP Features im aktuellen Image
deaktiviert wurden. Die entsprechenden Optionen finden sich unter
"Einstellungen ⇒ System ⇒ Netzwerkeinstellungen ⇒ Statusinformationen
über UPnP übertragen (empfohlen)".

Weiterführende Links
--------------------

-   <a href="http://de.wikipedia.org/wiki/Universal_Plug_and_Play" class="ext-link"><span class="icon">​</span>Wikipedia: uPnP</a>
-   <a href="http://blog.jbbr.net/2008/01/03/fritzbox-schneller-reconnect-unter-linux/" class="ext-link"><span class="icon">​</span>DSL Re-Connect per uPnP</a>
-   <a href="http://forum.ubuntuusers.de/topic/router-hacken-mit-hilfe-von-upnp/" class="ext-link"><span class="icon">​</span>Router hacken per uPnP</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](remove_upnp%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-19T14%3A53%3A19Z&amp;precision=second" class="timeline" title="Siehe Journal am 19.09.2008 14:53:19">vor 9 Jahren</a>]{}
[Zuletzt geändert am 19.09.2008 14:53:19]

</div>

</div>

-   Tags
-   [patches](../patches.html)

</div>
