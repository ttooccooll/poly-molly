# Poly-Molly

A natively polyrhythmic synthesized drum machine with 6 independent rhythm layers (3, 4, 5, 7, 9, 11 beats), offbeat support, separate main/offbeat sounds, swing, save/load, and MIDI input.

## Features

- 6 concentric ring rhythm layers with visual beat indicators
- 4 beat states: off, main, offbeat, both (click to cycle)
- Separate sound selection for main beats vs offbeats
- Swing affects offbeats only (main beats stay on grid)
- 12 high-quality synthesized sounds
- Save/Load patterns to JSON files
- MIDI input support - connect a MIDI controller and trigger layers by note number
- MIDI output - send notes to external MIDI devices (drum machines, synths, etc.)
- MIDI channel selector (1-16)
- Styled UI with custom scrollbar

## Usage

Open `index.html` in a modern browser. Click to start, then:
- Click pattern dots to cycle through beat states
- Use sliders to control BPM, volume, and swing
- Click Save to download current pattern as JSON
- Click Load to restore a saved pattern
- Connect a MIDI controller to trigger layers (note 0 = layer 0, etc.)

## Controls

- **Play/Pause**: Start/stop the rhythm
- **BPM**: 40-240
- **Volume**: Master volume
- **Swing**: 0-66% (delays offbeats)
- **Save**: Download pattern as JSON
- **Load**: Upload a pattern JSON file
- **MIDI**: Status indicator for connected MIDI devices

## Sounds

- kick, snare, hihat, clap, tom, rim, cowbell, noise, bass808, perc, blip, zap
