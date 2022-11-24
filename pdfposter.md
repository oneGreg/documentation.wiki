Quelle: [https://wiki.ubuntuusers.de/pdfposter/](https://wiki.ubuntuusers.de/pdfposter/)

```
sudo apt-get install pdfposter 
```

### A0-Poster auf 16 A4-Blättern drucken
Der folgende Befehl erzeugt aus einer Eingabedatei datei.pdf im Format A0 eine Ausgabedatei Poster.pdf im Format A4 mit 16 Seiten.

```
pdfposter -ma4 -p4x4a4 datei.pdf Poster.pdf 
```

### Direkte Vergrößerung auf A0 (eine Seite)
Der folgende Befehl erzeugt aus einer Eingabedatei datei.pdf eine Ausgabedatei Poster.pdf im Format A0. (Z.B. für eine Druckmaschine, die A0 drucken kann.)

```
pdfposter -mA0 datei.pdf Poster.pdf 
```