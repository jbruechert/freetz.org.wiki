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
