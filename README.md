# Cleaner company — static site

A five-page marketing site for a cleaning company: home, about, services, works and contact.

- Plain HTML, CSS and JavaScript — no framework and no build step
- `index.html` is the entry point; open it directly in a browser or serve the folder with any static server
- `styles.css` holds all styling, `assets/` holds icons and shared images, `uploads/` holds the site photography
- Pages share a small inline helper (`window.FC`) that resolves image paths, so the image URLs you see inside the HTML are generated at runtime rather than written literally

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Structure

```
index.html      home
about.html      about the company
services.html   service list
works.html      gallery of past jobs
contact.html    contact details and form
styles.css      stylesheet
assets/         icons, logos, shared images
uploads/        photos used across the pages
```
