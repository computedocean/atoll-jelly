# Atoll Jelly

A pocket lagoon you can poke: an interactive 3D diorama of a tropical atoll, built with [Three.js](https://threejs.org) in a single HTML file.

## What's in it

- A floating slice of lagoon on sand and soil layers, with a palm island, stilt huts on a pier, coral and reef fish
- Glass-like water that refracts the reef below, reflects the sky and catches sun glints
- Moving light patterns (caustics) on the sea floor
- A real wave simulation: ripples cross, bounce off the glass walls and wrap around the island
- Schools of fish that scatter when you stir and chase food when you drop it
- After dark: lit huts, fireflies, stars, and water that glows where it has been stirred

## Things to do

- **Drag the water** to stir ripples
- **Tap the water** to drop food; the fish swim over and eat it
- **Tap the seaplane** (or press *Fly seaplane*) to send it on a loop around the palms
- **Drag the sky** to turn the island; scroll or pinch to zoom
- **Keyboard**: focus the scene, then arrow keys to turn and `+` / `-` to zoom
- Settings panel: time of day (Day, Dusk, Night), water colour (Lagoon, Deep, Jelly), and sliders for waves, clarity and breeze

## Share a look

Settings are kept in the address, e.g. `#time=night&water=deep&waves=80`. The layout is seeded, so everyone sees the same island; add `?seed=7` before the `#` for a different one.

## Run it

Open `index.html` through any local web server, for example:

```
python -m http.server 8765
```

then visit http://localhost:8765. Three.js loads from the jsDelivr CDN, so an internet connection is needed.
