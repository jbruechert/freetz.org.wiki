<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

SMStools3
=========

[[[![SMStools3](/screenshots/251?width=493&format=raw&height=268)](/screenshots/251?format=raw "SMStools3")[[SMStools3](/screenshots/251 "SMStools3")]]]
Package um SMS mit einem UMTS-Stick zu versenden und zu empfangen.

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Falls die
FritzBox UMTS-Unterstützung hat, am besten den umtsd herauspatchen.

SMStools3 kann komplett per Webif bedient werden oder alternativ per
Terminal.\

Datenverzeichnis
----------------

Das "Datenverzeichnis" legt man am besten auf einen USB-Stick, damit
keine SMS verloren gehen. Dennoch wird ein `modsave` beim Beenden des
Packages ausgeführt, falls der Pfad mit `/tmp/flash` beginnt.

Senden und Empfangen mit dem Terminal
-------------------------------------

Eine SMS kann man diesem Befehl versendet werden, der Parameter `flash`
ist optional:

``` {.wiki}
rc.smstools3 sendsms flash +497771234567 Text der Nachricht
```

Empfangene SMS können so aufgelistet angezeigt:

``` {.wiki}
rc.smstools3 listsms
```

Weiteres
========

-   Komplette Dokumentation:
    <a href="http://smstools3.kekekasvi.com/" class="ext-link"><span class="icon">​</span>http://smstools3.kekekasvi.com/</a>
-   Falls der Stick nicht richtig erkannt wird, sondern nur als
    Datenträger:
    <a href="ppp.html#Weiteres" class="wiki">wiki:/packages/ppp#Weiteres</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](smstools3%3Faction=diff&version=7.html "Version 7 von cuma: listsms")
<a href="/timeline?from=2012-09-17T05%3A39%3A41Z&amp;precision=second" class="timeline" title="Siehe Journal am 17.09.2012 05:39:41">vor 5 Jahren</a>]{}
[Zuletzt geändert am 17.09.2012 05:39:41]

</div>

</div>

</div>
