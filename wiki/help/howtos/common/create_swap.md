<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Swap-File anlegen
=================

Was ist ein Swap-File, und wofür brauche ich es?
------------------------------------------------

Das Wort *Swap* kommt aus dem Englischen und bedeutet so viel wie
"austauschen" oder "auslagern" - und genau um letzteres geht es dabei:
Wird der Arbeitsspeicher (RAM) knapp, wird es für die Programme eng.
Damit es trotzdem munter weitergehen kann, kann das System gerade nicht
benötigte Bereiche aus dem Arbeitsspeicher auslagern. Das sind z.B.
Programme, die vielleicht gerade gelangweilt im Hintergrund hängen und
nix zu tun haben. Wird der Speicher später wieder benötigt, holt das
System ihn zurück.

Wer's genauer wissen möchte, schaut z.B. in der
<a href="http://de.wikipedia.org/wiki/Swapping" class="ext-link"><span class="icon">​</span>Wikipedia</a>
nach.

Wie lege ich es an?
-------------------

Jetzt kommt der interessantere Teil
![:)](../../../../chrome/wikiextras-icons-16/smiley.png) Im
Entwickler-Repository (`trunk`) gibt es dafür bereits im WebIF eine
einfache Möglichkeit. Wer lieber auf "Nummer sicher" geht, und daher die
Release (`freetz-1.0`) oder `stable` Branch verwendet, dem hilft ein
anderer Linux-PC weiter, auf dem man die benötigte Swap-Datei erstellt,
um sie dann auf die Box zu kopieren. Das sieht z.B. so aus:

``` {.wiki}
dd if=/dev/zero of=swapfile bs=1k count=64000
mkswap swapfile
scp swapfile root@fritz.box:/var/media/ftp/uStor01/
```

Dann im Freetz-WebIF unter *Einstellungen ⇒ Swap* noch den Pfad
eintragen, wo das System es finden kann (also
`/var/media/ftp/uStor01/swapfile`), und den Starttyp sinnvollerweise auf
"Automatisch" umstellen. Will man es sofort (ohne Reboot) aktivieren,
geht man im gleichen WebIF noch ins *Dienste* Menü, und startet den
Swap-Dienst manuell - er findet sich gleich im ersten Block bei den
*Basis-Paketen*.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](create_swap%3Faction=diff&version=2.html "Version 2 von Izzy: trunk hat es bereits im WebIF")
<a href="/timeline?from=2008-10-02T07%3A59%3A38Z&amp;precision=second" class="timeline" title="Siehe Journal am 02.10.2008 07:59:38">vor 9 Jahren</a>]{}
[Zuletzt geändert am 02.10.2008 07:59:38]

</div>

</div>

-   Tags
-   [help](../../../help.html)
-   [howtos](/tags/howtos)

</div>
