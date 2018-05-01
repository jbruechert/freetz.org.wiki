<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Freetz gets more from the Box!
==============================

[[[![](/screenshots/52?width=400&format=raw&height=230)](/screenshots/52?format=raw)[]]]
The fritzbox firmware developers can't foresee all the functions that
you might wish for. Freetz changes this. The functionality of the box
can be adapted to individual needs. With Freetz, functionality can be:

-   **added.**\
    That could, for example, be a web server or special VPN. The
    <a href="packages.html" class="wiki">list of packeges</a> provides
    an overview of what is possible.
-   **changed.**\
    Sometimes, functionality exists but in it's original form it can't
    be configured or there are limits on what can be configured. (e.g.
    the integrated firewall). In this case, the
    <a href="packages.html#CGI-Erweiterungen" class="wiki">list of enhancements</a>
    gives an overview of the possibilities.
-   **removed.**\
    This can be useful when a particular feature isn't needed or when
    additional space is needed to make way for additional packages (the
    box's memory is quite limited). There is also an overview of the
    options here in the
    <a href="patches.html" class="wiki">list of patches</a>.

How does Freetz work?
---------------------

The Fritzbox firmware consists of many individual components. They are
developed by various people and organisations and built together to form
the Firmware. Freetz removes individual components, changes their
configuration or puts new components in place. In this way, a new
firmware can be built to match individual requirements. This new
firmware can be installed using the normal firmware update function.

How do I obtain my own Firmware?
--------------------------------

For legal reasons you have to build your own firmware yourself. More on
this later.

Prerequisites
-------------

You will need:

-   A Linux-System. Either directly installed on the PC or in a virtual
    machine under Windows (e.g.
    <a href="http://www.ip-phone-forum.de/showthread.php?t=194433" class="ext-link"><span class="icon">​</span>Freetz-Linux</a>).
-   The Linux installation may need some additional packages to be
    installed. See
    <a href="help/howtos/common/install.html#Linux" class="wiki">einige Werkzeuge</a>
-   <a href="Download.html" class="wiki">download</a> the current
    release of Freetz.

The Process
-----------

Once the prerequisites are in place, you are ready to go. You need to
take the following steps: [[[![Freetz
menuconfig](/screenshots/53?width=200&format=raw&height=179)](/screenshots/53?format=raw "Freetz menuconfig")[Freetz
menuconfig]]]

-   **Gather Parts.**\
    The process is menu-driven. You can define define exactly what goes
    on the box and what features it will have. Freetz understands the
    dependencies between the components and ensures that it will put
    together a working combination.
-   **Produce.**\
    This part takes a while, depending on the performance of the PC but
    it will normal proceed without requiring any interaction. In
    accordance with the selected components, source files will be
    downloaded from the Internet. At the end, a complete firmware file
    will exist.
-   **Install** using the normal Firmware-Update on the Box.
-   **Configure** and **use** the new features of the box. In the
    configuration you will find a Freetz link. Under here, the packages
    can be configured.

Detailed information regarding the
<a href="help/howtos/common/install.html" class="wiki">FREETZ-Installation</a>
can be found on the
<a href="help/howtos/common/install.html" class="wiki">corresponding wiki-Site</a>.
There's also special
<a href="help/howtos/common/newbie.html" class="wiki">instructions for newbies</a>
which you should read if you're new to Freetz.

Legal Background
----------------

A large proportion of the Firmware components are Open Source software.
Their authors have explicity allowed the software to be used by anyone,
modified and distributed. Freetz makes good use of this.

Other parts of the Firmware are developed by AVM (or by other firms and
then licenced to AVM). These components are protected and not made
publicly available. In order to have a functioning box both these and
the free components are required.

For as long as this is the case, no complete firmware can be made
available for download. Freetz, therefore, is limited to providing the
tools with which anyone can build their own individual firmware.

The self-built firmware should not be made available publicly. In this
way we avoid upsetting AVM.

Support
-------

When a self-built (and not the original) firmware is installed on the
box, you can't expect any support from AVM if you have any questions or
problems. You may, however, be able to get help in the
<a href="http://www.ip-phone-forum.de/forumdisplay.php?f=525" class="ext-link"><span class="icon">​</span>IP-Phone-Forum</a>.

Donations / Support for the Project
-----------------------------------

If you like Freetz and would like to support its further development,
the developers would gladly receive any donation
(<a href="http://www.ip-phone-forum.de/showthread.php?p=959253#poststop" class="ext-link"><span class="icon">​</span>Details</a>).\
Donate directly with
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_donations&amp;business=paypal%40freetz%2eorg&amp;item_name=Freetz%20Entwickler%2dTeam&amp;no_shipping=1&amp;return=http%3a%2f%2fwww%2efreetz%2eorg&amp;cn=Name%20oder%20IPPF%2dPseudonym&amp;tax=0&amp;currency_code=EUR&amp;lc=DE&amp;bn=PP%2dDonationsBF&amp;charset=UTF%2d8" class="ext-link"><span class="icon">​</span>Paypal</a>.

Further Links
-------------

-   <a href="packages.html" class="wiki">Available Packages</a>
-   <a href="patches.html" class="wiki">Available Patches</a>
-   <a href="http://www.ip-phone-forum.de/forumdisplay.php?f=525" class="ext-link"><span class="icon">​</span>Support - Help and Support</a>
-   <a href="Download.html" class="wiki">Download Current Release</a>
-   <a href="FAQ.html" class="wiki">FAQ - Frequently Asked Questions</a>
-   <a href="help/howtos.html" class="wiki">How To ... - Documentation of freetz Modifications</a>
-   <a href="help/howtos/development/developer_information.html" class="wiki">Developer Information</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](freetz.en%3Faction=diff&version=8.html "Version 8 von M66B: Fix typo")
<a href="/timeline?from=2013-12-13T11%3A05%3A31Z&amp;precision=second" class="timeline" title="Siehe Journal am 13.12.2013 11:05:31">vor 4 Jahren</a>]{}
[Zuletzt geändert am 13.12.2013 11:05:31]

</div>

</div>

</div>
