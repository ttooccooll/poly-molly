# Poly-Molly - Polyrhythmic Synthesized Drum Machine

## Project Overview
- **Project name**: Poly-Molly
- **Type**: Interactive Web Application (Single HTML file)
- **Core functionality**: A natively polyrhythmic drum machine with 6 independent rhythmic layers, each with unique sounds, offbeat support, and precise timing
- **Target users**: Musicians, producers, and rhythm enthusiasts seeking complex polyrhythms

## UI/UX Specification

### Layout Structure
- Full-screen immersive experience
- Center: Main circular rhythm visualizer (700px diameter)
- Bottom: Control panel with transport, BPM, volume, and swing
- Right side: Vertical stack of rhythm lane controls
- Each rhythm layer represented as a concentric ring with both main and offbeat positions

### Visual Design

**Color Palette**
- Background: `#0a0a0f` (deep void black)
- Primary: `#ff2d55` (hot pink)
- Secondary: `#00d4aa` (electric teal)
- Tertiary: `#ffd60a` (golden yellow)
- Quaternary: `#5e5ce6` (electric purple)
- Quinary: `#ff9500` (orange)
- Senary: `#30d158` (green)
- Grid lines: `#1a1a2e`
- Text: `#e0e0e0`

**Typography**
- Primary font: "JetBrains Mono", monospace

**Visual Effects**
- Concentric rings that pulse on beats with glow
- Particles emanating from beat hits (small, fast, close to dot)
- Main beat positions shown as solid dots
- Offbeat positions shown as smaller dashed circles
- Scanline overlay for retro feel
- Vignette around edges

### Components

**Rhythm Rings (6 layers)**
- Each ring shows both main beats AND offbeat positions (2x beat count visual positions)
- 3-beat = 6 visual positions, 4-beat = 8 visual positions, etc.
- Main beats: larger solid circles
- Offbeats: smaller dashed circles
- Active beats pulse with glow and fade over time

**Beat States (4 states, click to cycle)**
- State 0: Off (dim)
- State 1: Main beat (solid, colored)
- State 2: Off beat (dashed outline)
- State 3: Both (solid with inner dot)

**Control Panel**
- Play/Pause button (large, circular)
- BPM slider (40-240)
- Volume slider (0-100%)
- Swing slider (0-66%, affects offbeats only)
- Save/Load buttons
- MIDI status + channel selector

**Rhythm Lane Controls**
- Layer name with beat count
- Sound selector (main beats)
- Offbeat sound selector (separate from main)
- Beats per cycle selector (2-16)
- Pattern dots showing states
- Mute button

## Functionality Specification

### Core Features

**Polyrhythm Engine**
- 6 independent rhythm layers (Triplet 3, Quad 4, Quint 5, Sept 7, Nonet 9, Hendec 11)
- Each layer has independent beat count and pattern
- Mathematically perfect timing using exact calculations
- Layers naturally interlock at different densities

**Offbeat Support**
- Each beat position can have: nothing, main beat, off beat, or both
- Offbeats fire exactly halfway between main beats
- Swing affects only offbeats (main beats stay precise)
- Separate sound selection for offbeats

**Sound Synthesis (Web Audio API)**
All sounds are synthesized with multi-layer oscillators and filters:

- **kick**: Deep sub (55Hz), punch transient (200Hz), click transient
- **snare**: Triangle body (175Hz), white noise body, high square snap
- **hihat**: Multi-layer filtered noise (bright, medium, shimmer, click)
- **clap**: Multiple short noise bursts + reverb tail
- **tom**: Deep sine body + triangle harmonic overtone
- **rim**: Sharp click + body tone
- **cowbell**: Two detuned filtered square waves
- **noise**: Bandpass filtered white noise burst
- **bass808**: Deep sub + subharmonic (24Hz)
- **perc**: Triangle + noise transient
- **blip**: Pitch-bending sine
- **zap**: Sweeping sawtooth with filter

**Pattern System**
- Click pattern dots to cycle through 4 states
- Default patterns have minimal notes for clean polyrhythms
- Visual feedback matches audio state

## Features Implemented

- [x] 6 concentric rings (3, 4, 5, 7, 9, 11 beats)
- [x] Main beat + offbeat positions visible on each ring
- [x] 4 beat states (off, main, offbeat, both)
- [x] Separate offbeat sound selection
- [x] Swing affects offbeats only
- [x] Glow fades after each hit
- [x] Smaller, faster particle explosions
- [x] 12 high-quality synthesized sounds
- [x] Precise polyrhythm timing
- [x] BPM control (40-240)
- [x] Volume control
- [x] Play/pause
- [x] Audio warmup to prevent clicks
- [x] Save/Load patterns to JSON
- [x] MIDI input support (triggers layers by note)
- [x] MIDI output (sends notes to external devices)
- [x] MIDI channel selector (1-16)
- [x] Styled scrollbar to match aesthetic

## Usage
Open `index.html` in a modern browser. Click to start, then use the controls to create polyrhythmic patterns.