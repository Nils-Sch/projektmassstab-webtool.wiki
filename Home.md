Welcome to the projektmassstab-webtool wiki!
`<html>
<body>
<!--StartFragment--><h1><span class="selected">Projektmaßstabs-Tool für ETRS/UTM in BricsCAD</span></h1><h2><span class="selected">Projekt-Übersicht</span></h2><p><span class="selected">Dieses Projekt bietet eine Komplettlösung zur Korrektur von Längenverzerrungen, die bei der Arbeit mit georeferenzierten Daten im ETRS89/UTM-Koordinatensystem systembedingt auftreten. Das Ergebnis sind längenrichtige CAD-Pläne, bei denen die Maße in der Zeichnung den tatsächlichen Maßen in der Natur entsprechen.</span></p><p><span class="selected">Die Lösung besteht aus zwei aufeinander abgestimmten Werkzeugen:</span></p><ol><li><p><strong><span class="selected">Online-Berechnungs-Tool:</span></strong><span class="selected"> Eine Webanwendung zur präzisen Ermittlung des lokalen Projektionsmaßstabs und aller notwendigen Parameter.</span></p></li><li><p><strong><span class="selected">BricsCAD Lisp-Tool:</span></strong><span class="selected"> Ein Lisp-Programm zur direkten Anwendung dieser Parameter auf die Objekte in Ihrer DWG-Zeichnung.</span></p></li></ol><h2><span class="selected">Zusammenspiel der Werkzeuge</span></h2><p><span class="selected">Der Arbeitsablauf ist so konzipiert, dass beide Werkzeuge nahtlos ineinandergreifen:</span></p><ol><li><p><strong><span class="selected">Berechnen:</span></strong><span class="selected"> Sie nutzen zuerst das </span><strong><span class="selected">Online-Tool</span></strong><span class="selected">, um die spezifischen Skalierungsfaktoren für Ihr Projektgebiet zu ermitteln.</span></p></li><li><p><strong><span class="selected">Anwenden:</span></strong><span class="selected"> Anschließend verwenden Sie das </span><strong><span class="selected">Lisp-Tool</span></strong><span class="selected"> in BricsCAD, um diese Faktoren auf Ihre Zeichnung anzuwenden. Das Lisp-Tool </span><code><span class="selected">GRADGON_INFO</span></code><span class="selected"> startet sogar direkt das Online-Tool im Browser, um den Prozess zu vereinfachen.</span></p></li></ol><h2><span class="selected">1. Das Online-Berechnungs-Tool</span></h2><p><span class="selected">Diese interaktive Webanwendung dient zur Berechnung der notwendigen Skalierungsparameter. Sie können die berechneten Werte direkt in eine CSV-Datei exportieren, die vom Lisp-Tool eingelesen wird.</span></p><p><strong><span class="selected">Funktionen:</span></strong></p><ul><li><p><span class="selected">Berechnung des Projektmaßstabs, der Streckenverzerrung und der Maßstabsanpassung für CAD.</span></p></li><li><p><span class="selected">Automatische Höhenermittlung aus dem DGM1000 des BKG.</span></p></li><li><p><span class="selected">Automatische Undulationsermittlung aus dem Quasigeoid-Modell des BKG.</span></p></li><li><p><span class="selected">Export der Ergebnisse als PDF-Protokoll und als kompatible CSV-Datei.</span></p></li></ul><blockquote><p><strong><span class="selected">Hier geht es zum Online-Tool:</span></strong><span class="selected">
</span><a href="https://nils-sch.github.io/projektmassstab-webtool/" title="null"><strong><span class="selected">https://nils-sch.github.io/projektmassstab-webtool/</span></strong></a></p></blockquote><h3><span class="selected">Hinweise zur Genauigkeit und Datenbasis</span></h3><p><span class="selected">Um schnelle Ladezeiten zu gewährleisten und die Datenmenge für die Firebase-Datenbank zu optimieren, wurden die zugrundeliegenden Modelle des BKG (DGM1000 und Quasigeoid) ausgedünnt.</span></p><ul><li><p><strong><span class="selected">Maximale Genauigkeit:</span></strong><span class="selected"> Das beste Ergebnis erzielen Sie, wenn Sie die exakte </span><strong><span class="selected">Höhe</span></strong><span class="selected"> und die </span><strong><span class="selected">Undulation</span></strong><span class="selected"> für Ihren Skalierungspunkt kennen und diese Werte im Online-Tool manuell eingeben (deaktivieren Sie dafür die jeweilige Checkbox "Automatisch berechnen").</span></p></li><li><p><strong><span class="selected">Krümmungsradius:</span></strong><span class="selected"> Für den Krümmungsradius der Gauß'schen Schmiegungskugel können Sie entweder den voreingestellten Standardwert verwenden oder eine präzisere dynamische Berechnung für das Ellipsoid auswählen.</span></p></li><li><p><strong><span class="selected">Praxistauglichkeit:</span></strong><span class="selected"> Für die allermeisten Projekte liefern die automatisch berechneten Werte eine absolut ausreichende Genauigkeit.</span></p></li><li><p><strong><span class="selected">Besondere Projekte:</span></strong><span class="selected"> Bei Projekten im stark bewegten Gelände (z.B. in den Mittelgebirgen oder den Alpen) sollte die zugrunde liegende Bezugshöhe für die Berechnungen zur Sicherheit mit allen Projektbeteiligten abgestimmt werden.</span></p></li></ul><h2><span class="selected">2. Das BricsCAD Lisp-Tool</span></h2><p><span class="selected">Dieses Lisp-Programm integriert die berechneten Faktoren direkt in Ihren BricsCAD-Workflow.</span></p><h3><span class="selected">Wichtige Vorbereitung</span></h3><p><span class="selected">Bevor Sie das Tool verwenden, beachten Sie bitte unbedingt die folgenden zwei Punkte:</span></p><blockquote><p><strong><span class="selected">Speicherort der Zeichnung</span></strong><span class="selected">
Das Tool erstellt eine Log-Datei im selben Verzeichnis wie Ihre DWG-Datei. Speichern Sie Ihre Zeichnung daher </span><strong><span class="selected">vor</span></strong><span class="selected"> der ersten Ausführung an dem Ort, an dem die weitere Bearbeitung stattfinden soll.</span></p></blockquote><blockquote><p><strong><span class="selected">Status der Layer</span></strong><span class="selected">
Alle Layer, die Objekte enthalten, die skaliert werden sollen, müssen </span><strong><span class="selected">eingeschaltet, aufgetaut und entsperrt</span></strong><span class="selected"> sein.</span></p></blockquote><h3><span class="selected">Download und Installation</span></h3><p><span class="selected">Laden Sie die Lisp-Datei über den folgenden Link herunter:</span></p><p><a href="https://drive.google.com/file/d/1DTa50rkWBC7vLWPUVccd8_4n1T9HRx3Y/view?usp=sharing" title="null"><strong><span class="selected">GRADGON_MASSTABSTOOL.LSP herunterladen</span></strong></a></p><p><strong><span class="selected">Installation in BricsCAD:</span></strong></p><ol><li><p><span class="selected">Öffnen Sie BricsCAD.</span></p></li><li><p><span class="selected">Geben Sie den Befehl </span><code><span class="selected">APPLOAD</span></code><span class="selected"> in die Befehlszeile ein.</span></p></li><li><p><span class="selected">Wählen Sie die heruntergeladene </span><code><span class="selected">.lsp</span></code><span class="selected">-Datei aus und klicken Sie auf </span><strong><span class="selected">Laden</span></strong><span class="selected">.</span></p></li><li><p><strong><span class="selected">Für die dauerhafte Nutzung:</span></strong><span class="selected"> Fügen Sie die Datei über den Button "Inhalt..." oder "Startup Suite" zum Autostart-Satz hinzu.</span></p></li></ol><h3><span class="selected">Befehlsübersicht</span></h3>
Befehl | Beschreibung
-- | --
GRADGON_SKALIEREN | Hauptbefehl: Führt durch den Prozess des CSV-Ladens und der Skalierung von Objekten.
GRADGON_ZURUECKSETZEN | Macht eine zuvor angewendete Skalierung vollständig rückgängig.
GRADGON_INFO | Fragt die Koordinaten eines Punktes ab und öffnet automatisch das Online-Berechnungs-Tool.

<h2><span class="selected">3. Schritt-für-Schritt-Anleitung (Kombinierter Workflow)</span></h2><ol><li><p><strong><span class="selected">Referenzpunkt ermitteln (in BricsCAD):</span></strong></p><ul><li><p><span class="selected">Geben Sie den Befehl </span><code><span class="selected">GRADGON_INFO</span></code><span class="selected"> ein und klicken Sie auf einen zentralen Punkt in Ihrem Projektgebiet.</span></p></li><li><p><span class="selected">Die Koordinaten werden angezeigt und das </span><strong><span class="selected">Online-Tool</span></strong><span class="selected"> öffnet sich automatisch in Ihrem Browser.</span></p></li></ul></li><li><p><strong><span class="selected">Faktoren berechnen (im Online-Tool):</span></strong></p><ul><li><p><span class="selected">Die Felder für Rechts- und Hochwert sollten bereits ausgefüllt sein. Ergänzen Sie die Projektinformationen.</span></p></li><li><p><span class="selected">Klicken Sie auf </span><strong><span class="selected">Berechnen</span></strong><span class="selected">.</span></p></li><li><p><span class="selected">Klicken Sie anschließend auf </span><strong><span class="selected">CSV-Export</span></strong><span class="selected">, um die </span><code><span class="selected">utm1.csv</span></code><span class="selected">-Datei herunterzuladen. Speichern Sie diese im selben Ordner wie Ihre DWG-Datei.</span></p></li></ul></li><li><p><strong><span class="selected">Skalierung durchführen (in BricsCAD):</span></strong></p><ul><li><p><span class="selected">Führen Sie den Hauptbefehl </span><code><span class="selected">GRADGON_SKALIEREN</span></code><span class="selected"> aus.</span></p></li><li><p><span class="selected">Wählen Sie im Dialogfenster die gerade heruntergeladene </span><code><span class="selected">utm1.csv</span></code><span class="selected">-Datei aus.</span></p></li><li><p><span class="selected">Wählen Sie anschließend die Zeichnungsobjekte aus, die skaliert werden sollen.</span></p></li><li><p><em><span class="selected">Fertig! Ihre Objekte sind nun längenrichtig.</span></em></p></li></ul></li><li><p><strong><span class="selected">Skalierung zurücksetzen (optional):</span></strong></p><ul><li><p><span class="selected">Führen Sie bei Bedarf den Befehl </span><code><span class="selected">GRADGON_ZURUECKSETZEN</span></code><span class="selected"> aus und wählen Sie die Objekte aus, um die Skalierung rückgängig zu machen.</span></p></li></ul></li></ol><h2><span class="selected">4. Technische und rechtliche Hinweise</span></h2><h3><span class="selected">Kompatibilität</span></h3><blockquote><p><span class="selected">Das Lisp-Tool wurde ausschließlich für und mit </span><strong><span class="selected">BricsCAD V23</span></strong><span class="selected"> entwickelt und getestet. Eine fehlerfreie Funktion in anderen CAD-Programmen, insbesondere älteren BricsCAD-Versionen oder AutoCAD, kann nicht garantiert werden.</span></p></blockquote><h3><span class="selected">Haftungsausschluss</span></h3><blockquote><p><span class="selected">Die Ergebnisse des Online-Tools und der Lisp-Routine dienen ausschließlich Informationszwecken. Trotz größter Sorgfalt bei der Erstellung wird keine Gewähr für die Richtigkeit und Vollständigkeit der Ergebnisse übernommen.</span></p></blockquote><h2><span class="selected">5. Kontakt und Credits</span></h2><ul><li><p><strong><span class="selected">Copyright:</span></strong><span class="selected"> © Nils Schneekloth</span></p></li><li><p><strong><span class="selected">Kontakt:</span></strong><span class="selected"> </span><a href="mailto:n.schneekloth@gmail.com" title="null"><span class="selected">n.schneekloth@gmail.com</span></a></p></li><li><p><strong><span class="selected">Credits:</span></strong><span class="selected"> Erstellt mit Unterstützung von Google Gemini.</span></p></li></ul><!--EndFragment-->
</body>
</html>Projektmaßstabs-Tool für ETRS/UTM in BricsCAD
Projekt-Übersicht
Dieses Projekt bietet eine Komplettlösung zur Korrektur von Längenverzerrungen, die bei der Arbeit mit georeferenzierten Daten im ETRS89/UTM-Koordinatensystem systembedingt auftreten. Das Ergebnis sind längenrichtige CAD-Pläne, bei denen die Maße in der Zeichnung den tatsächlichen Maßen in der Natur entsprechen.

Die Lösung besteht aus zwei aufeinander abgestimmten Werkzeugen:

Online-Berechnungs-Tool: Eine Webanwendung zur präzisen Ermittlung des lokalen Projektionsmaßstabs und aller notwendigen Parameter.

BricsCAD Lisp-Tool: Ein Lisp-Programm zur direkten Anwendung dieser Parameter auf die Objekte in Ihrer DWG-Zeichnung.

Zusammenspiel der Werkzeuge
Der Arbeitsablauf ist so konzipiert, dass beide Werkzeuge nahtlos ineinandergreifen:

Berechnen: Sie nutzen zuerst das Online-Tool, um die spezifischen Skalierungsfaktoren für Ihr Projektgebiet zu ermitteln.

Anwenden: Anschließend verwenden Sie das Lisp-Tool in BricsCAD, um diese Faktoren auf Ihre Zeichnung anzuwenden. Das Lisp-Tool GRADGON_INFO startet sogar direkt das Online-Tool im Browser, um den Prozess zu vereinfachen.

1. Das Online-Berechnungs-Tool
Diese interaktive Webanwendung dient zur Berechnung der notwendigen Skalierungsparameter. Sie können die berechneten Werte direkt in eine CSV-Datei exportieren, die vom Lisp-Tool eingelesen wird.

Funktionen:

Berechnung des Projektmaßstabs, der Streckenverzerrung und der Maßstabsanpassung für CAD.

Automatische Höhenermittlung aus dem DGM1000 des BKG.

Automatische Undulationsermittlung aus dem Quasigeoid-Modell des BKG.

Export der Ergebnisse als PDF-Protokoll und als kompatible CSV-Datei.

Hier geht es zum Online-Tool:
https://nils-sch.github.io/projektmassstab-webtool/

Hinweise zur Genauigkeit und Datenbasis
Um schnelle Ladezeiten zu gewährleisten und die Datenmenge für die Firebase-Datenbank zu optimieren, wurden die zugrundeliegenden Modelle des BKG (DGM1000 und Quasigeoid) ausgedünnt.

Maximale Genauigkeit: Das beste Ergebnis erzielen Sie, wenn Sie die exakte Höhe und die Undulation für Ihren Skalierungspunkt kennen und diese Werte im Online-Tool manuell eingeben (deaktivieren Sie dafür die jeweilige Checkbox "Automatisch berechnen").

Krümmungsradius: Für den Krümmungsradius der Gauß'schen Schmiegungskugel können Sie entweder den voreingestellten Standardwert verwenden oder eine präzisere dynamische Berechnung für das Ellipsoid auswählen.

Praxistauglichkeit: Für die allermeisten Projekte liefern die automatisch berechneten Werte eine absolut ausreichende Genauigkeit.

Besondere Projekte: Bei Projekten im stark bewegten Gelände (z.B. in den Mittelgebirgen oder den Alpen) sollte die zugrunde liegende Bezugshöhe für die Berechnungen zur Sicherheit mit allen Projektbeteiligten abgestimmt werden.

2. Das BricsCAD Lisp-Tool
Dieses Lisp-Programm integriert die berechneten Faktoren direkt in Ihren BricsCAD-Workflow.

Wichtige Vorbereitung
Bevor Sie das Tool verwenden, beachten Sie bitte unbedingt die folgenden zwei Punkte:

Speicherort der Zeichnung
Das Tool erstellt eine Log-Datei im selben Verzeichnis wie Ihre DWG-Datei. Speichern Sie Ihre Zeichnung daher vor der ersten Ausführung an dem Ort, an dem die weitere Bearbeitung stattfinden soll.

Status der Layer
Alle Layer, die Objekte enthalten, die skaliert werden sollen, müssen eingeschaltet, aufgetaut und entsperrt sein.

Download und Installation
Laden Sie die Lisp-Datei über den folgenden Link herunter:

[GRADGON_MASSTABSTOOL.LSP herunterladen](https://drive.google.com/file/d/1DTa50rkWBC7vLWPUVccd8_4n1T9HRx3Y/view?usp=sharing)

Installation in BricsCAD:

Öffnen Sie BricsCAD.

Geben Sie den Befehl APPLOAD in die Befehlszeile ein.

Wählen Sie die heruntergeladene .lsp-Datei aus und klicken Sie auf Laden.

Für die dauerhafte Nutzung: Fügen Sie die Datei über den Button "Inhalt..." oder "Startup Suite" zum Autostart-Satz hinzu.

Befehlsübersicht
Befehl

Beschreibung

GRADGON_SKALIEREN

Hauptbefehl: Führt durch den Prozess des CSV-Ladens und der Skalierung von Objekten.

GRADGON_ZURUECKSETZEN

Macht eine zuvor angewendete Skalierung vollständig rückgängig.

GRADGON_INFO

Fragt die Koordinaten eines Punktes ab und öffnet automatisch das Online-Berechnungs-Tool.

3. Schritt-für-Schritt-Anleitung (Kombinierter Workflow)
Referenzpunkt ermitteln (in BricsCAD):

Geben Sie den Befehl GRADGON_INFO ein und klicken Sie auf einen zentralen Punkt in Ihrem Projektgebiet.

Die Koordinaten werden angezeigt und das Online-Tool öffnet sich automatisch in Ihrem Browser.

Faktoren berechnen (im Online-Tool):

Die Felder für Rechts- und Hochwert sollten bereits ausgefüllt sein. Ergänzen Sie die Projektinformationen.

Klicken Sie auf Berechnen.

Klicken Sie anschließend auf CSV-Export, um die utm1.csv-Datei herunterzuladen. Speichern Sie diese im selben Ordner wie Ihre DWG-Datei.

Skalierung durchführen (in BricsCAD):

Führen Sie den Hauptbefehl GRADGON_SKALIEREN aus.

Wählen Sie im Dialogfenster die gerade heruntergeladene utm1.csv-Datei aus.

Wählen Sie anschließend die Zeichnungsobjekte aus, die skaliert werden sollen.

Fertig! Ihre Objekte sind nun längenrichtig.

Skalierung zurücksetzen (optional):

Führen Sie bei Bedarf den Befehl GRADGON_ZURUECKSETZEN aus und wählen Sie die Objekte aus, um die Skalierung rückgängig zu machen.

4. Technische und rechtliche Hinweise
Kompatibilität
Das Lisp-Tool wurde ausschließlich für und mit BricsCAD V23 entwickelt und getestet. Eine fehlerfreie Funktion in anderen CAD-Programmen, insbesondere älteren BricsCAD-Versionen oder AutoCAD, kann nicht garantiert werden.

Haftungsausschluss
Die Ergebnisse des Online-Tools und der Lisp-Routine dienen ausschließlich Informationszwecken. Trotz größter Sorgfalt bei der Erstellung wird keine Gewähr für die Richtigkeit und Vollständigkeit der Ergebnisse übernommen.

5. Kontakt und Credits
Copyright: © Nils Schneekloth

Kontakt: [n.schneekloth@gmail.com](mailto:n.schneekloth@gmail.com)

Credits: Erstellt mit Unterstützung von Google Gemini.`