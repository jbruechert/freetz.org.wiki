<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Allgemeine Hinweise zu Funktionsaufrufen
========================================

Der Aufruf von Funktionen, die auf
<a href="getmsg.html" class="wiki">getmsg</a> oder
<a href="rawmsg.html" class="wiki">rawmsg</a> basieren, sieht immer so
aus:

``` {.wiki}
  foomessage [OPTION]... <host> [<message>]...
```

Der einfachste und am meisten genutzte Fall ist dementsprechend

``` {.wiki}
  foomessage <host>
```

Als Optionen können alle Optionen verwendet werden, die auch
<a href="getmsg.html" class="wiki">getmsg</a> bzw.
<a href="rawmsg.html" class="wiki">rawmsg</a> verstehen.

Die Standard-Nachricht wird generell von einer Funktion mit der
Namenskonvention `default_foomessage` erzeugt und kann so einfach
überschrieben wird.

![&lt;!&gt;](../../../../chrome/wikiextras-icons-16/exclamation-red.png)
Bei den Funktionen können eventuell Umgebungsvariablen verwendet werden.
Diese werden vor dem Funktionsaufruf gesetzt. Der Callmonitor sorgt
automatisch für die Kodierung der Umgebungsvariablen, die Text enthalten
(z.B. `XBOX_CAPTION` und `DREAM_CAPTION`). Man kann also einfach

``` {.wiki}
  FOO_CAPTION="Dies ist der zu 100% richtige Titel" foomessage <host>
```

schreiben, ohne sich Gedanken über Kodierungen (URL- oder printf-)
machen zu müssen.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](call%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-20T19%3A41%3A43Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.09.2008 19:41:43">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.09.2008 19:41:43]

</div>

</div>

</div>
