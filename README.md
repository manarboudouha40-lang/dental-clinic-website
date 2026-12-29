# Cabinet Dentaire L’Éclat

Open `index.html` in a browser or deploy the project folder to a static web host. The site uses HTML, CSS and vanilla JavaScript.

## GitHub Pages

Upload `index.html`, `.nojekyll`, the `image/` folder and the required files in `assets/` together, preserving their directory names and letter case. The site uses relative paths so it can run under a repository subdirectory.

In the repository settings, select Pages, then deploy from the branch containing these files and its root folder. The published URL should open the root `index.html`.

## Clinic photographs

The website displays the original files in `image/` without altering them.

- `photo_5877330980287222502_y.jpg` — interior desk and treatment area
- `photo_5877330980287222500_y.jpg` — dental chair and equipment
- `photo_5877330980287222501_y.jpg` — exterior façade and clinic sign
- `photo_5877330980287222503_y.jpg` — surrounding street

The gallery opens a keyboard-accessible photo viewer. Earlier illustrative images in `assets/` are retained but are unused by the site.

## Typography

The site hosts Cormorant Garamond and Manrope for French, and Amiri and IBM Plex Sans Arabic for Arabic. Font files and their Open Font License texts are in `assets/fonts/`. The styles include system fallbacks.

## Functionality

- French is the default. The language switch saves the preference locally and enables RTL for Arabic.
- The appointment form prepares a WhatsApp message to +213 669 50 61 08. The visitor must send it, and the clinic must confirm availability. There is no appointment database.
- The map uses the location from the supplied Google Maps link. The directions button opens that link.
- The Facebook button searches for the supplied page name. Replace its URL with the official page URL when available.
- Opening hours and patient reviews remain unfilled. Instagram is omitted until an official URL is available.
