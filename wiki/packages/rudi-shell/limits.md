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

Grenzen & Einschränkungen
=========================

Wie erwähnt, gibt es kaum Grenzen bei dem, was man mit der Rudi-Shell
auf und mit der Box anstellen kann. Was man noch verbessern könnte,
wäre, dem Benutzer eine **interaktive Shell-Session** zu geben, welche
den Aufruf eines Skripts überdauert. Das würde z.B. bedeuten, daß ein
Verzeichniswechsel in Skript A noch Wirkung hätte für das anschließend
ausgeführte Skript B und nicht nur innerhalb von A. auch würden in A
geänderte oder gesetzte Umgebungsvariablen noch in B gelten etc. Das zu
erreichen, wäre nicht besonders schwierig. Alles, was man dazu bräuchte,
wäre ein virtuelles Terminal. Ich habe beispielsweise
<a href="../screen.html" class="wiki">Screen</a> installiert. Das Schöne
an diesem Werkzeug ist, daß man es nicht nur interaktiv an der Konsole
benutzen kann, sondern auch einer *Detached Session*, also einer vom
Terminal abgetrennten Benutzersitzung, per Fernsteuerung Befehle
schicken kann, die innerhalb der Sitzung ausgeführt werden. In
Verbindung mit einer Log-Datei oder einer
<a href="http://de.wikipedia.org/wiki/Named_Pipe" class="ext-link"><span class="icon">​</span>Named Pipe</a>
könnte man dann von außen die Ausgaben lesen und an den Web-Client
weiterreichen. Genau dieses Feature hatte ich ursprünglich
implementieren wollen, aber das war auch noch, als ich an einzeilige
Kommandos anstatt an ein mehrzeiliges Skript-Fenster dachte. Inzwischen
finde ich es so einfacher, eleganter und vor allem schlanker. Benutzer
kleiner Boxen brauchen nicht extra *Screen* in die Firmware einzubauen,
nur um ein klein wenig mehr Komfort in der Benutzersitzung zu haben.
Potentielle Probleme mit Mehrfach-Logins in dieselbe *Screen*-Sitzung
etc. müßten auch behandelt werden. Ich brauche das nicht. Wer es haben
will - die Idee habe ich ja formuliert, der Weg ist gewiesen.
Ausprobiert habe ich die *Screen*-Fernsteuerung via Kommandozeile
bereits, sie funktioniert gut.

Was geht noch alles nicht? Na ja, es macht kaum Sinn, Programme
aufzurufen, die ohne Benutzerinteraktion keinen Sinn ergeben, also z.B.
den <a href="../mc.html" class="wiki">Midnight Commander (mc)</a>,
`tail -f`, seitenweise Ausgaben mit `more` oder `top` in der nicht
automatisch terminierenden Variante. Von interaktiven Editoren wie `vi`
rede ich jetzt mal gar nicht - es gibt ja `sed` und `awk` für
kommandozeilenbasiertes Editieren. Für interaktives gibt es Down- und
Uploads (dazwischen offline am Client editieren, klar).

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](limits%3Faction=diff&version=1.html "Version 1 von Izzy")
<a href="/timeline?from=2008-09-20T18%3A51%3A10Z&amp;precision=second" class="timeline" title="Siehe Journal am 20.09.2008 18:51:10">vor 9 Jahren</a>]{}
[Zuletzt geändert am 20.09.2008 18:51:10]

</div>

</div>

-   Tags
-   [rudi-shell](/tags/rudi-shell)

</div>
