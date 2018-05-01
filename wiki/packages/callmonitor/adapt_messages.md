<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Anpassen der Benachrichtigungstexte
===================================

Um den Inhalt einer Benachrichtigung an die eigenenen Bedürfnisse
anpassen, gibt es folgenden Weg:

1.  Verzeichnis `/tmp/flash/callmonitor/actions.local.d` erstellen
2.  darin eine Datei `foobar.sh` anlegen (oder irgendetwas anderes mit
    Endung `.sh`)
3.  dorthinein nur die zu überschreibende Funktion kopieren (z.B.
    `mail_body() { ... } `) und anpassen (oder nur Variablen setzen wie
    z.B. `RELOOK_TIMEOUT`)
4.  `modsave flash` aufrufen, um die Datei im Flash zu sichern
5.  Callmonitor neustarten

Bei den meisten <a href="actions.html" class="wiki">Aktionen</a> ist
eine Funktion `default_foomessage` vorgesehen, die die Standardnachricht
für diesen Typ Aktion erzeugt; diese Funktion kann also einfach
überschrieben werden. Bei
<a href="actions/mail.html" class="wiki">mailmessage</a> mail gibt es
z.B. `mail_subject` und `mail_body`; bei anderen Aktionen hilft nur ein
Blick in den Quelltext (oder eine Nachfrage), solange bis deren
Funktionen auch im Wiki beschrieben sind.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](adapt_messages%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-20T15%3A16%3A05Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.09.2008 15:16:05">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.09.2008 15:16:05]

</div>

</div>

</div>
