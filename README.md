# WorldDrive — 3D Driving Game Prototype

A free, browser-based 3D open-world driving prototype for mobile and desktop.

## Play
Open the deployed site in a modern browser. On desktop use WASD / arrow keys, Space is reserved for handbrake expansion, C changes camera and R resets the car. On mobile use the on-screen steering, brake and accelerator controls.

## Current playable features
- Real-time 3D driving scene powered by Three.js
- Procedurally generated city blocks, roads, buildings, trees and street lights
- Destination themes: Surat, Tokyo, New York, London, Paris, Dubai, Sydney and Rio
- Accelerate, brake, steer, speedometer, distance counter and reset
- Chase, close chase and cockpit-style camera perspectives
- Day/night lighting toggle
- Responsive touch controls for phones and keyboard controls for PC
- No account or API key required

## Important scope notes
This is the first playable prototype, not a complete RaceMyCity-scale production game. City names currently select distinct procedural city environments; the street grids and buildings are generated game scenery, not exact surveyed 3D copies of those real cities. The cockpit-style view is a camera perspective, not a fully modeled vehicle interior. There is currently no online multiplayer, AI traffic, collision/damage, missions, licensed car brands, or continuous globe-scale driving. Those are future development phases.

## Technology
- Three.js via CDN (WebGL)
- HTML, CSS and JavaScript modules
- No backend required for this prototype

## Deploy on Render
Static site, publish directory `.`. The browser requires internet access to load the Three.js module from jsDelivr.
