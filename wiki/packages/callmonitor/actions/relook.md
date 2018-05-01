<div id="wikipage" class="trac-content">

DGStation Relook 400S
=====================

Die
<a href="http://www.dgstation.co.kr" class="ext-link"><span class="icon">​</span>DGStation Relook 400S</a>
unterstützt nur die Anzeige einer kurzen Zeile ohne Umlaute. Die
Anzeigedauer kann über die Umgebungsvariable `RELOOK_TIMEOUT`
beeinflusst werden (in Sekunden).

``` {.wiki}
  relookmessage (default_relookmessage)
```

Beispiel für Benutzung mit veränderter Anzeigedauer (25 Sekunden):

``` {.wiki}
  RELOOK_TIMEOUT=25 relookmessage 192.168.34.56
```

</div>
