<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

NFS
===

Um den doch etwas begrenzten Speicherplatz zu erweitern, kann man die
Fritzbox als NFS-Client benutzen. Da es kein Webinterface für diese
Funktion gibt muss das manuell erledigt werden. Zur Nutzung von
NFS-Shares muss das NFS-Kernel-Modul im menuconfig ausgewählt werden.
Abhängig von der verwendeten Konfiguration kann NFS auch fest im Kernel
sein. Dann kann man das modprobe weglassen und der mount-Befehl reicht
aus.

<div class="code">

    modprobe nfs
    mount -t nfs -o soft server:/export/fritzbox mountpunkt

</div>

Damit das nach dem Hochfahren der Fritzbox automatisch passiert kann man
z.B. das hier in die debug.cfg einbauen:

<div class="code">

    (
        nfssrv=mein.server.zu.hause

        while ! ping -c 1 $nfssrv ; do
            sleep 30
        done
        
        base=/var/mod/root
        mkdir $base/mnt
        modprobe nfs
        mount -t nfs -o soft $nfssrv:/export/fritzbox $base/mnt

        cd $base                                                                    
                                                 
        $base/mnt/startup.sh                       
    ) 2>&1 | logger &

</div>

Damit wird gewartet, bis der NFS-Server erreichbar ist, dann gemountet
und gleich ein dort liegendes `startup.sh` ausgeführt.

Alternative
-----------

Komfortabler geht das ganze mit
<a href="autofs.html" class="wiki">autofs</a>, damit werden die
Verzeichnisse nur bei Bedarf gemountet.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](nfs%3Faction=diff&version=5.html "Version 5 von cuma: Hinweis auf autofs ")
<a href="/timeline?from=2012-08-07T19%3A28%3A47Z&amp;precision=second" class="timeline" title="Siehe Journal am 07.08.2012 19:28:47">vor 6 Jahren</a>]{}
[Zuletzt geändert am 07.08.2012 19:28:47]

</div>

</div>

-   Tags
-   [filesystem](/tags/filesystem)
-   [packages](../packages.html)

</div>
