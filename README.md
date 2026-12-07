# Hello World

A minimalist web page featuring just a single line of text, crafted down to the smallest detail: a drifting aurora background, cursor-reactive particle effects, 3D perspective-tilting typography, and live in-browser customization without touching a single line of code.

## Key Features

* **Visual & Interactive Effects:**
  * Slow-drifting aurora background paired with a subtle film-grain texture.
  * Glowing particle system that dynamically connects and dodges your cursor.
  * Soft ambient glow following pointer movement.
  * 3D perspective-tilting headline with a continuous flowing gradient across every character and staggered character-by-character entrance animations.

* **4 Built-in Themes:**
  * **Dark** *(default)*: Sleek dark aesthetic with vibrant purple, cyan, and pink accents.
  * **iPhone**: Rounded iOS-inspired frosted glassmorphism style.
  * **Microsoft**: Crisp Fluent Design aesthetic with cool blue tones.
  * **Google**: Clean Material Design light mode with signature four-color accents.

* **Live Customization & Auto-Save:**
  * Edit the displayed text (up to 60 characters) and switch themes directly on the page.
  * Automatically persists your preferences in browser `localStorage` (`hello_text` and `hello_theme`).

* **Smooth Info View:**
  * Choreographed transition that lifts the main stage away while rising cards smoothly settle into place.

* **Zero Dependencies:**
  * Pure vanilla HTML, CSS, and JavaScript bundled into a single `index.html` file (only loads fallback Google Fonts on demand when switching themes).

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + E` *(or `Cmd + E`)* | Open / close the **Customize** panel |
| `Ctrl + I` *(or `Cmd + I`)* | Open / close the **Info** view |
| `Enter` | Save changes while the customize panel is open |
| `Esc` | Close the customize panel or return from the info view |
| `F11` | Toggle full-screen mode for an immersive experience |

## Getting Started

No build tools or package installations are required:

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Safari, Firefox), or deploy it straight to **GitHub Pages**, **Vercel**, or **Netlify**.

## Project Structure

```text
.
├── index.html   # Complete markup, styling, animations, and logic
└── README.md    # Project documentation
```

## License & Copyright

© 2026 **Zen**. All rights reserved.  
Designed and built by **Zen**.