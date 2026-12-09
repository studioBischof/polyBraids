# polyBraids GUI-Redesign – Umsetzungsspezifikation

Visualisierte Version: `docs/gui_vorschlag.png` (Vorschlag v5).
Alle Koordinaten beziehen sich auf den virtuellen 1180x700-Raum des Editors
(die bestehende Scale/Offset-Transformation in `resized()` bleibt unverändert).

## Globale Regeln
- **Sektions-Frames:** 1px Rahmen um jede logische Einheit. Rahmentitel 10px
  Bold links oben (Innenvorsprung 10px), dazu eine 1px-Haarlinie von hinter
  dem Titel bis zum rechten Rahmenrand (Höhe: y+12 des Frames).
- **Konstantes Raster:** Alle Frames aller 5 Spalten laufen bis zum
  **gleichen unteren Rand y=682**. Spaltenabstand 16px, Innenrand der Frames
  einheitlich **12px** (außer wo anders notiert).
- **Innere Blöcke** einer Spalte: 16px Abstand zwischen den Frames.

## Spalten-Geometrie (x, Breite)
| Spalte | x    | Breite | Inhalt                                   |
|--------|------|--------|------------------------------------------|
| 1      | 18   | 224    | MACRO OSC, SCOPE                         |
| 2      | 258  | 224    | FILTER, FILTER MODS                      |
| 3      | 498  | 224    | FILTER ENVELOPE, AMP ENVELOPE            |
| 4      | 738  | 224    | LFO CONFIG, MOD MATRIX                   |
| 5      | 978  | 184    | VOICES, VOICE HOLD, AMP                  |

## Header (y 0–56, Trennlinie bei y=56)
Unverändert: Titel, Subtitle, MASTER, Pegel, "…". Neu gruppiert:
- **Undo/Redo als eigener Block links:** Undo (250,16,32,24), Redo (286,16,32,24)
- **Großer Abstand (~26px)** zwischen Redo und der Preset-Gruppe
- Preset-Gruppe: Rescan (344,16,58,24), Dropdown (406,16,168,24),
  < (578,16,24,24), > (606,16,24,24), Save (634,16,50,24), Save As (688,16,62,24)
- Size (764,16,44,24)
- MASTER-Label (830,10), Slider-Linie (830–1080, y=32),
  Pegel (1110,16,14,24), "…" (1136,16,26,24)

## Spalte 1
### Frame MACRO OSC (18,64,224,340)
- Modell-Dropdown (26,90,146,26) + Pfeile < (180,90,24,26), > (210,90,24,26)
- Modell-Beschreibung: 2 Zeilen, 10px Grau, y=128 / y=142
- **TIMBRE / COLOR / NOISE: einheitliche Überschriften (9px Bold) direkt
  über ihrem Regler**, gleicher Rhythmus:
  - TIMBRE y=168, Slider y=192
  - COLOR y=218, Slider y=242
  - NOISE y=268, Slider y=292
- TUNING y=318, Knobs Coarse/Fine: Zentren (78,350) / (178,350), Radius 14

### Frame SCOPE (18,420,224,262)
- Eigener Frame mit 16px Abstand zum MACRO-OSC-Frame
- PRE/POST-Toggle oben rechts im Frame (150,432,34 je Seite)

## Spalte 2
### Frame FILTER (258,64,224,268) – Innenrand 12px
- Dropdown "LP Vintage Ladder" (270,86,200,26)
- Poly/Paraphonic-Toggle (270,122), je 98px breit
- CUTOFF: Label y=158, Slider y=180
- RESONANCE: Label y=200, Slider y=222
- DRIVE: Label y=242, Slider y=264
- COMPENSATION: Label y=284, Dropdown (270,298,200,24)

### Frame FILTER MODS (258,348,224,334)
- 2x2 Knobs (Radius 16), zentriert:
  - (322,475) KEYTRACK, (418,475) EG AMOUNT
  - (322,585) LFO AMOUNT, (418,585) VELOCITY AMOUNT

## Spalte 3
### Frame FILTER ENVELOPE (498,64,224,300)
- 4 vertikale Slider, **x = 520 / 576 / 632 / 688** (R-Slider mind.
  ~25px von der rechten Rahmenkante entfernt!), y=98…330, Labels A D S R y=336

### Frame AMP ENVELOPE (498,380,224,302)
- Gleiche x-Positionen, y=414…606, Labels y=612
- ENV-MODE-Label (506,632), Dropdown (506,646,208,24)

## Spalte 4
### Frame LFO CONFIG (738,64,224,320)
- Shape-Dropdown (746,92,208,26)
- Mono LFO (746,130,102,26) / Synced (850,130,104,26)
- Knobs (Radius 16): (802,238) LFO RATE, (906,238) LFO DELAY,
  (802,336) LFO FADE IN, (906,336) LFO FADE OUT

### Frame MOD MATRIX (738,400,224,282)
- **Spaltenköpfe 8px Grau direkt über der ersten Zeile (y-14):**
  SOURCE @x=746, DEST @x=818, AMOUNT @x=910
- 4 Zeilen mit **Zeilenabstand 64px** (h=24), Start y=446:
  - Source-Dropdown (746,y,68,24), Dest-Dropdown (818,y,68,24),
    Amount-Knob Zentrum (924,y+12), Radius 11
- **Amount-Wert unter dem Knob** (Zentrum, y+26, 8px Grau) – erscheint
  bei Bedienung (Drag/Shift/Rechtsklick), wie die anderen Werte

## Spalte 5
### Frame VOICES (978,64,184,264)
- Knobs (Radius 16): (1028,138) VOICES, (1114,138) PAN SPREAD
- STEAL MODE Label (986,196), Toggle (998,210) je 68px: Current | Retrigger
- VOICE PHASE Label (986,254), Toggle (998,268) je 68px: Retrigger | Free

### Frame VOICE HOLD (978,344,184,84)
- Latch (998,376,70,32), Kill (1076,376,70,32)

### Frame AMP (978,444,184,238)
- Knobs (Radius 16): (1028,540) VEL > AMP, (1114,540) LFO > AMP
- Rest des Frames bleibt bewusst leer (negativer Raum)

## Toggle-Design (dezente Umschalter)
Betrifft: Poly/Paraphonic, Current/Retrigger, Retrigger/Free, PRE/POST
(am Scope). Open: Mono LFO/Synced (siehe offene Punkte).
- **Keine Füllung** mehr (aktuell schwarzer Aktivauswahl-Block → entfernen)
- 1px hellgrauer Rahmen, 1px Trennlinie in der Mitte
- **Aktiv: fette Schrift + 2px-Unterstrich** (über Textbreite, y+19)
- Inaktiv: graue Schrift, normal
- Text vertikal mittig in den 24px, Links-/Rechtsjustify je Hälfte

## Nicht ändern
- Farbpalette / Theme-System (Dark, Atari, Inverse)
- Master-Regler + Pegel + "…" in der Kopfzeile
- Verhaltensebene: Zahlenwerte (Always/Dragging/Shift/Rechtsklick),
  Settings-Overlay, Preset-Logik
- Spalten-Bedeutung / Signalfluss (OSC → Filter → Envs → LFO → Voices)

## Hinweis zur Implementierung
Die bestehenden `removeFromTop`-Berechnungen in `resized()` sind durch diese
fixen Rahmen-Geometrien zu ersetzen (bzw. so umzulegen, dass die Frames
genau die aufgeführten Rechtecke ergeben). Die Rahmen werden in
`paint()`/einem eigenen `SectionFrame`-Widget der `shared`-Library
gezeichnet, damit polyPlaits das identische Raster verwenden kann.

Backup des aktuellen Stands: `src/PluginEditor.cpp.bak` (beide Projekte).
