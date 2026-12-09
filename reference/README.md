# Referenz: Cardinal-Patch (Braids + Surge VCF, 6 Stimmen)

Ziel dieses Ordners: der klangliche Referenzpunkt für das Plugin.
"Fertig" heißt: unser VST3 klingt im Rahmen der Messgenauigkeit wie dieser
Patch — bei besserer Bedienung und niedrigerer CPU-Last.

## Hier ablegen

- `patch.*` — die Patch-Datei, die Cardinal beim Speichern schreibt
- `osc_c4.wav` — Braids allein, C4, 2 s
- `osc_chord.wav` — 6 Töne (C3 D3 E3 G3 A3 C4), 2 s
- `filter_steps.wav` — gleicher Ton, Surge VCF mit den Stufen unten
- `notes.txt` — Sample Rate, Filtertyp/-subtype, Cutoff/Resonanz, ADSR, Besonderheiten

Der Patch allein reicht erstmal. Daraus kann ich die Parameter auslesen und
sagen, welche WAVs wirklich gebraucht werden.

## Aufnahme-Setup

- Cardinal **standalone** (nicht durch Bitwig), 48 kHz
- Kein Master-FX, keine Normalisierung, keine Dither, 24-bit oder 32-bit float
- Braids-Kontextmenü: **Low CPU = aus**, DRFT = aus, SIGN = aus, META = aus
- Surge VCF: IN_GAIN = 0 dB, MIX = 100 %, OUT_GAIN = 0 dB

## Testsignale

1. **Oszillator:** Modell CSAW, TIMBRE 0.5, COLOR 0.5, C4, 2 s halten.
2. **Akkord:** 6 Stimmen, C3 D3 E3 G3 A3 C4, gleiche Velocity, 2 s, Pan mittig.
3. **Filter:** CSAW C4, VCF-Typ/-Subtype wie im Patch, Cutoff in Stufen
   (z. B. 100 Hz, 300 Hz, 1 kHz, 3 kHz, 8 kHz) bei Resonanz 0 / 0.5 / 0.9.
   Jeweils 1 s pro Stufe, kurze Pausen dazwischen.

## Wichtig für den Vergleich

- Rack rechnet in ±5 V, ein VST in ±1. Absolute Pegel stimmen daher nicht
  überein — verglichen werden Spektrum, Hüllkurve und Klangcharakter nach
  Pegelnormalisierung.
- Sample-exakte Nulltests sind nicht zu erwarten (Jitter, Phase, Rauschen).
- Wenn dein Patch Pan pro Stimme nutzt: einmal mit Pan mittig aufnehmen.
