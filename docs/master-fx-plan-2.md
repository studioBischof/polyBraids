# Master-FX Runde 2 — IR Pre-Delay/Low-Cut + Tape Speed + Kompressor-Vereinfachung

Stand: 12.12.2026 · Nur **polyBraids** (polyPlaits bleibt unangetastet).

## Arbeitsregel (verbindlich)

- **Nur ein Coding-Agent gleichzeitig** — keine parallelen Code-Änderungen,
  damit sich keine zwei Agenten im selben Code verheddern.
- Subagenten-Modell: **`opencode-go/deepseek-v4.1-flash`** (OpenCode Go, DeepSeek Flash).
- Der planende Agent schreibt nur Doku; Code-Änderungen delegiert er an den
  einen Flash-Subagenten.

## Ziel

1. **IR**: ein **Pre-Delay**- und ein **Low-Cut**-Regler *vor* dem Mix-Knopf
   (beide wirken nur auf den Wet-Pfad der Faltung). Pre-Delay lässt Transienten
   des Dry-Signals durchgehen, Low-Cut hält Bass aus dem IR, damit er nicht
   „räumlich" wird.
2. **Kompressor**: **nur noch Feedback-Topologie.** Der Feed-Forward-Parameter,
   der Toggle und der gesamte Feed-Forward-Code entfallen komplett.
3. **Tape**: **Loss-Filter mit 3 Zuständen — Off / 30 ips / 15 ips**
   (CHOWTape-Loss-Filter, abschaltbar).

## Neue/geänderte Parameter (`createParameterLayout()`)

| ID | Typ | Range/Options | Default |
|---|---|---|---|
| `irPreDelay` | `AudioParameterFloat` | 0 … 50 ms, Schritt 0.5 | 0.0 |
| `irLowCut` | `AudioParameterFloat` | 20 … 1000 Hz, log-Skew (Zentrum ≈ 150 Hz) | 20.0 |
| `tapeSpeed` | `AudioParameterChoice` | `{"Off", "30 ips", "15 ips"}` | 1 („30 ips") |

- `compFeedForward` (`AudioParameterBool`) wird **entfernt**.
- `irLowCut` nutzt `NormalisableRange` mit `setSkewForCentre(150.0f)` (wie `cutoff`).
- Keine Mod-Matrix-Ziele (IR und Schalter/Choices sind laut Status bewusst
  keine Ziele). → **keine** `modMatrixOrder`-Migration nötig.

## DSP — `src/MasterFx.h` / `src/MasterFx.cpp`

### 1. IR Pre-Delay (nur Wet-Pfad)

- In `processIr()` **vor** der Dry/Wet-Crossfade-Schleife auf `wetBuffer`
  anwenden (nach der Faltung).
- Delay-Zeit aus `irPreDelay`: `delaySamples = ms * sampleRate / 1000`.
- `juce::dsp::DelayLine<float, juce::dsp::DelayLineInterpolationTypes::Linear>`
  je Kanal, `setMaximumDelayInSamples` ≈ 50 ms + Blockreserve.
- Delay-Zeit über `juce::SmoothedValue` glätten (Klick-frei).

### 2. IR Low-Cut (nur Wet-Pfad)

- Ebenfalls in `processIr()` vor der Crossfade-Schleife auf `wetBuffer`.
- 2-poliger Hochpass (`juce::dsp::IIR::Filter<float>`, 2 Kanäle), Butterworth
  (Q = 0.7071), Koeffizienten via `makeHighPass(sampleRate, cutoff, 0.7071f)`
  pro Block aus dem geglätteten Cutoff. Default 20 Hz = praktisch wirkungslos.

### 3. Tape Speed / Loss-Filter (Off / 30 ips / 15 ips)

Quelle: `AnalogTapeModel/Plugin/Source/Processors/Loss_Effects/LossFilter.{h,cpp}`
(Jatin Chowdhury, GPLv3). Portiert wird **nur** der Loss-Filter (ohne Azimuth).

- **Off** (Index 0): Loss-Filter komplett umgangen — kein FIR, kein Head-Bump,
  keine Latenz.
- **30 ips** (Index 1) / **15 ips** (Index 2): `speed` = 30.0 / 15.0.
- Feste physikalische Konstanten (eine Stelle im Code):
  - `spacing  = 2.0e-6` m, `thickness = 10.0e-6` m, `gap = 5.0e-6` m.
  - Liefern einen hörbaren Oktav-Unterschied der Höhenbedämpfung
    (15 ips dunkler, 30 ips heller). Bei Bedarf justierbar.

**Frequenzgang → symmetrischer linearphasiger FIR** (Order `N = round(64 * sampleRate/44100)`):

```
binWidth = fs / N
waveNumber = 2π · max(freq, 20) / (speed · 0.0254)          // 1 ips = 0.0254 m/s
thickTimesK = waveNumber · thickness
kGapOverTwo = waveNumber · gap / 2
H[k] = exp(-waveNumber · spacing)                            // Spacing-Loss
H[k] *= (1 - exp(-thickTimesK)) / thickTimesK                // Thickness-Loss
H[k] *= sin(kGapOverTwo) / kGapOverTwo                       // Gap-Loss
// IDFT (symmetrisch) → h[] linearphasig, Latenz N/2
```

**Head-Bump** (Peak-Filter):
```
bumpFreq = speed · 0.0254 / (gap · 500)
gain     = max(1.5 · (1000 - |bumpFreq - 100|) / 1000, 1.0)
peakFilter(sampleRate, bumpFreq, Q = 2.0, gain)              // juce::dsp::IIR
```

**Einbau-Ort**: nach der Hysterese-Stufe (native Rate), Reihenfolge:
`Hysterese (2×) → Loss-Filter → DC-Blocker (35 Hz) → Tone-Shelf → Output-Gain → Wow/Flutter`.

- FIR: `juce::dsp::FIR::Filter<float>` (2 Kanäle); Head-Bump: `juce::dsp::IIR::Filter<float>` (2 Kanäle).
- **Klick-frei** bei jedem Zustandswechsel (auch Off↔ips): Crossfade ~1024 Samples
  (bzw. ~20 ms) zwischen altem und neuem Zustand.

### 4. Kompressor: Feed-Forward entfernt

- `MasterFx.h` `Compressor`: `bool feedForward` löschen.
- `MasterFx.cpp` `processCompressor()`: die `fwd`-Zeilen löschen.
- `MasterFx.cpp` `Compressor::process()`:
  `detectorInput = feedForward ? x : x * feedbackGain` → `detectorInput = x * feedbackGain`.
- Detektor sieht immer das zuvor komprimierte Signal (Feedback).

## UI — `src/MasterFxOverlay.h`

- **IR** bekommt eine eigene Zeile mit 3 Knöpfen: `irPreDelay` („Pre Delay"),
  `irLowCut` („Low Cut"), `irMix` („Mix"). Caption „IR".
- Die bisherige kompakte Kopfzeile behält: `compSideHpf`, `ampVolume`,
  `masterVolume` (die Feed-Forward-Zelle entfällt; Layout entsprechend glätten).
- **Tape-Speed**: `MacroSixKnob` über `addKnob(state, "tapeSpeed", "Speed")` +
  `tapeSpeed->setValueLabels({"Off", "30 ips", "15 ips"})` (Muster:
  `wowDivision`/`flutterDivision`). Als 7. Knopf in der TAPE-Zeile, oder in der
  TAPE-Caption-Zeile — nach Layout, konsistent und lesbar.
- `compFeedForwardToggle` und die `OptionToggleButton`-Klasse (falls danach
  unbenutzt) entfernen.

## Abnahme

- Build: `cmake --build build --config Release --target MacroSix_VST3`.
- Kein Knacksen beim Drehen von Pre-Delay/Low-Cut und beim Umschalten
  Off↔30↔15 ips.
- 30 ips = heller, 15 ips = dunkler, Off = Loss-Filter inaktiv.
- Kompressor reagiert ausschließlich feedback-basiert (identisches
  Default-Verhalten, da vorher Default bereits Feedback war).
