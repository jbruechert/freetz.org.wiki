<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

JamVM
=====

**<a href="http://jamvm.sourceforge.net/" class="ext-link"><span class="icon">​</span>JamVM</a>**
ist eine neue
<a href="http://en.wikipedia.org/wiki/Java_Virtual_Machine" class="ext-link"><span class="icon">​</span>Java Virtual Machine</a>,
die der JVM Spezifikation Version 2 (blue book) entspricht. Im
<a href="http://bugblogger.com/java-vms-compared-160/" class="ext-link"><span class="icon">​</span>Vergleich mit den meisten anderen VM's</a>
(frei und kommerziell) ist *JamVM* extrem klein ("stripped executables"
für PowerPC nur \~160K, und für Intel 140K). Dennoch unterstützt es,
anders als andere "kleine" VMs (z.B. KVM) die vollständige
Spezifikation, und enthält Support für "object finalisation",
Soft/Weak/Phantom Referenzen, class-unloading, das
<a href="http://de.wikipedia.org/wiki/Java_Native_Interface" class="ext-link"><span class="icon">​</span>Java Native Interface</a>
(JNI) und die Reflection API.

JamVM nutzt die
<a href="http://de.wikipedia.org/wiki/GNU_Classpath" class="ext-link"><span class="icon">​</span>GNU Classpath</a>
Java Class Library. Eine Reihe von Klassen sind Referenz-Klassen, die
für eine spezielle VM angepasst werden müssen. Diese werden zusammen mit
*JamVM* gebündelt.

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) **Anmerkung:**
*JamVM* wird nicht mit der Class Library von Suns oder IBMs JVMs
funktionieren.

Da die normale Klassenbiliothek (glibj.zip) über 9 MB groß ist wird
standardmäßig nur eine reduzierte Version (mini.jar) installiert.
Deshalb muss jamvm folgendermaßen aufgerufen werden um z.B. die Datei
Hello.class im aktuellen Verzeichnis aufzurufen:

``` {.wiki}
jamvm -Xbootclasspath/a:/usr/share/classpath/mini.jar Hello
```

Weiterführende Links
--------------------

-   <a href="http://jamvm.sourceforge.net/" class="ext-link"><span class="icon">​</span>JavaVM Homepage</a>
-   <a href="http://bugblogger.com/java-vms-compared-160/" class="ext-link"><span class="icon">​</span>Vergleich verschiedener JVMs</a>
-   <a href="http://en.wikipedia.org/wiki/List_of_Java_virtual_machines" class="ext-link"><span class="icon">​</span>List of JVMs</a>
-   <a href="http://en.wikipedia.org/wiki/Free_Java_implementations" class="ext-link"><span class="icon">​</span>freie Java Implementierungen</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](jamvm%3Faction=diff&version=2.html "Version 2 von oliver: Add hint to mini.jar")
<a href="/timeline?from=2009-10-13T20%3A06%3A39Z&amp;precision=second" class="timeline" title="Siehe Journal am 13.10.2009 20:06:39">vor 8 Jahren</a>]{}
[Zuletzt geändert am 13.10.2009 20:06:39]

</div>

</div>

-   Tags
-   [packages](../packages.html)

</div>
