<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [mail](mail.html#mail)
2.  [Ersatz für mail\_missed\_call](mail.html#Ersatzfürmail_missed_call)

</div>

E-Mail-Benachrichtigung
=======================

Die Funktion `mailmessage` verschickt eine E-Mail mit Hilfe der Daten,
die für den Push-Service eingerichtet sind (falls man nicht beim Aufruf
etwas anderes befiehlt (mailer-Optionen)). Der Push-Service selbst kann
ruhig ausgeschaltet bleiben, wichtig sind die Einstellungen für
Adressen, Mailserver & Co. Beispiele zum Einsatz in Listeners:

``` {.wiki}
mailmessage
mailmessage -t me@my.self
mailmessage -s "Oh, oh ... ($SOURCE)"
```

-   Mailadressen, Servereinstellungen, Passwörter & Co. werden aus der
    Konfiguration des Push Service der FritzBox übernommen. Einzelne
    Teile können durch Optionen überschrieben werden (im Beispiel zum
    Beispiel die Zieladresse mit `-t`).
-   Die Optionen werden an `mail` durchgereicht; diese wiederum
    größtenteils an `mailer`. Deswegen können folgende Optionen
    verwendet werden:

    ``` {.wiki}
      -s STRING          - Subject. ("FRITZ!Box")
      -f STRING          - From. (NULL)
      -t STRING          - To. (NULL)
      -m STRING          - mailserver. (NULL)
      -a STRING          - authname. (NULL)
      -w STRING          - passwd. (NULL)
      -d STRING          - attachment. (NULL)
      -i STRING          - inline attachment. (NULL)
    ```

-   Zur Anpassung der Mails: siehe `mail_subject` und `mail_body` in
    `mail.sh` (zum Überschreiben am besten
    `/tmp/flash/callmonitor/actions.local.d/` verwenden, siehe
    <a href="../adapt_messages.html" class="wiki">Anpassen der Benachrichtigungstexte</a>).

mail
----

`mail` ist ein Skript, um Mails bei Mailserverfehlern
zwischenzuspeichern und erneut zu schicken (alle Parameter und
Attachments werden gepackt in `/var/spool/mail/` abgelegt).

-   Es wird von der Aktion mailmessage verwendet.
-   Ihr solltet regelmäßig (mit cron) ein `mail process` ausführen, um
    evtl. wartende Mail zu versenden.
-   `mail` gehört streng genommen nicht unbedingt zum Callmonitor, weil
    auch andere Dienste es brauchen könnten; vielleicht wird in Zukunft
    mal ein eigenes Paket daraus.

Ersatz für mail\_missed\_call
-----------------------------

Die Funktion `mail_missed_call` existiert seit Version 1.0 nicht mehr.
An ihre Stelle tritt eine allgemeine Benachrichtigungsfunktion per
E-Mail (`mailmessage`), die (auch) in Kombination mit dem Ereignis
`in:cancel` genutzt werden kann, um bei verpassten Anrufen eine Mail zu
verschicken:

``` {.wiki}
in:cancel   ^   ^   mailmessage
```

Das schöne ist, dass die Mail sofort rausgeschickt wird, wenn der
Gesprächspartner aufgibt; es gibt keine Wartezeit von einer Minute mehr
wie in den Vorversionen. Außerdem kann jetzt zuverlässiger bestimmt
werden, wann ein Anruf verpasst wurde.

Aber natürlich kann man sich so auch per Mail über alle eingehenden
Anrufe informieren lassen, oder über alle ausgehenden an eine bestimmte
Nummer oder oder oder …

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](mail%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-20T15%3A22%3A04Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.09.2008 15:22:04">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.09.2008 15:22:04]

</div>

</div>

</div>
