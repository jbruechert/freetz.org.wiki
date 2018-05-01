<div id="wikipage" class="trac-content">

Haserl
======

"*Haserl is a small program that uses shell or Lua script to create cgi
web scripts. It is intended for environments where PHP or ruby are too
big.*

*It was written for Linux, but is known to run on FreeBSD. A typical use
is to run cgi scripts in an embedded environment, using a small web
server, such as mini-httpd, lighty, or the server built into busybox.*"

Using busybox httpd / inet
--------------------------

Inetd custom config:

``` {.wiki}
#:httpd-start: test web interface
8088    stream  tcp nowait  root    /var/media/ftp/uFlash/httpd/httpd-start httpd-start -i
```

httpd-start:

``` {.wiki}
#!/bin/sh

export PATH=/sbin:/bin:/usr/sbin:/usr/bin:/mod/sbin:/mod/bin:/mod/usr/sbin:/mod/usr/bin
export LD_LIBRARY_PATH=/mod/lib

homedir=/var/media/ftp/uFlash/httpd/www
config=/var/media/ftp/uFlash/httpd/httpd.conf

cd "$homedir"
exec httpd "$@" -p 8088 -c "$config" -h "$homedir" -r "Freetz" 2>/dev/null
```

Allow execution:

``` {.wiki}
chmod +x httpd-start
```

httpd.conf can be an empty file:

``` {.wiki}
touch httpd.conf
```

/var/media/ftp/uFlash/httpd/www/cgi-bin/info.cgi:

``` {.wiki}
#!/usr/bin/haserl --shell=lua
Content-Type: text/html; charset=UTF-8

<html>
<body>
<h1>Info</h1>
<% for n,v in pairs(ENV) do print(n, v, '<br />') end %>
</body>
</html>
```

Allow execution:

``` {.wiki}
chmod +x info.cgi
```

Test:
<a href="http://fritz.box:8088/cgi-bin/info.cgi" class="ext-link"><span class="icon">​</span>http://fritz.box:8088/cgi-bin/info.cgi</a>

Links
-----

-   <a href="http://haserl.sourceforge.net/" class="ext-link"><span class="icon">​</span>Homepage</a>
-   [Patch for LUA support](/ticket/1326)

</div>
