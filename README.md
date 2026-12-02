# Spotify UI Clone

A static, Spotify-inspired music dashboard built with HTML and CSS. The page recreates the look of a desktop music app, including a sidebar, playlist prompts, music and chart cards, and a compact player bar. It is a front-end practice project and is not affiliated with Spotify.

> **Note:** This project is a visual mockup. Its navigation, buttons, and player controls are not connected to a music service, and it does not play audio.

## Preview

[Watch the project preview](https://github.com/SumithThota/Spotify-clone/assets/108344062/4d58eb50-8a9b-4eee-a484-80f553e73828)

## Features

- Dark music-app layout with a sidebar and scrollable main content area
- Sections for recently played items, trending music, and featured charts
- Responsive adjustments for some navigation controls on narrower screens
- Static player bar with track information, player icons, and a progress slider

## Run locally

No build step, package installation, or backend is required.

1. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/SumithThota/Spotify-clone.git
   cd Spotify-clone
   ```

2. Open `index.html` in a browser. Alternatively, start a local static server:

   ```bash
   python3 -m http.server 8000
   ```

   Then visit <http://localhost:8000>.

The page loads Montserrat from Google Fonts and icons from Font Awesome's CDN, so those resources require an internet connection. Images and player artwork are stored locally in `Assets/`.

## Project structure

```text
.
├── index.html       # Page markup
├── spotify.css      # Layout, colors, and responsive styling
└── Assets/          # Artwork, logo, and player icons
```

## Built with

- HTML5
- CSS3
- Google Fonts (Montserrat)
- Font Awesome 6
