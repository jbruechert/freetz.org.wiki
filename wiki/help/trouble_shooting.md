<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Troubleshooting](trouble_shooting.html#Troubleshooting)
    1.  [Troubleshooting
        .config](trouble_shooting.html#Troubleshooting.config)
    2.  [Troubleshooting
        Build-Abbruch](trouble_shooting.html#TroubleshootingBuild-Abbruch)

</div>

Troubleshooting
---------------

### Troubleshooting .config

Je nach Änderungen am Buildsystem und Config-Variablen kann eine
existierende (alte) `.config` Datei eingeschränkt oder garnicht mehr
verwendet werden.\
Mögliche Abhilfe:

``` {.wiki}
$ yes "" || make oldconfig <--- Alte .config Datei auffrischen
oder
$ make menuconfig          <--- Ggf. .config Datei neu erstellen
```

### Troubleshooting Build-Abbruch

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Sollte während
des Build-Prozesses ein Abbruch auftreten, so kann man versuchen diese
Strategien anzuwenden:

Einzelnes Paketes erneut erstellen:

``` {.wiki}
$ make iptables-dirclean     <--- Sourceverzeichnis eines problematischen Package löschen (hier: iptables)
weiter mit
$ make iptables-precompiled  <--- Versuchen problematisches Package von Anfang neu zu bauen
```

Von Anfang neu bauen:

``` {.wiki}
$ make dirclean          <--- Source-Verzeichnisse aller bisher erstellter Software löschen
weiter mit
$ make                   <--- Versuchen problematische Software von Anfang neu zu bauen
```

Bei Nichterfolg können
<a href="../WikiStart.html#WikiForumundIRC" class="wiki">Wiki, Forum und IRC</a>
genutzt werden, um das Problem weiter zu behandeln.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](trouble_shooting%3Faction=diff&version=4.html "Version 4 von cuma")
<a href="/timeline?from=2012-04-14T10%3A57%3A25Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.04.2012 10:57:25">vor 6 Jahren</a>]{}
[Zuletzt geändert am 14.04.2012 10:57:25]

</div>

</div>

</div>
