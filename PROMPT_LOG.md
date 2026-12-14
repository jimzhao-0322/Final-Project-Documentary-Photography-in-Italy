# Vibe Coding Prompt Log — Final Project

**Project:** Neither Gone nor Going On: Frames, Loss and Memory in Italian Documentary Photography  
**Author:** Jim Zhao  
**Date:** December 2026

---

## Prompt 1 — Overall Style and Color Palette

**Prompt:** "Help me design a final project website for my documentary photography essay on Italian Documentary Photography. The style should be minimalist, high-end, with an academic feel. Use a warm white background, deep black text, and a dark red accent color (nodding to the red circle in Gentile's contact sheet). Use Playfair Display and Inter fonts."

**What we achieved:** Established the visual tone of the entire site — warm white background (`#faf9f6`), ink-black body text, and dark red accent (`#8b1c1c`). Imported Google Fonts: Playfair Display for serif headings and Inter for sans-serif body text, giving the site a gallery and academic paper feel.

---

## Prompt 2 — Building the Home Page Structure

**Prompt:** "Build the index.html using Bootstrap 5. Create a navbar, a hero section with the main title, and an introductory section with a two-column grid layout (text on the left, image on the right)."

**What we achieved:** Built the index page skeleton using Bootstrap 5's grid system: a responsive navigation bar, a large hero section with the main title, and a two-column introduction area (text on the left, Gentile's contact sheet on the right).

---

## Prompt 3 — Building the Gallery Page

**Prompt:** "Build the gallery.html page. Use alternating row layouts (image left/text right, then text left/image right) for three different categories: Pose, Threshold, and Tone. Include text excerpts from my essay. Use CSS Grid to structure the labels and text."

**What we achieved:** Completed `gallery.html` using a Z-pattern alternating layout across three categories: Pose (Moro Polaroid, two girls applying lipstick), Threshold (woman in a psychiatric hospital), and Tone (Afghan Girl, feminist march embrace). Added a custom CSS Grid (`.analysis-grid`) to align labels such as Pose/Loss/Threshold with their descriptions.

---

## Prompt 4 — Adding jQuery Interactions

**Prompt:** "Add jQuery interactions. Make the main title change color randomly when clicked. Add a form that slides down when the user clicks 'Add Personal Reflection', and dynamically appends the user's input to the page."

**What we achieved:** Included jQuery 3.7.1 and implemented the `$(document).ready()` boilerplate. Added click-to-change-color with a subtle scale bounce on the main title. Added an "Add Personal Reflection" button under the Moro image that slides down a form using `.slideToggle()`, and on submit dynamically appends a reflection card using `.append()` and `.fadeIn()`.

---

## Prompt 5 — Global Hover Effects and Dynamic Quote Banner

**Prompt:** "Add a dynamic quote banner below the hero title that randomly shows a quote from my essay. Make the banner fade out when clicked, and make the Logo change color on hover."

**What we achieved:** Added a quote banner below the hero section with a white background and dark red left border. Each page load randomly shows a quote from the essay (including Roland Barthes). Clicking the banner triggers `.fadeOut()`. Also added a random theme color to the navbar logo on load, with a hover effect that turns it dark red.

---

## Prompt 6 — Philosophy Voting Interaction

**Prompt:** "Add an interactive philosophy question at the bottom of the about.html page where users can vote and see a response with a fade animation."

**What we achieved:** Added a philosophy voting section at the bottom of `about.html` ("Does the photograph capture the truth, or rob them of truth?"). Clicking either button fades out the button group with `.fadeOut()`, then fades in a purple feedback message with `.fadeIn()` and subtly shifts the background color.

---

## Prompt 7 — Debugging and Image Path Fixes

**Prompt:** "The images are not loading. How do I fix the path?" and "How do I make the Bootstrap Modal pop up when clicking an image?"

**What we achieved:** Corrected the image folder path casing (`Image/`) to match the code, and integrated Bootstrap Modal so that every image on the home and gallery pages can be clicked to open a full-screen high-resolution viewer.