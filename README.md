![C++](https://img.shields.io/badge/C%2B%2B-17%2F20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JUCE](https://img.shields.io/badge/Framework-JUCE-8CC84B?style=flat-square)
![Formats](https://img.shields.io/badge/Formats-VST3%20%7C%20AU%20%7C%20Standalone-38bdf8?style=flat-square)
![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-64748b?style=flat-square)

Welcome to the official project page of the **X1 Plugin Series**. All plugins are built with C++ and the JUCE framework and are available as free, open-source releases.

---

<a id="plugins"></a>
## Plugins<br/>

### Neomorph X1
![Version](https://img.shields.io/badge/Version-v1.0.0-38bdf8?style=flat-square)
![Category](https://img.shields.io/badge/Type-Synthesizer-1e2433?style=flat-square)

<img width="690" height="" alt="Screenshot_NeomorphX1" src="https://github.com/user-attachments/assets/5a710898-2712-4d96-863f-fb73a6566a4a" />
<br/><br/>
Versatile synthesizer featuring a clean tabbed interface, flexible modulation matrix, and built-in step sequencer.

* **Voice Modes:** Mono, Poly, and Legato
* **Modulation:** Free-form envelope generator & modulation matrix
* **Workflow:** MIDI-Learn, factory and user preset management

👉 **[Download (Latest Release)](https://github.com/NetAndif/neomorph-x1/releases/latest)** · **[Source Code & Docs](https://github.com/NetAndif/neomorph-x1)** · **[User-Manual - coming soon](https://netandif.github.io/manuals/NeomorphX1-manual.html)**

---

### Cyberverb X1
![Version](https://img.shields.io/badge/Version-v1.0.0-38bdf8?style=flat-square)
![Category](https://img.shields.io/badge/Type-Reverb%20%26%20Delay-1e2433?style=flat-square)

<img width="690" height="" alt="Screenshot_CyberverbX1" src="https://github.com/user-attachments/assets/61094423-49d5-4d3a-a8b1-9ed6aecfd9e7" />
<br/><br/>
Combined stereo reverb and delay effect designed for lush atmospheres, rhythmic echoes, and precise sound design.

* **Signal Flow:** Switchable serial and parallel routing
* **Tone Shaping:** Input gain control for subtle saturation
* **Presets:** Hierarchically organized XML factory presets

👉 **[Download (Latest Release)](https://github.com/NetAndif/cyberverb-x1/releases/latest)** · **[Source Code & Docs](https://github.com/NetAndif/cyberverb-x1)**

---

### Neostep X1
![Version](https://img.shields.io/badge/Version-v1.0.0-38bdf8?style=flat-square)
![Category](https://img.shields.io/badge/Type-MIDI%20Sequencer-1e2433?style=flat-square)

<img width="690" height="" alt="NeostepX1_Screenshot" src="https://github.com/user-attachments/assets/86c6fa34-0775-4ca8-860b-2adafb558c5e" />
<br/><br/>
4-track, 32-step MIDI sequencer with a hands-on hardware-inspired workflow for rhythmic and melodic patterns.

* **Sequencing:** Dedicated MIDI channels per track plus swing and groove controls
* **Automation:** Dual CC automation lanes with LFO modulation
* **Timing:** Built-in multi-mode metronome

👉 **[Download (Latest Release)](https://github.com/NetAndif/neostep-x1/releases/latest)** · **[Source Code & Docs](https://github.com/NetAndif/neostep-x1)**

---

### monotone X1
![Version](https://img.shields.io/badge/Version-v1.1.0-38bdf8?style=flat-square)
![Category](https://img.shields.io/badge/Type-Mono%20Bass%20Synth-1e2433?style=flat-square)

<img width="690" height="" alt="monotoneX1_Screenshot_1280" src="https://github.com/user-attachments/assets/d17da8f2-4b87-4b09-b0bf-b0d9fb818645" />
<br/><br/>
Monophonic analog-style bass synthesizer built for punchy low-end and classic lead sounds.

* **Controls:** Direct, musical parameter scaling
* **Storage:** Auto-Save, Import / Export
* **Convenience:** Modern, LCD-style preset-bank

👉 **[Download (Latest Release)](https://github.com/NetAndif/monotone-x1/releases/latest)** · **[Source Code & Docs](https://github.com/NetAndif/monotone-x1)**

---

### NeoDrum X1
![Version](https://img.shields.io/badge/Version-v1.0.0-38bdf8?style=flat-square)
![Category](https://img.shields.io/badge/Type-Drum%20Machine-1e2433?style=flat-square)

<img width="690" height="" alt="NeoDrumX1_Screenshot" src="https://github.com/user-attachments/assets/a2a4a435-8ebc-4934-8442-db811b99df80" />
<br/><br/>
DrumKit-Generator and -Player with Hardware-like design & user-friendly interface.

* **Controls:** Direct parameter control per pad / sample
* **Storage:** Auto-Save, Import / Export
* **Convenience:** LCD display with inline preset-name editor

👉 **[Download (Latest Release)](https://github.com/NetAndif/neodrum-x1/releases/latest)** · **[Source Code & Docs](https://github.com/NetAndif/neodrum-x1)**

---

<a id="installation"></a>
## Installation & Compatibility

| Platform | Architecture | Default Plugin Paths |
| :--- | :--- | :--- |
| **macOS** | Apple Silicon | **VST3:** `~/Library/Audio/Plug-Ins/VST3`<br>**AU:** `~/Library/Audio/Plug-Ins/Components` |
| **Windows** | Windows 10 / 11 (64-bit) | **VST3:** `C:\Program Files\Common Files\VST3` |
| **Linux** | Ubuntu / Debian (`x86_64`) | **VST3:** `~/.vst3` (or run the standalone binary directly) |

### First-Launch Notes
* **macOS (Gatekeeper):** Since open-source builds are typically not notarized with a paid Apple Developer account, macOS may display a security warning on first launch. You can allow the plugin via *System Settings → Privacy & Security → Open Anyway*.
* **DAW Rescan:** After copying the files to your system's plugin folder, trigger a plugin rescan inside your DAW.

---

## Feedback & Support

Feel free to submit questions, feature requests, or bug reports via **GitHub Discussions** or **Issues** in the respective plugin repository.

[![Support the X1 Series](https://img.shields.io/badge/Support%20Development-paypal.biz%2Fnetandif-38bdf8?style=flat-square&logo=paypal&logoColor=white)](https://www.paypal.biz/netandif)
