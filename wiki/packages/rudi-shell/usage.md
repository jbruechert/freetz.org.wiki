<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Rudi-Shell](../rudi-shell.html#Rudi-Shell)
    1.  [Feature-Übersicht](../rudi-shell.html#Feature-Übersicht)
    2.  [Systemvoraussetzungen](../rudi-shell.html#Systemvoraussetzungen)
        1.  [Server](../rudi-shell.html#Server)
        2.  [Client](../rudi-shell.html#Client)
        3.  [Was NICHT gebraucht
            wird](../rudi-shell.html#WasNICHTgebrauchtwird)
        4.  [Platzbedarf der
            Rudi-Shell](../rudi-shell.html#PlatzbedarfderRudi-Shell)
2.  [Installation](install.html#Installation)
3.  [Funktionsweise](functions.html#Funktionsweise)
4.  [Illustrierte
    Anwendungsfälle](usage.html#IllustrierteAnwendungsfälle)
    1.  [Shell-Skript ausführen](usage.html#Shell-Skriptausführen)
    2.  [Historie verwenden](usage.html#Historieverwenden)
    3.  [Download Tar-Archiv](usage.html#DownloadTar-Archiv)
    4.  [Download langer
        Konsolenausgabe](usage.html#DownloadlangerKonsolenausgabe)
    5.  [Datei-Upload](usage.html#Datei-Upload)
5.  [Grenzen & Einschränkungen](limits.html#GrenzenEinschränkungen)
6.  [Tips & Tricks](tips.html#TipsTricks)
    1.  [Sicherer Zugriff via HTTPS](tips.html#SichererZugriffviaHTTPS)
    2.  [HTTPS-Zugriff reloaded &
        improved](tips.html#HTTPS-Zugriffreloadedimproved)
    3.  [Firmware remote flashen](tips.html#Firmwareremoteflashen)

</div>

Illustrierte Anwendungsfälle
============================

Shell-Skript ausführen
----------------------

Befehl eingeben, ausführen, Ergebnis anschauen - fertig.

[[[![Rudi-Shell: Shell-Skript
ausführen](/screenshots/40?width=661&format=raw&height=459)](/screenshots/40?format=raw "Rudi-Shell: Shell-Skript ausführen")[Rudi-Shell:
Shell-Skript ausführen]]]

Historie verwenden
------------------

Historien-Liste öffnen, per Maus oder Tastatur durchblättern. Beim
Blättern aktualisieren sich schon Befehlsfenster und Ergebniskonsole.
Durch Drücken des Knopfes "Hist. löschen" wird die Historie bereinigt
und ist wieder jungfräulich.

[[[![Rudi-Shell:
History](/screenshots/41?width=377&format=raw&height=330)](/screenshots/41?format=raw "Rudi-Shell: History")[Rudi-Shell:
History]]]

Download Tar-Archiv
-------------------

Man kann mittels eines Befehls wie `tar c *` ein Archiv erzeugen, im
Beispiel von allen Dateien und Unterverzeichnissen im aktuellen
Verzeichnis - übrigens bei Shellskript-Start immer `/usr/mww/cgi-bin`,
weil von dort aus die CGI-Skripten ausgeführt werden. Wenn man
zusätzlich den Download-Schalter vor dem Ausführen aktiviert und evtl.
zur Bequemlichkeit noch den Dateiendung-Schalter *.tar*, erhält man das
Archiv direkt als Download, den man speichern kann, wohin man will. Was
hier technisch passiert, ist, daß die Standardausgabe der Shell - wir
haben ja keine Zieldatei für *Tar* angegeben, also gilt die
Standardausgabe - umgeleitet wird, und zwar in den Rückgabekanal des
CGI-Skripts hin zum Browser des Benutzers.

**Trouble-Shooting:** Manchmal kommt es vor, daß *Tar* (oder auch andere
Shell-Befehle) zusätzlich zur eigentlichen Ausgabe noch Meldungen
(Fehler, Informationen, Warnungen) in einen anderen Ausgabekanal, die
sog. Fehlerausgabe, schreiben. Da ohne weitere Vorkehrungen bei der
Rudi-Shell - wie bei anderen interaktiven Shells auch - Standard- und
Fehlerausgabe gebündelt werden, landen evtl. Informationen im Download,
die wir dort gar nicht haben wollen. Im Falle unseres *Tar*-Archivs wird
dadurch die Datei "verunreinigt" und ist nicht mehr entpackbar. Um das
zu diagnostizieren, lassen wir uns das Tar-Archiv einfach kurzerhand auf
die Konsole ausgeben (Download-Schalter deaktivieren). Das sieht dann so
aus:

[[[![Rudi-Shell: Tar
Diagnose](/screenshots/42?width=494&format=raw&height=332)](/screenshots/42?format=raw "Rudi-Shell: Tar Diagnose")[mit
Fehlermeldungen verunreinigtes Tar-Archiv]]]

Es gibt im Prinzip zwei Möglichkeiten, solche Verunreinigungen zu
umgehen: Erstens kann man die Shell explizit anweisen, die Fehlerausgabe
umzuleiten in eine Datei, auf eine andere Konsole oder ins Nirgendwo
(`/dev/null`, das beliebte Faß ohne Boden), wie im folgenden Beispiel:

[[[![Rudi-Shell: Fehlerausgabe ins Nirvana
umleiten](/screenshots/43?width=495&format=raw&height=321)](/screenshots/43?format=raw "Rudi-Shell: Fehlerausgabe ins Nirvana umleiten")[Rudi-Shell:
Fehlerausgabe ins Nirvana umleiten]]]

Die zweite (etwas unsicherere, da nicht immer vorhersehbare) Möglichkeit
besteht schlicht in der Vermeidung von Fehlerausgaben, indem man vorher
die Syntax von Befehlen, notwendige Berechtigungen etc. prüft. In
unserem Fall kann man die Meldung vermeiden, indem man vorher in das
passende Basisverzeichnis wechselt, aus dem heraus *Tar* operieren soll:

[[[![Rudi-Shell: Fehlerausgabe durch vorbereitende Schritte
vermeiden](/screenshots/44?width=491&format=raw&height=310)](/screenshots/44?format=raw "Rudi-Shell: Fehlerausgabe durch vorbereitende Schritte vermeiden")[Rudi-Shell:
Fehlerausgabe durch vorbereitende Schritte vermeiden]]]

Download langer Konsolenausgabe
-------------------------------

Lange Konsolenausgaben eines Skripts werden von Rudi auf knapp 64 KB
gekürzt, weil je nach Browser das Umkopieren mehrerer hundert KB langer
Ausgaben aus dem unsichtbaren IFrame, worin die Original-Ausgabe
zunächst landet, den Browser extrem ausbremst. Außerdem ist solch ein
langer Text im Browser nur schlecht zu analysieren, das sollte man
lieber offline in einem leistungsfähigen Editor mit guten Suchfunktionen
machen. Ein Beispiel für eine lange Ausgabe ist z.B. `ls -leAR /`, also
die detaillierte Anzeige sämtlicher Dateien mit vollem Datum usw,
rekursiv beginnend im Wurzelverzeichnis.

Es gibt browserbedingte Unterschiede, die beeinflussen, wieviel von
diesen 64 KB tatsächlich beim Umkopieren im Hauptfenster ankommen. Der
*Internet Explorer* schneidet gar nichts ab (er würde auch 1 MB
umkopieren und daraufhin, warum auch immer, für eine Weile blockieren).
Opera kappt den Text bei 32 KB, Firefox bereits bei 8 KB. Nun sind 8 KB
nicht sehr viel, aber in den meisten Fällen ausreichend für normale
Befehle. Im Hinblick auf die Historie, welche ja u.U. sehr viele Befehle
mit zugehörigen Ausgaben speichern muß, ist die Begrenzung auch gesund.

Wer nun also eine lange Konsolenausgabe in voller Länge genießen will,
aktiviert einfach den Download-Schalter und lädt sich das Ganze als
Textdatei herunter:

[[[![Rudi-Shell: Lange Konsolenausgabe als
Datei-Download](/screenshots/45?width=483&format=raw&height=183)](/screenshots/45?format=raw "Rudi-Shell: Lange Konsolenausgabe als Datei-Download")[Rudi-Shell:
Lange Konsolenausgabe als Datei-Download]]]

Datei-Upload
------------

Das Ausführen von Befehlen und das Herunterladen von Dateien und
Konsolen-Ausgaben sind bereits mächtige Werkzeuge, aber richtig Spaß
macht die Arbeit mit der Rudi-Shell erst durch die Möglichkeit,
beliebige Dateien hochzuladen. Das geht ganz einfach:

[[[![Rudi-Shell: Erfolgreicher
Datei-Upload](/screenshots/46?width=544&format=raw&height=180)](/screenshots/46?format=raw "Rudi-Shell: Erfolgreicher Datei-Upload")[Rudi-Shell:
Erfolgreicher Datei-Upload]]]

*Für die Techniker: Es handelt sich um einen normalen Form-based Upload
gemäß
<a href="http://www.ietf.org/rfc/rfc1867.txt" class="ext-link"><span class="icon">​</span>RFC 1867</a>.*

Nun kann beim Upload auch mal etwas schief gehen. Dann benötigt man eine
entsprechende, einigermaßen informative Rückmeldung des Systems. Auch
hierfür ist gesorgt - das sieht dann so aus:

[[[![Rudi-Shell: Fehler beim
Datei-Upload](/screenshots/47?width=539&format=raw&height=216)](/screenshots/47?format=raw "Rudi-Shell: Fehler beim Datei-Upload")[Rudi-Shell:
Fehler beim Datei-Upload]]]

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](usage%3Faction=diff&version=2.html "Version 2 von Izzy")
<a href="/timeline?from=2008-09-21T13%3A51%3A41Z&amp;precision=second" class="timeline" title="Siehe Journal am 21.09.2008 13:51:41">vor 9 Jahren</a>]{}
[Zuletzt geändert am 21.09.2008 13:51:41]

</div>

</div>

-   Tags
-   [rudi-shell](/tags/rudi-shell)

</div>
