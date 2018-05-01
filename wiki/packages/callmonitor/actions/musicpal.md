<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Freecom MusicPal
================

Version 1.15.1 enthält die neue Aktion **musicalpalmessage**, mit der
man Nachrichten auf dem Display eines MusicPals von Freecom darstellen
kann. Es werden maximal zwei Zeilen unterstützt; die Anzeigedauer
(standardmäßig 25 Sekunden) kann über die Umgebungsvariable
MUSICPAL\_TIMEOUT verändert werden. Für den Fall, dass die Anzeige
vorher freigegeben werden soll, steht die Aktion **musicalpalclear**
bereit.

Einige Beispiele:

<div class="code">

    # Standardnachricht, Benutzername und Passwort "admin"
    musicpalmessage musicpal.domain.my

    # eigene Nachricht mit zwei Zeilen, andere Zugangsdaten
    musicpalmessage --user="root" --password="secret" musicpal.domain.my "Wichtiger Anruf${LF}von ${SOURCE}!"

    # alternative Syntax
    musicpalmessage root:secret@musicpal.domain.my "Wichtiger Anruf${LF}von ${SOURCE}"

    # Nachricht löschen
    musicpalclear musicpal.domain.my

</div>

Zum Anpassen der Standardnachricht kann die Shell-Funktion
`default_musicpalmessage` überschrieben werden.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](musicpal%3Faction=diff&version=2.html "Version 2 von buehmann")
<a href="/timeline?from=2009-08-30T11%3A43%3A13Z&amp;precision=second" class="timeline" title="Siehe Journal am 30.08.2009 11:43:13">vor 9 Jahren</a>]{}
[Zuletzt geändert am 30.08.2009 11:43:13]

</div>

</div>

</div>
