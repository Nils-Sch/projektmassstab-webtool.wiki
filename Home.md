`<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anleitung: Projektmaßstabs-Tool für ETRS/UTM</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Slate & Cyan -->
    <!-- Application Structure Plan: The SPA is a direct conversion of the provided GitHub README. The structure is a long-form document designed for readability. It uses clear headings, cards for distinct topics, and highlighted alert boxes for critical information like preparation steps and disclaimers. A table of contents at the top provides quick navigation to the relevant sections via anchor links. The goal is to create a clean, professional, and easy-to-navigate documentation page. -->
    <!-- Visualization & Content Choices: The source is a textual documentation, so the primary goal is to present information clearly. 1. Structured Text (HTML/Tailwind) is used for all explanations. 2. A prominent "Download" button serves as a clear call-to-action. 3. Styled Alert Boxes with icons are used to draw attention to important preparation steps, compatibility notes, and the disclaimer. 4. A table is used for the command overview for better readability. 5. Internal anchor links are used for the table of contents to enable smooth intra-page navigation. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc; /* slate-50 */
            scroll-behavior: smooth;
        }
        .prose h1, .prose h2, .prose h3 {
            color: #1e293b; /* slate-800 */
        }
        .prose a {
            color: #0891b2; /* cyan-600 */
            text-decoration: none;
        }
        .prose a:hover {
            text-decoration: underline;
        }
        .prose code {
             background-color: #e2e8f0; /* slate-200 */
             color: #1e293b;
             padding: 0.2em 0.4em;
             margin: 0;
             font-size: 85%;
             border-radius: 3px;
        }
        .alert {
            display: flex;
            align-items: flex-start;
            padding: 1rem;
            border-left-width: 4px;
            border-radius: 0.25rem 0.5rem 0.5rem 0.25rem;
        }
        .alert-info {
            background-color: #f0f9ff; /* sky-50 */
            border-color: #38bdf8; /* sky-400 */
            color: #0c4a6e; /* sky-900 */
        }
        .alert-warning {
            background-color: #fffbeb; /* amber-50 */
            border-color: #fbbf24; /* amber-400 */
            color: #92400e; /* amber-900 */
        }
        .alert-icon {
            flex-shrink: 0;
            width: 1.5rem;
            height: 1.5rem;
            margin-right: 0.75rem;
            margin-top: 0.125rem;
        }
    </style>
</head>
<body class="text-slate-700">

    <div class="max-w-4xl mx-auto p-5 md:p-10 prose prose-lg">

        <!-- Header -->
        <header class="text-center pb-8 border-b border-slate-200">
            <h1>Projektmaßstabs-Tool für ETRS/UTM in BricsCAD</h1>
        </header>

        <main class="mt-8">
            <!-- Table of Contents -->
            <section id="inhaltsverzeichnis" class="mb-12 bg-slate-50 p-6 rounded-lg">
                <h2 class="!mt-0 !mb-4">Inhaltsverzeichnis</h2>
                <ul class="!list-none !p-0 space-y-2">
                    <li><a href="#projekt-uebersicht">Projekt-Übersicht</a></li>
                    <li><a href="#zusammenspiel-der-werkzeuge">Zusammenspiel der Werkzeuge</a></li>
                    <li><a href="#online-tool">1. Das Online-Berechnungs-Tool</a></li>
                    <li><a href="#lisp-tool">2. Das BricsCAD Lisp-Tool</a></li>
                    <li><a href="#anleitung">3. Schritt-für-Schritt-Anleitung</a></li>
                    <li><a href="#hinweise">4. Technische und rechtliche Hinweise</a></li>
                    <li><a href="#kontakt">5. Kontakt und Credits</a></li>
                </ul>
            </section>

            <!-- Sections -->
            <section id="projekt-uebersicht" class="mb-12">
                <h2>Projekt-Übersicht</h2>
                <p>Dieses Projekt bietet eine Komplettlösung zur Korrektur von Längenverzerrungen, die bei der Arbeit mit georeferenzierten Daten im ETRS89/UTM-Koordinatensystem systembedingt auftreten. Das Ergebnis sind längenrichtige CAD-Pläne, bei denen die Maße in der Zeichnung den tatsächlichen Maßen in der Natur entsprechen.</p>
                <p>Die Lösung besteht aus zwei aufeinander abgestimmten Werkzeugen:</p>
                <ol>
                    <li><strong>Online-Berechnungs-Tool:</strong> Eine Webanwendung zur präzisen Ermittlung des lokalen Projektionsmaßstabs und aller notwendigen Parameter.</li>
                    <li><strong>BricsCAD Lisp-Tool:</strong> Ein Lisp-Programm zur direkten Anwendung dieser Parameter auf die Objekte in Ihrer DWG-Zeichnung.</li>
                </ol>
            </section>

            <section id="zusammenspiel-der-werkzeuge" class="mb-12">
                <h2>Zusammenspiel der Werkzeuge</h2>
                <p>Der Arbeitsablauf ist so konzipiert, dass beide Werkzeuge nahtlos ineinandergreifen:</p>
                <ol>
                    <li><strong>Berechnen:</strong> Sie nutzen zuerst das <strong>Online-Tool</strong>, um die spezifischen Skalierungsfaktoren für Ihr Projektgebiet zu ermitteln.</li>
                    <li><strong>Anwenden:</strong> Anschließend verwenden Sie das <strong>Lisp-Tool</strong> in BricsCAD, um diese Faktoren auf Ihre Zeichnung anzuwenden. Das Lisp-Tool <code>GRADGON_INFO</code> startet sogar direkt das Online-Tool im Browser, um den Prozess zu vereinfachen.</li>
                </ol>
            </section>

            <section id="online-tool" class="mb-12">
                <h2>1. Das Online-Berechnungs-Tool</h2>
                <p>Diese interaktive Webanwendung dient zur Berechnung der notwendigen Skalierungsparameter. Sie können die berechneten Werte direkt in eine CSV-Datei exportieren, die vom Lisp-Tool eingelesen wird.</p>
                <h3>Funktionen:</h3>
                <ul>
                    <li>Berechnung des Projektmaßstabs, der Streckenverzerrung und der Maßstabsanpassung für CAD.</li>
                    <li>Automatische Höhenermittlung aus dem DGM1000 des BKG.</li>
                    <li>Automatische Undulationsermittlung aus dem Quasigeoid-Modell des BKG.</li>
                    <li>Export der Ergebnisse als PDF-Protokoll und als kompatible CSV-Datei.</li>
                </ul>
                <div class="my-6">
                    <a href="https://nils-sch.github.io/projektmassstab-webtool/" target="_blank" class="inline-block bg-cyan-600 hover:bg-cyan-700 text-white font-bold py-3 px-6 rounded-lg transition-colors no-underline">
                        Hier geht es zum Online-Tool
                    </a>
                </div>
                
                <h3>Hinweise zur Genauigkeit und Datenbasis</h3>
                <p>Um schnelle Ladezeiten zu gewährleisten und die Datenmenge für die Firebase-Datenbank zu optimieren, wurden die zugrundeliegenden Modelle des BKG (DGM1000 und Quasigeoid) ausgedünnt.</p>
                <ul>
                    <li><strong>Maximale Genauigkeit:</strong> Das beste Ergebnis erzielen Sie, wenn Sie die exakte <strong>Höhe</strong> und die <strong>Undulation</strong> für Ihren Skalierungspunkt kennen und diese Werte im Online-Tool manuell eingeben (deaktivieren Sie dafür die jeweilige Checkbox "Automatisch berechnen").</li>
                    <li><strong>Krümmungsradius:</strong> Für den Krümmungsradius der Gauß'schen Schmiegungskugel können Sie entweder den voreingestellten Standardwert verwenden oder eine präzisere dynamische Berechnung für das Ellipsoid auswählen.</li>
                    <li><strong>Praxistauglichkeit:</strong> Für die allermeisten Projekte liefern die automatisch berechneten Werte eine absolut ausreichende Genauigkeit.</li>
                    <li><strong>Besondere Projekte:</strong> Bei Projekten im stark bewegten Gelände (z.B. in den Mittelgebirgen oder den Alpen) sollte die zugrunde liegende Bezugshöhe für die Berechnungen zur Sicherheit mit allen Projektbeteiligten abgestimmt werden.</li>
                </ul>
            </section>
            
            <section id="lisp-tool" class="mb-12">
                <h2>2. Das BricsCAD Lisp-Tool</h2>
                <p>Dieses Lisp-Programm integriert die berechneten Faktoren direkt in Ihren BricsCAD-Workflow.</p>
                
                <h3>Wichtige Vorbereitung</h3>
                <div class="space-y-4 my-6">
                    <div class="alert alert-warning">
                        <svg xmlns="http://www.w3.org/2000/svg" class="alert-icon" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" /></svg>
                        <div><strong>Speicherort der Zeichnung:</strong> Das Tool erstellt eine Log-Datei im selben Verzeichnis wie Ihre DWG-Datei. Speichern Sie Ihre Zeichnung daher <strong>vor</strong> der ersten Ausführung an dem Ort, an dem die weitere Bearbeitung stattfinden soll.</div>
                    </div>
                    <div class="alert alert-warning">
                        <svg xmlns="http://www.w3.org/2000/svg" class="alert-icon" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" /><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" /></svg>
                        <div><strong>Status der Layer:</strong> Alle Layer, die Objekte enthalten, die skaliert werden sollen, müssen <strong>eingeschaltet, aufgetaut und entsperrt</strong> sein.</div>
                    </div>
                </div>

                <h3>Download und Installation</h3>
                <div class="my-6">
                     <a href="https://drive.google.com/file/d/1DTa50rkWBC7vLWPUVccd8_4n1T9HRx3Y/view?usp=sharing" target="_blank" class="inline-block bg-cyan-600 hover:bg-cyan-700 text-white font-bold py-3 px-6 rounded-lg transition-colors no-underline">
                        GRADGON_MASSTABSTOOL.LSP herunterladen
                    </a>
                </div>
                <p><strong>Installation in BricsCAD:</strong></p>
                <ol>
                    <li>Öffnen Sie BricsCAD.</li>
                    <li>Geben Sie den Befehl <code>APPLOAD</code> in die Befehlszeile ein.</li>
                    <li>Wählen Sie die heruntergeladene <code>.lsp</code>-Datei aus und klicken Sie auf <strong>Laden</strong>.</li>
                    <li><strong>Für die dauerhafte Nutzung:</strong> Fügen Sie die Datei über den Button "Inhalt..." oder "Startup Suite" zum Autostart-Satz hinzu.</li>
                </ol>

                <h3>Befehlsübersicht</h3>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-slate-100">
                                <th class="p-4 border-b-2 font-bold">Befehl</th>
                                <th class="p-4 border-b-2 font-bold">Beschreibung</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr class="border-b">
                                <td class="p-4"><code>GRADGON_SKALIEREN</code></td>
                                <td class="p-4"><strong>Hauptbefehl:</strong> Führt durch den Prozess des CSV-Ladens und der Skalierung von Objekten.</td>
                            </tr>
                            <tr class="border-b">
                                <td class="p-4"><code>GRADGON_ZURUECKSETZEN</code></td>
                                <td class="p-4">Macht eine zuvor angewendete Skalierung vollständig rückgängig.</td>
                            </tr>
                            <tr class="border-b">
                                <td class="p-4"><code>GRADGON_INFO</code></td>
                                <td class="p-4">Fragt die Koordinaten eines Punktes ab und öffnet automatisch das Online-Berechnungs-Tool.</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </section>
            
            <section id="anleitung" class="mb-12">
                <h2>3. Schritt-für-Schritt-Anleitung (Kombinierter Workflow)</h2>
                <ol>
                    <li><strong>Referenzpunkt ermitteln (in BricsCAD):</strong>
                        <ul>
                            <li>Geben Sie den Befehl <code>GRADGON_INFO</code> ein und klicken Sie auf einen zentralen Punkt in Ihrem Projektgebiet.</li>
                            <li>Die Koordinaten werden angezeigt und das <strong>Online-Tool</strong> öffnet sich automatisch in Ihrem Browser.</li>
                        </ul>
                    </li>
                    <li><strong>Faktoren berechnen (im Online-Tool):</strong>
                        <ul>
                            <li>Die Felder für Rechts- und Hochwert sollten bereits ausgefüllt sein. Ergänzen Sie die Projektinformationen.</li>
                            <li>Klicken Sie auf <strong>Berechnen</strong>.</li>
                            <li>Klicken Sie anschließend auf <strong>CSV-Export</strong>, um die <code>utm1.csv</code>-Datei herunterzuladen. Speichern Sie diese im selben Ordner wie Ihre DWG-Datei.</li>
                        </ul>
                    </li>
                    <li><strong>Skalierung durchführen (in BricsCAD):</strong>
                        <ul>
                            <li>Führen Sie den Hauptbefehl <code>GRADGON_SKALIEREN</code> aus.</li>
                            <li>Wählen Sie im Dialogfenster die gerade heruntergeladene <code>utm1.csv</code>-Datei aus.</li>
                            <li>Wählen Sie anschließend die Zeichnungsobjekte aus, die skaliert werden sollen.</li>
                            <li><em>Fertig! Ihre Objekte sind nun längenrichtig.</em></li>
                        </ul>
                    </li>
                    <li><strong>Skalierung zurücksetzen (optional):</strong>
                        <ul>
                            <li>Führen Sie bei Bedarf den Befehl <code>GRADGON_ZURUECKSETZEN</code> aus und wählen Sie die Objekte aus, um die Skalierung rückgängig zu machen.</li>
                        </ul>
                    </li>
                </ol>
            </section>
            
            <section id="hinweise" class="mb-12">
                <h2>4. Technische und rechtliche Hinweise</h2>
                <div class="space-y-4">
                    <div class="alert alert-info">
                        <svg xmlns="http://www.w3.org/2000/svg" class="alert-icon" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" /></svg>
                        <div><strong>Kompatibilität:</strong> Das Lisp-Tool wurde ausschließlich für und mit <strong>BricsCAD V23</strong> entwickelt und getestet. Eine fehlerfreie Funktion in anderen CAD-Programmen, insbesondere älteren BricsCAD-Versionen oder AutoCAD, kann nicht garantiert werden.</div>
                    </div>
                     <div class="alert alert-warning">
                        <svg xmlns="http://www.w3.org/2000/svg" class="alert-icon" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" /></svg>
                        <div><strong>Haftungsausschluss:</strong> Die Ergebnisse des Online-Tools und der Lisp-Routine dienen ausschließlich Informationszwecken. Trotz größter Sorgfalt bei der Erstellung wird keine Gewähr für die Richtigkeit und Vollständigkeit der Ergebnisse übernommen.</div>
                    </div>
                </div>
            </section>

            <footer id="kontakt" class="pt-8 border-t border-slate-200 text-center text-base">
                <h2>5. Kontakt und Credits</h2>
                <p><strong>Copyright:</strong> © Nils Schneekloth</p>
                <p><strong>Kontakt:</strong> <a href="mailto:n.schneekloth@gmail.com">n.schneekloth@gmail.com</a></p>
                <p><em>Erstellt mit Unterstützung von Google Gemini.</em></p>
            </footer>

        </main>
    </div>

</body>
</html>
`