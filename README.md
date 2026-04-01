# Sophia Vale Portfolio

Premium, editorial-style static portfolio site for a brand designer.

## Stack
- HTML5
- CSS3
- Vanilla JavaScript (minimal, performance-focused)

## Pages
- `index.html` — Home
- `about.html` — About
- `case-study.html` — Featured case study

## Project Structure
```
.
├── about.html
├── case-study.html
├── index.html
├── scripts/
│   └── main.js
├── styles/
│   └── main.css
└── README.md
```

## Run Locally
Because this is a static site, you can run it with any local file server.

### Option 1: Python
```bash
python3 -m http.server 5173
```
Then open: `http://localhost:5173`

### Option 2: VS Code Live Server
Open the folder and run Live Server on `index.html`.

## Deploy on Vercel
1. Push this repository to GitHub.
2. In Vercel, click **Add New Project**.
3. Import the repo.
4. Framework preset: **Other**.
5. Build command: *(leave empty)*.
6. Output directory: *(leave empty)*.
7. Deploy.

Vercel will serve the static files directly.

## Performance Notes
- Minimal JavaScript (navigation toggle + in-view reveals)
- CSS-first interactions and transitions
- No heavy animation libraries
- Responsive and mobile-first layout
- `prefers-reduced-motion` support
