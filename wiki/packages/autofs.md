<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

autofs
======

Mit diesem Paket können verschiedene Dateisysteme nach /var/media/autofs
gemountet werden.

Zweck ist, dass Mountpoints nur eingebunden werden, wenn darauf
zugegriffen wird. Nach einem Timeout ohne Zugriffe werden sie wieder
ausgehängt. Das funktioniert mit allen Dateisystemen und ist besonders
praktisch bei Netzwerk-Freigaben (NFS, CIFS, DAVFS etc.), da der Server,
auf den man zugreifen möchte, nicht bei Start des Freetz-Packages, das
diesen mountet, erreichbar sein muss, sondern nur bei Zugriff.

Optionale Aufrufparameter
-------------------------

Zur Fehlersuche empfiehlt sich der Parameter `-v` und zusätzlich evtl
`-d`. Die Meldungen werden per
<a href="syslogd.html" class="wiki">syslogd-cgi</a> ausgegeben.

[]

Beispielkonfigurationen der auto.conf
-------------------------------------

### NFS

Für NFS wird lediglich das Modul nfs.ko benötigt.

``` {.wiki}
NFS-SHARE -rw,soft,intr,rsize=8192,wsize=8192         SERVER:/SHARE
```

### Samba

Hierfür wird das Paket
<a href="cifsmount.html" class="wiki">cifsmount</a> benötigt, dessen
Webinterface nicht.

``` {.wiki}
SMB-SHARE -fstype=cifs,user=USER,pass=PASS,ro         ://SERVER/SHARE
```

### WebDAV

Für WebDAV wird das <a href="davfs2.html" class="wiki">davfs2</a>-Paket
(ohne Webinterface) benötigt.

``` {.wiki}
DAV-SHARE -fstype=davfs,conf=/tmp/flash/autofs/davfs.conf     :http\://SERVER
```

Außerdem noch diese 2 Dateien je Mountpoint:

/tmp/flash/autofs/davfs.conf

``` {.wiki}
secrets /tmp/flash/autofs/davfs.secrets
ask_auth 0
#falls benötigt:
#if_match_bug 1
```

/tmp/flash/autofs/davfs.secrets (Dateirechte 600!)

``` {.wiki}
http://SERVER USERNAME    PASSWORT
```

### SSHfs

Es werden die Packages OpenSSH und SSHfs-FUSE benötigt

``` {.wiki}
SSH-SHARE -fstype=fuse,rw,allow_other             :sshfs\#USER@SERVER\:/
```

Außerdem muss der Server in der known\_hosts bekannt sein und in id\_rsa
oder id\_dsa muss der private Schlüssel hinterlegt sein. Diese Dateien
können mit dem
SSH/<a href="authorized-keys.html" class="wiki">authorized_keys</a>
Package bearbeitet werden

### HTTP(s), FTP(s), LDAP

Momentan nicht möglich, da
<a href="http://sourceforge.net/projects/curlftpfs/" class="ext-link"><span class="icon">​</span>CurlFtpFS</a>
momentan nicht in Freetz verfügbar ist. Siehe auch
<a href="https://wiki.archlinux.org/index.php/Autofs" class="ext-link"><span class="icon">​</span>archLinux Wiki</a>.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](autofs%3Faction=diff&version=7.html "Version 7 von cuma: fix renamed page")
<a href="/timeline?from=2012-11-10T13%3A02%3A50Z&amp;precision=second" class="timeline" title="Siehe Journal am 10.11.2012 13:02:50">vor 5 Jahren</a>]{}
[Zuletzt geändert am 10.11.2012 13:02:50]

</div>

</div>

</div>
