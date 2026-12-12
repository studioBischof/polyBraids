# Master-FX Chain — Umsetzungsplan (polyBraids)

Stand: siehe fx-chain.json (Werte) und die Diskussion. Hier nur der konkrete Bauplan.

## Ziel

Master-FX-Kette am Ausgang von polyBraids, einzeln schaltbar über die Titelzeile:

```
Stimmen-Mix (l, r)
  → Amp-Volume (saturierender Eingangs-Gain, ersetzt den globalen Pan)
  → IR (Faltung, eigenes Recording)
  → Kompressor (Mid/Side)
  → Tape (subtil)
  → Master-Volume (bestehender "gain"-Parameter)
  → Output
```

## IR-Datei

`C:\Users\bjoern\Documents\OpenCode\polyMutable\IRs\7H Studio B Close 100% 96kHz.wav`
(96 kHz, sehr leise → beim Laden normieren oder Wet-Gain).

## Neue Parameter (Parameter-Tree, camelCase)

Amp:
- `ampVolume`  float 0..1, default 1.0  (ersetzt `pan` als globalen Offset; Mod-Matrix-"Pan" bleibt)

FX-Schalter (Bool):
- `irEnabled`, `compEnabled`, `tapeEnabled` (default: true)

IR:
- `irMix`  float 0..50 %, default 30 % (max. 50 % Wet)

Kompressor (Mid/Side, jeweils Threshold/Ratio/Attack/Release):
- `compThrMid` (−30..0 dB, −20), `compRatioMid` (1..10, 2), `compAttackMid` (1..100 ms, 15), `compReleaseMid` (10..1000 ms, 600)
- `compThrSide` (−30..0 dB, −16), `compRatioSide` (1..10, 3), `compAttackSide` (1..100 ms, 12), `compReleaseSide` (10..1000 ms, 400)
- `compSideHpf` (20..1000 Hz, 100)  – Sidechain-Highpass vor dem Detektor
- (optional) `compMakeupMid`, `compMakeupSide` (−12..+12 dB, 0)

Tape:
- `tapeDrive` (0..1, 0.2), `tapeSaturation` (0..1, 0.25), `tapeBias` (0..1, 0.5)

## DSP-Details

1. **Amp-Volume (Sättigung):** tanh-Soft-Clipper. `y = tanh(x * ampVolume * k)` mit
   Makeup, sodass `ampVolume = 1.0` bei moderatem Pegel ≈ unity bleibt und erst bei
   heißem Signal sanft sättigt. (Empfehlung: tanh wie Airwindows "Drive"/"Density"
   bzw. Surge `sst::waveshapers` `wst_tanh`; fürs erste reicht `std::tanh`.)

2. **IR:** `juce::dsp::Convolution` mit `loadImpulseResponse(buffer, irSampleRate,
   targetSampleRate, ...)` (resampled intern). IR beim Laden trimmen (~1 s bzw. Tail
   < −60 dB) und normieren (RMS) oder Wet-Gain. `irMix` als Dry/Wet.

3. **Kompressor M/S:** Mid=(L+R)/2, Side=(L−R)/2. Pro Pfad: Detektor (RMS/Peak +
   Attack/Release-Ballistik) mit **Sidechain-HPF** davor, **Feedback-Gain-Computer**
   (programmabhängig, weicher Knee). Rekombination L=Mid+Side, R=Mid−Side.
   (Entspricht dem in BYOD verifizierten Verhalten; `chowdsp_compressor` hat dafür
   `FeedBackCompGainComputer` + `CompressorLevelDetector` als Vorlage.)

4. **Tape:** subtile Sättigung über Drive/Saturation/Bias (Tanh + Bias-Asymmetrie).
   (Voller ChowTape-Port ist ein separater, größerer Schritt.)

## UI-Änderungen

1. Titelzeile: Size-Button (FullscreenButton, aktuell bei x=1220−324) ersetzen durch
   `[IR] [Comp] [Tape] [Edit]`. IR/Comp/Tape = Toggle (ButtonAttachment auf die Bool-
   Parameter), Edit öffnet ein Overlay (analog `GuiSettingsOverlay`) mit den Chain-
   Parametern.
2. Size-Funktionalität: Doppelklick in die Titelzeile (leerer Bereich) statt Button.
3. Horizontale Linie entfernen: `MacroSixContent::paint` (PolyWidgets.h ~1987)
   `g.drawHorizontalLine(56, ...)`.
4. Amp-Section: `pan` → `ampVolume` in `defaultAmpSection()` (UiLayout.h) **und** in
   `Documents/polyBraids/ui/amp.json`.

## Integrationspunkte

- Parameter: `PluginProcessor.cpp` `createParameterLayout()` (~Z. 230–625).
- FX-Einschleifung: `PluginProcessor.cpp` `processBlock()` — nach dem Stimmen-Mix
  (Z. ~2784, vor `gainSmooth`) die Kette einfügen; Master-Gain danach.
- `panOffset`-Nutzung (Z. 1205, 2734, 2777) entfernen → `pan`-Parameter entfällt.
- Titelzeile-Layout: `PluginEditor.cpp` `resized()` (~Z. 1829).
- Overlay: `GuiSettingsOverlay` in `PolyWidgets.h` als Vorlage.
- CMake: `juce_audio_formats` zu `MacroSix` hinzufügen (WAV-Laden).

## Aufgaben

- **Task 1 (DSP):** Parameter + Amp-Volume + IR + Kompressor + Tape + processBlock +
  CMake. Neue Datei `src/MasterFx.h/.cpp` (MasterFxChain-Klasse).
- **Task 2 (UI):** Titelzeilen-Buttons, Edit-Overlay, Linie entfernen, Doppelklick-Size,
  Amp-Section (UiLayout.h + amp.json).
