# 🎨 Vincent van Gogh — Painted Experience

[Try the portfolio demo](https://boikobo-portfolio-staging.bmetsing12.workers.dev/work/Van%20Gogh%20Gallery/)

A visually immersive one-page website exploring **Vincent van Gogh** and three paintings from the final years of his life. The experience is designed to feel closer to a digital museum exhibition than a traditional website, combining artwork, contextual information, responsive layouts, and audio narration.

## ✨ Features

- 🎨 Museum-inspired landing page focused on Vincent van Gogh
- 🖼️ Exhibition section featuring three paintings
- 📖 Short biography and artist record
- 📝 Artwork details including date, medium, dimensions, and location
- 🎧 Audio narration for each featured painting
- ▶️ Play/pause controls for the audio guides
- 🔇 Automatically stops the previous narration when another painting is played
- 💬 Van Gogh quote section
- 📱 Responsive layout for desktop and mobile devices
- ♿ Keyboard-friendly focus states and descriptive image alt text
- 🧑‍🦽 Reduced-motion support through `prefers-reduced-motion`
- 🧭 Smooth-scrolling navigation with a skip-to-content link
- 🌙 Dark, canvas-inspired visual design
- ✨ Subtle text reveal animation
- 🖋️ Custom typography using Google Fonts
- 🖌️ Generated paper-grain texture without an external texture image

## 🖼️ Featured Artworks

The website presents the paintings in chronological order:

1. **Sunflowers (1888)**
   - Painted: August 1888
   - Medium: Oil on canvas
   - Dimensions: 92.1 × 73 cm
   - Painted in: Arles

2. **The Starry Night (1889)**
   - Painted: June 1889
   - Medium: Oil on canvas
   - Dimensions: 73.7 × 92.1 cm
   - Painted in: Saint-Rémy-de-Provence

3. **Wheatfield with Crows (1890)**
   - Painted: July 1890
   - Medium: Oil on canvas
   - Dimensions: 50.2 × 103 cm
   - Painted in: Auvers-sur-Oise

## 🎧 Audio Narration

Each artwork has its own audio guide:

- `audio/sunflowers_audio.mp3`
- `audio/starry-night_audio.mp3`
- `audio/wwc_audio.mp3`

The JavaScript audio controller ensures that **only one narration can play at a time**. Starting another artwork's narration automatically pauses and resets any currently playing track.

## 📂 Project Structure

```text
project/
│
├── audio/
│   ├── starry-night_audio.mp3
│   ├── sunflowers_audio.mp3
│   └── wwc_audio.mp3
│
├── index.html
├── starrynight.jpg
├── sunflowers.jpg
├── WWC.jpg
├── vangogh.jpg
├── vangogh.ico
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/beekay12/van-Gogh.git
```

### 2. Open the project folder

```bash
cd van-Gogh
```

### 3. Launch the website

Open `index.html` in a modern web browser.

No build process, package manager, or installation is required.

> **Important:** Keep the `audio` folder and image files in the same relative locations shown in the project structure so that all media loads correctly.

## 🛠️ Built With

- **HTML5** — semantic page structure and content
- **CSS3** — layout, responsive design, typography, animations, textures, and styling
- **JavaScript** — interactive audio controls
- **Google Fonts**
  - Archivo
  - Fraunces
- **HTML5 Audio** — painting narration playback

## ♿ Accessibility

Accessibility has been considered throughout the experience.

The project includes:

- Semantic HTML elements such as `header`, `main`, `section`, `article`, `figure`, and `footer`
- Descriptive `alt` text for artwork
- Accessible labels for audio controls
- Visible `:focus-visible` keyboard focus indicators
- A **Skip to content** link
- Reduced-motion support using `prefers-reduced-motion`
- Responsive layouts for different screen sizes

## 🎨 Design Inspiration

The visual direction is inspired by the atmosphere of Van Gogh's work and the feeling of walking through a small contemporary museum exhibition.

The design uses:

- Deep blue tones inspired by *The Starry Night*
- Warm golden and ochre accents inspired by *Sunflowers*
- Aged-canvas colours
- Serif typography for an editorial/art-gallery feel
- Minimal navigation
- Large artwork displays
- Alternating exhibition layouts
- Subtle paper-grain texture
- Museum-style artwork records and captions

## 🧑‍🎨 Artist Information

The website introduces Vincent van Gogh and includes:

- **Born:** 30 March 1853, Zundert
- **Died:** 29 July 1890, Auvers-sur-Oise
- **Movement:** Post-Impressionism
- **Active:** 1880–1890

## 🔮 Future Improvements

- [ ] Artwork lightbox viewer
- [ ] Expanded painting history and descriptions
- [ ] Interactive timeline of Van Gogh's life
- [ ] Interactive museum experience
- [ ] Additional accessibility settings
- [ ] More interactive artwork elements
- [ ] Additional paintings and audio guides
- [ ] More advanced page transitions and animations

## 👨‍💻 Author

**Boikobo Metsing**

GitHub: https://github.com/beekay12/

## 📜 License

This project is created for **educational and portfolio purposes**.

Artwork and related visual assets remain the property of their respective copyright holders, collections, museums, or other rights holders where applicable.
