<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

</div>

Benachrichtigung auf einem Samsung TV
=====================================

Die Funktion `samsung` verschickt eine Benachrichtigung über einen
Telefonanruf mit Hilfe der SOAP-Methode an ein Samsung TV:

``` {.wiki}
samsung {IP des TV}
```

Also z.B.:

``` {.wiki}
samsung 192.168.178.19
```

Es werden der Anrufer-Name (sofern im Telefonbuch oder in den Callers
eingetragen, ansonsten die Telefonnummer), die angerufene Nummer, sowie
Datum und Uhrzeit angezeigt. Die Länge der darstellbaren Zeichen hängt
vom Inhalt ab. Wenn nicht mehr Text angezeigt werden kann (z.B. bei
Adresszusätzen in den Callers), wird er am Ende abgeschnitten, so dass
er mit "…" endet.

Der Listener-Eintrag im Callmonitor kann dazu z.B. so aussehen:

``` {.wiki}
in:request ^ ^ samsung tv
```

Zum Testen kann man folgendes direkt vom Terminal der Fritzbox
ausführen:

``` {.wiki}
callaction samsung tv
```

\
Die Funktion `samsung_text` verschickt eine Nachricht mit Hilfe der
SOAP-Methode an ein Samsung TV, z.B.:

``` {.wiki}
echo "Hello, world!" | callaction samsung_text 192.168.178.19 \
--from="Absender" --from-number="069 123456" \
--to-number="089 987654" --to="Empfänger" \
--date="2010-05-21" --time="21:56:00"
```

Analog zum obigen Beispiel werden hier Anrufer-Name und dessen
Telefonnummer, Empfänger-Name und dessen Telefonnummer sowie Datum und
Uhrzeit angezeigt. D.h. die Nachricht wird mit derselben Methode (SOAP)
wie bei der Benachrichtigung über einen Telefonanruf verschickt, zzgl.
der o.g. Daten.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](samsung%3Faction=diff&version=1.html "Version 1 von ao: added this section")
<a href="/timeline?from=2010-05-24T10%3A50%3A27Z&amp;precision=second" class="timeline" title="Siehe Journal am 24.05.2010 10:50:27">vor 8 Jahren</a>]{}
[Zuletzt geändert am 24.05.2010 10:50:27]

</div>

</div>

-   Tags
-   [samsung](/tags/samsung)

</div>
