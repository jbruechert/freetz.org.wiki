<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Kaputtes Telefonbuch reparieren
===============================

Symptom
-------

Es können keine neuen Einträge hinzugefügt werden. Beim Versuch dessen
kommt die Fehlermeldung:

> FEHLER: Telefonbucheintrag fehlerhaft

Ursache
-------

Die Datei `/var/flash/phonebook` hat es "zerlegt" - wie und warum auch
immer.

Lösung
------

Wie der Pfad unter *Überschrift* schon andeutet, ist eine Datei im Flash
kaputt - die also "nur" durch eine heile ersetzt werden muss. Wohl dem,
der noch ein Freetz Backup hat - für alle anderen hilft es nur, das
Telefonbuch komplett zu leeren:

<div class="code">

    touch /tmp/leeredatei
    cat /tmp/leeredatei > /var/flash/phonebook
    rm /tmp/leeredatei

</div>

Anschließend die Box neu starten (am besten, indem man sie kurz vom Netz
trennt - bei einem normalen "Reboot" könnte sie sonst auf den Gedanken
kommen, vor dem Herunterfahren wieder die kaputte Version aus dem RAM in
den Flash zu speichern.

Wer nun noch ein Freetz Backup von einem Zeitpunkt hat, wo das
Telefonbuch noch in Ordnung war, kann aus dieser Archivdatei einfach das
Telefonbuch entpacken, auf den USB-Stick bzw. ins RAM der Box kopieren,
und selbige anstatt der leeren Datei zum Überschreiben des Telefonbuches
im Flash benutzen:

<div class="code">

    # Auf dem PC
    tar czf freetz-backup.tar.gz flash/phonebook
    scp flash/phonebook root@fritz.box:/tmp/newphonebook
    rm flash/phonebook
    rmdir flash
    # Auf der Box
    cat /tmp/newphonebook > /var/flash/phonebook
    rm /tmp/newphonebook

</div>

Und dann wieder den Stromstecker ziehen, wie oben beschrieben.

> *Quelle:
> <a href="http://www.ip-phone-forum.de/showthread.php?t=176144" class="ext-link"><span class="icon">​</span>IPPF Thread</a>*

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](repair_phonebook%3Faction=diff&version=2.html "Version 2 von Izzy")
<a href="/timeline?from=2008-10-02T06%3A26%3A55Z&amp;precision=second" class="timeline" title="Siehe Journal am 02.10.2008 06:26:55">vor 9 Jahren</a>]{}
[Zuletzt geändert am 02.10.2008 06:26:55]

</div>

</div>

-   Tags
-   [help](../../../help.html)
-   [howtos](/tags/howtos)

</div>
