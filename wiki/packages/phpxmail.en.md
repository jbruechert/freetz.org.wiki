<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Introduction
============

The mail to/from my hosting provider got interrupted now and then and
the support wasn't that good. Setting up a mail server using Freetz and
PHPXMail was very simple. Now I can select my own blocklists and see in
the logs what is (not) happening.

Basic setup guide
=================

1.  To prevent disappointment: check if your internet provider allows
    SMTP (port 25) traffic
2.  Build and install Freetz with PHPXMail and
    <a href="avm-firewall.html" class="wiki">AVM-firewall-cgi</a>
    1.  PHPXMail selects XMail and PHP
    2.  Be prepared for the space requirements …
3.  Setup Firewall (Freetz menu Packages &gt; AVM-Firewall)
    1.  Select port forwarding
    2.  Forward TCP port 25 to Fritz!Box port 10025 (SMTP)
    3.  Forward TCP port 110 to Fritz!Box port 10110 (POP3)
    4.  Apply settings
    5.  Reboot
4.  Setup XMail (Freetz menu Packages &gt; XMail)
    1.  Set start type to automatic
    2.  Fill in a **existing** directory for settings & storage, for
        example

        ``` {.wiki}
        /var/media/ftp/uStor01/XMail
        ```

5.  Activate SMTP & POP3
6.  Activate unencrypted admin access
7.  Activate all logging for the time being
8.  Apply
9.  Start XMail (freetz menu Services &gt; XMail &gt; Start)
10. Change the user name of the web interface to set XMail password
    (Freetz menu Settings &gt; webcfg &gt; change password)
11. Open PHPXMail configuration site (Freetz menu Packages &gt;
    PHPXMail &gt; here)
    1.  Login with user *admin* and the set web interface password
    2.  Goto server config
        1.  Enable *DefaultSMTPGateways*
        2.  Fill in your provider's smtp server address
        3.  Save values
        4.  Read
            <a href="http://www.xmailserver.org/Readme.html#smtp_client_authentication" class="ext-link"><span class="icon">​</span>this</a>
            if you need to authenticate
    3.  Goto server domains &gt; new domain
    4.  Enter your domain name, for example *your-domain.com*
    5.  Submit
    6.  Goto server config
        1.  Enable and set *CustMapsList* to (see
            <a href="http://xmailforum.homelinux.net/index.php?showtopic=4620" class="ext-link"><span class="icon">​</span>here</a>):

            ``` {.wiki}
            zen.spamhaus.org.:0
            ```
12. Create an MX record that points to the external IP of your FritzBox
    1.  See for example
        <a href="http://www.dyndns.com/support/kb/email_mail_exchangers_and_dns.html" class="ext-link"><span class="icon">​</span>here</a>
        for information
    2.  Use
        <a href="http://www.dyndns.com/" class="ext-link"><span class="icon">​</span>DynDNS</a>
        or similar if you have a dynamic IP address
    3.  I created an MX record with a higher priority than the existing
        records, so in case of problems mail will be handled by my
        hosting provider as usual
13. Setup your preferred e-mail client
    1.  Server: external IP of your FritzBox
    2.  User name: *postmaster @ your-domain.com*
14. Test your configuration
    1.  Send a test mail to *postmaster @ your-domain.com* (check server
        logs &gt; smtp)
    2.  Receive the test mail with your e-mail client (check server
        logs &gt; pop3)
    3.  Check for open mail relaying for example
        <a href="http://www.abuse.net/relay.html" class="ext-link"><span class="icon">​</span>here</a>
15. Setup as many other domains and accounts as you like …

If you want to forward e-mail:

1.  Goto the domain user you want to forward mail for
2.  Select the link user mail proc
3.  Enter redirect|&lt;forwarding e-mail address&gt;
4.  Submit

It is not a bad idea to backup your XMail settings and storage
directory!

Setup SSL
=========

1.  Build XMail with SSL support
2.  Login using telnet (or better SSH)
3.  Goto the XMail settings directory
4.  Create the file *openssl.cnf* with the example contents from
    <a href="http://www.iona.com/support/docs/orbix2000/2.0/tls/html/OpenSslUtils3.html" class="ext-link"><span class="icon">​</span>here</a>
5.  Enter the following commands:

    ``` {.wiki}
    openssl_genrsa 2048 > server.key
    openssl_req -new -x509 -key server.key -out server.cert -days 365 -config openssl.cnf
    ```

6.  Answer the questions with anything you like, but use your domain
    name as common name (CN)
7.  Forward TCP port 465 to Fritz!Box port 10465 (SSMTP)
8.  Forward TCP port 995 to Fritz!Box port 10995 (POP3S)
9.  Activate the XMail options SSMTP and POP3S (note that the checkboxes
    don't show up checked again before changeset
    <a href="/changeset/4760" class="changeset" title="Fixed XMail SSL settings; addresses #788.
      (Das scheint schon vor meiner ...">r4760</a>)
10. Test by checking your e-mail with SSL (port 995) enabled

Useful links
============

-   <a href="http://www.xmailserver.org/" class="ext-link"><span class="icon">​</span>XMail Home Page</a>
-   <a href="http://sourceforge.net/projects/phpxmail/" class="ext-link"><span class="icon">​</span>PHPXmail source forge</a>
-   <a href="http://wiki.qnap.com/wiki/PhpXMail_Configuration" class="ext-link"><span class="icon">​</span>PhpXMail Configuration</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=103699&amp;highlight=PHPXMail" class="ext-link"><span class="icon">​</span>IPPF: Mailserver für die Fritzbox?</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=205071&amp;highlight=PHPXMail" class="ext-link"><span class="icon">​</span>IPPF: [PATCH]: XMail funktioniert</a> \*
-   <a href="http://sial.org/howto/openssl/self-signed/" class="ext-link"><span class="icon">​</span>OpenSSL Self-signed Test Certificates</a>
-   <a href="http://www.lwithers.me.uk/articles/cacert.html" class="ext-link"><span class="icon">​</span>HOWTO: Creating SSL certificates with CAcert.org and OpenSSL</a>
-   <a href="http://www.php-faq.de/q-scripte-webmailer.html" class="ext-link"><span class="icon">​</span>Welche Webmail-Oberflächen in PHP gibt es?</a>
-   <a href="http://www.afterlogic.com/products/webmail-pro" class="ext-link"><span class="icon">​</span>AfterLogic WebMail Pro</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](phpxmail.en%3Faction=diff&version=28.html "Version 28 von markuschen")
<a href="/timeline?from=2011-05-14T14%3A34%3A44Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.05.2011 14:34:44">vor 7 Jahren</a>]{}
[Zuletzt geändert am 14.05.2011 14:34:44]

</div>

</div>

-   Tags
-   [mail](/tags/mail)
-   [network](/tags/network)
-   [packages](../packages.html)

</div>
