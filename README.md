(**Live demo:** [View it here](https://jbj-123.github.io/color-palette/))

Features:
Generate a new palette of five random colors with the "Generate Palette" button. A fresh palette also loads each time the page opens.
See each color's hex code displayed under its swatch.
Copy to clipboard by clicking either the copy icon or the color swatch itself.
Visual feedback: the copy icon briefly turns into a green checkmark to confirm the copy worked.
Responsive layout: the palette grid rearranges itself to fit phones, tablets, and desktops.

Built With:
HTML for the page structure
CSS for styling, including CSS Grid, gradients, and hover animations
JavaScript for generating colors, updating the page, and handling clicks
Font Awesome icons and the Roboto font from Google Fonts

How It Works:
Each color is built by picking six random characters from 0–9 and A–F to form a hex code such as #4FC3F7.
A single click listener on the palette container handles every copy action (event delegation), instead of attaching a separate listener to each color.
Copying uses the browser's Clipboard API (navigator.clipboard.writeText).

What I Learned:
Selecting and updating elements with the DOM
Handling click events and using event delegation
Working with Promises (.then() / .catch()) through the Clipboard API
Creating responsive layouts with CSS Grid and media queries

