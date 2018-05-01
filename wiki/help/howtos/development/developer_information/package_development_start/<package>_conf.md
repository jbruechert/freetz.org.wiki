<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

### &lt;package&gt;\_conf

This is an optional script to generate a config file (e.g.
&lt;package&gt;.conf) that the package expects as argument containing
the configuration parameters.\

In the build environment located at:

> \~/freetz-trunk/make/files/root/etc/default.&lt;package&gt;/&lt;package&gt;\_conf

on router located at:

> /mod/etc/default.&lt;package&gt;/&lt;package&gt;\_conf

\

The config data (e.g. &lt;package&gt;.conf) will be created as part of
the rc.&lt;package&gt; script, before the daemon is started according
the following guideline.

+-----------------------+-----------------------+-----------------------+
| 1.  If script         | > if exist goto 3\    | (not seen yet)        |
|     /tmp/flash/&lt;pa | > most often the      |                       |
| ckage&gt;\_conf       | > case\               | (not seen yet)        |
|     exist it will be  | >                     |                       |
|     used to generate  |                       |                       |
|     &lt;package&gt;.c |                       |                       |
| onf                   |                       |                       |
| 2.  else the script   |                       |                       |
|     /etc/default.&lt; |                       |                       |
| package&gt;/&lt;packa |                       |                       |
| ge&gt;\_conf          |                       |                       |
|     is executed which |                       |                       |
|     will generate     |                       |                       |
|     &lt;package&gt;.c |                       |                       |
| onf                   |                       |                       |
| 3.  If the optional   |                       |                       |
|     /tmp/flash/&lt;pa |                       |                       |
| ckage&gt;.conf.extra  |                       |                       |
|     exist add it to   |                       |                       |
|     the generated     |                       |                       |
|     &lt;package&gt;.c |                       |                       |
| onf                   |                       |                       |
+-----------------------+-----------------------+-----------------------+

Lets look at an existing freetz package.\
We can do this easily on the build environment.\
For this lets select the package
<a href="../../../../../packages/radvd.html" class="wiki">radvd</a>.\

On the build environment:

``` {.wiki}
cd ~/freetz-trunk/make/radvd/files/root/etc/default.radvd/
```

We need to export some variables that the script expects:

``` {.wiki}
export RADVD_ADDRESS='a:b:c::1/64'
export RADVD_CLIENTS='fe80::aaaa:bbbb:cccc:dddd'
export RADVD_ENABLED='yes'
export RADVD_FORWARD='no'
export RADVD_INTERFACE='lan'
export RADVD_MTU='0'
export RADVD_PREFIX='x:y:z::/64'
export RADVD_SETIPV6='yes'
```

Now we can execute the &lt;package&gt;\_conf:

``` {.wiki}
./radvd_conf
```

This should generate the following on standard out:

``` {.wiki}
interface lan
{
        AdvSendAdvert on;
        AdvLinkMTU 0;
        prefix x:y:z::/64
        {

        };
        clients
        {
        fe80::aaaa:bbbb:cccc:dddd;
        };
};
```

This is what Radvd expects as config file.

Using `find ./*/files/root/etc/default.*/ -name *_conf` from
`~/freetz-trunk/make` gives you a list of all scripts already included
in freetz.\
Use these as example for creating your own script.\

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](%3Cpackage%3E_conf%3Faction=diff&version=3.html "Version 3 von RomMon")
<a href="/timeline?from=2014-01-26T19%3A49%3A04Z&amp;precision=second" class="timeline" title="Siehe Journal am 26.01.2014 19:49:04">vor 4 Jahren</a>]{}
[Zuletzt geändert am 26.01.2014 19:49:04]

</div>

</div>

</div>
