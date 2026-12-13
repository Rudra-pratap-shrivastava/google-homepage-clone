# Google Homepage Clone

**Live Demo:** [https://rudra-pratap-shrivastava.github.io/google-homepage-clone/](https://rudra-pratap-shrivastava.github.io/google-homepage-clone/)

## Project Overview

A responsive, static recreation of the Google Search (`google.com` / India region) homepage UI built strictly with **HTML5** and **CSS3**.

> **Scope Note:** Search execution, autocomplete suggestions, voice/image capture, and user authentication are intentionally out of scope. This project focuses exclusively on visual reconstruction, typography, spacing, responsiveness, and accessibility using pure HTML and CSS without any JavaScript, frameworks, or external dependencies.

## Preview

### Desktop (`1440×900`)
![Desktop view at 1440x900](screenshots/desktop-1440x900.png)

### Mobile (`390×844`)
![Mobile view at 390x844](screenshots/mobile-390x844.png)

### Interactive Hover & Focus States (`1440×900`)
| Search Bar Hover | Search Bar Keyboard Focus | Button Keyboard Focus |
| :---: | :---: | :---: |
| ![Search bar hover](screenshots/state-hover-search-1440x900.png) | ![Search bar focus](screenshots/state-focus-search-1440x900.png) | ![Button focus](screenshots/state-focus-button-1440x900.png) |

## Features

- **Top Navigation Header:** Right-aligned links (`Gmail`, `Images`), an interactive-styled 3×3 Google Apps grid icon button inside a 40px circular hover target, and a pill-shaped `Sign in` button.
- **Inline SVG Google Wordmark:** Crisp, resolution-independent vector wordmark in the brand palette (`#4285F4`, `#EA4335`, `#FBBC05`, `#34A853`) scaled fluidly via CSS `clamp()`.
- **Search Input Pill:** Full-width (`max-width: 584px`) rounded search container featuring a magnifying glass icon, a native `<input type="search">` with a visually hidden `<label>`, and inline SVG Voice and Google Lens buttons.
- **Action Buttons:** `Google Search` and `I'm Feeling Lucky` `<button type="button">` elements with border, elevation, and color hover/active states.
- **Language Bar:** `"Google offered in:"` followed by 9 Indian language links (`hi`, `bn`, `te`, `mr`, `ta`, `gu`, `kn`, `ml`, `pa`) with explicit `lang` attributes and natural flex wrapping.
- **Sticky Bottom Footer:** Full-width `#f2f2f2` footer anchored to the bottom of the viewport with the `India` region row and two wrapping link groups (`About`, `Advertising`, `Business`, `How Search works` / `Privacy`, `Terms`, `Settings`).
- **Accessibility & Motion Support:** Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`, `role="search"`), logical keyboard `Tab` order, high-contrast `:focus-visible` and `:focus-within` rings, `forced-colors` support, pointer-coarse touch targets (`44px`), and `@media (prefers-reduced-motion: reduce)`.

## Technologies Used

- **HTML5** (semantic landmarks, accessible form labeling, `lang` attributes)
- **CSS3** (custom properties, Flexbox, `clamp()`, media queries, transitions, `:focus-visible`, `:focus-within`)
- **Inline SVG** (Google wordmark, 3×3 apps grid, search magnifying glass, microphone, and Google Lens icons)
- **Optional Dev Server (`package.json`):** Contains only an `npm run dev` / `npm start` static-server shortcut (`npx --yes serve . -l 5500`); it is not part of the website and introduces zero project dependencies.

## Project Structure

```text
google-homepage-clone/
├── index.html
├── css/
│   └── style.css
├── screenshots/
│   ├── desktop-1920x1080.png
│   ├── desktop-1440x900.png
│   ├── desktop-1366x768.png
│   ├── desktop-1024x768.png
│   ├── tablet-768x1024.png
│   ├── mobile-390x844.png
│   ├── mobile-360x800.png
│   ├── mobile-320x640.png
│   ├── state-hover-search-1440x900.png
│   ├── state-focus-search-1440x900.png
│   └── state-focus-button-1440x900.png
├── .gitignore
├── LICENSE
├── package.json
└── README.md
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Rudra-pratap-shrivastava/google-homepage-clone.git
   ```
2. Navigate into the project directory:
   ```bash
   cd google-homepage-clone
   ```

## How to Run

No `npm install` or build step is required because this is a pure HTML/CSS project with no build tools or dependencies.

1. **Direct file open (Recommended):** Double-click `index.html`, or run `start index.html` in Windows PowerShell / Command Prompt.
2. **Optional (`npm run dev`):** Run `npm run dev` (needs Node.js; starts a local server at `http://localhost:5500`; the website itself still uses no JavaScript or npm packages).
3. **Optional (VS Code Live Server):** Right-click `index.html` and choose **Open with Live Server**.
4. **Optional (Python HTTP server):** Run `python -m http.server 5500` in the project directory and open `http://localhost:5500`.

## Design Decisions

- **Layout:** A full-viewport Flexbox column (`min-height: 100dvh`) keeps the `<header>` at the top, `<main>` expanding (`flex: 1`) with asymmetric vertical padding (`clamp(40px, 12vh, 130px)` bottom padding) for optical centering without negative margins, and `<footer>` anchored to the bottom.
- **Typography & Color Contrast:** Uses system sans-serif fallbacks (`arial, helvetica, sans-serif`) with zero external font requests. Footer text and links use `#5f6368` on `#f2f2f2` (`5.40:1` contrast ratio) and primary body text uses `#202124` on `#ffffff` (`16.10:1`) to satisfy WCAG AA contrast requirements.
- **Inline SVG Logo:** Rather than relying on an external image or web font that renders inconsistently across operating systems, the logo is crafted with inline SVG paths in a `272×92` `viewBox` inside a semantic `<h1>` with a `.visually-hidden` text label.
- **Search Bar & Controls:** Uses `min-height: 46px`, `border-radius: 24px`, and `font-size: 1rem` (`16px`) on the search input to prevent mobile browser zoom on focus while keeping all icon hit areas at `40×40px` (`44×44px` on `@media (pointer: coarse)`).
- **Responsiveness:** Tested across 8 viewports from `1920×1080` down to `320×640` with breakpoints at `768px` and `480px`, ensuring zero horizontal overflow and clean wrapping of language and footer links.

## Limitations

- Purely static UI: submitting text, pressing Enter, or clicking `Google Search`, `I'm Feeling Lucky`, voice/image tools, or navigation links does not trigger searches or navigate to live pages.
- No dropdown menus (such as the Google Apps launcher panel or Settings popover) or live autocomplete suggestions, as JavaScript and remote backends are excluded by design.

## Future Improvements

- Add a pure CSS `@media (prefers-color-scheme: dark)` theme mapped onto the existing CSS custom properties.
- Add a CSS-only `:focus-within` / `:target` accessible popover preview for the Settings or Apps menu while remaining HTML/CSS-only.

## Learning Outcomes

- Reconstructing a familiar minimalist interface with accurate spacing, visual hierarchy, and optical vertical balance using Flexbox and CSS custom properties.
- Crafting crisp geometric inline SVGs for brand logos and multi-color icons without external assets.
- Implementing WCAG-compliant focus management, contrast ratios, semantic landmarks, and responsive reflow down to `320px` viewports.

## Author

**Rudra Pratap Shrivastava**  
GitHub: [https://github.com/Rudra-pratap-shrivastava](https://github.com/Rudra-pratap-shrivastava)

## Disclaimer

Google and the Google logo are trademarks of Google LLC. This project is an independent educational recreation built purely for front-end layout and CSS practice, and is not affiliated with, sponsored by, or endorsed by Google LLC.
