<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Freetz Linux
============

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Freetz Linux unter
    VirtualBox](freetz_linux.html#FreetzLinuxunterVirtualBox)
2.  [Freetz Linux unter
    VMWare](freetz_linux.html#FreetzLinuxunterVMWare)
    1.  [Freetz Linux unter VMware ESXi V4.1 Hypervisor (funktioniert
        auch mit
        …](freetz_linux.html#FreetzLinuxunterVMwareESXiV4.1HypervisorfunktioniertauchmitvSphereHypervisor5.5)
    2.  [Freetz Linux unter VMware Player
        V2.5](freetz_linux.html#FreetzLinuxunterVMwarePlayerV2.5)
3.  [Freetz Linux unter Virtual
    PC](freetz_linux.html#FreetzLinuxunterVirtualPC)

</div>

Freetz Linux unter VirtualBox
-----------------------------

1.) VirtualBox starten, Datei → Appliance importieren auswählen und dem
Dialog folgen. Als Image die gerade runtergeladene freetz-linux Datei
angeben.\
2.) Der Import dauert einen Augenblick. Danach noch mit **Ändern** die
Einstellungen kontrollieren.\

Freetz Linux unter VMWare
-------------------------

Je nach dem, in welchem VMware Produkt Freetz Linux nachher laufen soll,
habe ich zwei Wege ausprobiert. Folgende Tools sind dabei hilfreich
(aber nicht alle für beide Wege notwendig):\

-   <a href="http://www.ip-phone-forum.de/showpost.php?p=1400234&amp;postcount=1" class="ext-link"><span class="icon">​</span>Freetz-Linux</a>
    selbst\
-   <a href="https://www.virtualbox.org/wiki/Downloads" class="ext-link"><span class="icon">​</span>Virtualbox</a>\
-   <a href="http://www.vmware.com/support/developer/ovf/" class="ext-link"><span class="icon">​</span>VMWare OVF Tool</a>\
-   <a href="http://notepad-plus-plus.org/" class="ext-link"><span class="icon">​</span>Notepad++</a>
    als guter Editor\
-   <a href="http://downloads.vmware.com/de/d/info/infrastructure_operations_management/vmware_vcenter_converter_standalone/5_0" class="ext-link"><span class="icon">​</span>VMware vCenter Converter standalone</a>\

### Freetz Linux unter VMware ESXi V4.1 Hypervisor (funktioniert auch mit vSphere Hypervisor 5.5)

1.) VirtualBox starten, Datei → Appliance importieren auswählen und dem
Dialog folgen …\
2.) Der Import dauert einen Augenblick. Danach Datei → Appliance
exportieren auswählen und dem Dialog folgen\
→ Speicherort und Dateinamen wählen. Dabei die Dateiendung von \*.ova in
\*.ovf abändern.\
Die OVF Version sollte auf 1.0 eingestellt werden.\
3.) Die unter anderem enstandene \*.ovf Datei in einen Texteditor laden\
4.)
&lt;vssd:VirtualSystemType&gt;virtualbox-2.2&lt;/vssd:VirtualSystemType&gt;
abändern in
&lt;vssd:VirtualSystemType&gt;vmx-07&lt;/vssd:VirtualSystemType&gt; und
die \*.ovf Datei speichern\
→ vmx-07 tituliert VM Version 7 (z.B. für ESXi V4.1), ältere VM
Versionen sollten mit vmx-04 zurecht kommen\
5.) vSphere Client starten, zum ESXi Hypervisor verbinden.\
6.) Datei → OVF-Vorlage bereitstellen. Dem Dialog folgen und gewünschte
Einstellungen machen. Importvorgang abwarten.\
7a.) Virtuelle Maschine starten.\
7b.) Wer beim Systemstart einen Segmentation Fault Fehler bekommt:\
→ VM ausschalten, in den Optionen der VM-Einstellungen
Paravirtualisierung aktivieren und die VM erneut starten.\

### Freetz Linux unter VMware Player V2.5

1.) VirtualBox starten, Datei → Appliance importieren auswählen und dem
Dialog folgen …\
2.) Der Import dauert einen Augenblick. Danach Datei → Appliance
exportieren auswählen und dem Dialog folgen\
→ Speicherort und Dateinamen wählen. Dabei die Dateiendung von \*.ova in
\*.ovf abändern.\
3.) Die unter anderem enstandene \*.ovf Datei in einen Texteditor laden\
4.)
&lt;vssd:VirtualSystemType&gt;virtualbox-2.2&lt;/vssd:VirtualSystemType&gt;
abändern in
&lt;vssd:VirtualSystemType&gt;vmx-07&lt;/vssd:VirtualSystemType&gt; und
die \*.ovf Datei speichern\
→ vmx-07 tituliert VM Version 7 (z.B. für ESXi V4.1), ältere VM
Versionen sollten mit vmx-04 zurecht kommen\
5.) Kommandozeile öffnen (Windows: Start → Ausführen → cmd \[ENTER\])\
6.) In das OVFTool Verzeichnis wechseln und die VM wie folgt
konvertieren\
→ ovftool \[\*.ovf Datei\] \[\*.vmx Datei\]\
7.) VMware Player starten und die VM laden.\

Die in Szenario 2 erzeugte \*.vmx Datei kann ebenfalls genutzt werden
auf dem ESXi Hypervisor und manuell über den Datenspeicherbrowser in die
Bestandsliste aufgenommen werden. Dabei bitte den oben erwähnten Hinweis
zum Segmentation Fault berücksichtigen.\
Evtl. ist die Erzeugung der \*.vmx und \*.vmdk Dateien sowieso sinnvoll,
um sich das konvertierte Freetz-Linux so wegspeichern zu können.\

Zur Information:\
Den oben aufgeführten VMware vCenter Converter standalone habe ich nur
einmal bei einem ESXi Hypervisor benutzen müssen, da keiner der beiden
beschriebenen Wege funktioniert hat.\

Und noch ein paar Screenshots passend zu den Hinweisen oben:
[[[![convert command
line](/screenshots/222?width=647&format=raw&height=174)](/screenshots/222?format=raw "convert command line")[convert
command line]]]\
[[[![](/screenshots/223?width=676&format=raw&height=418)](/screenshots/223?format=raw)[]]]\
[[[![](/screenshots/224?width=1065&format=raw&height=727)](/screenshots/224?format=raw)[]]]\
[[[![](/screenshots/225?width=1183&format=raw&height=673)](/screenshots/225?format=raw)[]]]\
\

Freetz Linux unter Virtual PC
-----------------------------

Getestet habe ich unter Windows XP x86 mit Virtual PC 2007 sowie Windows
7 x86\_64 Windows Virtual PC.\
Folgende Tools sind dabei hilfreich:\

-   <a href="http://www.ip-phone-forum.de/showpost.php?p=1400234&amp;postcount=1" class="ext-link"><span class="icon">​</span>Freetz-Linux</a>
    selbst\
-   <a href="https://www.virtualbox.org/wiki/Downloads" class="ext-link"><span class="icon">​</span>Virtualbox</a>\
-   <a href="http://www.microsoft.com/downloads/de-de/details.aspx?FamilyID=04d26402-3199-48a3-afa2-2dc0b40a73b6" class="ext-link"><span class="icon">​</span>Virtual PC 2007</a>
    (für Windows XP\
-   <a href="http://www.microsoft.com/windows/virtual-pc/" class="ext-link"><span class="icon">​</span>Windows Virtual PC</a>
    (für Windows 7 … XP-Mode nicht erforderlich)\

1a.) VirtualBox starten, Datei → Appliance importieren auswählen und dem
Dialog folgen … Der Import dauert einen Augenblick.\
1b.) VirtualBox beenden\
2.) Folgende Kommandos absetzen, um die zwei Festplatten zu
kovertieren:\
→ VBoxManage.exe clonehd freetz-linux-1.2.1-disk1.vmdk freetz.vhd
—format VHD\
→ VBoxManage.exe clonehd freetz-linux-1.2.1-disk2.vmdk freetz2.vhd
—format VHD\
3a.) Virtual PC starten und einen neuen virtuellen Computer anlegen
(Details siehe Screenshot).\
3b.) Den neuen virtuellen PC starten.\
4.) Höchstwahrscheinlich wird die Grafikauflösung etc. nicht ordentlich
erkannt (siehe Screenshot). Wenn dem so ist, weiter bei 5.\
5.) Virtuelle Maschine neu starten (Tastenkombination \[Alt
GR\]+\[ENTF\])\
6.) Während der Bootmanager Grub aktiv ist, \[ESC\] drücken, um ins Menu
zu gelangen.\
7a.) Taste \[e\] drücken beim ersten Menueintrag. Nochmal Taste \[e\]
drücken bei den Kernel Bootparametern.\
→ Folgende Bootoptionen hinzufügen: vga=791 noreplace-paravirt\
7b.) \[RETURN\] drücken\
7c.) \[b\] drücken, um Ubuntu zu starten\
8.) Daraufhin sollte der gewohnte Ubuntu Bildschirm erscheinen und
Freetz-Linux bis zum Konsolenlogin starten\
9.) Die manuellen Eingaben nun festigen in der Grub Konfiguration.
Folgendes Kommando absetzen:\
→ sudo nano /boot/grub/menu.lst\
→ Recht weit unten in der Datei die Optionen ergänzen, die beim ersten
Booten benutzt wurden\
→ Mit \[STRG\]+\[O\] speichern und \[STRG\]+\[X\] beenden\
10.) Virtuelle Maschine neu starten, um zu sehen, ob die Werte fest
übernommen wurden.\

Und noch ein paar Screenshots passend zu den Hinweisen oben:\
[[[![vpc2007\_convert.jpg](/screenshots/230?width=649&format=raw&height=186)](/screenshots/230?format=raw "vpc2007_convert.jpg")[vpc2007\_convert.jpg]]]\
[[[![vpc2007\_params.jpg](/screenshots/233?width=741&format=raw&height=416)](/screenshots/233?format=raw "vpc2007_params.jpg")[vpc2007\_params.jpg]]]\
[[[![vpc2007\_wrong\_graphic.jpg](/screenshots/234?width=647&format=raw&height=153)](/screenshots/234?format=raw "vpc2007_wrong_graphic.jpg")[vpc2007\_wrong\_graphic.jpg]]]\
[[[![vpc2007\_kernel\_boot\_params.jpg](/screenshots/232?width=544&format=raw&height=147)](/screenshots/232?format=raw "vpc2007_kernel_boot_params.jpg")[vpc2007\_kernel\_boot\_params.jpg]]]\
[[[![vpc2007\_freetz\_linux.jpg](/screenshots/231?width=644&format=raw&height=404)](/screenshots/231?format=raw "vpc2007_freetz_linux.jpg")[vpc2007\_freetz\_linux.jpg]]]\
[[[![vpc2007\_grub.jpg](/screenshots/235?width=647&format=raw&height=262)](/screenshots/235?format=raw "vpc2007_grub.jpg")[vpc2007\_grub.jpg]]]\
\

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](freetz_linux%3Faction=diff&version=2.html "Version 2 von hauruck")
<a href="/timeline?from=2014-06-07T20%3A59%3A10Z&amp;precision=second" class="timeline" title="Siehe Journal am 07.06.2014 20:59:10">vor 4 Jahren</a>]{}
[Zuletzt geändert am 07.06.2014 20:59:10]

</div>

</div>

</div>
