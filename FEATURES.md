# Feature Checklist — Final Project

**Project:** Neither Gone nor Going On  
**Author:** Jim Zhao

- [x] **Responsive Navigation Bar** — A consistent Bootstrap fixed-top navbar across all pages, linking `Introduction / The Frames / Methodology`, with active-state highlighting. Collapses into a hamburger menu on mobile.
- [x] **Editorial Hero Section** — Large Playfair Display title with italic subtitle on the home page, delivering a gallery and academic-grade typographic hierarchy.
- [x] **Dynamic Quote Banner** — A white banner with a dark red left border below the hero title. Uses `Math.random()` to display a random quote from the essay (e.g., Roland Barthes). Clicking the banner triggers jQuery `.fadeOut()`.
- [x] **Interactive Logo Color** — The navbar `J.Z.` logo randomly picks a theme color (ink black, dark red, deep purple, forest green, dark gold) on page load. On hover it turns dark red, and reverts when the mouse leaves.
- [x] **Z-Pattern Gallery Layout** — `gallery.html` uses Bootstrap grid with alternating image/text rows for a Z-shaped visual reading flow.
- [x] **CSS Grid Analysis Layout** — A custom `.analysis-grid` (`grid-template-columns: 100px 1fr`) aligns the "Pose / Loss / Threshold / Remains" labels with their descriptions.
- [x] **Bootstrap Modal Image Zoom** — Clicking any image on the home or gallery page opens a full-screen centered Bootstrap Modal for high-resolution viewing, with a close button.
- [x] **Dynamic Personal Reflection Form** — Under the Moro image in `gallery.html`, clicking "Add Personal Reflection" slides out a form (name + reflection) using jQuery `.slideToggle()`. On submit, `.append()` and `.fadeIn()` generate a new comment card, then clear and collapse the form.
- [x] **Philosophy Vote Interaction** — At the bottom of `about.html`, clicking either vote option ("It captures the truth." / "It robs them of truth.") fades out the buttons with `.fadeOut()` and fades in a feedback message with `.fadeIn()`, with a subtle background shift.
- [x] **CSS Hover Micro-interactions** — Images lift and scale slightly on hover (`transform: translateY(-5px) scale(1.01)`); the quote banner lifts on hover; buttons invert colors for a responsive, lively feel.
- [x] **Responsive Design** — Built on Bootstrap 5 grid (`col-md-6`, `col-md-7`, etc.) and media queries, stacking into a single column on mobile with fluid images and text.
- [x] **Typographic System** — Google Fonts: Playfair Display for headings and Inter for body text, with line-height 1.9 for comfortable long-form reading.