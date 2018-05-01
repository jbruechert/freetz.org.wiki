<div id="wikipage" class="trac-content">

dnsd
====

Small static DNS server daemon (BusyBox applet)

Links
-----

-   <a href="http://www.busybox.net/downloads/BusyBox#dnsd" class="ext-link"><span class="icon">​</span>Man page</a>
-   <a href="http://en.wikipedia.org/wiki/Domain_Name_System" class="ext-link"><span class="icon">​</span>DNS</a>
    (wikipedia)

Example use case
----------------

I forward port 53 from outside to 10053, using
<a href="avm-firewall.html" class="wiki">AVM firewall CGI</a>, where
<a href="iodine.html" class="wiki">iodine</a> runs. *iodine* forwards
requests for unknown domains to port 5353 where *dnsd* runs. *dnsd*
answers requests for just a few sub-domains I want to use too.

</div>
