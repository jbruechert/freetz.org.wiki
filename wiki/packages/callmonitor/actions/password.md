<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Benutzernamen und Passwörter
============================

Alle Aktionen, die auf `getmsg` basieren, verstehen folgende Optionen,
mit denen man Benutzername und Passwort für das Webinterface der Zielbox
angeben kann:

``` {.wiki}
  -U USERNAME
  --user USERNAME
  -P PASSWORD
  --password PASSWORD
```

Außerdem können die Daten in einer Kurzschreibweise direkt beim
Hostnamen angegeben werden:

``` {.wiki}
  USERNAME:PASSWORD@HOST:PORT
```

Beispiel
--------

Also zum Beispiel:

``` {.wiki}
  dboxmessage john:secret@mydbox
```

Das bewirkt das gleiche wie

``` {.wiki}
  dboxmessage --user=john --password=secret mydbox
```

oder

``` {.wiki}
  dboxmessage -U john -P secret mydbox
```

Oder falls die D-Box auf einem anderen als dem Standardport lauscht:

``` {.wiki}
  dboxmessage john:secret@mydbox:3818
  dboxmessage --user=john --password=secret --port=3818 mydbox
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](password%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-20T17%3A03%3A56Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.09.2008 17:03:56">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.09.2008 17:03:56]

</div>

</div>

</div>
