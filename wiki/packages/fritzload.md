<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

FritzLoad
=========

<a href="http://sourceforge.net/apps/trac/avmload/" class="ext-link"><span class="icon">​</span>FritzLoad</a>
ist eine Software die automatisiert Dateien von bzw. zu Sharehostern
herunter- und hochladen kann und diese auf einem gemounteten Medium
(z.B. USB-Stick) ablegt.

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Es ist kein
Bestandteil von Freetz und wird nicht von Freetz supportet!\
\
Bei Fragen oder Problemen bitte auf der
<a href="http://sourceforge.net/apps/trac/avmload/" class="ext-link"><span class="icon">​</span>FritzLoad Homepage</a>
oder im passenden
<a href="http://www.ip-phone-forum.de/showthread.php?t=147334" class="ext-link"><span class="icon">​</span>IPPF-Thread</a>
nachschauen.

Probleme mit Freetz
-------------------

Es hat sich gezeigt, dass FritzLoad

-   das Starten der Fritzbox durch eine Warteschleife verzögert
    (<a href="http://sourceforge.net/apps/trac/avmload/ticket/1320" class="ext-link"><span class="icon">​</span>Link</a>)
-   Probleme mit external und onlinechanged verursacht
-   es sich nicht ordnungsgemäß beendet und damit das Aushängen von
    Datenträgern verhindert
    (<a href="/ticket/910" class="closed ticket" title="defect: [7270v3_aktuelles preview_REV_5262]alle externen dienste Beenden bei ... (closed: duplicate)">#910</a>)

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Deshalb: Vor
einer Ticketerstellung bitte ohne FritzLoad testen.

Gründe und mögliche Lösungen
----------------------------

FritzLoad installiert in rc.custom das selbe Script das ohne Freetz in
debug.cfg genutzt würde. Dadurch werden unnötige Warteschleifen
hinzugefügt und rc.custom läuft dauerhaft.

Eine bessere und Freetz-konformere Lösung wäre hier ein separates
Init-Script für Freetz dem Paket hinzuzufügen das in autorun.sh
gestartet und in autostop.sh gestoppt würde. Auf jegliche Installation
jenseits Entpacken auf den Stick könnte dann auch verzichtet werden, und
FritzLoad wäre zur Fehlersuche jederzeit im Handumdrehen "abziehbar".

Diese Lösung sollte dann auch vom FritzLoad Autor gepflegt werden.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](fritzload%3Faction=diff&version=4.html "Version 4 von hippie2000: typo")
<a href="/timeline?from=2011-10-09T13%3A43%3A49Z&amp;precision=second" class="timeline" title="Siehe Journal am 09.10.2011 13:43:49">vor 6 Jahren</a>]{}
[Zuletzt geändert am 09.10.2011 13:43:49]

</div>

</div>

</div>
