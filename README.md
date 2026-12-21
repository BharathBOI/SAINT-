#SAINT — SAINTS DON'T CRY

A Christmas-themed interactive microsite built with HTML, CSS and vanilla JavaScript.
**SAINT** is a small creative web experiment that combines pixel art, nostalgic Christmas aesthetics, interactive elements and a little internet humour. Its visual identity takes inspiration from the pointillist art style from "a sunday afternoon on the island of la grande jatte" by  Georges Seurat and the visual language of Frank Ocean's blonde and Boys Don't Cry, reimagined with a festive twist.

#Live Website

[Visit SAINT](https://saint-delta.vercel.app/)

# Features

## 1. Code-generated artwork
The central Santa portrait is rendered using an HTML Canvas element. Its pixel data is embedded directly into the JavaScript as Base64-encoded data, decoded and processed in the browser.
The artwork is not simply displayed as an external image file — its underlying pixel data is part of the code.

## 2. Christmas-inspired visual design
- Deep navy background with layered radial gradients.
- Pixel-art Christmas garlands and decorative bows.
- Custom SVG illustrations and icons.
- Festive typography and visual effects.
- Responsive layout for smaller screens.

### 3. Interactive elements

| Naughty List - Opens the US Department of Justice's Epstein files page. 
| Nice List - Opens a camera interface using the browser's camera access. 
| Decorate a Tree - Opens an external Christmas tree decoration experience. 
| Make a Cookie - Opens a YouTube video. 
| Drink Milk - Opens Milk Drinking Simulator 3. 
| Audio - Controls the looping background audio. 
| Snow - Toggles the snowfall effect. 

## 4. Camera interaction
The Nice List feature contains a camera interface with a video element, status display and close button. Camera access is subject to browser permission and device availability.

## 5. Background audio
The website includes a looping audio element with a custom play/pause interface and progress indicator.

# Tech Stack

- HTML5 — Page structure and canvas element.
- CSS3 — Layout, responsive styling, gradients, animations and visual effects.
- JavaScript (Vanilla) — Canvas rendering, pixel-data decoding and interactive behaviour.
- SVG — Custom pixel-style icons and decorative illustrations.
- HTML Canvas API — Rendering the central artwork.

No frontend framework is required.

# Project Structure

```text
SAINT/
│
├── index.html
├── saint-audio.mp3
└── README.md
```

The audio file is referenced by the HTML as `saint-audio.mp3` and should be placed alongside the HTML file.

# Getting Started

## Run locally

1. Clone the repository:

   ```bash
   git clone <YOUR-REPOSITORY-URL>
   ```

2. Navigate to the project directory:

   ```bash
   cd SAINT
   ```

3. Open the project in Visual Studio Code.

4. Run `index.html` using a local development server, such as the Live Server extension.

Alternatively, open the HTML file directly in a browser. A local server is recommended, particularly for camera-related functionality.

## Deployment

The project is a static website and can be deployed using platforms such as Vercel or GitHub Pages.

No build command or framework-specific configuration is required.

# Browser Permissions

The Nice List camera feature requires camera permission from the user. Camera access generally requires HTTPS or a localhost development environment.

Background audio playback may also require an explicit user interaction due to browser autoplay restrictions.

# External Resources

- [US Department of Justice](https://www.justice.gov/epstein)
- [Wishful Tree](https://wishfultree.com/)
- [YouTube](https://youtu.be/hcTZAk8a9as?si=qoac1vT5o6JfY26A)
- [Milk Drinking Simulator 3](https://nikolaiderrett.itch.io/milk-drinking-simulator-3)

# Credits & Inspiration

Inspired by the visual identity of Frank Ocean's *Boys Don't Cry*, Christmas imagery, pixel art and the idea of turning a simple festive webpage into an interactive experience.
Inspired by Georges Seurat 1886 work
Inspired by people who are told not to cry

Built as a creative web experiment.

---

**SAINT — SAINTS DON'T CRY.**
