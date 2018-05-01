<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

BIP
===

Der Bip
<a href="http://de.wikipedia.org/wiki/Internet_Relay_Chat" class="ext-link"><span class="icon">​</span>IRC</a>
Proxy ist eine Anwendung, die, wie das Wort
*<a href="http://de.wikipedia.org/wiki/Proxy_(Rechnernetz)" class="ext-link"><span class="icon">​</span>Proxy</a>*
es bereits andeutet, zwischen IRC Server und IRC Client sitzt. Er hält
quasi die permanente Verbindung zu dem/den IRC Server(n), kann die Logs
zwischenspeichern, und selbige sogar an einen sich (wieder-)
verbindenden Client weiterleiten - was es z.B. erlaubt, selbige zwischen
mehreren Rechnern auszutauschen (sofern man selbst mehrere Rechner zum
Chatten benutzt).

Mehr Informationen gibt es auf der
<a href="http://bip.milkypond.org/" class="ext-link"><span class="icon">​</span>BIP Homepage</a>.

Auswahl
-------

[[[![Menuconfig](/screenshots/212?width=373&format=raw&height=212)](/screenshots/212?format=raw "Menuconfig")[[Menuconfig](/screenshots/212 "Menuconfig")]]]
Wenn man einen Bip-Proxy auf seiner Fritzbox betreiben möchte muss
dieser beim Bau eines Freetz-Image im Menuconfig ausgewählt werden:

Zu finden ist dieser im **menuconfig** unter : **Package selection** =⇒
**Testing** =⇒ Bip 0.8.x

\
Konfiguration
-------------

[[[![Menu in der
Fritzbox](/screenshots/213?width=440&format=raw&height=405)](/screenshots/213?format=raw "Menu in der Fritzbox")[[Menu
in der Fritzbox](/screenshots/213 "Menu in der Fritzbox")]]]

Im Main-Menu des Bip-Proxy müssen dann noch ein beliebiger Port (im
Beispiel haben wir die 2222 gewählt) und der Speicherort des Log-Files
angegeben werden. Des weiteren müsst ihr noch die **user.config** von
hier :

``` {.wiki}
###client_side_ssl = false;
### Networks
network {
    name = "freetz";
    server { host = "random.ircd.de"; port = 6667; };
};
### Users
user {
    name = "Mustermann";
    password = "xxxxxxxxxxxxxxxxxxxxxxxx";
    default_nick = "";
    default_user = "Mustermann";
    default_realname = "Mustermann";
    connection {
        name = "freetz";
        network = "freetz";
#       away_nick = "Mustermann-away";
        follow_nick = false;
        ignore_first_nick = false;
        channel {
        name = "#fritzbox";
        };

    };
        
};
```

kopieren und nach Euren Wünschen anpassen. Geändert werden muss
eigentlich nur der **Mustermann** gegen Euren **Usernamen**. Unter
**Networks** kann auch folgender Eintrag genutzt werden:

``` {.wiki}
network {
    name = "freetz";
    server { host = "irc.fu-berlin.de"; port = 6667; };
};
```

**Hinweis:** Nach **jeder** Änderungen an der **user.config** und
drücken des Button **Übernehmen** muss man ca. 5 Minuten warten bis sich
der User wieder am IRC-Chanel anmelden kann.

Links
-----

Hier findet man noch weitere Erläuterungen zu BIP und welche
Einstellungen man beim IRC-Client vornehmen muss:
<a href="http://nerderati.com/2010/11/perpetual-irc-the-proxy-edition/" class="ext-link"><span class="icon">​</span>http://nerderati.com/2010/11/perpetual-irc-the-proxy-edition/</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](bip%3Faction=diff&version=7.html "Version 7 von stan23: link added")
<a href="/timeline?from=2011-04-17T07%3A04%3A54Z&amp;precision=second" class="timeline" title="Siehe Journal am 17.04.2011 07:04:54">vor 7 Jahren</a>]{}
[Zuletzt geändert am 17.04.2011 07:04:54]

</div>

</div>

-   Tags
-   [im](/tags/im)
-   [network](/tags/network)
-   [packages](../packages.html)
-   [proxy](/tags/proxy)

</div>
