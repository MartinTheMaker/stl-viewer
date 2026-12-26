# STL Viewer

Ein deutschsprachiger 3D-Viewer für binäre und ASCII-STL-Dateien. Die gesamte Anwendung steckt in einer HTML-Datei und funktioniert offline. Modelle bleiben auf deinem Gerät.

## Schnellstart

1. Öffne [stl_viewer.html](./stl_viewer.html) auf GitHub und lade die Datei über **Download raw file** herunter.
2. Öffne die gespeicherte Datei per Doppelklick in einem aktuellen Browser mit WebGL 2.
3. Ziehe eine STL-Datei in das Fenster oder klicke auf **Öffnen**.

Du brauchst weder einen lokalen Server noch zusätzliche Pakete.

## Bedienung

| Aktion | Steuerung |
| --- | --- |
| Drehen | Mit gedrückter linker Maustaste ziehen |
| Verschieben | Mit gedrückter rechter Maustaste ziehen |
| Zoomen | Mausrad drehen |
| Isometrische Ansicht wiederherstellen | **Zurücksetzen** anklicken |

Für eine Draufsicht ohne perspektivische Verzerrung wähle **Oben** und **Orthografisch**. Insgesamt stehen sieben feste Ansichten zur Verfügung.

In der Seitenleiste kannst du Farbe und Schattierung ändern sowie Drahtgitter, Bodengitter, Achsen und Bounding Box einblenden. Auf kleinen Bildschirmen öffnest du die Seitenleiste über **Details**.

## Messwerte

Der Viewer zeigt Dreiecksanzahl, Abmessungen, Oberfläche und Volumen an. STL speichert keine Maßeinheit. Der Viewer interpretiert die Koordinaten als Millimeter.

Bei offenen Netzen zeigt der Viewer für das Volumen **Nicht bestimmbar** an. Selbstüberschneidungen oder überlappende Körper können auch bei geschlossenen Netzen zu falschen Werten führen.

## Lizenz

Der STL Viewer steht unter der [MIT-Lizenz](./LICENSE). Die HTML-Datei enthält [Three.js](https://threejs.org/) einschließlich OrbitControls und den zugehörigen MIT-Lizenzhinweis.
