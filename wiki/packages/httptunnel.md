<div id="wikipage" class="trac-content">

httptunnel
==========

**<a href="http://www.nocrew.org/software/httptunnel.html" class="ext-link"><span class="icon">​</span>httptunnel</a>**
erstellt eine virtuell, bi-direktionale Datenverbindung, welche über das
HTTP Protokoll getunnelt wird. Die erforderlichen HTTP-Requests können
bei Bedarf auch über Proxies geleitet werden.

Dieser Ansatz ist hilfreich für all jene, die hinter einer restriktiven
Firewall sitzen. Sofern WWW Zugriff erlaubt ist - und sei es auch nur
über einen Proxy -, kann *httptunnel* verwendet werden, um z.B. per
Telnet auf einen Rechner außerhalb der Firewall zuzugreifen.

Ein etwas anschaulicheres Beispiel anbei von
<a href="http://www.ip-phone-forum.de/member.php?u=62645" class="ext-link"><span class="icon">​</span>sweetie-pie</a>
aus
<a href="http://www.ip-phone-forum.de/showthread.php?p=536622#post536622" class="ext-link"><span class="icon">​</span>diesem Thread</a>:

``` {.wiki}
PC in der Firma          Proxy in der Firma         Fritzbox

   +-------+    Verbunden auf                       +-------+    Heimnetz
   |Putty  |--+ 127.0.0.1:22                        |sshd   |--> via ssh-Tunnel
   |-------|  |                +-----+              |       |<-+ (Port 22)  
   |htc    |<-+ Port 22        |HTTP |              |-------|  |
   |       |------------------>|Proxy|------------->|hts    |--+
   +-------+                   +-----+    Port 9999 +-------+
```

Derzeit ist httptunnel nur als Binary (3.3) für Freetz verfügbar, d.h.
es gibt noch kein WebGUI für grafische Einstellungen.

Weiterführende Links
--------------------

-   <a href="http://www.nocrew.org/software/httptunnel.html" class="ext-link"><span class="icon">​</span>httptunnel Homepage</a>
-   <a href="http://linuxwiki.org/HttpTunnel" class="ext-link"><span class="icon">​</span>Mini-HowTo bei LinuxWiki.org</a>
-   <a href="http://en.wikipedia.org/wiki/HTTP_tunnel" class="ext-link"><span class="icon">​</span>Wikipedia Artikel zum HTTP Tunneling</a>
    (Englisch)
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=167980" class="ext-link"><span class="icon">​</span>Thread im IP-Phone-Forum</a>

</div>
