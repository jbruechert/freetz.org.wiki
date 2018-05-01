<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

s3fslite
========

"*s3fslite is a fork of s3fs, originally written by Randy Rizun. It is a
file system that stores all data in an Amazon S3 bucket. It allows
access to a bucket as though it were a local file system. It is useful
for publishing static web data that can be read easily by a browser, or
for backing up private or shared data.*"

Usage
-----

See the home page for detailed usage instructions. Be sure to specify
the following options:

``` {.wiki}
-o attr_cache=
-o writeback_cache=
```

to a non-memory location to prevent running out of memory when storing
larger files (your box could crash and reboot).

For example:

``` {.wiki}
s3fs <bucket> <mount point> \
-o attr_cache=/var/media/ftp/uStor01/... \
-o writeback_cache=/var/media/ftp/uStor01/...
```

You can store your credentials in */tmp/flash/passwd-s3fs*, if you don't
want to specify them on the command line.\

It is possible to use a *mime.types* file, if you want to access your
objects from internet: (for example for a static web site) 

-   Copy */etc/mime.types* to your box, for example to
    */var/media/ftp/uStor01/mime.types*
-   Create a symbolic link like this: *ln -s
    /var/media/ftp/uStor01/mime.types /tmp/flash/mime.types*

Using *rsync* to make backups:

``` {.wiki}
rsync -avW --delete /source-folder/ /mount-point/
```

Advice: read the man page of rsync, before using it.

Links
-----

-   <a href="http://github.com/russross/s3fslite" class="ext-link"><span class="icon">​</span>Home page</a>
-   <a href="http://trac.freetz.org/ticket/796" class="ext-link"><span class="icon">​</span>Ticket</a>
    (with patch)
-   <a href="http://aws.amazon.com/s3/" class="ext-link"><span class="icon">​</span>Amazon S3</a>
-   <a href="http://optics.ph.unimelb.edu.au/help/rsync/rsync.html" class="ext-link"><span class="icon">​</span>Man page rsync</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](s3fslite%3Faction=diff&version=2.html "Version 2 von M66B: Password file, mime types")
<a href="/timeline?from=2010-06-09T08%3A21%3A13Z&amp;precision=second" class="timeline" title="Siehe Journal am 09.06.2010 08:21:13">vor 8 Jahren</a>]{}
[Zuletzt geändert am 09.06.2010 08:21:13]

</div>

</div>

</div>
