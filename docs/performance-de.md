# CPU-Analyse (24-Voice- und Unison-Betrieb)

Stand: 10.12.2026 · polyBraids 0.6.0 · gemessen auf Intel Core i7-5820K (6 Kerne / 12 Threads, ~4 GHz)

## Fragestellung

Lohnt es sich, den DSP-Code zu optimieren, damit 24 Voices im Unison-Modus
weniger CPU-Last brauchen?

**Kurze Antwort: Nein — solange keine Klangänderung akzeptiert wird.** Der
Code ist für das, was er tut, bereits effizient. Der einzige echte Engpass ist
die Vintage-Ladder-Filtermodellierung, deren Kosten dem (bereits SIMD-
optimierten) nichtlinearen Runge-Kutta-Solver inhärent sind. Große CPU-
Ersparnis ist nur über eine bewusste Klang-/Nutzungsentscheidung möglich, nicht
durch bit-exakte Code-Optimierung.

## Messmethode

- Offline-Render-Harness `MacroSixRender` mit neuem `--bench`-Modus
  (nur im Harness; das Plugin/VST3 ist davon unberührt).
- Single-Threaded, Release-Build (`/O2`), 48 kHz.
- Gemessen wird die Wall-Clock-Zeit für N Sekunden gehaltenen Akkords.
  `cpuPct` = Anteil an **einem** CPU-Kern (= `rtFactor` × 100).

Aufruf:

```
MacroSixRender.exe --bench <voices> <unison> <notes> <block> <seconds> <shape> <filterType> <noise>
```

- `shape`: Braids-Model-Index 0–46 (Namen in `src/BraidsModelInfo.h`)
- `filterType`: 0 = LP K35, 1 = LP Vintage Ladder, 2 = LP OB-Xd 12 dB,
  3 = LP OB-Xd 24 dB, 4 = HP OB-Xd 12 dB, 5 = BP OB-Xd 12 dB
- `noise`: 0.0 = aus, 0.4 = an

Basis-Szenario für die Sweeps: 24 Voices, Unison 1, 24 Noten, Block 512,
3 s Audio, Noise aus. Die Werte sind Einzelläufe; die günstigen Filter
(f0/f2/f4/f5) unterscheiden sich nur um ~1–3 % (Messrauschen). Echte
Ausreißer sind nur die Vintage Ladder (f1) und OB-Xd 24 dB (f3).

## Ergebnis

### Oszillator: alle 47 Modelle (Standard-Filter K35, 24 Voices)

| Bereich | cpuPct |
|---|---|
| günstigstes Model (TOY\*) | 9,9 % |
| teuerstes Model (HARM) | 13,6 % |

Streuung über alle 47 Modelle nur ~4 %. Die fünf teuersten Modelle:

| Model | cpuPct |
|---|---|
| HARM | 13,6 % |
| FOLD | 12,8 % |
| -_x3 | 12,7 % |
| WMAP | 12,3 % |
| WTx4 | 12,2 % |

Kein Model ist ein Ausreißer. Der Oszillator (inkl. des 2×-Oversamplings auf
96 kHz und des linearen Resamplings) ist damit **kein** lohnendes
Optimierungsziel.

### Filter: die eigentliche Kostenstelle (24 Voices, CSAW)

| Filter | cpuPct |
|---|---|
| LP K35 (Standard) | 10,4 % |
| BP OB-Xd 12 dB | 10,3 % |
| HP OB-Xd 12 dB | 10,4 % |
| LP OB-Xd 12 dB | 10,2 % |
| LP OB-Xd 24 dB | 14,1 % |
| **LP Vintage Ladder** | **37,9 %** |

Die Vintage Ladder kostet **3,5–4× so viel** wie alles andere.

### Worst-Case-Kombinationen (teuerste Modelle × alle Filter)

| Model | K35 | Vint. Ladder | OB-Xd 12 | OB-Xd 24 | HP 12 | BP 12 |
|---|---|---|---|---|---|---|
| HARM | 13,6 % | 40,6 % | 15,2 % | 16,7 % | 13,2 % | 12,9 % |
| FOLD | 13,2 % | 40,5 % | 13,0 % | 16,3 % | 12,8 % | 12,8 % |
| -_x3 | 12,7 % | **40,8 %** | 12,8 % | 16,4 % | 12,8 % | 13,2 % |

Sobald die Vintage Ladder aktiv ist, dominiert sie die Kosten; die
Modellwahl fällt dann kaum noch ins Gewicht.

### Skalierung

Die Kosten sind rein per-Sample-pro-Stimme und skalieren exakt linear
(~1,6 %/Stimme bei Vintage Ladder, ~0,45 %/Stimme bei K35):

| Voices (Vint. Ladder, Unison 1) | cpuPct |
|---|---|
| 6 | 10,2 % |
| 12 | 19,4 % |
| 18 | 28,5 % |
| 24 | 37,6 % |

Die Blockgröße (128 vs. 512 Samples) ist praktisch ohne Einfluss — die Last
ist per-Sample-gebunden.

### Realistischer Worst Case

HARM + Vintage Ladder + Noise, 24 Voices, Unison 8:
**~42 % eines Kerns.** (Für eine einzelne Instanz im Realzeit-Betrieb
unproblematisch; eng wird es erst bei mehreren Instanzen, geringer
Puffergröße oder voll ausgelastetem Kern.)

## Bewertung

Bereits vorhandene, gute Praktiken (kein Handlungsbedarf):

- Surge-Filter laufen nativ SIMD (SSE2/SSE4.1, `SIMDE_UNAVAILABLE=1`).
- Denormal-Schutz (`juce::ScopedNoDenormals`).
- ADSR-Parameter werden nur bei Änderung neu berechnet.
- Filter-Cutoff wird geglättet (`filterNoteSmooth`).
- Inaktive Stimmen werden freigegeben.

Der Engpass (Vintage Ladder) ist dem Modell inhärent: mehrere
Newton-Iterationen pro Sample zur Lösung der nichtlinearen
Ladder-Rückkopplung. Das ist bereits SIMD und bit-genau praktisch nicht
reduzierbar.

## Empfehlung

Große CPU-Ersparnis ist nur über eine **bewusste Klang-/Nutzungsentscheidung**
möglich (keine Code-Änderung):

1. **Vintage Ladder → OB-Xd 24 dB**: ähnlicher Ladder-Charakter,
   **14–17 % statt 38–41 %** (größter einzelner Hebel).
2. **Paraphonic-Filtermodus**: alle Voices durch *ein* Filter →
   Filterkosten ÷ 24.
3. **Unison 8 → 4**: halbiert die aktiven Stimmen → halbiert die CPU.

## Bit-exakt mögliche Mikro-Optimierungen (nicht umgesetzt)

Diese Änderungen sind klangneutral, bringen aber insgesamt nur ~2–4 % und
lösen das Limit nicht. Aufgelistet als Referenz, falls später relevant:

1. `FilterCoefficientMaker::MakeCoeffs` nur aufrufen, wenn sich Cutoff/
   Resonanz geändert haben (aktuell alle 16 Samples pro Stimme, auch bei
   statischem Filter).
2. Ringbuffer `kRingSize` (32768 floats ≈ 128 KB pro Stimme ≈ 3 MB bei
   24 Stimmen) verkleinern; benötigt werden nur ~2× Blockgröße + 2.
3. Die 2× `std::sqrt` für das Equal-Power-Panning pro Sample pro Stimme
   durch eine Lookup-Tabelle oder Polynom-Approximation ersetzen.
