<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Inadyn
------

Inadyn is an update client that keeps your IP address up to date at your
DNS name provider.\
But also if you have a free Host Service from dyn.com you can use the
update client to update your account within every 30 days to prevent it
from being deleted.\
Just using the service is not sufficient to prevent your account from
getting expired.\
An update client prevents your account from becoming expired, and also
makes sure a IP address change is updated for your host service.\
More info about Inadyn can be found via:
<a href="http://dyn.com/support/clients/linux/" class="ext-link"><span class="icon">​</span>http://dyn.com/support/clients/linux/</a>\
For general update client information you can look here:
<a href="http://dyn.com/support/clients/" class="ext-link"><span class="icon">​</span>http://dyn.com/support/clients/</a>

It appears from the forum that it is not possible anymore to apply for a
new free account. But on page
<a href="http://dyn.com/legal/account-ownership-and-recovery-policy/" class="ext-link"><span class="icon">​</span>http://dyn.com/legal/account-ownership-and-recovery-policy/</a>
there is a reference that a new account can be created via
<a href="https://account.dyn.com/entrance/" class="ext-link"><span class="icon">​</span>https://account.dyn.com/entrance/</a>
Just give it a try.

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) From
7-May-2014

> From 7-May the free Dyn account will stop. See
> <a href="http://dyn.com/blog/why-we-decided-to-stop-offering-free-accounts/" class="ext-link"><span class="icon">​</span>Dyn blog</a>.\

\

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Since
14-May-2013

> Starting now, if you would like to maintain your free Dyn account, you
> must log into your account once a month. Failure to do so will result
> in expiration and loss of your hostname. This activity helps us
> eliminate hostnames that are no longer needed and/or dormant. Note
> that using an update client will no longer suffice for this monthly
> login.

Dyn users should have a look at the following (german):
<a href="http://www.ip-phone-forum.de/showthread.php?t=260356" class="ext-link"><span class="icon">​</span>http://www.ip-phone-forum.de/showthread.php?t=260356</a>
and <a href="opendd.html" class="wiki">OpenDD</a>

### Creating a Feetz Image with Inadyn

Follow the directions from the [/wiki/WikiStart.en\#
Wiki](../WikiStart.en.html#%20Wiki)\
After the following step you can configure the packages you want to have
included in your image.

``` {.wiki}
make menuconfig
```

Make sure the following is selected:

``` {.wiki}
[*] Show advanced options
```

``` {.wiki}
Package selection  --->  Testing  --->    [*] Inadyn-mt 02.24.36
```

### Setup in Freetz web-interface

To update your account within the default 30 days you can use the
parameter forced\_update\_period followed by the update period in
seconds.\
E.g. for one day you can use 86400 or for 10 days 864000.

[[[![Howto Inadyn
Setup](/screenshots/238?width=870&format=raw&height=624)](/screenshots/238?format=raw "Howto Inadyn Setup")[Howto
Inadyn Setup]]]

If you have enabled the syslog you can verify the syslog messages. E.g.
via a telnet or ssh connection you can using the following command:

``` {.wiki}
logread
```

Or via the Freetz web interface: Status &gt; Syslog You can filter on
INADYN to show only Inadyn related messages. You will see that the every
10 minutes by default the IP address is verified for changes. Only if
the IP address changed, your account at your DNS provider is updates
with this new IP address.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](inadyn-mt.en%3Faction=diff&version=4.html "Version 4 von RomMon")
<a href="/timeline?from=2014-04-07T18%3A14%3A27Z&amp;precision=second" class="timeline" title="Siehe Journal am 07.04.2014 18:14:27">vor 4 Jahren</a>]{}
[Zuletzt geändert am 07.04.2014 18:14:27]

</div>

</div>

</div>
