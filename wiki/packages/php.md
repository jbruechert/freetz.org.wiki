<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

PHP
===

"*PHP is a widely-used general-purpose scripting language that is
especially suited for Web development and can be embedded into HTML.*"

Memory usage
------------

It works, but it needs a lot of memory, so a swap file is advisable
(about 32 MB will do in most cases).

``` {.wiki}
-rwxr-xr-x    1 root     root       5036004 Apr 25 18:41 php-cgi
```

``` {.wiki}
VmPeak:    10740 kB
VmSize:    10740 kB The size of the virtual memory allocated to the process
VmRSS:      3068 kB The amount of memory mapped in RAM ( instead of swapped out )
```

This is why
<a href="http://www.fastcgi.com/" class="ext-link"><span class="icon">​</span>fast-CGI</a>
is better too: instead of loading the PHP binary over and over again it
stays in memory, also giving the system the opportunity to swap out
unused parts of it.

Another thing is that *php.ini* will use valuable flash space and is
quite big. A solution is to make a symbolic link to an USB storage
device:

``` {.wiki}
cp /tmp/flash/php.ini /var/media/ftp/uFlash/hiawatha/php.ini
rm /tmp/flash/php.ini
ln -s /var/media/ftp/uFlash/hiawatha/php.ini /tmp/flash/php.ini
modsave
```

Links
-----

-   <a href="http://www.php.net/" class="ext-link"><span class="icon">​</span>Home page</a>
-   <a href="http://www.w3schools.com/php/" class="ext-link"><span class="icon">​</span>PHP Tutorial</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](php%3Faction=diff&version=3.html "Version 3 von M66B")
<a href="/timeline?from=2011-04-28T07%3A36%3A37Z&amp;precision=second" class="timeline" title="Siehe Journal am 28.04.2011 07:36:37">vor 7 Jahren</a>]{}
[Zuletzt geändert am 28.04.2011 07:36:37]

</div>

</div>

</div>
