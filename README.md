# ABGRUND

Acid-grunge experimental film & sound festival website. Monochrome, industrial, GSAP-driven
scroll animations.

## Pages

- `index.html` — landing / home
- `program.html` — festival program / schedule
- `artists.html` — artist lineup (Objekt, Caterina Barbieri, Ben Frost, KMRU, Laurel Halo,
  Pan Daijing, Ryoji Ikeda, Marta De Pascalis, and more)
- `about.html` — about the festival
- `tickets.html` — ticket info
- `contact.html` — contact details

## Tech stack

- Static HTML / CSS / vanilla JS — no build step, no framework
- [GSAP](https://gsap.com/) + ScrollTrigger for scroll-driven animations
- Google Fonts: Anton, Space Grotesk, Space Mono

## Local preview

No build step is required. Either open a page directly in a browser:

```
open index.html
```

or serve the folder with any static file server (recommended, since some browsers restrict
relative asset loading over `file://`):

```
python3 -m http.server 8080
# then visit http://localhost:8080
```

## File structure

```
.
├── index.html       # home
├── program.html      # schedule
├── artists.html      # lineup
├── about.html        # about
├── tickets.html       # tickets
├── contact.html       # contact
├── style.css         # all styling
└── app.js            # nav, scroll progress bar, GSAP animations
```
