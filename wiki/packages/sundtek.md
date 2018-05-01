<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Sundtek DVB Treiber
===================

[[[![Sundtek DVB
driver](/screenshots/256?width=328&format=raw&height=345)](/screenshots/256?format=raw "Sundtek DVB driver")[[Sundtek
DVB driver](/screenshots/256 "Sundtek DVB driver")]]] Dieses Package
stellt den Treiber für USB-Sticks von Sundtek bereit, mit denen DVB
(c/s/t) empfangen werden kann.

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Die Fritzbox
sollte mindestens USB 2.0 haben, 11 MBit/s reichen nicht aus.\
![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Mit Kernel
2.6.19.2 (Fritzbox 7270v1 und 7570) gibt es momentan ein Memoryleak,
siehe
<a href="/ticket/472" class="closed ticket" title="defect: DigiTemp verbraucht RAM (closed: fixed)">#472</a>.\

Parameter für 'mediaclient'
---------------------------

In dieses Textfeld können Parameter zum initialisieren für den
`mediaclient` eingetragen werden. Wenn dies genutzt wird, wird die
Hardwareerkennung vom `mediasrv` abgewartet was etwa 10 Sekunden
benötigt

Treiber verwenden
-----------------

Um den Treiber benutzen zu können muss vorher dieser Befehl ausgeführt
werden:

``` {.wiki}
export LD_PRELOAD=/usr/lib/libmediaclient.so
```

USB-Stick initialisieren
------------------------

Der USB-Stick muss für die Fritzbox in den Übertrangungsmodus "bulk"
versetzt werden:

``` {.wiki}
mediaclient --dtvtransfermode=bulk
```

Dies ist nur einmalig nötig und der Stick muss danach neu angesteckt
werden.

Weiteres
--------

Nutzbar z.B. zur Aufzeichnung der Auslastung des Segmentes von
Kabelinternet mit
<a href="rrdstats.html#segment" class="wiki">RRDstats</a>. Es soll damit
auch Streaming zu einem Windows PC mit einer aktuellen Betaversion des
DVB-Viewer via SAT&gt;IP möglich sein.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](sundtek%3Faction=diff&version=4.html "Version 4 von cuma: refs #1945")
<a href="/timeline?from=2012-11-28T13%3A21%3A11Z&amp;precision=second" class="timeline" title="Siehe Journal am 28.11.2012 13:21:11">vor 5 Jahren</a>]{}
[Zuletzt geändert am 28.11.2012 13:21:11]

</div>

</div>

</div>
