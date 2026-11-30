<p align="center">
  <img src="./public/images/VCLabS.png" alt="VCLabS — Virtual Chemistry Lab Simulator" width="300">
</p>

<h1 align="center">VCLabS — Virtual Chemistry Lab Simulator</h1>

<p align="center">
  <em>Step into a virtual laboratory and learn chemistry by exploring it.</em>
</p>

<p align="center">
  <a href="#live-demo">Live Demo</a> ·
  <a href="#the-five-spaces">Spaces</a> ·
  <a href="#how-to-use-the-showcase">Usage</a> ·
  <a href="#getting-started">Getting Started</a> ·
  <a href="#about-the-models">Models</a>
</p>

---

## Overview

**VCLabS** is a 3D exploration game that helps secondary school students learn basic chemistry through guided experiments, apparatus discovery, tutorials, and quizzes. Instead of reading about lab equipment and procedures, students walk through a virtual lab and learn them in context.

This repository hosts the **interactive web showcase** of VCLabS: a browser-based 3D viewer where anyone can look around every environment in the game.

> **Note:** The showcase presents the environments only. It does not include the original game's playable experiments, movement system, or quiz scoring.

## Live Demo

🔗 **[Open the showcase](#)** <!-- TODO: replace # with your deployed URL -->

<!-- Optional: add a screenshot or GIF of the viewer here
<p align="center">
  <img src="./public/images/showcase-preview.png" alt="VCLabS showcase preview" width="800">
</p>
-->

## The Five Spaces

| Space | Purpose |
| --- | --- |
| 🏛️ **Main Lobby** | Central navigation hub that connects every other room |
| 🎓 **Tutorial Room** | Introduces the virtual laboratory and how to move around it |
| 🧪 **Experiment Room** | Supports guided chemistry activities |
| 🔬 **Apparatus Room** | Presents laboratory equipment so students can learn what each item is for |
| ❓ **Quiz Game Room** | Reinforces learning through questions |

## Features

- **Room selector** — jump to any of the five environments
- **Orbit** — rotate the model to view it from any angle
- **Zoom and pan** — inspect details up close
- **Fullscreen mode** — open the viewer at full size for a more immersive look
- **Runs in the browser** — nothing to install for visitors

## How to Use the Showcase

| Action | Mouse | Touch |
| --- | --- | --- |
| Rotate | Left-click + drag | One-finger drag |
| Zoom | Scroll wheel | Pinch |
| Pan | Right-click + drag | Two-finger drag |
| Fullscreen | Fullscreen button in the viewer | Fullscreen button in the viewer |

<!-- Adjust the controls above if your viewer maps them differently. -->

## Getting Started

To run the showcase locally:

```bash
# 1. Clone the repository
git clone <your-repository-url>
cd <repository-folder>

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Then open the local address shown in your terminal.

<!-- Adjust the commands above to match your project's actual setup. -->

## Project Structure

```text
.
├── public/
│   ├── images/      # Logo and static images
│   └── models/      # GLB environment models
├── src/             # Showcase source code
└── README.md
```

<!-- Update to reflect your real folder layout. -->

## About the Models

The five environments were designed in **Shapr3D** and exported in **GLB** format for the web. GLB packs geometry, materials, and textures into a single file, which keeps loading simple and fast in the browser.

## Learning Goals

VCLabS is built around a few simple ideas:

- **Familiarity first** — students meet the lab and its equipment in a low-pressure virtual setting
- **Learn by exploring** — discovery replaces memorisation
- **Reinforce with practice** — quizzes check understanding after exploration

## Roadmap

- [ ] Add hotspots or labels to identify apparatus inside the viewer
- [ ] Add short descriptions for each room
- [ ] Improve loading performance for large models

<!-- Edit or remove to match your plans. -->

## Credits

- **3D modelling:** Shapr3D
- **Created by:** <!-- your name / team -->

## License

<!-- Add your license here, e.g. MIT. -->