# Loft-Tür-Visualisator

Ein interaktiver **3D-Konfigurator für Loft-Türen und Glastrennwände**. Individuelle Türvarianten lassen sich direkt im Browser gestalten und aus verschiedenen Perspektiven betrachten. Änderungen an Abmessungen, Rahmenfarbe und Sprossenaufteilung werden unmittelbar in der 3D-Ansicht dargestellt.

## Live-Konfigurator

**[▶ Loft-Tür-Konfigurator starten](https://wedel88.github.io/Loft-Tur-Visualisator/)**

Die Anwendung läuft direkt im Browser. Eine Installation ist nicht erforderlich.

## Funktionen

- Dreh- und Schiebetüren als ein- oder zweiflügelige Varianten
- Glastrennwände im Loft-Stil
- Standard- und Slim-Zargen für Drehtüren
- Individuell einstellbare Breite und Höhe
- Frei wählbare Rahmenfarbe
- Anpassbare horizontale und vertikale Sprossenaufteilung
- Optionale Seitenteile links und rechts mit individuell einstellbarer Breite und Sprossenaufteilung
- Optionales Oberlicht mit einstellbarer Höhe und vertikaler Unterteilung
- Interaktive 3D-Ansicht mit direkter Aktualisierung

## Bedienung

1. Im Bedienfeld unter `elementType` den gewünschten Elementtyp auswählen: Drehtür, Schiebetür oder Trennwand.
2. Breite und Höhe des Elements einstellen.
3. Bei Türen die gewünschte Anzahl der Türflügel und bei Drehtüren die Zargenvariante auswählen.
4. Rahmenfarbe und Sprossenaufteilung anpassen.
5. Bei Bedarf Seitenteile und Oberlicht hinzufügen.

### 3D-Ansicht steuern

| Maussteuerung | Funktion |
| --- | --- |
| Linke Maustaste + Ziehen | Ansicht drehen |
| Mausrad | Vergrößern und verkleinern |
| Rechte Maustaste + Ziehen | Ansicht verschieben |

## Verwendete Technologien

| Technologie | Einsatz |
| --- | --- |
| HTML5 | Grundstruktur der Webanwendung |
| JavaScript (ES-Module) | Konfigurationslogik und dynamische Geometrie |
| [Three.js](https://threejs.org/) (0.155.0) | 3D-Visualisierung, Materialien und Beleuchtung |
| OrbitControls | Interaktive Kamerasteuerung |
| [dat.GUI](https://github.com/dataarts/dat.gui) (0.7.9) | Bedienfeld und Konfiguration |
| GitHub Pages | Bereitstellung der Webanwendung |

## Lokale Ausführung (optional)

Die gesamte Anwendung befindet sich in der Datei `index.html`. Es sind weder npm noch ein Build-Prozess erforderlich.

Repository klonen:

```bash
git clone https://github.com/wedel88/Loft-Tur-Visualisator.git
cd Loft-Tur-Visualisator
```

Mit installiertem Python 3 kann ein lokaler Webserver gestartet werden:

```bash
python -m http.server 8000
```

Anschließend [http://localhost:8000](http://localhost:8000) im Browser öffnen.

Ein aktueller WebGL-fähiger Browser und eine Internetverbindung zum Laden der externen Bibliotheken werden benötigt.

---

*Die 3D-Visualisierung dient der gestalterischen Planung und ersetzt keine verbindliche technische Fertigungszeichnung.*
