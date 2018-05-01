<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

### rc.&lt;package&gt;

Responsible to start/stop the deamon with the proper parameters, and
having the package included in the menu of the web-interface.\
An executable Shell script.\
The configdata (e.g. &lt;package&gt;.conf) will be created as part of
the rc.&lt;package&gt; script, before the deamon is started.

In the build environment located at:\

> \~/freetz-trunk/make/files/root/etc/init.d/rc.&lt;package&gt;

On the router located at:\

> /mod/etc/init.d/rc.&lt;package&gt;\
> \

The /mod/etc/init.d is part of the PATH variable so the
rc.&lt;package&gt; scripts can be executed from all locations.\

> \# echo \$PATH\
> /mod/sbin:/mod/bin:/mod/usr/sbin:/mod/usr/bin:/mod/etc/init.d:/sbin:/bin:/usr/sbin:/usr/bin

Executing the rc script with an unrecognized parameter will return the
usage information of the specific rc.&lt;package&gt; script. e.g.:

> rc.&lt;package&gt; —help Usage: /mod/etc/init.d/rc.&lt;package&gt;
> \[load|unload|start|stop|remove|restart|status\]

### rc script

To find example just use `find` on the build environment from
`~/freetz-trunk/make/`:

> find ./\*/files/root/etc/init.d/ -name rc.\* | grep -v .svn

This gives a list of existing scripts already part of freetz you can
look at.\

The content of a very generic rc script:

``` {.wiki}
#!/bin/sh

DAEMON=<package>
PID_FILE=/var/run/$DAEMON.pid
. /etc/init.d/modlibrc

start() {
        modlib_startdaemon $DAEMON --config /mod/etc/$DAEMON.conf
        }

case $1 in
     ""|load)
                modreg cgi '<package>' '<package>'
                modreg daemon $DAEMON

                modlib_start $<PACKANG>_ENABLED
                ;;
        unload)
                modunreg daemon $DAEMON
                modunreg cgi '<package>'
                modlib_stop
                ;;
        start)
                modlib_start
                ;;
        stop)
                modlib_stop
                ;;
        restart)
                modlib_restart
                ;;
        status)
                modlib_status
                ;;
        *)
                echo "Usage: $0 [load|unload|start|stop|restart|status]" 1>&2
                exit 1
                ;;
esac

exit 0
```

The `/etc/init.d/modlibrc` script will use the variables defined in the
part before this script is called.\
E.g. `DAEMON` and `PID_FILE` as shown in the generic example.\

This script firsts sets the PATH variable and LD\_LIBRARY\_PATH
variable.\
The PATH defines the paths to locations of binaries that should be
executable system wide.\
The LD\_LIBRARY\_PATH defines the locations of (shared) libraries.\

PATH variable:

> \# echo \$PATH\
> /mod/sbin:/mod/bin:/mod/usr/sbin:/mod/usr/bin:/mod/etc/init.d:/sbin:/bin:/usr/sbin:/usr/bin

\
LD\_LIBRARY\_PATH variable:

> \# echo \$LD\_LIBRARY\_PATH\
> /mod/lib:/mod/usr/lib

#### rc.&lt;package&gt; (or rc.&lt;packages&gt; load)

At system startup the rc.&lt;package&gt; script is invoked without any
parameters. This causes the following to happen:

1.  the `/etc/init.d/modlibrc` script to run
2.  next the package loaded in the web-interface menu with the
    `modreg cgi '<package>' '<package>'` line
3.  `modreg daemon $DAEMON` validates if
    /mod/etc/init.d/rc.&lt;package&gt; exist, not sure what happens in
    the `replace` function.
4.  If parameter `<PACKAGE>_ENABLED` is yes (not no) the function
    `start()` is called, which should start the package with its
    configured parameters.

#### rc.&lt;package&gt; start

if rc.&lt;package&gt; start is executed, and the main case statement for
start) contains modlib\_start it with execute the modlib\_start function
of /etc/init.d/modlibrc. If modlib\_start is executed without any
parameters it will first verify if the daemon is already running using
function moblib\_check\_running, which returns a interger indicating the
daemon state. Possible states: : 0 already running, 3 stopped, or 5
inetd If state 0 'already running' is returned, it will just perform:
echo "Starting \${DAEMON\_LONG\_NAME} … already running." If state 3
'stopped' is returned, it will initiate the start function part of the
rc.&lt;package&gt; script, and return the exit status of the last
command which was executed.

#### rc.&lt;package&gt; stop

if rc.&lt;package&gt; stop is executed, and the main case statement for
stop) contains modlib\_stop it with execute the modlib\_stop function of
/etc/init.d/modlibrc. If modlib\_stop is executed it will first verify
if the daemon current state using function moblib\_check\_running, which
returns a interger indicating the daemon state. Possible states: : 0
already running, 3 stopped, or 5 inetd If state 0 'already running' is
returned, it will execute the following fuctions, if available, from the
rc.&lt;pacakge&gt; script: If availabel if will first execute the
'stop\_pre' function. Next the 'stop' fuction with parameter '0',
followed by the 'stop\_post' function. If the stop function returned a 0
exit code, and after the 3 functions the pid released (kill -0 pid) it
will execute: echo 'done.', else it will execute: echo 'failed.' with
the returned exit code of the stop function. If state 3 'stopped' is
returned, it will will just perform: echo 'not running.'

#### rc.&lt;package&gt; restart

if rc.&lt;package&gt; restart is executed, and the main case statement
for restart) contains modlib\_restart it with execute the
modlib\_restart function of /etc/init.d/modlibrc. This fuction will just
execute modlib\_stop, followed by modlib\_start.

#### rc.&lt;package&gt; status

The rc.&lt;package&gt; status is executed if the web-interface needs to
determine if the package is running or stopped. A return code of 1 means
stopped, a return code of 0 means running.

### verify rc script

If you run into issues with the script you can verify the rc script on
the FritzBox with the following command:

> sh -x rc.&lt;package&gt; \[command\]

This will execute each step, and show the intermediate results. This is
very helpful to locate an issue.\
Perform this for 'start', 'stop', and 'status'

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](rc.%3Cpackage%3E%3Faction=diff&version=3.html "Version 3 von RomMon")
<a href="/timeline?from=2014-04-04T22%3A37%3A58Z&amp;precision=second" class="timeline" title="Siehe Journal am 04.04.2014 22:37:58">vor 4 Jahren</a>]{}
[Zuletzt geändert am 04.04.2014 22:37:58]

</div>

</div>

</div>
