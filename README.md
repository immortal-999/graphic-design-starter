<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Graphic Design Starter — Preview</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <main class="container">
    <h1>Graphic Design Starter — Templates</h1>
    <section class="grid">
      <article>
        <h2>Logo (SVG)</h2>
        <div class="preview">
          <!-- inline SVG preview -->
          <img src="templates/logo.svg" alt="Logo template preview">
        </div>
        <p>Editable vector logo template (SVG).</p>
      </article>

      <article>
        <h2>Poster (SVG)</h2>
        <div class="preview">
          <img src="templates/poster.svg" alt="Poster template preview">
        </div>
        <p>Simple poster layout ready to edit.</p>
      </article>

      <article>
        <h2>Business Card (SVG)</h2>
        <div class="preview">
          <img src="templates/business-card.svg" alt="Business card preview">
        </div>
        <p>Two-sided business card template (editable).</p>
      </article>
    </section>

    <footer>
      <p>Open to contributions — see <a href="CONTRIBUTING.md">CONTRIBUTING.md</a>.</p>
    </footer>
  </main>
</body>
</html>

style.css

:root{--bg:#fff;--muted:#666;--accent:#2b6cb0}
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial;background:#f6f8fb;color:#111}
.container{max-width:940px;margin:2rem auto;padding:1rem}
h1{margin:0 0 1rem 0;font-size:1.25rem}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:1rem}
.preview{background:#fff;border:1px solid #e6eef8;padding:1rem;border-radius:6px;display:flex;align-items:center;justify-content:center;height:180px}
.preview img{max-width:100%;max-height:100%}
footer{margin-top:1.25rem;color:var(--muted)}
a{color:var(--accent)}

templates/logo.svg

<svg xmlns="http://www.w3.org/2000/svg" width="240" height="120" viewBox="0 0 240 120" role="img" aria-label="Logo template">
  <rect rx="12" width="240" height="120" fill="#2b6cb0"/>
  <circle cx="48" cy="60" r="28" fill="#fff"/>
  <text x="86" y="68" font-family="sans-serif" font-size="22" fill="#fff">Brand</text>
</svg>

templates/poster.svg

<svg xmlns="http://www.w3.org/2000/svg" width="420" height="594" viewBox="0 0 420 594" role="img" aria-label="Poster template">
  <rect width="100%" height="100%" fill="#fff"/>
  <rect x="20" y="20" width="380" height="200" rx="8" fill="#2b6cb0"/>
  <text x="40" y="80" font-size="32" fill="#fff" font-family="sans-serif">Event Title</text>
  <text x="40" y="140" font-size="16" fill="#fff">Date — Location</text>
  <text x="40" y="260" font-size="14" fill="#111">Short description or details go here.</text>
</svg>

templates/business-card.svg

<svg xmlns="http://www.w3.org/2000/svg" width="350" height="200" viewBox="0 0 350 200" role="img" aria-label="Business card template">
  <rect width="100%" height="100%" fill="#ffffff" stroke="#e6eef8"/>
  <rect x="8" y="8" width="120" height="120" rx="8" fill="#2b6cb0"/>
  <text x="140" y="48" font-size="18" font-family="sans-serif" fill="#111">Jane Doe</text>
  <text x="140" y="74" font-size="12" fill="#666">Designer • jane@domain.com</text>
</svg>

.DS_Store
dist/
node_modules/
