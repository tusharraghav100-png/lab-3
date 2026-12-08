# Lab 3: Enhanced Responsive Personal Portfolio

An upgraded personal portfolio website built on top of Lab 2 using modern CSS features including **Flexbox**, **CSS Grid**, **relative CSS units**, **keyframe animations**, **interactive hover transitions**, and **responsive media queries**.

## Features Implemented

- **Semantic Structure**: Organized into `<header>`, `<main>` (Hero, About, Skills, Projects, Contact), `<footer>`, and a floating Back-to-Top button.
- **Layout Upgrade (Flexbox & Grid)**:
  - **Flexbox** powers the sticky navigation bar, two-column hero section, action button alignment, and centered contact form.
  - **CSS Grid** arranges the **My Skills** cards (`repeat(3, 1fr)`) and **My Projects** cards (`repeat(auto-fit, minmax(18rem, 1fr))`).
- **Relative Units**: Uses `rem`, `%`, `vw`, `clamp()`, and `fr` units across typography, spacing, containers, and grid tracks for smooth proportional scaling.
- **Animations & Interactive Effects**:
  - `@keyframes colorShift` animates the `"Full Stack Developer"` hero heading across theme colors.
  - `@keyframes fadeInUp` provides a smooth entrance animation for page sections.
  - Hover transitions (`0.3s ease`) on navigation links, buttons, skill cards, project cards, and the Back-to-Top button.
- **Clean, Maintainable Code**: Well-indented HTML5 and CSS3 organized with `:root` custom properties and section comments.

## Project Files

- `index.html` — Semantic HTML structure for all portfolio sections
- `style.css` — Responsive styles using Flexbox, Grid, animations, and media queries
- `avatar.svg` — Clean vector developer profile illustration
- `README.md` — Lab documentation and responsive testing instructions

## Steps to View Responsive Behavior

1. Open `index.html` in a modern browser (Chrome, Edge, or Firefox), or serve the folder locally:
   ```bash
   python -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser.
2. Open **Browser Developer Tools** (`F12` or `Ctrl + Shift + I`) and click the **Toggle Device Toolbar** (`Ctrl + Shift + M`).
3. Resize the viewport or select device presets to verify each tested breakpoint:

### Breakpoints Tested

| Viewport / Device | CSS Breakpoint | Expected Layout Behavior |
| :--- | :--- | :--- |
| **Desktop** | `> 900px` (tested at `1280px` & `1440px`) | Horizontal navbar; two-column hero (text left, avatar right); 3-column Skills grid; multi-column Projects grid. |
| **Tablet** | `<= 900px` (tested at `820px`) | Skills grid adjusts from 3 columns to **2 columns** (`repeat(2, 1fr)`); comfortable spacing preserved. |
| **Small Tablet / Large Mobile** | `<= 768px` (tested at `768px` & `600px`) | Navbar stacks cleanly; Hero reflows vertically with **text above the image**; Skills and Projects collapse to **1 column**. |
| **Mobile** | `<= 480px` (tested at `375px` & `414px`) | Compact vertical padding, responsive font scaling via `clamp()`, full-width stacked form inputs, and properly spaced Back-to-Top button. |
