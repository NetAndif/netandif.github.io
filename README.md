![C++](https://img.shields.io/badge/C%2B%2B-17%2F20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JUCE](https://img.shields.io/badge/Framework-JUCE-8CC84B?style=flat-square)
![Formats](https://img.shields.io/badge/Formats-VST3%20%7C%20AU%20%7C%20Standalone-38bdf8?style=flat-square)
![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-64748b?style=flat-square)

Willkommen auf der Projektseite der **X1 Plugin Series**. Alle Plugins werden mit C++ und dem JUCE-Framework entwickelt und stehen als kostenlose Open-Source-Releases zur Verfügung.

---

<a id="plugins"></a>
## Plugins

### Neomorph X1
![Version](https://img.shields.io/badge/Version-v1.0.0-38bdf8?style=flat-square)
![Category](https://img.shields.io/badge/Typ-Synthesizer-1e2433?style=flat-square)

![Neomorph X1 Screenshot](assets/neomorph-x1.png)

Vielseitiger Synthesizer mit aufgeräumter Tab-Oberfläche, flexibler Modulationsmatrix und integriertem Step-Sequencer.

* **Voice-Modi:** Mono, Poly und Legato
* **Modulation:** Frei zeichnenbarer Hüllkurvengenerator & Modulationsmatrix
* **Workflow:** MIDI-Learn und Factory-Preset-Verwaltung

👉 **[Download (Latest Release)](https://github.com/DEIN-USERNAME/neomorph-x1/releases/latest)** · **[Quellcode & Dokumentation](https://github.com/DEIN-USERNAME/neomorph-x1)**

---

### Cyberverb X1
![Version](https://img.shields.io/badge/Version-v1.0.0-38bdf8?style=flat-square)
![Category](https://img.shields.io/badge/Typ-Reverb%20%26%20Delay-1e2433?style=flat-square)

![Cyberverb X1 Screenshot](assets/cyberverb-x1.png)

Kombinierter Stereo-Reverb- und Delay-Effekt für dichte Atmosphären, rhythmische Echos und präzises Sounddesign.

* **Signalfluss:** Umschaltbares serielles und paralleles Routing
* **Klangformung:** Input-Gain-Regelung für gezielte Sättigung
* **Presets:** Hierarchisch sortierte XML-Factory-Presets

👉 **[Download (Latest Release)](https://github.com/DEIN-USERNAME/cyberverb-x1/releases/latest)** · **[Quellcode & Dokumentation](https://github.com/DEIN-USERNAME/cyberverb-x1)**

---

### Neostep X1
![Version](https://img.shields.io/badge/Version-v0.9.0-38bdf8?style=flat-square)
![Category](https://img.shields.io/badge/Typ-MIDI%20Sequencer-1e2433?style=flat-square)

![Neostep X1 Screenshot](assets/neostep-x1.png)

4-Spur-, 32-Step-MIDI-Sequencer mit direktem Hardware-Workflow für Rhythmus- und Melodie-Patterns.

* **Sequencing:** Eigene MIDI-Kanäle pro Spur sowie Swing- und Groove-Kontrolle
* **Automation:** Zwei CC-Automation-Lanes inklusive LFO-Modulation
* **Timing:** Integriertes Multi-Mode-Metronom

👉 **[Download (Latest Release)](https://github.com/DEIN-USERNAME/neostep-x1/releases/latest)** · **[Quellcode & Dokumentation](https://github.com/DEIN-USERNAME/neostep-x1)**

---

### monotone X1
![Version](https://img.shields.io/badge/Version-v0.9.0-38bdf8?style=flat-square)
![Category](https://img.shields.io/badge/Typ-Mono%20Bass%20Synth-1e2433?style=flat-square)

![monotone X1 Screenshot](assets/monotone-x1.png)

Monophoner Analog-Style-Bass-Synthesizer für druckvolle Bässe und klassische Lead-Sounds.

* **Bedienung:** Direkte, musikalische Parameter-Skalierung
* **Speicher:** Moderne LCD-Preset-Bank
* **Komfort:** Automatisches debounced Preset-Saving

👉 **[Download (Latest Release)](https://github.com/DEIN-USERNAME/monotone-x1/releases/latest)** · **[Quellcode & Dokumentation](https://github.com/DEIN-USERNAME/monotone-x1)**

---

<a id="installation"></a>
## Installation & Kompatibilität

| Plattform | Architektur | Standard-Plugin-Pfade |
| :--- | :--- | :--- |
| **macOS** | Universal Binary (Apple Silicon & Intel) | **VST3:** `~/Library/Audio/Plug-Ins/VST3`<br>**AU:** `~/Library/Audio/Plug-Ins/Components` |
| **Windows** | Windows 10 / 11 (64-Bit) | **VST3:** `C:\Program Files\Common Files\VST3` |
| **Linux** | Ubuntu / Debian (`x86_64`) | **VST3:** `~/.vst3` (oder direkt das Standalone-Binary starten) |

### Hinweise zur ersten Ausführung
* **macOS (Gatekeeper):** Da Open-Source-Builds häufig nicht über einen kostenpflichtigen Apple-Developer-Account notarisiert sind, kann beim ersten Öffnen eine Sicherheitsmeldung erscheinen. Über *Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen* lässt sich das Plugin freigeben.
* **DAW-Rescan:** Nach dem Kopieren der Dateien in den jeweiligen Plugin-Ordner einmal den Plugin-Scan in deiner DAW neu anstoßen.

---

## Feedback & Support

Fragen, Feature-Wünsche oder Bug-Reports kannst du direkt in den **GitHub Discussions** oder **Issues** des jeweiligen Plugin-Repositories einreichen.
