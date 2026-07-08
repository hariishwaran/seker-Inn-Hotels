# Sekar Inn — Website

A single-page site for Sekar Inn (Arumuganeri, Thoothukudi) — rooms, amenities,
reviews, and location.

## Structure

```
sekar-inn/
├── index.html              # main page
├── assets/
│   ├── css/
│   │   └── style.css       # all styles
│   ├── js/
│   │   └── script.js       # nav, filters, reveal animations, hero/room 3D + zoom effects
│   └── img/
│       ├── favicon.png
│       ├── logo.png        # nav + footer emblem
│       ├── hero.jpg        # hero banner photo
│       └── room-*.jpg      # room photos
└── README.md
```

## Running locally

This is a static site — no build step required. Just serve the folder, e.g.:

```bash
npx serve .
# or
python3 -m http.server
```

Then open `http://localhost:<port>`.

## Deploying

Works as-is on GitHub Pages, Netlify, Vercel, or any static host — push the
folder and point the host at `index.html`.

### GitHub Pages
1. Push this folder to a GitHub repo.
2. Repo → Settings → Pages → Deploy from branch → select `main` (or your
   default branch) and `/ (root)`.
3. Your site will be live at `https://<username>.github.io/<repo>/`.

## Editing

- Colors, fonts, spacing → `assets/css/style.css` (CSS variables at the top).
- Copy/content/room listings → `index.html`.
- Animations & interactivity (nav, filters, hero tilt/zoom, room card tilt) →
  `assets/js/script.js`.
- Replace any photo by swapping the file in `assets/img/` with the same
  filename, or update the `src`/`background-image` path in `index.html`.
# seker-Inn-Hotels
