# Studio Fitness Website

A simple, static website for Studio Fitness. The project includes HTML, CSS, JS, and media assets for a marketing/presentation site.

## Project Structure

- `index.html` — Main landing page
- `css/` — Stylesheets and fonts
- `js/` — JavaScript files (and `vendor/` libraries)
- `img/` — Images and icons
- `video/` — Video assets
- `default.php` — Optional PHP entry point (if deployed on PHP-compatible hosting)

## Local Preview

Because this is a static site, you can simply open `index.html` in a browser.

For a better dev experience (CORS-safe, proper routing), use a local server:

- Python 3: `python3 -m http.server 8080` then open http://localhost:8080
- Node (serve): `npx serve .` then open the printed URL

## Deployment

Any static hosting will work (GitHub Pages, Netlify, Vercel, etc.).

- GitHub Pages: place files in the repository and enable Pages for the `main` branch (or `/docs`).
- Netlify/Vercel: drag-and-drop the folder or connect the repo.

## Development Notes

- Assets are in `img/`, `video/`, and `css/fonts/`.
- Third-party JS is under `js/vendor/`.
- Update content and links in `index.html` (and `default.php` if using PHP hosting).

## License

Add your preferred license here (e.g., MIT).
