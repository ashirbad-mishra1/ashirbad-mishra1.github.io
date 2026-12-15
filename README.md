# Ashirbad Mishra: academic website

Plain static site: `index.html`, `style.css`, and `assets/`. No build step. Served with GitHub Pages.

## Preview locally
- Quickest: double-click `index.html` to open it in your browser.
- Or run a local server (closer to how it behaves online):
  ```
  python3 -m http.server 8000
  ```
  then open http://localhost:8000 and press Ctrl+C in Terminal to stop.

## Editing
- Text highlighted in yellow (`class="ph"`) is placeholder text. Replace it, then remove the `ph` class.
- When done, delete the `ph-banner` div at the top of `index.html`.
- Photo: put your photo in `assets/` (e.g. `profile.jpg`) and update the `<img src>` in `index.html`.
- CV: `assets/cv.pdf` is linked from the Download CV button.
- Colors and fonts live at the top of `style.css` (`:root` variables).
