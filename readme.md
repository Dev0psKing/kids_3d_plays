# 🎨 Wall Textures for Kids - 3D Interactive Presentation

## Project Overview

A WebGL-based interactive 3D presentation displaying four child-friendly wall textures on a rotating cube. Built with Three.js, this application showcases textures suitable for a children's room environment, designed to appeal to a 5-year-old audience.

**Live Demo:** https://dev0psking.github.io/kids_3d_plays/
---

## Table of Contents

- [Features](#features)
- [Technical Stack](#technical-stack)
- [Installation & Setup](#installation--setup)
- [Usage Guide](#usage-guide)
- [Texture Descriptions](#texture-descriptions)
- [Code Structure](#code-structure)
- [Controls & Interaction](#controls--interaction)
- [Customization Guide](#customization-guide)
- [Browser Compatibility](#browser-compatibility)
- [Troubleshooting](#troubleshooting)

---

## Features

- ✅ Four unique procedurally generated textures displayed on a 3D cube
- ✅ Automatic clockwise rotation showcasing each texture sequentially
- ✅ Interactive camera controls for viewing from any angle
- ✅ Arrow key controls for manual cube rotation
- ✅ Child-friendly color palette and imagery (stars, animals, flowers, dots)
- ✅ Responsive design adapting to different screen sizes
- ✅ Soft lighting system with shadows for realistic appearance
- ✅ Floating decorative elements enhancing visual appeal

---

## Technical Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| Three.js | 0.128.0 | 3D rendering engine |
| WebGL | 2.0 | GPU-accelerated graphics |
| HTML5 Canvas | - | Procedural texture generation |
| JavaScript ES6+ | - | Application logic |
| OrbitControls | Three.js addon | Camera manipulation |

---

## Installation & Setup

### Method 1: Local Development

1. **Download the project file**
   - Save the HTML code as `index.html`

2. **Run a local server** (required for ES modules)

   ```bash
   # Using Python 3
   python -m http.server 8000

   # Using Node.js (npx)
   npx serve .

   # Using VS Code Live Server extension
   # Right-click index.html → "Open with Live Server"