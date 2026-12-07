# ⬡ POLYGON / RACE PRO 2.0

**Same Edge. More Sides. One Synchronized Finish.**

![Version](https://img.shields.io/badge/version-2.0-8b5cf6)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Offline](https://img.shields.io/badge/runtime-offline-10b981)

## Overview

Polygon Race Pro 2.0 is an interactive mathematical geometry simulation featuring 14 regular polygons, from a triangle to a hexadecagon. Every polygon stands on the same edge, and each moving pen completes its perimeter in exactly eight seconds at the default settings. Polygons with more sides travel faster, allowing all pens to return to the shared starting corner simultaneously.

The project combines geometric mathematics, real-time visualization, neon animations, and an interactive analytics dashboard in a standalone browser application.

## Project Preview

![Polygon Race Pro 2.0 dashboard](images/dashboard.png)

## Key Features

- 14 regular polygons with equal side lengths and synchronized lap completion.
- Shared-edge and individual polygon visualization modes.
- Play, pause, restart, reverse, timeline seeking, and 0.1-second stepping.
- Configurable lap duration (2–30 seconds) and playback speed (0.25×–3×).
- Adjustable edge length, pen size, zoom, and polygon visibility.
- Customizable neon glow, trails, grid, outlines, vertices, and labels.
- Four themes: Midnight, Studio Light, Aurora Green, and Amber Lab.
- Live perimeter, area, pen speed, distance, and lap statistics.
- PNG visualization export and CSV geometry data export.
- Fullscreen mode, keyboard shortcuts, and responsive layout.
- No backend, external runtime library, or installation required.

## Race Visualization

![Synchronized polygon race and timeline controls](images/race-visualization.png)

## Mathematical Model

Let `n` be the number of sides, `s` the common side length, and `T` the configured lap duration.

| Quantity | Formula |
| --- | --- |
| Perimeter | `P = n × s` |
| Pen speed | `v = n × s / T` |
| Regular polygon area | `A = n × s² / (4 × tan(π/n))` |
| Circumradius | `R = s / (2 × sin(π/n))` |

With a common side length of 1 unit and an 8-second lap:

| Polygon | Sides | Perimeter (u) | Pen speed (u/s) |
| --- | ---: | ---: | ---: |
| Triangle | 3 | 3 | 0.375 |
| Square | 4 | 4 | 0.500 |
| Pentagon | 5 | 5 | 0.625 |
| Hexagon | 6 | 6 | 0.750 |
| Heptagon | 7 | 7 | 0.875 |
| Octagon | 8 | 8 | 1.000 |
| Nonagon | 9 | 9 | 1.125 |
| Decagon | 10 | 10 | 1.250 |
| Hendecagon | 11 | 11 | 1.375 |
| Dodecagon | 12 | 12 | 1.500 |
| Tridecagon | 13 | 13 | 1.625 |
| Tetradecagon | 14 | 14 | 1.750 |
| Pentadecagon | 15 | 15 | 1.875 |
| Hexadecagon | 16 | 16 | 2.000 |

The 16-gon is approximately 5.03 shared-edge lengths tall. Although the polygons have different perimeters and pen speeds, all complete their laps at the same simulated time. At 1× playback speed, eight simulated seconds correspond to eight seconds of elapsed playback time.

## Real-Time Geometry Analytics

![Live mathematical data and geometry formulas](images/geometry-analytics.png)

## Technology Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Application structure |
| CSS3 | Responsive interface and themes |
| JavaScript (ES6+) | Simulation logic, controls, and calculations |
| Canvas 2D API | Real-time polygon rendering |
| requestAnimationFrame | Frame-based animation |

## Getting Started

1. Download or clone this repository using the URL provided by GitHub.
2. Open the project folder.
3. Open `index.html` in a modern web browser.

Alternatively, open the folder in Visual Studio Code and launch `index.html` using the Live Server extension. No package installation is needed.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play / pause |
| `R` | Restart |
| `Right Arrow` | Step forward by 0.1 seconds |
| `F` | Toggle fullscreen |

## Project Structure

```text
polygon-race-pro/
├── index.html
├── README.md
└── images/
    ├── dashboard.png
    ├── race-visualization.png
    └── geometry-analytics.png
```

## Deployment

The project is a static web application and can be deployed using GitHub Pages or Vercel. Keep `index.html` at the root of the published directory and preserve the `images/` folder for the README screenshots.

## Applications

- Interactive mathematics and geometry education
- Polygon motion and perimeter visualization
- JavaScript and Canvas API demonstrations
- STEM exhibitions and technical portfolios

## Author

**Davinder Singh**

[GitHub](https://github.com/thedavinder01)

---

**POLYGON / RACE PRO 2.0** — Exploring mathematics through synchronized motion.
