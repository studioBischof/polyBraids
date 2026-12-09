# Cardinal-Referenzpatch — Analyse

Quelle: `C:\Users\bjoern\Documents\Cardinal\patches\Braids-Referez-Patch.vcv`
Format: Zstandard → TAR → `patch.json` (VCV/Rack 2.4.1)
Kopien: `patch.vcv` (Original), `patch.json` (entpackt)

## Aufbau

Ein **Braids**, ein **Surge VCF**, zwei **Surge EGxVCA** (Filter-EG und Amp-VCA),
ein **Surge LFO** (16-Step-Ramp), zwei **Venom Mix4** (nur Scope-Zuführung),
ein **Autinn Scope40**, plus Cardinal Host-MIDI/Audio/Time.

Signalweg:

```
HostMIDI[0] Pitch  -> Braids[1] Pitch
Braids[0] Out      -> VCF[0] In L          -> Scope[0]
VCF[0] Out         -> Amp-EGxVCA[0] In L
Amp-EGxVCA[0/1]    -> HostAudio8[0/1]      (L/R)
Amp-EGxVCA[2] Env  -> Mix4 B[1]            -> Scope[3]
Filter-EGxVCA[2]   -> VCF[4] Mod 2         -> Mix4 A[1] -> Scope[2]
HostMIDI[1] Gate   -> beide EGxVCA[2] Gate, LFO[0]/[1]
HostMIDI[2] Vel    -> VCF[2] Mod 0, Mix4 A/B[0], EGxVCA[4]
HostMIDI[0] Pitch  -> VCF[3] Mod 1
LFO[0]             -> VCF[5] Mod 3          -> Scope[1]
HostTime[3]        -> LFO[2] Clock
Mix4 A[0] Out      -> Braids[3] Timbre
```

## Wichtig: Eine Stimme — 6× im Bitwig Instrument Selector

- **1 Braids-Instanz**, `HostMIDI` mit `channels: 1`, `polyMode: 0`
- Ein Audioausgang, ein VCF, eine Amp-VCA
- In Bitwig läuft dieser Patch **6×** in einem Instrument Selector
  (Round-Robin bzw. Free Voice). Jede Instanz ist eine Stimme, jede Note
  geht an eine andere Instanz. Der 6-Stimmen-Sound ist also **6× dieselbe
  mono Stimme**, nicht ein polyphoner Patch.
- Der LFO ist eine **16-Step-Rampe** (Steps 0 … 1), die den Filter langsam
  auf- und zufährt — offensichtlich zum Anhören/Auswählen der Braids-Modelle.
- Der zweite EGxVCA ist nur der **Filter-Envelope**, kein Audio-VCA.
- Der Scope zeigt vier Spuren: Braids-Waveform, LFO, Filter-EG+Velocity,
  Amp-EG+Velocity. Genau das ist der „Oscillator zur Anzeige der OSC-Kurve".

Für das Plugin heißt das: **eine Stimme exakt nachbauen**, dann 6 Instanzen
davon intern. Wichtig ist dabei Voice-Sleeping (unbenutzte Stimmen kosten
keine CPU) und eine Stimmenverwaltung wie der Selector (Round-Robin /
Free Voice / Voice-Stealing).

## Braids

| Parameter | Wert | Bedeutung |
|---|---|---|
| SHAPE | 0.036 → Modell 2 | `//-_` Sawtooth with dephasing |
| FINE | 0.0 | 0 |
| COARSE | -1.0 | -1 Oktave |
| FM | 0.0 | 0 |
| TIMBRE | 0.0 | 0 |
| MODULATION | -1.0 | Timbre-CV-Attenuverter (invertiert) |
| COLOR | 1.0 | voll |
| settings | shape=2, sonst 0 | META/DRFT/SIGN aus |
| lowCpu | false | 96-kHz-Resampling aktiv |

Die Route `Mix4 A -> Braids TIMBRE` ist **wirkungslos**: TIMBRE=0 und
MODULATION=-1, das positive CV wird also negativ und auf 0 geklemmt.

## Surge VCF

| Parameter | Wert |
|---|---|
| Typ | 10 = `fut_vintageladder` → **LP Vintage Ladder** |
| Subtype | 1 = `st_vintage_type1_compensated` → **Type 1 Compensated** |
| Cutoff | -1.16 → MIDI 46.08 → **~117 Hz** |
| Resonanz | 0.0 |
| In-Gain | 1.3 |
| Mix | 1.0 (100 %) |
| Out-Gain | 1.0 |

> **Update — erster Filter im Plugin:** **LP K35, Moderate Saturation**
> (`fut_k35_lp` = 13, `st_k35_moderate` = 2). Der Referenzpatch nutzt noch
> Vintage Ladder (10/1). Für den A/B-Test bitte im Patch auf K35/2 umstellen
> oder eine zweite Referenz rendern.
>
> K35 ist nichtlinear (Saturation). Beim Vergleich Pegel normalisieren und
> darauf achten, dass der Drive nicht schon im Eingangsgain steckt.

Modulationstiefen (Oct/V):

| Ziel | Mod 0 | Mod 1 | Mod 2 | Mod 3 |
|---|---|---|---|---|
| Frequency | 0.44 (Vel) | 0.01 (Pitch) | 0.505 (Filter-EG) | 0.994 (LFO) |
| Resonance | 0 | 0 | 0 | 0 |
| In-Gain | 0 | 0 | 0 | -0.034 (LFO) |
| Mix | 0 | 0 | 0 | 0 |
| Out-Gain | 0 | 0 | 0 | 0 |

## K35-Referenz (`Braids-K35-Ref.vcv`)

Gespeichert am 07.12.2026; Kopie als `patch-k35.vcv/.json`.

| Parameter | Wert |
|---|---|
| Braids-Modell | 0 = **CSAW** |
| TIMBRE | 0.005 |
| MODULATION | 0.95 (Timbre-CV aktiv) |
| COLOR | 0.0 |
| COARSE | -1.0 |
| DRFT/SIGN/META | aus |
| Low CPU | aus |
| Filter | **13 = K35 LP**, **2 = Moderate Saturation** |
| Cutoff | -1.9 → MIDI 37.2 → **~70.1 Hz** |
| Resonanz | 0.425 |
| In-Gain / Mix / Out-Gain | 1.0 / 1.0 / 1.0 |
| Velocity → Cutoff | 0.265 Oct/V (≈ 2.65 Oct bei 0–10 V) |
| Pitch → Cutoff | 0.01 Oct/V (≈ 1 % Keytracking) |
| Filter-EG → Cutoff | 0.505 Oct/V (≈ 5.05 Oct bei 0–10 V) |
| LFO → Cutoff | 0.0 |

Hüllkurven:

| | Attack | Decay | Sustain | Release |
|---|---|---|---|---|
| Filter-EG | 0.004 s | 0.428 s | 0.307 | 0.204 s |
| Amp-EG | 0.180 s | 0.076 s | 0.268 | 0.746 s |

Der LFO ist hier eine **Sinuswelle** (Shape 0.005, Amplitude 0.907,
Envelope A 0.92 / H 0.615 / D 0.615 / S 1.0 / R 1.0) und geht **nur auf den
Scope** (über Bogaudio Offset), nicht auf den Filter.

Zusätzlich: Mix4 (Velocity + Filter-EG, Mix 0.458) → Braids **TIMBRE**,
MODULATION 0.95. Das ist Teil des K35-Referenzsounds. Da Filter-EG bei uns
laut Vorgabe **nur** auf Cutoff geht, übernehmen wir diese Route nicht
standardmäßig — Velocity → Timbre bleibt ein freier Matrix-Slot.

## Keytracking

- K35-Referenz: Pitch → VCF Mod 1 mit 0.01 Oct/V ≈ **1 % Keytracking**
  (praktisch aus).
- Älteres Experiment `Braids_Mono_Keytrack.vcv`: MindMeld ShapeMaster erzeugt
  eine eigene Keytracking-Kurve → VCF Mod 1. Das ist mehr, als wir brauchen.
- Plugin: **Keytrack-Regler 0–100 %**, Center C4 (MIDI 60):
  `cutoff_oct += keytrack * (note - 60) / 12`.
  100 % = Filter folgt der Note 1:1. Default 0 % (bzw. 1 % wie Referenz).

## Hüllkurven (Surge EGxVCA, digital, ADSR, Standard-Kurven)

| | Attack | Decay | Sustain | Release |
|---|---|---|---|---|
| Filter-EG | 0.620 s | 0.702 s | 1.000 | 1.885 s |
| Amp-EG | 0.548 s | 0.076 s | 1.000 | 2.133 s |

Wegen Sustain = 1.0 ist der Decay praktisch unhörbar; es bleibt ein
langsamer Attack mit vollem Halten und langem Release.

## LFO (Referenz vs. Ziel)

**Im Referenzpatch:** Surge LFO, Shape = Step Sequencer (16 Steps als lineare
Rampe 0 … 1), Rate 0.42, tempo-synchron, Envelope A 0.675 / S 1.0 / R 0.69,
pro Instanz eine eigene Phase. Ausgang → VCF Mod 3 mit 0.994 Oct/V.

**Im Ziel-Plugin (abgestimmt):** keine Schrittsequenz nötig. Stattdessen
einfache Wellenformen — **Sinus, Sägezahn, Puls, Dreieck** — plus
Einschwingen (Fade-in/Ramp). Tempo-Sync optional, Phase-Reset bei Note-on.
Der LFO läuft **pro Stimme**, damit das Verhalten dem 6×-Selector entspricht.
Der Step-Sequencer kann später als Bonus nachkommen, ist aber nicht nötig.

## Konsequenzen für unser Plugin

1. Dieser Patch liefert exakte Werte für **eine Stimme** und ist die perfekte
   Kalibrierung für Braids-Modell 2. Als erster Filter bauen wir **K35 LP,
   Moderate Saturation**; der Patch selbst nutzt noch Vintage Ladder.
2. Für einen fairen A/B-Test brauchen wir eine **reduzierte Version**:
   LFO aus, Velocity-Mod aus, Filter-EG auf festen Wert, nur eine Note.
3. Für den 6-Stimmen-Vergleich brauchen wir den **Performance-Patch** (oder
   die Bestätigung, dass 6× dieselbe Stimme verwendet wird).
4. Der Scope ist ein gutes Vorbild für die GUI: Waveform + Hüllkurven anzeigen.
5. LFO kommt von Anfang an mit: **Sinus, Sägezahn, Puls, Dreieck** plus
   Fade-in, pro Stimme. Kein Step-Sequencer nötig.
6. **Einfache Modmatrix**: Modwheel, Velocity, Aftertouch, LFO auf Timbre,
   Color, Cutoff, Resonanz, Pan, Pitch, Amp.
   Die beiden Hüllkurven sind **fest verdrahtet**: Amp-EG → Volume,
   Filter-EG → Cutoff. Sie sind keine freien Matrix-Quellen.
7. **Scope**: klanggetriggert (Zero-Crossing mit Hysterese), damit die
   Oszillatorform stabil steht. Abgriff vor dem Filter, letzte oder
   gewählte Stimme; Auto-Zeitbasis aus der Pitch.
8. **MOD entfällt für den Start.** Fokus: **Timbre + Filter**. Color bleibt
   als Braids-Parameter vorhanden, wird aber nicht extra aufgewertet.

### Einheiten im Plugin

Die Cardinal-Werte sind **Oct/V**, weil dort CV-Spannungen anliegen. Im
Plugin-UI werden die Anteile in **Prozent** angezeigt:

- 100 % = voller Cutoff-Modulationsbereich (ca. 10 Oct, 20 Hz – 20 kHz)
- Velocity → Cutoff: 0.265 Oct/V ≈ 2.65 Oct ≈ **27 %**
- Filter-EG → Cutoff: 0.505 Oct/V ≈ 5.05 Oct ≈ **50 %**
- Keytrack: 0–100 %, 100 % = 1 Oct Cutoff pro Oktave Note
- Modmatrix: −100 … +100 %

### Default-Modulation

| Route | Default |
|---|---|
| Amp-EG → Volume | fest, 100 % |
| Filter-EG → Cutoff | fest, **50 %** (≈ 5 Oct) |
| Velocity → Cutoff | **27 %** (≈ 2.65 Oct) |
| Keytrack → Cutoff | **0 %** (0–100 %, 100 % = 1 Oct/Oct) |
| Velocity → Amp | **0 %** (Route vorhanden, optional hochdrehen) |
| LFO → Cutoff | **0 %** (−100 … +100 %) |
| Modwheel / Aftertouch | freie Slots, 0 % |

Der LFO läuft trotzdem pro Stimme weiter (Phase, Fade-in), auch wenn sein
Amount 0 % ist. So ist er beim Hochdrehen sofort da.

## Offene Fragen

- Velocity → Cutoff: Default 27 % (Referenz) oder weniger (z. B. 15 %)?
- Filter-EG-Amount: Default 50 % (Referenz) oder kleiner (z. B. 30 %)?
- Keytrack: Default 0 % (Referenz) oder direkt 50 % (musikalisch)?
- Velocity → Amp: wirklich 0 % als Default, oder ein kleiner Wert?
- Modmatrix: reichen 4 Slots (Velocity, Modwheel, Aftertouch, LFO) für den
  Anfang, oder gleich 6?
- Scope: Abgriff vor dem Filter (Oszillatorform) oder umschaltbar
  vor/nach Filter?
- Soll die GUI eine Stimmenzahl 1–6 und einen Stealing-Modus bekommen
  (zum Sparen von CPU, analog zum Selector)?
