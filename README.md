# Interactive Fireworks Simulation

A fullscreen interactive fireworks simulation built with pure HTML, CSS, and JavaScript.  
Users can launch fireworks by clicking or tapping anywhere on the screen, with multiple explosion styles, sound effects, and interactive modes powered by the Canvas API and Web Audio API.

No external libraries are used.

---

## Features

- Click or tap to launch fireworks
- Multiple explosion shapes:
  - Sphere
  - Ring
  - Heart
  - Spiral
  - Chrysanthemum
- Realistic rocket physics with gravity and friction
- Particle-based explosions
- Starfield background with subtle animation
- Sound effects for launch and explosion
- Mute control
- Auto-fire mode
- Cursor follow mode
- Adjustable explosion size
- Fullscreen responsive canvas
- Desktop and mobile support

---

## Preview

Open `index.html` in a modern browser and interact with the canvas to launch fireworks.

---

## Project Structure

```
interactive-fireworks/
│
├── index.html
└── README.md
```

---

## Getting Started

### Run Locally

1. Download or clone this repository
2. Open `index.html` in a modern web browser
3. Click or tap anywhere to launch fireworks
4. Use the UI panel to change modes and settings

No installation or server setup is required.

---

## Built With

- HTML5
- CSS3
- JavaScript (Vanilla)
- Canvas API
- Web Audio API

---

## Controls

- Click / Tap: Launch a firework
- Shift + Click: Launch a larger burst
- Auto: Automatically launches fireworks
- Follow: Fireworks follow cursor or touch position
- Mute: Toggle sound effects
- Explosion Type: Select explosion shape
- Size Slider: Adjust explosion size
- Toggle Stars: Enable or disable background stars
- Clear Trails: Clear the canvas trails

---

## How It Works

### Firework Launch
- Rockets are launched from the bottom of the screen toward a target point
- Velocity, gravity, and friction simulate realistic motion
- Rockets explode at peak height or after slowing down

### Explosion System
- Explosion shapes are mathematically generated
- Each explosion spawns multiple particles with randomized velocities
- Particle colors are generated using HSV color space

### Sound System
- Launch and explosion sounds are generated dynamically
- Uses oscillators and noise buffers via the Web Audio API
- No audio files are loaded

### Rendering Loop
- Canvas is updated using `requestAnimationFrame`
- Semi-transparent clearing creates motion trails
- Starfield and particle effects are rendered every frame

---

## Customization

### Change Gravity
```js
const gravity = 0.06;
```

### Change Friction
```js
const friction = 0.9859;
```

### Adjust Auto-Fire Rate
```js
autoTimer = setTimeout(autoFire, rand(1500, 2800));
```

### Add New Explosion Shapes
Add a new case inside the `explosionShape()` function and map points accordingly.

---

## Browser Support

- Google Chrome
- Microsoft Edge
- Firefox
- Safari
- Mobile browsers (Android and iOS)

Some browsers require user interaction before audio playback.

---

## Learning Purpose

This project demonstrates:
- Canvas-based particle systems
- Physics simulation using gravity and friction
- Procedural shape generation
- Web Audio API sound synthesis
- Interactive UI without frameworks
- Performance-friendly animation loops

---

## License

This project is open-source and free to use for learning and personal projects.
