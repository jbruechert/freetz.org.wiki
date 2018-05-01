<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Troubleshooting](trouble_shooting#Troubleshooting)
    1.  [Troubleshooting
        .config](trouble_shooting#Troubleshooting.config)
    2.  [Troubleshooting
        Build-Abbruch](trouble_shooting#TroubleshootingBuild-Abbruch)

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
<a href="../WikiStart#WikiForumundIRC" class="wiki">Wiki, Forum und IRC</a>
genutzt werden, um das Problem weiter zu behandeln.

</div>
