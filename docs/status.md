# polyBraids — Projektstand & Übergabe

Stand: 13.12.2026 · **Version 1.0.3**. Alle Änderungen sind **gebaut und deployed** (`../VST3/polyBraids.vst3`).

## Seit 1.0.2 (Release 1.0.3)

- **Reset** unter den sechs Theme-Reglern (rechts bündig mit „While Dragging",
  links der Hinweis „Theme adjustments are saved separately from the presets."):
  entfernt die gespeicherten Style-Keys des aktuellen Themes, sodass
  `setTheme()` wieder die Palette-Defaults verwendet.
- **Flüssigere Theme-Regler**: `GuiSettingsOverlay` bündelt Slider-Schritte und
  restyled höchstens ~60×/s; der aktiv gezogene Regler wird nicht
  zurückgeschrieben. `gui-state.json` wird nur noch pro 150-ms-Timer-Tick und
  beim Editor-Schließen geschrieben (vorher pro Slider-Schritt).

## Projekt

- Pfad: `C:\Users\bjoern\Documents\OpenCode\polyMutable\polyBraids`
- JUCE-VST3-Synthesizer (Braids-Macro-Oszillator + Surge-Filter), C++20, **AGPLv3**, VS 2026.
- Build (cmake ist nicht im PATH):
  ```
  & "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe" --build build --config Release --target MacroSix_VST3
  ```
- Deploy automatisch nach `../VST3/polyBraids.vst3`.
- Alte Builds werden beim Deploy entfernt. Ist das Bundle von der DAW gelockt,
  wird es als `polyBraids.vst3.old` beiseitegelegt; nicht mehr gelockte
  Altlasten räumt der nächste Build weg. Danach bleiben nur der zuletzt
  geladene (gelockte) Stand und der neue Build übrig.

## Master-FX-Kette (`src/MasterFx.h` / `src/MasterFx.cpp`, Klasse `MasterFxChain`)

```
Stimmen-Mix → Amp (sauberer Lineargain, ampVolume 0…2, Default 1.0)
           → IR (Faltung, 565 ms, Stereo)
           → Compressor (Mid/Side, nur Feedback)
           → Tape (+ Wow/Flutter)
           → Master-Gain ("gain"-Parameter, nach der Kette in processBlock)
```

`processBlock()`-Fluss: Stimmen-Mix → `masterFx.process()` (amp→IR→comp→tape) → `gainSmooth.applyGain()` (Master) → finaler Clamp ±4.

## Parameter (exakt, in `createParameterLayout()`)

| ID | Wert |
|---|---|
| `ampVolume` | 0…2, Default **1.0** |
| `masterFxEnabled` | bool, **true** |
| `irEnabled` / `compEnabled` / `tapeEnabled` | bool, **true** |
| `irMix` | 0…50 %, **10** (Schritt 0,5, max. 50 % Wet) |
| `irPreDelay` | 0…50 ms, **15** (Pre-Delay, nur Wet-Pfad) |
| `irLowCut` | 20…1000 Hz (log), **53** Hz (2-pol. Hochpass, nur Wet-Pfad) |
| `compThrMid` | **−15.9** dB |
| `compRatioMid` | **5.1** |
| `compAttackMid` | **20.8** ms |
| `compReleaseMid` | **601** ms |
| `compThrSide` | **−20.3** dB |
| `compRatioSide` | **3.0** |
| `compAttackSide` | **15.8** ms |
| `compReleaseSide` | **805** ms |
| `compMakeupMid` | −12…+24 dB, **1.1** |
| `compMakeupSide` | −12…+24 dB, **0** |
| `tapeDrive` | **0.5** (ChowTape-Default, levelneutral) |
| `tapeSaturation` | **0.25** |
| `tapeBias` | **0.5** |
| `tapeInGain` | −20…+20 dB, **0** (Input-Gain vor der Hysterese, Center 0 dB) |
| `tapeTone` (fix) | High-Shelf 7 kHz, **+6 dB fest, nur bei IPS 15/30** (Kompensation; bei IPS Off aus, 20 ms Crossfade) |
| `tapeOutGain` | intern −5…+35 dB, **15**; Anzeige **−20…+20 dB** um 0 (Center 0 dB = intern +15 dB) |
| `tapeSpeed` | Choice **Off / 30 IPS / 15 IPS**, Default **Off** (CHOWTape-Loss-Filter) |
| `wowDepth` / `flutterDepth` | **0** / **0.30** |
| `wowRate` / `flutterRate` | 1.0 / **0.30** (Flutter 0…1, log 0.1–100 Hz) |
| `wowSync` / `flutterSync` | bool, **false** (Tempo-Sync) |
| `wowDivision` / `flutterDivision` | Choice 0…14 (Notenwerte), **9** / **10** |
| `wowVariance` / `wowDrift` | 0…1, **0** |

Anzeige der IR-Regler (`MacroSixKnob`): `irPreDelay` mit einer Nachkommastelle
+ „ ms", `irLowCut` ganzzahlig + „ Hz", `irMix` ganzzahlig + „ %".
`tapeInGain`/`tapeOutGain` zeigen dB mit einer Nachkommastelle; `tapeBias`,
`tapeSaturation`, `tapeDrive`, `wowRate` und `flutterRate` mit zwei
Nachkommastellen. Tape Output zeigt in der Mitte **0 dB** (intern +15 dB,
Anzeige ±20 dB; Marker und Doppelklick bei 0). Shift-Feinregeln ist auf den
Parameter-Interval begrenzt (mind. 10 % des Intervalls pro Pixel), damit grobe
Raster (0,5 dB) winzige Feinbewegungen nicht verschlucken.

## Kompressor (an BYOD angeglichen, Quellcode-verifiziert)

- **Mid/Side ohne /2**: `mid = L+R`, `side = L−R`, Rückkodierung `L=(mid+side)*0.5`, `R=(mid−side)*0.5` (wie BYOD-StereoSplitter `mode=1`).
- **Nur Feedback-Topologie** (Feed-Forward entfernt): `detectorInput = x*fbGain`.
- **Ballistische Hüllkurve** (Attack+Release geglättet, kein Instant-Attack), Soft-Knee 6 dB, Gain direkt.
- Sidechain-HPF fix auf **20 Hz** (nur DC-/Subsonic-Schutz des Detektors, kein Regler mehr), Makeup getrennt Mid/Side, Enable-Fade (~20 ms) gegen Klicks.
- **Referenz:** Die fruehere Planungsnotiz „Airwindows ButterComp2" (`docs/fx-chain.json`) ist ueberholt; die Umsetzung orientiert sich an BYOD/`chowdsp_compressor`. ButterComp2 ist weder eingebunden noch klangliches Vorbild – der Widener-Charakter kommt aus der M/S-Topologie.

## Tape

- Hysterese (`TapeHysteresis`, ChowTape) läuft **2×-oversampled** (`juce::dsp::Oversampling<double>`, `filterHalfBandPolyphaseIIR`); Hysterese-State auf `sampleRate * 2` vorbereitet → kein Aliasing mehr, weniger „matschig".
- **Loss-Filter (Tape-Speed, neu)**: CHOWTape-Loss-Modell (linearphasiger FIR aus Spacing-/Thickness-/Gap-Loss + Head-Bump-Peak), 3 Modi **Off / 30 IPS / 15 IPS** (Default **Off**). Feste Konstanten: Spacing 2 µm, Thickness 10 µm, Gap 5 µm. 30 IPS heller, 15 IPS dunkler; Off = echter Bypass ohne Latenz. Jeder Moduswechsel wird ~1024 Samples überblendet (kein Knacksen).
- **Input Gain vor der Hysterese** (`tapeInGain`, −20…+20 dB, Default 0, Center 0 dB): Pegel in den Drive regelbar, unabhängig von `tapeDrive` (ChowTapes „Input Gain"). Wird vor dem ±8-Feld-Clip angewendet, Makeup unverändert.
- Danach **DC-Blocker (35 Hz)**, nur bei aktiver Saturation (bei Saturation 0 per 10-ms-Crossfade `tapeDcBlockSmooth` aus), und der **High-Shelf „Tone"** (7 kHz, +6 dB) als IPS-Verlustkompensation: bei **IPS 15/30** aktiv, bei **IPS Off** per 20-ms-Crossfade (`tapeToneSmooth`) aus.
- **Output Gain am Ende der Tape-Stufe** (`tapeOutGain`, intern −5…+35 dB, Default 15, Anzeige ±20 dB um 0, ChowTapes „Output Gain"): wird nach dem Tone-Shelf bei nativer Rate angewendet (pro Block aus dem Parameter gelesen, in der Sample-Schleife multipliziert). Der Input Gain (`tapeInGain`) bleibt davor unverändert.
- **Saturation 0 = Hysterese-Bypass** (12.12.2026): `tapeSatWetSmooth` blendet
  das Hysterese-Modell in 10 ms auf den Stage-Eingang zurück, während das Modell
  weiterläuft (warmer State). Der Dry-Pfad wird dabei mit dem Klein-signal-Gain
  des Modells (`makeup * M_s / (3a)`) skaliert, damit der Pegel beim Zudrehen
  nicht springt. Tape-EQ, Wow/Flutter und Output Gain bleiben aktiv.
- **Wow/Flutter bleibt native Rate** (modulierter Fractional-Delay, float).
- Hysteresemathematik (`cook`, `hysteresisFunc`, `process`) unverändert.
- **Enable-Crossfade** (~30 ms, `tapeEnableSmooth`): Tape-Stufe wird weich ein-/ausgeblendet (`dry + (wet−dry)·e`); `processTape()` wird immer aufgerufen, bei Bypass früh zurück. Kein Knacksen beim Ein-/Ausschalten (auch bei deutlichem Boost/Cut über `tapeOutGain`).

## IR (`loadIr()` + `processIr()`)

- Datei: `C:\Users\bjoern\Documents\OpenCode\polyMutable\IRs\7H Studio B Close 100% 96kHz.wav` (96 kHz, stereo).
- **565 ms** gekappt, **Einheits-Energie-Normalisierung (einmalig, fest)** — KEIN adaptiver Wet-Gain/AGC mehr (das war das Störgeräusch, wurde entfernt).
- **`Stereo::yes`** (echtes Stereo-Convolution, vorher fälschlich `Stereo::no` = Mono).
- Equal-Power-Crossfade (`dry·cosθ + wet·sinθ`), `irMixSmooth` fadet beim Start/Re-Entry von 0 ein (50 ms).
- **Pre-Delay + Low-Cut (neu, nur Wet-Pfad)**: vor der Crossfade-Schleife wird der gefaltete Wet-Anteil durch eine geglättete fraktionelle DelayLine (Pre-Delay 0…50 ms) und einen 2-poligen Hochpass (Low-Cut 20…1000 Hz, log) geschickt. Dry bleibt unberührt → Transienten gehen durch, Bass geht nicht in den IR.
- Faltung läuft **dauerhaft** (kein Skip) → kein Toggle-Klick; `convolution.prepare()` nur bei Spec-Änderung, sonst nur `reset()`.

## UI

- Titelzeile: Master-FX-Sektion als **umrahmter Bereich** (1 px `outline`-Rahmen, Höhe = Buttonhöhe 28 px, **x=738, Breite 207** – links bündig mit der LFO-Sektion, endet vor dem Master-Volume; kein Untertitel mehr) — `[Master-Balken] ER [Mix-Knopf] > COMP > TAPE …`. Master = vertikaler Balken (6 px, volle Höhe, analog Mod-Matrix) an `masterFxEnabled`; ER/COMP/TAPE/… = **boxlose** `MacroSixPushButton` (nur Text). ER/COMP/TAPE laufen im **calm-Modus** (`setCalmText`, 12.12.2026): regular 15 px wie „Save", aktiv nur 2 px Unterstrich, inaktiv `dimText`; `…` bleibt normal (Hover-Wash). `>` = gezeichnete Chevrons; Mix-Knopf an `irMix`; `…` öffnet das Overlay. **Master aus** = Balken grau + halbtransparenter Grau-Overlay über dem ganzen Rahmen (klick-transparent, Balken bleibt bedienbar). Master-Volume bei **x=952 (196 px)**, Meter **1140**, Settings **1174**. Undo/Redo und Preset-Gruppe sind dafür weiter nach links gerückt. **Doppelklick auf Titelzeile = Fullscreen**.
- **Init-Preset immer oben:** `refreshPresetList()` schiebt das Root-`Init` nach dem Einlesen an Position 0; das Popup-Menü fügt es vor den Ordner-Submenüs ein. Combo, Menü und Prev/Next folgen derselben Reihenfolge.
- Edit-Overlay (`src/MasterFxOverlay.h`) **neu gegliedert** (12.12.2026; Briefing
  `docs/master-fx-overlay-briefing.md`, Referenz `docs/design/master-fx-overlay-mockup-v10.png`):
  virtuelles Panel **920×590**, 9 Spalten × 92 px in 3 Gruppen (20 px Gaps).
  Reihe A Signalfluss: **eigene Karte** (0,30,604,66) um Amp-Volume ▷
  **Chain-Box im Hauptseiten-Stil** (126,40,320,32, titelloser
  `MacroSixSectionFrame`) ▷ Master-Volume + Meter. In der Box: Master-Balken
  (`ModSlotSwitch`, 6×24 an x152) + `ER › COMP › TAPE` (boxlos, calm-Text:
  regular + Unterstrich; 1.6 px Chevrons statt Dreiecken, kein ER-Mix-Knopf).
  **Master aus** → klick-transparenter Wash (`ChainDimWash`, `background`
  Alpha 0.62) über der ganzen Chain-Box, wie auf der Hauptseite.
  **Drei Sektionsrahmen** im TOS-Stil (`MacroSixSectionFrame`, 1 px outline,
  Titel 11 px accent innen 10/6 + Haarlinie, keine Füllung, klick-transparent):
  „EARLY REFLECTIONS IR" (0,114,276,174) | „COMP" (296,114,572,174) mit
  Untertiteln MID (x306) / SIDE (x602) bei y138 | „TAPE" (0,312,572,188),
  umfasst Tape- **und** WOW/FLUTTER-Reihe.
  Reihe B (in Rahmen 1+2, Knobs y160): ER (Pre Delay/Low Cut/Mix) | COMP MID
  (Thr/Ratio/Makeup) | COMP SIDE (Thr/Ratio/Makeup). Reihe C (y222): IR-Label
  (x26 = linke PRE-DELAY-Kreiskante) + Dropdown „Studio B Close" (204×26, rechts
  bündig MIX-Kreiskante, **kein Parameter**, Platzhalter für spätere IR-Liste) |
  Mid/Side Attack+Release.
  Reihe D TAPE (y336): Input/Bias/Saturation/Drive/**IPS-Toggle**/Output, im
  Tape-Bereich **ohne Gruppensprung** – alle Regler im 92-px-Raster
  (52 px zwischen den Kreisen, ≈ 67 Bildschirm-px bei 1,29× Skalierung).
  Drive sitzt bei x276, IPS-Box (364, 344, 100, 24), Output bei x460.
  IPS-Speed als **3er-Toggle** (OFF|15|30, Segmente boxlos, 1 px Trenner,
  aktiv = fett + Unterstrich; Display↔Param-Index {0,2,1}, Gesture denormalisiert).
  Reihe E (Captions y406, Knobs y434): WOW (Depth/Rate/Variance/Drift) |
  FLUTTER (Depth/Rate), ebenfalls ohne 20-px-Sprung (Drift 276, Flutter-Gruppe
  ab 368); **SYNC-Boxen 48×20 direkt über dem Rate-Knob** (Flutter-SYNC 482).
  Der COMP-Bereich behält den 20-px-MID/SIDE-Gruppenabstand.
  Rate↔Division-Swap per Sync bleibt. Close bei y514.
  Abstände: innerhalb Rahmen 8 px Caption→Knobs, Rahmen-Innenluft 24–46 px oben,
  19 px unten, zwischen Rahmen 24 px. Freie Sektions-Captions, alter Speed-Knob,
  „WOW MOD"-Caption und LEVEL-Reihe entfallen.
- **Overlay-Floor** (12.12.2026): `PolyOverlayPanel::setDarkenedFloor(true)` im
  Master-FX-Overlay, Floor aus `polytheme::overlayFloorColour()` (Atari 10 %,
  Dark/Inverse 30 % dunkler als `background`); die drei Sektionskarten sind in
  `paintPanelDecoration()` mit `background` gefüllt und treten so als Karten
  hervor. Settings-Overlay bleibt auf `background`.
- **Graue Highlight-Knobs** (`MacroSixKnob::setHighlighted`, theme-abhängige Füllung in
  `SquareLookAndFeel::drawRotarySlider`: Dark `0xff363b44`, Atari `0xffe4e4e4`,
  Inverse `0xff4a4a4a`): Amp/Master Volume, Mix, Mid/Side Makeup, Tape Input/Output,
  Wow/Flutter Depth — zusätzlich `ampVolume` der Hauptseite (AMP-Section).
- **Overlays skalieren immer uniform mit** der Hauptseite (Faktor `min(w/1220, h/676)`,
  zentriert, kein Clamping): Master-FX virtuell 920×590, Settings 520×460.
  Titel beider Overlays **15 px bold** (`text`), Sektions-Captions bleiben 11 px accent.
  Shared-Bausteine (generisch, für spätere Plaits-Integration): `PolyOverlayPanel`,
  `PolyLevelMeter` (Peak-Quelle als `std::function`; Overlay liest `peekOutputPeak()`
  nicht-konsumierend, Hauptseite weiter `consumeOutputPeak()`).
- Amp-Section: `pan` → `ampVolume` (globaler Pan-Offset entfernt; `Level/Pan` in der Mod-Matrix bleibt).
- Amp-Volume-Regler: reiner Lineargain (keine Sättigung mehr; Verzerrung übernimmt Tape).
- **Filter Type/Compensation:** Wechsel blendet den Ausgang 4 ms aus, übernimmt die neue Topologie am nächsten Block, resettet die Filter-States (auch paraphon) und blendet 4 ms wieder ein → kein lautes Knacksen beim Ladder-Kompensationswechsel.
- Resize oben-links verankert, Mindestgröße 1040×576.

## Mod-Matrix

- **11 Tape-Parameter als Ziele** (stable IDs 25–27, 29–36): `Tape/Drive`, `Tape/Sat`, `Tape/Bias`, `Tape/In`, `Tape/Out`, `Tape/Wow Depth`, `Tape/Wow Rate`, `Tape/Wow Var`, `Tape/Wow Drift`, `Tape/Flut Depth`, `Tape/Flut Rate`. `Tape/Tone` (ID 28) entfällt — der 7-kHz-Shelf ist fest (+6 dB, nur bei IPS 15/30) und kein Mod-Ziel mehr.
- Tape ist block-level → Mod-Werte werden über das „letzte Stimme"-Muster aggregiert (wie `LFO1Ramp`/`LFO2Ramp`) und per `MasterFxChain::setTapeModulation(...)` durchgereicht; in `processTape()` auf die Parameter addiert (im gültigen Bereich geclamped; `flutterRate` auf den normalisierten 0…1-Wert vor der Log-Map).
- **Ziele UND Quellen** tragen `Sektion/Name`-Namen (z. B. `Osc/Coarse`, `Ctrl/MODW`) und werden im Dropdown als **echte Unterordner** (PopupMenu mit Submenüs) angezeigt; Titel zeigt nur den Leaf-Namen. Umsetzung in `PluginEditor.cpp` via `PresetComboBox::onShowPopup` + `juce::ParameterAttachment` (kein `ComboBoxAttachment`).
- **Migrationen:** `modMatrixOrder` = **14** (Ziele 12→13, Quellen 13→14). Quellen-Migration greift für `>= 10 && < 14`; Orders 7–9 werden über den `< 10`-Block (stabile ID) gemappt. Tone-Entfernung: `modMatrixOrder` 16→17 — Order-16-States werden über stabile IDs auf die 45er-Liste gemappt (`Tape/Tone` fällt auf None zurück).
- **NICHT als Mod-Ziele:** Compressor, IR, sowie `wowSync`/`flutterSync`/`wowDivision`/`flutterDivision` (Schalter/Choices).

## Sicherheit/Robustheit

- NaN/Inf-Guards überall + finaler Clamp `±4` (FX-Kette + nach Master-Gain).
- Comp-Enable-Fade, IR-Fade-in, Convolution-prepare-once.

## Agent-Hinweis

- **Nur ein Coding-Agent gleichzeitig** — nie parallele Code-Änderungen, damit
  sich keine zwei Agenten im selben Code verheddern. Der planende Agent schreibt
  nur Doku und delegiert alle Code-Änderungen an genau einen Subagenten.
- Subagenten-Modell: **`opencode/deepseek-v4.1-flash-free`** (DeepSeek Flash,
  freies Modell). Grund: `opencode-go` ist am Wochenlimit → aktuell das freie
  Pendant nutzen. Bei Bedarf „Extra Usage" in der OpenCode Console aktivieren,
  um später auf `opencode-go/deepseek-v4.1-flash` zurückzuwechseln.
- **Vision/Bild-Input**: DeepSeek Flash (auch das freie
  `opencode/deepseek-v4.1-flash-free`) kann Bilder lesen — `read` auf PNG/JPEG
  funktioniert im Subagenten-Modus (verifiziert per Gegentest mit
  `opencode-go/deepseek-v4.1-flash`). Das Haupt-Modell `opencode-go/deepseek-v4-pro`
  (DeepSeek Pro) kann **KEINE** Bilder lesen („model does not support image
  input"). Für Bild-/Design-Aufgaben also einen vision-fähigen Subagenten
  (z. B. `opencode/deepseek-v4.1-flash-free` oder `opencode-go/qwen3.8-flash`)
  einsetzen, nicht das Pro-Hauptmodell.
- **Bild-Caching (verbindlich)**: Die Datei-Panel-/Browser-Anzeige der Desktop-App
  cached Bilder — wird eine gleichnamige PNG-Datei überschrieben und erneut
  geöffnet, sieht der Nutzer unter Umständen weiterhin den **alten Stand**
  (passiert am 12.12.2026 beim Master-FX-Mockup: altes Grid-Bild trotz
  aktualisierter Datei). Gerenderte Mockups, Screenshots und andere Bilder
  deshalb **immer unter einem neuen Dateinamen** speichern (Versions-Suffix
  wie `-v2`, `-v3`) und den neuen Pfad öffnen. Nie erwarten, dass ein
  Reload derselben Datei die Ansicht aktualisiert.
- **Rollenverteilung (Workflow)**:
  - **DeepSeek Pro** (`deepseek-v4-pro`, Haupt-Modell) = Orchestrierung,
    komplexe Coding-/Funktions-Ideen, Planung, finale Code-Verifikation.
  - **Qwen** (`qwen3.8-flash`, bei Präzisionsbedarf `qwen4-max`) = Design-/
    Bild-Planung: liest Skizzen/Visuals und erstellt präzise Briefings
    (Abstände, vorhandene Widgets) + optionaler visueller Check.
  - **DeepSeek Flash** (`opencode/deepseek-v4.1-flash-free`, freies Modell) =
    Umsetzung/Coding nach Briefing.
  - Design-/Briefing-Pass (Qwen) ist **kein Coding** und läuft daher vor der
    Umsetzung, ohne die „nur ein Coding-Agent"-Regel zu brechen.
- Die beiden Dauer-Agenten-Sessions (DSP `ses_d9b0003adffeiiLFRTUBAV2MKs`, UI `ses_d9af5514effeEq5qgDm7VNrEKU`) sind auf opencode-go — **nicht wiederverwenden**, neue Session mit `opencode/deepseek-v4.1-flash-free` starten.

## Offen / unbestätigt

1. **IR-Klang (Stereo + AGC-Entfernung)** ist gerade erst gebaut — der A/B-Vergleich gegen Bitwig steht noch aus.
2. **Equal-Power vs. linearer Mix**: Equal-Power gibt bei 30 % Mix ~45 % Wet; Bitwig nutzt linear (~30 %). Das **Cap auf 50 % Wet ist umgesetzt** (`irMixOrder` 2, Migration alter States erhält den Rohwert und kappt > 50); ob Equal-Power oder linear bleibt weiterhin offen. Falls „zu viel Hall", auf linear umstellen (Punkt offen).
3. **Tape-Enable-Klick** → mit dem Enable-Crossfade behoben (siehe Tape-Abschnitt); IR-Re-Entry-Fade bestand schon vorher.
