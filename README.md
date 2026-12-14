# Neither Gone nor Going On

**Project:** Neither Gone nor Going On: Frames, Loss and Memory in Italian Documentary Photography  
**Author:** Jim Zhao  
**Courses:** Web Design & Documentary Photography and Film in Italy  
**Date:** December 2026

---

## Project Summary

This website is a digital exhibition and academic portfolio based on my essay *"Neither Gone nor Going On: Frames, Loss and Memory in Italian Documentary Photography."* Through five curated photographs, it explores how documentary images frame their subjects, what is lost at the moment of capture, and why certain photographs are remembered while others disappear.

The site is structured around three analytical lenses from the essay: **Pose** (staged vs. candid), **Threshold** (inside vs. outside), and **Tone** (black-and-white vs. color). The design uses a warm-white, ink-black, and dark-red palette to echo the red circle on Tony Gentile's contact sheet, combining an academic editorial layout with interactive elements.

---

## Getting Started

1. Download or clone this repository.
2. Keep all files and the `Image` folder in the same directory.
3. Open `index.html` in any modern web browser (Chrome, Safari, Firefox) to view the site locally.
4. Alternatively, view the live version on the NYU i6 server:  
   **https://i6.cims.nyu.edu/~jz7371/personal/final_project/index.html** *(replace with your actual live link)*

---

## Full Feature List

- **Responsive Navigation:** A fixed Bootstrap 5 navbar across all three pages with active-state highlighting and mobile collapse.
- **Editorial Hero Section:** Large Playfair Display title and italic subtitle establishing an academic gallery tone.
- **Dynamic Quote Banner:** A randomly rotating quote banner below the hero, displaying quotes from the essay (e.g., Roland Barthes). Clicking it fades the banner out via jQuery `.fadeOut()`.
- **Interactive Logo:** The navbar `J.Z.` logo randomly picks a color from the site's theme palette on load and turns dark red on hover.
- **Z-Pattern Gallery:** Alternating image/text rows in `gallery.html` built with Bootstrap's grid.
- **CSS Grid Detail Layout:** A custom `.analysis-grid` aligns analytical labels (Pose, Loss, Threshold, Remains) with their descriptions.
- **Modal Image Viewer:** Clicking any photograph opens a full-screen centered Bootstrap Modal for close inspection.
- **Personal Reflection Form:** Clicking "Add Personal Reflection" slides down a form with jQuery; submitting dynamically appends a new reflection card with `.append()` and `.fadeIn()`.
- **Philosophical Voting Section:** At the bottom of `about.html`, users vote on whether a staged image can still capture truth; buttons fade out and a reflective response fades in.
- **Subtle Micro-interactions:** Hover effects on images and banners via CSS `transform` and `box-shadow` transitions.
- **Responsive Layout:** Bootstrap breakpoints ensure the site stacks cleanly on mobile devices.
- **Typography & Color System:** Google Fonts (Playfair Display + Inter) and CSS variables for consistent academic styling.

---

## Tech Stack

- HTML5 (semantic structure)
- CSS3 (custom variables, Flexbox, CSS Grid, media queries)
- Bootstrap 5 (Grid, Navbar, Modal)
- jQuery 3.7.1 (DOM manipulation, animations, event listeners)
- Google Fonts

---

## Acknowledgments

All photographs are used strictly for educational and academic purposes. Copyright belongs to the original photographers (Tony Gentile, Franco Pinna, Steve McCurry, Carla Cerati, Gianni Berengo Gardin, Uliano Lucas, and others).