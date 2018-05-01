<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Subversion
==========

<a href="http://subversion.tigris.org/" class="ext-link"><span class="icon">​</span>Subversion</a>
(SVN) ist eine Freie Software zur Versionsverwaltung von Dateien und
Verzeichnissen.

Die Versionierung erfolgt in einem zentralen Projektarchiv (engl.
repository) in Form einer einfachen Revisionszählung. Wenn Änderungen an
Inhalten verteilt auf den Computern der Bearbeiter ausgeführt werden,
werden zwischen dem Projektarchiv und einem Arbeitsplatz jeweils nur die
Unterschiede zu bereits vorhandenen Ständen übertragen.

Enthaltene Programmteile
------------------------

  --------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  svn             Das Kommandozeilenprogramm
  svnadmin        Ein Werkzeug zum Erstellen, Verändern oder Reparieren eines Repositorys
  svndumpfilter   Ein Programm zum Filtern von Subversion-Repository-Dump-Streams
  svnlook         Ein Werkzeug zur direkten Untersuchung eines Subversion-Repositorys
  svnserve        Ein spezielles Server-Programm, dass als Hintergrundprozess laufen oder von SSH aufgerufen werden kann; eine weitere Möglichkeit, das Repository über ein Netzwerk verfügbar zu machen
  svnsync         Ein Programm zum inkrementellen Spiegeln eines Repositorys über ein Netzwerk
  svnversion      Ein Programm, das den Zustand einer Arbeitskopie (durch Revisionen der vorliegenden Objekte) berichtet
  --------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

WebIF
-----

[[[![Subversion](/screenshots/117?width=200&format=raw&height=145)](/screenshots/117?format=raw "Subversion")[[Subversion](/screenshots/117 "Subversion")]]]

\
Konfiguration
-------------

Ein Repository wird mit folgendem Befehl angelegt

``` {.wiki}
svnadmin create --fs-type fsfs /PFAD_ZU_DEM_EXT2_TRAEGER/REPOSITORY_NAME
```

REPOSITORY\_NAME ist ein Platzhalter und darf beliebig gewählt werden.
Der Datenträger muss mit ext2 bzw. ext3 formatiert werden, Repositories
auf FAT- bzw. NTFS-Trägern werden von Freetz (derzeit noch) nicht
unterstützt.

Nachdem das Repository angelegt ist, sind in dem Verzeichnis
REPOSITORY\_NAME/**conf** folgende Dateien zu finden bzw. neu anzulegen.
Welche Einträge in diesen gemacht werden können und was sie bedeuten,
kann
<a href="http://svnbook.red-bean.com/nightly/en/svn.serverconfig.svnserve.html" class="ext-link"><span class="icon">​</span>hier</a>
nachgelesen werden. Die allereinfachte Konfiguration könnte z.B. so
aussehen:

**authz** einfach leer

**passwd**

``` {.wiki}
[users]
DeinName = DeinPasswort
```

**svnserve.conf**

``` {.wiki}
[general]
anon-access = none
auth-access = write
password-db = passwd
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](subversion%3Faction=diff&version=5.html "Version 5 von er13: added configuration section")
<a href="/timeline?from=2011-07-03T17%3A31%3A21Z&amp;precision=second" class="timeline" title="Siehe Journal am 03.07.2011 17:31:21">vor 7 Jahren</a>]{}
[Zuletzt geändert am 03.07.2011 17:31:21]

</div>

</div>

-   Tags
-   [inetd](/tags/inetd)
-   [network](/tags/network)
-   [packages](../packages.html)
-   [programming](/tags/programming)
-   [server](/tags/server)

</div>
