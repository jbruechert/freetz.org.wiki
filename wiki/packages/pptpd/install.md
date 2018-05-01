<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [PoPTop - PPTP-VPN-Server](../pptpd.html#PoPTop-PPTP-VPN-Server)
    1.  [What is PPTP?](../pptpd.html#WhatisPPTP)
    2.  [What is Poptop?](../pptpd.html#WhatisPoptop)
2.  [Installation](install.html#Installation)
    1.  [Kernel 2.6 (Freetz)](install.html#Kernel2.6Freetz)
    2.  [Kernel 2.4 (ds-mod)](install.html#Kernel2.4ds-mod)
        1.  1.  [Vorbereitungen](install.html#Vorbereitungen)

        2.  [Patch einspielen](install.html#Patcheinspielen)
        3.  [Kernel konfigurieren und
            kompilieren](install.html#Kernelkonfigurierenundkompilieren)
        4.  [Kompilieren des Images vorbereiten und
            durchführen](install.html#KompilierendesImagesvorbereitenunddurchführen)
3.  [Das Web-Frontend zum Paket](webif.html#DasWeb-FrontendzumPaket)
    1.  [Portweiterleitung](webif.html#Portweiterleitung)
4.  [Konfiguration](config.html#Konfiguration)
    1.  [pptpd.conf](config.html#pptpd.conf)
    2.  [options.pptpd](config.html#options.pptpd)
    3.  [chap-secrets](config.html#chap-secrets)
    4.  [Troubleshooting](config.html#Troubleshooting)
    5.  [Troubleshooting keine
        Fehlermeldung](config.html#TroubleshootingkeineFehlermeldung)

</div>

Installation
============

Kernel 2.6 (Freetz)
-------------------

pptpd ist mittlerweile als Paket in
<a href="../../WikiStart.html" class="wiki">Freetz</a> integriert,
sodass es hier nur noch bei `make menuconfig` entsprechend ausgewählt
werden muss. Nach speichern der Konfiguration sowie erfolgreichem `make`
ist pptp dann im erstellten Image enthalten.

![/!\\](../../../chrome/wikiextras-icons-16/exclamation.png) Wichtig ist
hier: Aufgrund der Crypt-Module wird ein "replaced kernel" benötigt
(kann entsprechend in `make menuconfig` ausgewählt werden). Nur dann ist
pptpd sichtbar und selektierbar!

Kernel 2.4 (ds-mod)
-------------------

Wer pptpd in einem Image mit Kernel 2.4 (also mit dem "alten" DS-Mod)
verbauen will, hat ein wenig mehr Hand anzulegen:

#### Vorbereitungen

Man braucht einen [Crosscompiler?] um den Kernel kompilieren zu können.
Falls noch nicht vorhanden:

``` {.wiki}
make toolchain
```

Anschließend:

``` {.wiki}
make menuconfig
```

Die entsprechende Box auswählen, für die nachfolgend der PPTP-Server
kompiliert werden soll. (Es wird nach der entsprechenden Kernel-Größe
4MB oder 8MB unterschieden.)

*menuconfig* beenden und die Einstellungen abspeichern.

Folgende Dateien herunterladen:

-   <a href="http://www.ip-phone-forum.de/attachment.php?attachmentid=9892&amp;d=1157118571" class="ext-link"><span class="icon">​</span>pptp-patch.zip</a>
-   <a href="http://www.ip-phone-forum.de/attachment.php?attachmentid=10966&amp;d=1161809653" class="ext-link"><span class="icon">​</span>pptpd-1.3.0_fixed.tar.gz</a>

Die Verzeichnisse für spätere Anpassungen vorbereiten:

``` {.wiki}
make kernel-dirclean
make kernel-menuconfig
```

Hier noch keine Einstellungen vornehmen, einfach Beenden und
Abspeichern.

### Patch einspielen

`pptp-patch.zip` entpacken und Patch einspielen

-   für 8MB-Kernel
    <div class="code">

        unzip pptp-patch.zip -d DS-MOD-VERZEICHNIS/source/ref-ohio-8mb-04.06/kernel/kernel_ohio-8mb_build/kernel
        cd DS-MOD-VERZEICHNIS/source/ref-ohio-8mb-04.06/kernel/kernel_ohio-8mb_build/kernel
        patch -p0 < pptp-patch.patch

    </div>

-   für 4MB-Kernel
    <div class="code">

        unzip pptp-patch.zip -d DS-MOD-VERZEICHNIS/source/ref-4mb-04.06/kernel/kernel_ohio-8mb_build/kernel
        cd DS-MOD-VERZEICHNIS/source/ref-4mb-04.06/kernel/kernel_ohio-8mb_build/kernel
        patch -p0 < pptp-patch.patch

    </div>

Beim Patchen werden euch noch ein paar Hinweise erwarten:

``` {.wiki}
The next patch would create the file linux-2.4.17_mvl21/include/asm-mips/kmap_types.h,
which already exists!  Assume -R? [n]
Apply anyway? [n]
```

Dort einfach alles mit *ENTER* betätigen.

### Kernel konfigurieren und kompilieren

``` {.wiki}
make kernel-menuconfig
```

Folgende Pakete zusätzlich auswählen:

``` {.wiki}
Network device support --->
  <*> PPP (point-to-point protocol) support
  [*] PPP multilink support
  [*] PPP support for async serial ports
  <*> PPP Deflate compression
  <*> Microsoft PPP compression/encyptions

Cryptographic options --->
  [*] Cryptographic API
  <*> SHA1 digest algorithms
  <*> ARC4 cipher algorithms
```

Beenden und Abspeichern

``` {.wiki}
make kernel-precompiled
```

Sollte der Kompiliervorgang mit einem Segmentation-Fault abbrechen, den
Vorgang mit `make kernel-precompiled` noch einmal starten. Weshalb der
Fehler auftritt ist mir noch nicht klar, aber es entsteht schließlich
ein lauffähiges Kernel-Image.

### Kompilieren des Images vorbereiten und durchführen

Das [Addon-Paket?] `pptpd-1.3.0_fixed.tar.gz` nach
`DS-MOD-VERZEICHNIS/addon` entpacken und anschließen in die Datei
`static.pkg` eintragen.

``` {.wiki}
tar -C DS-MOD-VERZEICHNIS/addon -xvzf pptpd-1.3.0_fixed.tar.gz
echo pptpd-1.3.0 >> DS-MOD-VERZEICHINS/addon/static.pkg
```

Um die Erstellung des fertigen Firmware-Images vorzubereiten:

``` {.wiki}
make menuconfig
```

Dort die gewünschten Einstellungen vornehmen sowie sonstige Paktete
auswählen.

Für das PPTP-Server-Image ist zusätzlich die Einbindung folgender
Libraries nötig:

``` {.wiki}
Advanced options -->
    Shared libraries-->
        [*] libcc_s.so.1
        uClibc --->
            [*] libutil-0.9.28.so
</code>
```

Zuguterletzt erstellen wird das endgültige Image mit:

``` {.wiki}
make
```

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](install%3Faction=diff&version=5.html "Version 5 von cuma")
<a href="/timeline?from=2009-06-24T14%3A42%3A22Z&amp;precision=second" class="timeline" title="Siehe Journal am 24.06.2009 14:42:22">vor 9 Jahren</a>]{}
[Zuletzt geändert am 24.06.2009 14:42:22]

</div>

</div>

</div>
