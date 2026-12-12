# Master-FX-Overlay Neugliederung — Coding-Briefing (verbindlich)

Stand: 12.12.2026 · Projekt: **polyBraids** (`C:\Users\bjoern\Documents\OpenCode\polyMutable\polyBraids`)
Verbindliche visuelle Referenz: **`docs/design/master-fx-overlay-mockup-v10.png`**
(= v9 mit aufgehobenem Tape-Gruppenabstand, inkl. Design-Vermerken;
Raster-Variante `docs/design/master-fx-overlay-grid-v10.png`, Chain-Text-Vergleich
`docs/design/master-fx-header-calm-v4.png`). Alle Bilder lesen (vision-fähig) und
die Geometrie unten dagegen prüfen. Ältere Mockup-Dateien ohne `-v10` bzw. `-v4`
(v1–v9) sind veraltet — nicht verwenden.

## Arbeitsregeln

- **Du bist der einzige Coding-Agent.** Keine parallelen Code-Änderungen.
- **Nur polyBraids** bauen und prüfen. polyPlaits wird jetzt **nicht** gebaut und
  nicht angefasst — es soll aber später in Braids integriert werden. Deshalb:
  Shared-Header (`shared/ui/PolyWidgets.h`, `shared/UiTheme.h`) nur generisch
  erweitern (keine Braids-Spezifika in Shared-Code), keine Namens-Kollisionen
  mit polyPlaits' lokalen Klassen (deshalb `PolyLevelMeter` statt `LevelMeter`).
- **Keine DSP-Änderungen**, keine neuen Parameter, keine Parameter-Entfernungen.
  Einzige Processor-Änderung: nicht-konsumierender Peak-Getter (siehe §6).
- Bestehende Bedienlogik bleibt erhalten (Attachments, Sync-Swap, Value-in-Label,
  Shift/Rechtsklick-Werte, Doppelklick-Reset, Close bei Klick außerhalb).
- Build (cmake nicht im PATH), Working Directory `polyBraids`:
  ```
  & "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe" --build build --config Release --target MacroSix_VST3
  ```
  Deploy nach `../VST3/polyBraids.vst3` passiert automatisch.

## 1. Master-FX-Overlay — Geometrie (`src/MasterFxOverlay.h`)

Virtuelle Panel-Größe **920×590** (v4: +50 px Höhe für die Sektionsrahmen),
Innenrand **24 px** → Body **872×542** bei Panel-lokal (24,24). Alle Koordinaten
unten sind **Body-lokal**; Panel-lokal = +24.

### Spaltenraster (9 Spalten, 3 Gruppen)

```
GROUP_GAP = 20
COL_PITCH = (872 - 2*20) / 9 = 92          // Integer-Division
col_x(i)  = i*92 + (i>=3 ? 20 : 0) + (i>=6 ? 20 : 0)
cx(i)     = col_x(i) + 46                  // Knob-Zentrum
```
col_x: 0, 92, 184, 296, 388, 480, 592, 684, 776.
Knob-Zelle = `(col_x(i), rowY, 92, 54)`. `MacroSixKnob` (Rotary) zentriert den
Kreis (Ø40) in der Zelle, Caption unten 14 px — unverändert nutzen.

### Zeilen (Body-lokal y, v4)

| Block | y | Höhe | Inhalt |
|---|---|---|---|
| Titel | 0 | 24 | „MASTER FX CHAIN“, 15 px bold, Farbe `text`, links |
| A Signalfluss | 36 | 54 | Kreis-Mittellinie y=56, Captions Mitte y83; Karte (0,30,604,66), Chain-Box (126,40,320,32) |
| Rahmen 1+2 | 114 | 174 | ER (x0, w276) + COMP (x296, w572) |
| B Untertitel | 138 | 14 | „MID“/„SIDE“ (nur im COMP-Rahmen), Textmitte y145 |
| B Knobs | 160 | 54 | Kreis-Mittellinie y=180, Captions Mitte y207 (in Rahmen 1+2) |
| C IR/Att/Rel | 222 | 54 | Kreis-Mittellinie y=242, Captions Mitte y269 (in Rahmen 1+2) |
| Rahmen 3 | 312 | 188 | TAPE (x0, w572) inkl. WOW/FLUTTER |
| D Knobs | 336 | 54 | Kreis-Mittellinie y=356, Captions Mitte y383 (in Rahmen 3) |
| E Captions+SYNC | 406 | 20 | „WOW“/„FLUTTER“ + SYNC-Boxen (in Rahmen 3) |
| E Knobs | 434 | 54 | Kreis-Mittellinie y=454, Captions Mitte y481 (in Rahmen 3) |
| Close | 514 | 28 | rechtsbündig |

Abstände: Titel→A 12 · A→Rahmen 1/2 **24** · innerhalb Rahmen 1/2:
Rahmen-Oberkante→Knob-Zeile B 46, B-Captions→C-Knobs **8**, C-Captions→Rahmen-
Unterkante 19 · Rahmen 1/2→Rahmen 3 **24** · innerhalb Rahmen 3: Oberkante→
TAPE-Knobs 24, TAPE-Captions→E-Zeile 23 (WOW-Caption 10 px über Knob-Reihe),
E-Zeile→E-Knobs 8, E-Captions→Rahmen-Unterkante 19 · Rahmen 3→Close 14.
(Nichts wird an die Rahmen gepresst; Rahmen-Innenluft oben 24–46 px.)

**Gruppenabstände (v10):** In der **Tape-Sektion** (Reihe D und E) gibt es
**keinen** 20-px-Gruppensprung – alle Regler stehen im 92-px-Raster (52 px
zwischen den Kreisen), inklusive Drive, Drift und der Flutter-Gruppe. Im
**Compressor** bleibt der 20-px-Abstand zwischen MID (col3–5) und SIDE (col6–8)
als gewollte Trennung der beiden Hälften erhalten.

### Sektionsrahmen (v4, TOS-Stil wie Hauptseite)

Drei `MacroSixSectionFrame` (bereits generisch in `shared/ui/PolyWidgets.h`,
**unverändert wiederverwenden**) als Kinder von `panel`, jeweils `toBack()`:

| Rahmen | Bounds (Body-lokal) | Titel |
|---|---|---|
| 1 | (0, 114, 276, 174) | „EARLY REFLECTIONS IR“ |
| 2 | (296, 114, 572, 174) | „COMP“ |
| 3 | (0, 312, 572, 188) | „TAPE“ |

- Look kommt vom Widget: 1 px `outline`, Titel 11 px bold `accent` bei Innen
  (10, 6), Haarlinie `outline` ab Titelende+8 bis rechts 10 px, kein Fill im Widget.
- `setInterceptsMouseClicks(false, false)` ist dort schon gesetzt → klickt nicht.
- COMP-Rahmen enthält zusätzlich die Untertitel „MID“ bei (306, 138, 276, 14)
  und „SIDE“ bei (602, 138, 276, 14) (11 px bold `accent`, linksbündig).
- Der IR-Rahmen endet rechts exakt auf der MIX-Kreiskante (x250 + 26 = 276);
  wird der Dropdown-Rand breiter, Rahmenbreite anpassen statt Dropdown quetschen.
- **Panel-Floor dunkler als die Sektionskarten** (Nachtrag 12.12.2026):
  `PolyOverlayPanel::setDarkenedFloor(true)` im Master-FX-Overlay; der Floor
  kommt aus `polytheme::overlayFloorColour()` (Atari 10 % dunkler, Dark/Inverse
  30 %). Die drei Sektionsflächen werden in `paintPanelDecoration()` **vor** der
  Chain-Box/den Chevrons mit `background` gefüllt (dieselben Bounds wie die
  Rahmen), damit die Karten aus dem Fenster hervortreten. Das IPS-Box-Fill
  bleibt `background`. Settings-Overlay bleibt unverändert (Floor = `background`).
- Alle Rahmen sind nicht fokussierbar/klickbar, nur Deko.

### Reihe A — Signalfluss

- **Karte um die komplette Reihe** (Nachtrag 12.12.2026, Mockup v7):
  Bounds Body-lokal **(0, 30, 604, 66)**, Füllung `background`, 1 px `outline`.
  In `paintPanelDecoration()` **vor** Chain-Box/Chevrons/Sektionsflächen zeichnen
  (Karte → Sektionsflächen → Chain-Box → Chevrons → IPS-Box). Umschließt
  Amp-Volume, Chain-Box, Master-Volume, Meter und die Captions
  (6 px über den Kreisoberkanten y36, 6 px unter den Knob-Zellen y90,
  10 px rechts vom Meter x594).
- **Chain-Box wie Hauptseite** (Nachtrag 12.12.2026): eigener
  `MacroSixSectionFrame` ohne Titel, Body-lokal **(126, 40, 320, 32)** –
  exakt zwischen den beiden Volume-Knobs, 1 px `outline`, kein Fill im Widget
  (die Reihen-Karte darunter bleibt sichtbar). Enthält Master-Balken, ER,
  Chevron, COMP, Chevron, TAPE. Der kleine ER-Mix-Regler der Hauptseite fehlt
  bewusst (der Mix sitzt größer in Rahmen 1). Keine Richtungs-Dreiecke mehr;
  stattdessen zwei 1.6 px Chevrons in `text` auf der Panel-Ebene, Zentrum
  (225.5, 56) und (337.5, 56), halbe Höhe 5 / halbe Breite 3
  (wie `FxChainArrow` in der Titelzeile), nicht klickbar.
- `ampVolume` Knob Zelle col0, **highlight** (§2), Label „Amp Volume“.
- `gain` Knob Zelle col5, **highlight**, Label „Master Volume“.
- **LevelMeter** 14×28 bei (580, 42) — shared Widget `polyui::PolyLevelMeter` (§6),
  Peak-Quelle = nicht-konsumierend.
- **Master-Balken** (`ModSlotSwitch`, `setCompactBar(true)`, an
  `masterFxEnabled` gebunden) bei (152,44,6,24), direkt am linken Rand der
  Chain-Box; zeichnet nur den vertikalen Balken.
- Chain-Toggles **boxlos** (`MacroSixPushButton` mit `setDrawsBox(false)`, wie die
  Titelzeile; die Chain-Box ist ihr einziger Rahmen), Höhe 24, y=44,
  **calm** (v4, §9: aktiv = regular + 2 px Unterstrich, inaktiv `dimText`;
  kein Fett mehr):
  ER (168,44,40,24) · COMP (247,44,70,24) · TAPE (358,44,62,24).
  Bestehende `ButtonAttachment`s auf `irEnabled`, `compEnabled`,
  `tapeEnabled` und `masterFxEnabled` behalten (Sync mit Titelzeile).
- **Master aus → Chain-Box ausgrauen** (Nachtrag 12.12.2026): klick-transparenter
  `ChainDimWash` (eigene Mini-Komponente in `MasterFxOverlay.h`) exakt über der
  Chain-Box (126,40,320,32), `background` mit Alpha 0.62 – wie
  `MasterFxDimOverlay` auf der Hauptseite. Zustand wird im 30-Hz-Timer aus
  `chainMasterSwitch` gelesen, deckt Klick, Automation und Preset-Loads ab;
  der Master-Balken bleibt durchklickbar.
- Reihenfolge links→rechts: Amp-Knob ▷ `[▮ ER › COMP › TAPE]` ▷ Master-Knob + Meter.

### Reihe B — ER / COMP MID / COMP SIDE (im Rahmen 1+2)

Caption entfällt als freie Zeile — der **Rahmentitel** (§ Sektionsrahmen) ersetzt
sie. Im COMP-Rahmen die Untertitel „MID“ (306,138,276,14) und „SIDE“
(602,138,276,14), 11 px bold `accent`, linksbündig.

Knobs y=160 (Kreis-Mitte 180), Zellen col0…col8:
`irPreDelay` „Pre Delay“ · `irLowCut` „Low Cut“ · `irMix` „Mix“ **highlight** ·
`compThrMid` „Mid Thresh“ · `compRatioMid` „Mid Ratio“ · `compMakeupMid` „Mid Makeup“ **highlight** ·
`compThrSide` „Side Thresh“ · `compRatioSide` „Side Ratio“ · `compMakeupSide` „Side Makeup“ **highlight**.

Wert-Anzeige (12.12.2026): `irPreDelay` eine Nachkommastelle + „ ms“,
`irLowCut` ganzzahlig + „ Hz“, `irMix` ganzzahlig + „ %“ — über
`MacroSixSlider::setValueSuffix` in `shared/ui/PolyWidgets.h`, gilt auch für den
kleinen Mix-Knopf der Titelzeile. Defaults: Pre-Delay **15 ms**,
Low Cut **53 Hz**, Mix **10 %**, Mid Makeup **+1.1 dB**.
`tapeOutGain` läuft intern von −5…+35 dB (Default 15), zeigt aber **−20…+20 dB
um 0** an (`setDisplayOffset(-15)`), Center/Marker/Doppelklick bei 0 dB.

### Reihe C — IR-Dropdown + Attack/Release (y=222, im Rahmen 1+2)

- Label „IR“ (`styleCaptionLabel`) bei **(26, 235, 20, 14)** — linke Textkante =
  linke Kante des PRE-DELAY-Kreises darüber (cx(0)−20 = 26), NICHT auf Rahmenkante.
  `Justification::centredLeft` (v3-Fix beibehalten).
- **ComboBox** (46, 229, 204, 26): rechtes Ende bündig mit MIX-Kreis-Rechtskante
  (cx(2)+20 = 250). Farben/Look wie `MacroSixChoice`: background `control`,
  text `text`, outline `outline`, arrow `accent`, `squareLookAndFeel()`.
  Ein Item „Studio B Close“ (ID 1), selektiert, **kein Parameter/Attachment**;
  `onChange` leerer Platzhalter für spätere IR-Auswahl. Text 13 px, nicht uppercase.
- Knobs y=222 (Kreis-Mitte 242): `compAttackMid` col3 „Mid Attack“ ·
  `compReleaseMid` col4 „Mid Release“ · `compAttackSide` col6 „Side Attack“ ·
  `compReleaseSide` col7 „Side Release“. col5/col8 bleiben leer.

### Reihe D — TAPE (im Rahmen 3, Knobs y=336)

- Rahmentitel „TAPE“ (§ Sektionsrahmen); freie Caption entfällt.
- Knobs y=336 (Kreis-Mitte 356): `tapeInGain` col0 „Input“ **highlight** ·
  `tapeBias` col1 „Bias“ · `tapeSaturation` col2 „Saturation“ ·
  `tapeDrive` **(276,336,92,54)** „Drive“ · `tapeOutGain` **(460,336,92,54)**
  „Output“ **highlight**. col6–8 leer.
  **Kein Gruppenabstand in der Tape-Sektion** (Design-Vermerk v10): Drive sitzt
  direkt im 92-px-Raster nach Saturation (276 statt col3=296), alles rechts
  davon 20 px weiter links. 92 px Pitch = 52 px zwischen den Kreisen
  (≈ 67 Bildschirm-px bei 1,29× Overlay-Skalierung) – überall gleich.
- **IPS-Speed 3er-Toggle** (ersetzt den bisherigen `tapeSpeed`-Knob!):
  - **Eine Gesamt-Box** **(364, 344, 100, 24)**: 1 px `outline`, Füllung `background`.
    (v4: vertikal auf Kreis-Mitte 356 zentriert, vorher y306.)
  - Drei Segmente **ohne eigene Boxen/Linien** (`MacroSixPushButton` mit
    `setDrawsBox(false)`), Breiten 33/34/33: OFF (364,344,33,24),
    15 (397,344,34,24), 30 (431,344,33,24).
  - **1 px Trennlinien** in `outline` bei x=397 und x=431, volle Boxhöhe (344–368).
  - Aktives Segment = fett + 2 px Unterstrich (bestehendes PushButton-Verhalten);
    genau eines aktiv (Radio-Verhalten) — IPS bleibt **nicht** calm (§9).
  - Binding an `tapeSpeed` (AudioParameterChoice: 0=Off, 1=30 IPS, 2=15 IPS) über
    `juce::ParameterAttachment`: Display-Reihenfolge OFF/15/30 ↔ Param-Index
    **{0, 2, 1}**. Klick = `setValueAsCompleteGesture((float)paramIndex)` —
    JUCE erwartet hier den **denormalisierten** Wert (Parameterindex), nicht
    normalisiert (siehe `juce_ParameterAttachments.h`); der Callback liefert
    ebenfalls den denormalisierten Index.
  - Caption „IPS SPEED“ (`styleCaptionLabel`) zentriert in der IPS-Box auf der
    Knob-Caption-Linie: **(368, 376, 92, 14)**, Justification centred.
- Alten `tapeSpeed`-Knob und dessen `setValueLabels` entfernen.

### Reihe E — WOW / FLUTTER (im Rahmen 3, Captions y406, Knobs y434)

- Captions: „WOW“ (10,406,358,20) · „FLUTTER“ (368,406,184,20), Text vertikal
  mittig, 11 px bold `accent`, linksbündig. WOW sitzt um 10 px eingerückt wie
  der TAPE-Rahmentitel, damit der Text nicht auf der Rahmenlinie klebt.
- **SYNC-Boxen** (`MacroSixPushButton`, mit Box, **nicht** calm) 48×20 direkt über
  dem Rate-Knob: wowSync (114,406,48,20) über col1 · flutterSync
  **(482,406,48,20)** über der Flutter-Rate. Bestehende Attachments auf
  `wowSync`/`flutterSync` behalten.
- Knobs y=434 (Kreis-Mitte 454): `wowDepth` col0 „Wow Depth“ **highlight** ·
  `wowRate` col1 „Wow Rate“ **und** `wowDivision` col1 (gleiche Zelle, Swap per Sync) ·
  `wowVariance` col2 „Variance“ · `wowDrift` **(276,434,92,54)** „Drift“ ·
  `flutterDepth` **(368,434,92,54)** „Flutter Depth“ **highlight** ·
  `flutterRate`/`flutterDivision` **(460,434,92,54)** „Flutter Rate“ (Swap).
- Division-Value-Labels (128/1 … 1/128) und die bestehende Timer-Swap-Logik
  (`updateSyncVisibility`) unverändert übernehmen. `wowModCaption` entfällt.

### Close

`FlashTextButton` „Close“ 100×28 bei (772,514) Body-lokal; Styling/onClick wie bisher.

### Entfernen

Alte LEVEL-Reihe (`levelCaption`, alte Positionen von amp/master), alte
Header-Toggle-Platzierung, `tapeSpeed`-Knob, `wowModCaption`, die freien
Sektions-Captions „EARLY REFLECTIONS IR“ / „COMP MID“ / „COMP SIDE“ / „TAPE“
(jetzt Rahmentitel), alte `panelBounds()`-Clamps (ersetzt durch Skalierung §3).

## 2. Graue Highlight-Knobs (neues, subtiles Merkmal)

- `MacroSixKnob::setHighlighted(bool)` in `shared/ui/PolyWidgets.h`:
  setzt `slider.getProperties().set("polyKnobHighlight", bool)` + repaint.
- `SquareLookAndFeel::drawRotarySlider` (`shared/UiTheme.h`): Ist das Property
  gesetzt, Kreis-Füllung statt `control`:
  - Theme 0 (Dark): `juce::Colour(0xff363b44)`
  - Theme 1 (Atari): `juce::Colour(0xffe4e4e4)`
  - Theme 2 (Inverse): `juce::Colour(0xff4a4a4a)`
  Umriss (1.5 px `outline`) und Pointer (2.5 px `accent`) unverändert.
- Im Overlay highlighten: `ampVolume`, `gain`, `irMix`, `compMakeupMid`,
  `compMakeupSide`, `tapeInGain`, `tapeOutGain`, `wowDepth`, `flutterDepth`.
- **Hauptseite**: nach dem Build der AMP-Section
  (`ampSection`, `PluginEditor.cpp` ~Z.349) per
  `dynamic_cast<MacroSixKnob*>(ampSection->getControlForParameter("ampVolume"))`
  → `setHighlighted(true)`.
- Die frühere Caption „MASTER-FX“ unter dem FX-Rahmen entfällt; der Rahmen
  sitzt bündig mit der LFO-Sektion (`x=738, Breite 224`).

## 3. Overlays skalieren immer uniform mit (beide!)

Prinzip wie die Hauptseite: **gleicher Skalenfaktor**
`s = min(editorBreite/1220.0f, editorHöhe/676.0f)` (siehe `MacroSixEditor::resized`).

- Neues inneres `juce::Component panel;` im Overlay; **alle** Controls werden
  Kinder von `panel` und in virtuellen Koordinaten layoutet
  (Master-FX: 920×590, Body = panel-lokal reduced(24); Settings: 520×460).
- `resized()`: `ox = round((w − virtW*s)/2)`, `oy = round((h − virtH*s)/2)`;
  `panel.setBounds(ox, oy, virtW, virtH)`; `panel.setTransform(AffineTransform::scale(s))`.
  JUCE skaliert um die Component-Origin → sichtbares Rechteck (ox,oy,virtW*s,virtH*s).
- `paint()` des Overlays: nur nochBackdrop `black.withAlpha(0.6f)`.
  Rahmen (Füllung `background`, 1 px `outline`, 2 px `accent`-Streifen oben)
  wandert in `panel.paint()` (lokale Bounds).
- `mouseDown`-Außerhalb-Test gegen das **skalierte** Rechteck
  `(ox, oy, round(virtW*s), round(virtH*s))` (als Member aus `resized()` merken).
- Theme-Restyle (`styleComponentForTheme`) rekursiert über Kinder → erreicht
  `panel`-Kinder automatisch; prüfen.
- Kein Clamping mehr: bei Mindestfenster (900×500) skaliert alles proportional,
  bei großen Fenstern wächst es mit (wie die Hauptseite).

## 4. GuiSettingsOverlay (`shared/ui/PolyWidgets.h`)

- Gleiche Skalierungs-Mechanik (§3) mit virtueller Größe **520×460**
  (Body 472×412 nach reduced(24)).
- Titel: **15 px bold, Farbe `text`** (Heading wie im Master-FX-Overlay),
  Titelzeile Höhe 20 statt 18. Sektions-Captions bleiben `styleCaptionLabel`
  (11 px bold accent).
- Innenlayout: bestehende `removeFromTop`-Reihenfolge behalten, aber mit der
  **festen** virtuellen Body-Breite 472: themeWidth=(472−20)/3=150,
  numbersWidth=folderWidth=(472−10)/2=231. Footer/About wie bisher.
- Link-Unterstrich-Zeichnung aus `paint()` in `panel.paint()` verlagern
  (linkLabel ist Kind von panel).

## 5. Master-FX-Overlay Titel

„MASTER FX CHAIN“, **15 px bold, Farbe `text`**, linksbündig, Zeile 24 px.
(Nicht `styleCaptionLabel` — das bleibt für Sektions-Captions.)

## 6. LevelMeter shared + Peak-Getter

- Neue Klasse **`polyui::PolyLevelMeter`** in `shared/ui/PolyWidgets.h`
  (Name bewusst NICHT `LevelMeter`, um Kollisionen mit den lokalen Klassen
  beider Editoren zu vermeiden): Konstruktor nimmt `std::function<float()>`
  als Peak-Quelle; Timer 30 Hz; Paint identisch zur bisherigen `LevelMeter`
  in `polyBraids/src/PluginEditor.cpp` Z.16–72 (control-Füllung, outline-Rahmen,
  Balken Atari `0xffb3b3b3` sonst `accent`, Clip-Hold 30 Ticks, Decay 0.92).
- `polyBraids/src/PluginEditor.cpp`: lokale `LevelMeter`-Klasse entfernen,
  Haupt-Meter als `PolyLevelMeter` mit Quelle
  `[this]{ return processor.consumeOutputPeak(); }` (Verhalten unverändert).
- `src/PluginProcessor.h`: zusätzlich
  `float peekOutputPeak() const { return outputPeak.load(std::memory_order_relaxed); }`
  (nicht-konsumierend; `consumeOutputPeak` bleibt für die Hauptanzeige).
- `MasterFxOverlay`-Konstruktor erweitert:
  `MasterFxOverlay(juce::AudioProcessorValueTreeState&, std::function<float()> peakSource)`;
  Aufrufstelle `PluginEditor.cpp` ~Z.1228 anpassen: Quelle
  `[this]{ return processor.peekOutputPeak(); }`.
  Meter 14×28 an Position aus §1 Reihe A.

## 7. Abnahme

1. Build polyBraids (Befehl oben) fehlerfrei; Deploy nach `../VST3`.
2. Geometrie gegen `master-fx-overlay-mockup-v10.png` prüfen: Panel 920×590,
   Spalten/Zeilen, Abstände 8/16/24, **drei Rahmen** (0/114/276×174,
   296/114/572×174, 0/312/572×188) mit Titel+Haarlinie und Rahmen-Innenluft,
   Reihe-A-Karte (0,30,604,66) mit Chain-Box (126,40,320,32) und zwei Chevrons
   statt Dreiecken, IPS-Gesamtbox mit Trennern, SYNC über RATE,
   IR eingerückt (x26) + Dropdown 204×26 bündig MIX-Rechtskante, 9 graue Knobs.
3. Skalierung: Overlay + Settings bei 900×500 und bei großem Fenster proportional,
   zentriert, nichts abgeschnitten; Klick außerhalb schließt weiterhin.
4. Bedienung: IPS-Toggle wechselt `tapeSpeed` klickfrei (bestehender Crossfade),
   Sync swappt Rate↔Division, Attachments synchron zur Titelzeile,
   Value-in-Label/Shift/Rechtsklick/Doppelklick unverändert, Presets laden korrekt.
5. Hauptseite: FX-Rahmen links bündig mit der LFO-Sektion (x=738, Breite 207),
   ohne „MASTER-FX"-Caption; Master-Volume/Meter/Settings unverändert;
   ampVolume-Knob grau; Haupt-Meter unverändert.
6. Chain-Text §9: Titelzeile ER/COMP/TAPE und Overlay-Chain ER/COMP/TAPE
   in regular (kein Bold), aktiv nur Unterstrich, inaktiv `dimText`;
   Master-Balken, IPS/SYNC unverändert. Vergleich: `master-fx-header-calm-v4.png`.
7. Kurzer Abschlussbericht: geänderte Dateien, Build-Ergebnis, offene Punkte.

## 8. Fallen / Hinweise

- Integer-Bounds für 1 px-Linien (kein Anti-Alias-Doppelstrich), wie im Projekt üblich.
- `MacroSixPushButton`-Font = min(15, Höhe*0.85); bei 24 px Box also 15 px —
  Breiten aus §1 decken fett+normal ab.
- IPS-Segmente: Unterstrich liegt bei Box-Unterkante −5 (bestehendes Verhalten).
- ComboBox ohne Attachment: `setSelectedId(1, dontSendNotification)` nach
  `addItem`, sonst löst es beim Aufbau Notifications aus.
- `panel.setTransform` + `setBounds`: Reihenfolge egal, aber Bounds müssen die
  **virtuelle** Größe sein, nicht die skalierte.
- Keine neuen Parameter → keine Mod-Matrix-Migration nötig.

## 9. Ruhiger Chain-Text (v4; §1 Reihe A + Hauptseite Titelzeile)

Ziel: ER/COMP/TAPE sollen so leicht wirken wie „Save“/„Save As“ (regular 15 px),
nicht mehr fett. „Aktiv“ bleibt über die 2 px Unterstreichung erkennbar.

- `MacroSixPushButton` (shared, generisch halten): neues
  `void setCalmText(bool)` + Member `calmText = false`. In `paintButton`:
  - `calmText == false` → **exakt** bisheriges Verhalten (aktiv fett + 2 px
    Unterstrich `accent`, inaktiv `text`). IPS/SYNC bleiben so.
  - `calmText == true` → immer regular (nicht `boldened()`), aktiv `text` +
    2 px Unterstrich `accent` an gleicher Stelle (`bottom−5`, Höhe 2), inaktiv
    `polytheme::dimText` ohne Unterstrich. `flashFor` unverändert.
- Setzen in `src/PluginEditor.cpp` bei `erButton`, `compButton`, `tapeButton`
  (Titelzeile, boxlos, nach `setDrawsBox(false)`) und in
  `src/MasterFxOverlay.h` bei den drei Chain-Toggles ER/COMP/TAPE (boxlos in der
  Chain-Box; der Master-Balken `chainMasterSwitch` bleibt unberührt).
- **Nicht** calm: IPS-Segmente (OFF/15/30) und SYNC-Toggles.
- Titelzeilen-Geometrie nicht ändern (feste Breiten 24/47/41 px bleiben,
  zentrierter Text nutzt den Platz). Vergleichsbild:
  `docs/design/master-fx-header-calm-v4.png` (links neu, rechts alt).

