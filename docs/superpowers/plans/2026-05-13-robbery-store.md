# The Robbery Store — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a premium all-black static joke-brand website called "The Robbery Store" deployable to GitHub Pages.

**Architecture:** Six static HTML pages sharing one CSS file and one JS file. No build step, no framework. All pages reference assets via relative paths so the site works both locally and on GitHub Pages without configuration.

**Tech Stack:** HTML5, CSS3 (custom properties), vanilla JS, Google Fonts (Playfair Display + Inter)

---

## File Map

| File | Responsibility |
|------|---------------|
| `index.html` | Hero landing page |
| `books.html` | 5-book product grid |
| `posters.html` | 5-poster gallery grid |
| `merch.html` | 5 T-shirt product grid |
| `learn-to-rob.html` | Mentorship program page |
| `appreciation.html` | Fourth-wall Walid tribute |
| `assets/css/styles.css` | Entire design system — variables, nav, cards, modal, layout |
| `assets/js/main.js` | "You have been robbed." modal + nav mobile toggle |
| `assets/images/home/` | hero-bg.jpg, logo.png, bob-portrait-hero.jpg |
| `assets/images/books/` | book-cover-1.jpg through book-cover-5.jpg |
| `assets/images/posters/` | poster-schopenhauer.jpg, poster-wildwest.jpg, poster-ferrari.jpg, poster-bodybuilder.jpg, poster-pirate.jpg |
| `assets/images/merch/` | tshirt-thike.jpg, tshirt-adibobs.jpg, tshirt-larceny-vuitton.jpg, tshirt-burglari.jpg, tshirt-roblex.jpg |
| `assets/images/learn/` | instructor-portrait.jpg, testimonial-1.jpg, testimonial-2.jpg, testimonial-3.jpg |
| `assets/images/appreciation/` | walid-photo.jpg |

---

## Task 1: Project Scaffold

**Files:**
- Create: entire folder structure + `.gitignore` + `README.md`

- [ ] **Step 1: Create folder structure**

```
Bobsite/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│       ├── home/
│       ├── books/
│       ├── posters/
│       ├── merch/
│       ├── learn/
│       └── appreciation/
```

Run in PowerShell from the `Bobsite` root:
```powershell
New-Item -ItemType Directory -Force assets/css, assets/js, assets/images/home, assets/images/books, assets/images/posters, assets/images/merch, assets/images/learn, assets/images/appreciation
```

Expected: directories created, no errors.

- [ ] **Step 2: Create `.gitignore`**

Create `Bobsite/.gitignore`:
```
.DS_Store
Thumbs.db
*.log
```

- [ ] **Step 3: Create `README.md`**

Create `Bobsite/README.md`:
```markdown
# The Robbery Store

Premium criminal aesthetics. Luxury. Crime. Legacy.

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to Settings → Pages
3. Set Source to `main` branch, root folder `/`
4. Site will be live at `https://<username>.github.io/<repo-name>/`

## Adding Images

Drop AI-generated images into the correct folders before deploying:

- `assets/images/home/` — hero-bg.jpg, logo.png, bob-portrait-hero.jpg
- `assets/images/books/` — book-cover-1.jpg through book-cover-5.jpg
- `assets/images/posters/` — poster-schopenhauer.jpg, poster-wildwest.jpg, poster-ferrari.jpg, poster-bodybuilder.jpg, poster-pirate.jpg
- `assets/images/merch/` — tshirt-thike.jpg, tshirt-adibobs.jpg, tshirt-larceny-vuitton.jpg, tshirt-burglari.jpg, tshirt-roblex.jpg
- `assets/images/learn/` — instructor-portrait.jpg, testimonial-1.jpg, testimonial-2.jpg, testimonial-3.jpg
- `assets/images/appreciation/` — walid-photo.jpg
```

- [ ] **Step 4: Init git and commit**

```bash
git init
git add .gitignore README.md
git commit -m "chore: init project scaffold"
```

---

## Task 2: Design System CSS

**Files:**
- Create: `assets/css/styles.css`

- [ ] **Step 1: Write the full stylesheet**

Create `assets/css/styles.css`:

```css
/* ─── Google Fonts ─────────────────────────────────────────── */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Inter:wght@300;400;500&display=swap');

/* ─── Variables ────────────────────────────────────────────── */
:root {
  --black: #000000;
  --white: #ffffff;
  --off-white: #e5e5e5;
  --gray: #888888;
  --dark-gray: #111111;
  --mid-gray: #222222;
  --border: rgba(255, 255, 255, 0.12);
  --font-serif: 'Playfair Display', Georgia, serif;
  --font-sans: 'Inter', system-ui, sans-serif;
  --max-width: 1200px;
  --nav-height: 64px;
}

/* ─── Reset ────────────────────────────────────────────────── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  background: var(--black);
  color: var(--off-white);
  font-family: var(--font-sans);
  font-size: 16px;
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}
a { color: inherit; text-decoration: none; }
img { display: block; width: 100%; object-fit: cover; }
ul { list-style: none; }

/* ─── Navigation ───────────────────────────────────────────── */
.nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  height: var(--nav-height);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 40px;
  background: rgba(0, 0, 0, 0.92);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
  z-index: 100;
}
.nav-wordmark {
  font-family: var(--font-serif);
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  white-space: nowrap;
}
.nav-links {
  display: flex;
  gap: 32px;
}
.nav-links a {
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--gray);
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--white); }
.nav-toggle {
  display: none;
  background: none;
  border: none;
  color: var(--white);
  font-size: 1.5rem;
  cursor: pointer;
}

/* ─── Page Wrapper ─────────────────────────────────────────── */
.page {
  padding-top: var(--nav-height);
  min-height: 100vh;
}

/* ─── Page Header ──────────────────────────────────────────── */
.page-header {
  padding: 80px 40px 48px;
  text-align: center;
  border-bottom: 1px solid var(--border);
}
.page-header h1 {
  font-family: var(--font-serif);
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 900;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--white);
}
.page-header p {
  margin-top: 12px;
  font-size: 0.875rem;
  letter-spacing: 0.08em;
  color: var(--gray);
  text-transform: uppercase;
}

/* ─── Hero ─────────────────────────────────────────────────── */
.hero {
  position: relative;
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 0 40px;
  overflow: hidden;
}
.hero-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  opacity: 0.35;
  z-index: 0;
}
.hero-content {
  position: relative;
  z-index: 1;
  max-width: 800px;
}
.hero-eyebrow {
  font-size: 0.7rem;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: var(--gray);
  margin-bottom: 24px;
}
.hero h1 {
  font-family: var(--font-serif);
  font-size: clamp(3rem, 10vw, 7rem);
  font-weight: 900;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: var(--white);
  line-height: 1;
  margin-bottom: 24px;
}
.hero-tagline {
  font-size: clamp(0.875rem, 2vw, 1.125rem);
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--off-white);
  margin-bottom: 48px;
}
.hero-statement {
  font-size: 0.9rem;
  line-height: 1.8;
  color: var(--gray);
  max-width: 560px;
  margin: 0 auto 48px;
}
.hero-ctas {
  display: flex;
  gap: 16px;
  justify-content: center;
  flex-wrap: wrap;
}

/* ─── Buttons ──────────────────────────────────────────────── */
.btn {
  display: inline-block;
  padding: 14px 32px;
  font-family: var(--font-sans);
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  cursor: pointer;
  transition: all 0.2s;
  border: 1px solid var(--white);
  background: transparent;
  color: var(--white);
}
.btn:hover {
  background: var(--white);
  color: var(--black);
}
.btn-primary {
  background: var(--white);
  color: var(--black);
}
.btn-primary:hover {
  background: transparent;
  color: var(--white);
}

/* ─── Product Grid ─────────────────────────────────────────── */
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1px;
  background: var(--border);
  max-width: var(--max-width);
  margin: 0 auto;
}
.product-card {
  background: var(--black);
  padding: 32px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.product-card:hover .product-img-wrap img {
  transform: scale(1.03);
}
.product-img-wrap {
  aspect-ratio: 3 / 4;
  overflow: hidden;
  background: var(--dark-gray);
  display: flex;
  align-items: center;
  justify-content: center;
}
.product-img-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}
.product-img-wrap.square { aspect-ratio: 1 / 1; }
.product-img-wrap.landscape { aspect-ratio: 4 / 3; }
.product-info { flex: 1; }
.product-label {
  font-size: 0.65rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--gray);
  margin-bottom: 6px;
}
.product-name {
  font-family: var(--font-serif);
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 8px;
}
.product-desc {
  font-size: 0.8rem;
  color: var(--gray);
  line-height: 1.6;
  margin-bottom: 12px;
}
.product-price {
  font-size: 0.85rem;
  font-weight: 500;
  letter-spacing: 0.05em;
  color: var(--off-white);
}
.product-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 16px;
  border-top: 1px solid var(--border);
}

/* ─── Section ──────────────────────────────────────────────── */
.section {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 80px 40px;
}
.section-title {
  font-family: var(--font-serif);
  font-size: clamp(1.5rem, 4vw, 2.5rem);
  font-weight: 700;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: var(--white);
  margin-bottom: 40px;
}
.section-title.centered { text-align: center; }
.divider {
  border: none;
  border-top: 1px solid var(--border);
}

/* ─── Learn page ───────────────────────────────────────────── */
.program-intro {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}
.program-intro-img {
  aspect-ratio: 3 / 4;
  background: var(--dark-gray);
  overflow: hidden;
}
.program-intro-img img { width: 100%; height: 100%; object-fit: cover; }
.program-intro-text p {
  font-size: 1rem;
  line-height: 1.9;
  color: var(--gray);
  margin-bottom: 20px;
}

.curriculum-list { display: flex; flex-direction: column; gap: 1px; background: var(--border); }
.curriculum-item {
  background: var(--black);
  padding: 32px 40px;
  display: flex;
  gap: 32px;
  align-items: flex-start;
}
.curriculum-number {
  font-family: var(--font-serif);
  font-size: 2.5rem;
  font-weight: 900;
  color: var(--mid-gray);
  line-height: 1;
  min-width: 60px;
}
.curriculum-content h3 {
  font-family: var(--font-serif);
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 8px;
  letter-spacing: 0.02em;
}
.curriculum-content p { font-size: 0.875rem; color: var(--gray); line-height: 1.7; }

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1px;
  background: var(--border);
}
.testimonial {
  background: var(--black);
  padding: 40px;
}
.testimonial-img {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: var(--dark-gray);
  overflow: hidden;
  margin-bottom: 20px;
}
.testimonial-img img { width: 100%; height: 100%; object-fit: cover; }
.testimonial-quote {
  font-size: 0.9rem;
  line-height: 1.8;
  color: var(--gray);
  font-style: italic;
  margin-bottom: 20px;
}
.testimonial-author {
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--off-white);
}

.pricing-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1px;
  background: var(--border);
}
.pricing-card {
  background: var(--black);
  padding: 48px 40px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}
.pricing-card.featured { background: var(--dark-gray); }
.pricing-tier {
  font-size: 0.7rem;
  font-weight: 500;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--gray);
}
.pricing-price {
  font-family: var(--font-serif);
  font-size: 3rem;
  font-weight: 900;
  color: var(--white);
  line-height: 1;
}
.pricing-price span { font-size: 1rem; font-weight: 400; color: var(--gray); }
.pricing-features {
  display: flex;
  flex-direction: column;
  gap: 12px;
  flex: 1;
}
.pricing-features li {
  font-size: 0.8rem;
  color: var(--gray);
  padding-left: 16px;
  position: relative;
}
.pricing-features li::before {
  content: '—';
  position: absolute;
  left: 0;
  color: var(--mid-gray);
}
.pricing-cta { margin-top: auto; }

/* ─── Appreciation page ────────────────────────────────────── */
.appreciation-hero {
  padding: 120px 40px 80px;
  text-align: center;
  max-width: 720px;
  margin: 0 auto;
}
.appreciation-hero h1 {
  font-family: var(--font-serif);
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 900;
  color: var(--white);
  margin-bottom: 32px;
}
.appreciation-hero p {
  font-size: 1rem;
  line-height: 2;
  color: var(--gray);
  margin-bottom: 20px;
}
.appreciation-photo {
  max-width: 400px;
  margin: 60px auto;
  aspect-ratio: 1 / 1;
  background: var(--dark-gray);
  overflow: hidden;
}
.appreciation-photo img { width: 100%; height: 100%; object-fit: cover; }
.appreciation-signature {
  text-align: center;
  padding: 60px 40px;
  border-top: 1px solid var(--border);
}
.appreciation-signature p {
  font-family: var(--font-serif);
  font-size: 1.5rem;
  font-style: italic;
  color: var(--off-white);
}

/* ─── Modal ────────────────────────────────────────────────── */
.modal {
  position: fixed;
  inset: 0;
  z-index: 999;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s;
}
.modal.open {
  opacity: 1;
  pointer-events: all;
}
.modal-backdrop {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.85);
  cursor: pointer;
}
.modal-box {
  position: relative;
  background: var(--dark-gray);
  border: 1px solid var(--border);
  padding: 60px 80px;
  text-align: center;
  max-width: 480px;
  width: 90%;
}
.modal-text {
  font-family: var(--font-serif);
  font-size: 2rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 32px;
  letter-spacing: 0.02em;
}
.modal-subtext {
  font-size: 0.8rem;
  color: var(--gray);
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 32px;
}

/* ─── Footer ───────────────────────────────────────────────── */
.footer {
  border-top: 1px solid var(--border);
  padding: 40px;
  text-align: center;
  font-size: 0.75rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--mid-gray);
  margin-top: 80px;
}

/* ─── Responsive ───────────────────────────────────────────── */
@media (max-width: 768px) {
  .nav { padding: 0 20px; }
  .nav-links { display: none; flex-direction: column; position: fixed; top: var(--nav-height); left: 0; right: 0; background: var(--black); border-bottom: 1px solid var(--border); padding: 24px; gap: 20px; }
  .nav-links.open { display: flex; }
  .nav-toggle { display: block; }
  .hero { padding: 0 20px; }
  .product-grid { grid-template-columns: 1fr 1fr; }
  .program-intro { grid-template-columns: 1fr; gap: 40px; }
  .testimonials-grid { grid-template-columns: 1fr; }
  .pricing-grid { grid-template-columns: 1fr; }
  .section { padding: 60px 20px; }
  .page-header { padding: 60px 20px 32px; }
  .modal-box { padding: 40px 24px; }
}
@media (max-width: 480px) {
  .product-grid { grid-template-columns: 1fr; }
}
```

- [ ] **Step 2: Commit**

```bash
git add assets/css/styles.css
git commit -m "feat: add complete design system CSS"
```

---

## Task 3: Modal JavaScript

**Files:**
- Create: `assets/js/main.js`

- [ ] **Step 1: Write main.js**

Create `assets/js/main.js`:

```js
document.addEventListener('DOMContentLoaded', () => {
  const modal = document.getElementById('robbery-modal');
  if (!modal) return;

  const backdrop = modal.querySelector('.modal-backdrop');
  const closeBtn = modal.querySelector('.modal-close');

  function openModal() {
    modal.classList.add('open');
    modal.setAttribute('aria-hidden', 'false');
    document.body.style.overflow = 'hidden';
  }

  function closeModal() {
    modal.classList.remove('open');
    modal.setAttribute('aria-hidden', 'true');
    document.body.style.overflow = '';
  }

  document.querySelectorAll('[data-rob]').forEach(btn => {
    btn.addEventListener('click', openModal);
  });

  backdrop.addEventListener('click', closeModal);
  closeBtn.addEventListener('click', closeModal);

  document.addEventListener('keydown', e => {
    if (e.key === 'Escape') closeModal();
  });

  // Mobile nav toggle
  const toggle = document.querySelector('.nav-toggle');
  const navLinks = document.querySelector('.nav-links');
  if (toggle && navLinks) {
    toggle.addEventListener('click', () => {
      navLinks.classList.toggle('open');
    });
  }
});
```

- [ ] **Step 2: Commit**

```bash
git add assets/js/main.js
git commit -m "feat: add modal JS and mobile nav toggle"
```

---

## Task 4: Home Page

**Files:**
- Create: `index.html`

- [ ] **Step 1: Write index.html**

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>The Robbery Store — Luxury. Crime. Legacy.</title>
  <link rel="stylesheet" href="./assets/css/styles.css">
</head>
<body>

  <nav class="nav">
    <a href="./index.html" class="nav-wordmark">The Robbery Store</a>
    <ul class="nav-links">
      <li><a href="./books.html">Books</a></li>
      <li><a href="./posters.html">Posters</a></li>
      <li><a href="./merch.html">Merch</a></li>
      <li><a href="./learn-to-rob.html">Learn to Rob</a></li>
      <li><a href="./appreciation.html">Appreciation</a></li>
    </ul>
    <button class="nav-toggle" aria-label="Toggle menu">&#9776;</button>
  </nav>

  <main class="page">
    <section class="hero">
      <img class="hero-bg" src="./assets/images/home/hero-bg.jpg" alt="">
      <div class="hero-content">
        <p class="hero-eyebrow">Est. Since the Beginning of Time</p>
        <h1>The Robbery Store</h1>
        <p class="hero-tagline">Luxury &nbsp;·&nbsp; Crime &nbsp;·&nbsp; Legacy</p>
        <p class="hero-statement">
          The Robbery Store is the world's foremost authority on premium criminal aesthetics.
          Founded on the unshakeable principles of acquisition, redistribution, and unapologetic style,
          we offer a curated selection of literature, fine art, and apparel for the discerning outlaw.
        </p>
        <div class="hero-ctas">
          <a href="./books.html" class="btn btn-primary">Shop Books</a>
          <a href="./posters.html" class="btn">Shop Prints</a>
          <a href="./merch.html" class="btn">Shop Merch</a>
        </div>
      </div>
    </section>

    <section class="section" style="text-align:center; border-top: 1px solid var(--border);">
      <p style="font-size:0.7rem; letter-spacing:0.3em; text-transform:uppercase; color:var(--gray); margin-bottom:16px;">The Collection</p>
      <h2 class="section-title centered">Everything a Criminal Needs.</h2>
      <p style="max-width:560px; margin:0 auto; color:var(--gray); font-size:0.9rem; line-height:1.9;">
        From the literature that started a movement, to the prints that hang in the finest lairs,
        to the apparel that says everything without saying a word — The Robbery Store has it all.
      </p>
      <div style="display:flex; gap:40px; justify-content:center; margin-top:48px; flex-wrap:wrap;">
        <a href="./books.html" style="display:flex; flex-direction:column; align-items:center; gap:12px; color:var(--gray); font-size:0.75rem; letter-spacing:0.15em; text-transform:uppercase; transition:color 0.2s;">
          <span style="font-family:var(--font-serif); font-size:2.5rem; color:var(--white);">I.</span>
          The Literature
        </a>
        <a href="./posters.html" style="display:flex; flex-direction:column; align-items:center; gap:12px; color:var(--gray); font-size:0.75rem; letter-spacing:0.15em; text-transform:uppercase; transition:color 0.2s;">
          <span style="font-family:var(--font-serif); font-size:2.5rem; color:var(--white);">II.</span>
          The Prints
        </a>
        <a href="./merch.html" style="display:flex; flex-direction:column; align-items:center; gap:12px; color:var(--gray); font-size:0.75rem; letter-spacing:0.15em; text-transform:uppercase; transition:color 0.2s;">
          <span style="font-family:var(--font-serif); font-size:2.5rem; color:var(--white);">III.</span>
          The Collection
        </a>
        <a href="./learn-to-rob.html" style="display:flex; flex-direction:column; align-items:center; gap:12px; color:var(--gray); font-size:0.75rem; letter-spacing:0.15em; text-transform:uppercase; transition:color 0.2s;">
          <span style="font-family:var(--font-serif); font-size:2.5rem; color:var(--white);">IV.</span>
          The Program
        </a>
      </div>
    </section>

    <footer class="footer">
      © The Robbery Store. All rights redistributed.
    </footer>
  </main>

  <div id="robbery-modal" class="modal" aria-hidden="true">
    <div class="modal-backdrop"></div>
    <div class="modal-box">
      <p class="modal-text">You have been robbed.</p>
      <p class="modal-subtext">Thank you for your contribution.</p>
      <button class="modal-close btn">Noted.</button>
    </div>
  </div>

  <script src="./assets/js/main.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `index.html` directly in a browser (double-click or `start index.html` in PowerShell).
Expected:
- All-black background
- Nav with wordmark left, links right
- Large "THE ROBBERY STORE" hero text
- Three CTA buttons
- No console errors

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add home page"
```

---

## Task 5: Books Page

**Files:**
- Create: `books.html`

- [ ] **Step 1: Write books.html**

Create `books.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Books — The Robbery Store</title>
  <link rel="stylesheet" href="./assets/css/styles.css">
</head>
<body>

  <nav class="nav">
    <a href="./index.html" class="nav-wordmark">The Robbery Store</a>
    <ul class="nav-links">
      <li><a href="./books.html">Books</a></li>
      <li><a href="./posters.html">Posters</a></li>
      <li><a href="./merch.html">Merch</a></li>
      <li><a href="./learn-to-rob.html">Learn to Rob</a></li>
      <li><a href="./appreciation.html">Appreciation</a></li>
    </ul>
    <button class="nav-toggle" aria-label="Toggle menu">&#9776;</button>
  </nav>

  <main class="page">
    <header class="page-header">
      <h1>The Literature</h1>
      <p>Essential Reading for the Modern Criminal Mind</p>
    </header>

    <div class="product-grid">

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/books/book-cover-1.jpg" alt="The Art of the Heist" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Hardcover — First Edition</p>
          <h2 class="product-name">The Art of the Heist</h2>
          <p class="product-desc">The seminal work. A masterclass in precision, patience, and the clean getaway. Required reading for anyone serious about the craft.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$34.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/books/book-cover-2.jpg" alt="Steal Your Way to the Top" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Hardcover — Second Edition</p>
          <h2 class="product-name">Steal Your Way to the Top</h2>
          <p class="product-desc">A motivational guide for those who refuse to wait for opportunity. It arrives. Whether you were invited or not.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$29.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/books/book-cover-3.jpg" alt="The Robbery Manifesto" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Hardcover — Limited Print</p>
          <h2 class="product-name">The Robbery Manifesto</h2>
          <p class="product-desc">The definitive philosophical text. Dense. Uncompromising. Banned in several municipalities.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$39.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/books/book-cover-4.jpg" alt="365 Days of Larceny" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Paperback — Daily Edition</p>
          <h2 class="product-name">365 Days of Larceny</h2>
          <p class="product-desc">One lesson per day. One year of transformation. By December, you will be unrecognizable to law enforcement.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$24.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/books/book-cover-5.jpg" alt="The Grand Collection: Volume I" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Collector's Box Set — Vol. I</p>
          <h2 class="product-name">The Grand Collection: Volume I</h2>
          <p class="product-desc">All four works in a single leather-bound slipcased edition. For the collector who takes their crimes seriously.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$119.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

    </div>

    <footer class="footer">
      © The Robbery Store. All rights redistributed.
    </footer>
  </main>

  <div id="robbery-modal" class="modal" aria-hidden="true">
    <div class="modal-backdrop"></div>
    <div class="modal-box">
      <p class="modal-text">You have been robbed.</p>
      <p class="modal-subtext">Thank you for your contribution.</p>
      <button class="modal-close btn">Noted.</button>
    </div>
  </div>

  <script src="./assets/js/main.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `books.html`. Expected: 5 product cards in a grid, each with a dark placeholder box (image area), title, description, price, and "Add to Cart" button. Clicking "Add to Cart" opens the modal.

- [ ] **Step 3: Commit**

```bash
git add books.html
git commit -m "feat: add books page"
```

---

## Task 6: Posters Page

**Files:**
- Create: `posters.html`

- [ ] **Step 1: Write posters.html**

Create `posters.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Posters — The Robbery Store</title>
  <link rel="stylesheet" href="./assets/css/styles.css">
</head>
<body>

  <nav class="nav">
    <a href="./index.html" class="nav-wordmark">The Robbery Store</a>
    <ul class="nav-links">
      <li><a href="./books.html">Books</a></li>
      <li><a href="./posters.html">Posters</a></li>
      <li><a href="./merch.html">Merch</a></li>
      <li><a href="./learn-to-rob.html">Learn to Rob</a></li>
      <li><a href="./appreciation.html">Appreciation</a></li>
    </ul>
    <button class="nav-toggle" aria-label="Toggle menu">&#9776;</button>
  </nav>

  <main class="page">
    <header class="page-header">
      <h1>The Prints</h1>
      <p>Fine Art for the Criminally Discerning</p>
    </header>

    <div class="product-grid">

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/posters/poster-schopenhauer.jpg" alt="The Philosopher" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Limited Edition — 50 Prints</p>
          <h2 class="product-name">The Philosopher</h2>
          <p class="product-desc">"Property is merely that which has not yet been redistributed." — Oil on canvas aesthetic. For the intellectually criminal.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$89.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/posters/poster-wildwest.jpg" alt="The Outlaw" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Collector's Edition — Numbered</p>
          <h2 class="product-name">The Outlaw</h2>
          <p class="product-desc">Wanted in 47 states. Available here exclusively. A tribute to the golden age of unapologetic crime.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$79.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/posters/poster-ferrari.jpg" alt="The Hustle" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Premium Edition — Giclée Print</p>
          <h2 class="product-name">The Hustle</h2>
          <p class="product-desc">"The road to wealth is paved with borrowed assets." Speed. Style. No alibi required.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$99.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/posters/poster-bodybuilder.jpg" alt="Robbery Gains" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Motivational Series — Vol. IV</p>
          <h2 class="product-name">Robbery Gains</h2>
          <p class="product-desc">No pain. No gain. No alibi. The only gains program endorsed by Robbery Bob himself.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$69.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap">
          <img src="./assets/images/posters/poster-pirate.jpg" alt="The Captain" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Maritime Collection — Signed</p>
          <h2 class="product-name">The Captain</h2>
          <p class="product-desc">All seas are international waters. All wealth is communal. The Captain takes what the ocean provides.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$89.99</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

    </div>

    <footer class="footer">
      © The Robbery Store. All rights redistributed.
    </footer>
  </main>

  <div id="robbery-modal" class="modal" aria-hidden="true">
    <div class="modal-backdrop"></div>
    <div class="modal-box">
      <p class="modal-text">You have been robbed.</p>
      <p class="modal-subtext">Thank you for your contribution.</p>
      <button class="modal-close btn">Noted.</button>
    </div>
  </div>

  <script src="./assets/js/main.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `posters.html`. Expected: 5 poster cards, each card's image area shows a dark placeholder until images are added, modal fires on "Add to Cart."

- [ ] **Step 3: Commit**

```bash
git add posters.html
git commit -m "feat: add posters page"
```

---

## Task 7: Merch Page

**Files:**
- Create: `merch.html`

- [ ] **Step 1: Write merch.html**

Create `merch.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Merch — The Robbery Store</title>
  <link rel="stylesheet" href="./assets/css/styles.css">
</head>
<body>

  <nav class="nav">
    <a href="./index.html" class="nav-wordmark">The Robbery Store</a>
    <ul class="nav-links">
      <li><a href="./books.html">Books</a></li>
      <li><a href="./posters.html">Posters</a></li>
      <li><a href="./merch.html">Merch</a></li>
      <li><a href="./learn-to-rob.html">Learn to Rob</a></li>
      <li><a href="./appreciation.html">Appreciation</a></li>
    </ul>
    <button class="nav-toggle" aria-label="Toggle menu">&#9776;</button>
  </nav>

  <main class="page">
    <header class="page-header">
      <h1>The Collection</h1>
      <p>Wear Your Convictions</p>
    </header>

    <div class="product-grid">

      <article class="product-card">
        <div class="product-img-wrap square">
          <img src="./assets/images/merch/tshirt-thike.jpg" alt="Thiké Tee" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Premium Cotton — Unisex</p>
          <h2 class="product-name">Thiké™</h2>
          <p class="product-desc">Just Take It. The original sportswear of the criminal class. Engineered for speed, discretion, and maximum style.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$65.00</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap square">
          <img src="./assets/images/merch/tshirt-adibobs.jpg" alt="Adibobs Tee" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Premium Cotton — Unisex</p>
          <h2 class="product-name">Adibobs™</h2>
          <p class="product-desc">Impossible Is Nothing. So Is Your Security System. Three bars. Infinite potential. Zero evidence.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$65.00</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap square">
          <img src="./assets/images/merch/tshirt-larceny-vuitton.jpg" alt="Larceny Vuitton Tee" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Premium Cotton — Unisex</p>
          <h2 class="product-name">Larceny Vuitton™</h2>
          <p class="product-desc">A Journey of a Thousand Miles Begins With One Stolen Step. The monogram that says everything without saying anything admissible.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$65.00</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap square">
          <img src="./assets/images/merch/tshirt-burglari.jpg" alt="Burglari Tee" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Premium Cotton — Unisex</p>
          <h2 class="product-name">Burglari™</h2>
          <p class="product-desc">Jewels Are For Those Who Dare. Italian craftsmanship meets criminal ambition. Worn by those who take the finest things seriously.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$65.00</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

      <article class="product-card">
        <div class="product-img-wrap square">
          <img src="./assets/images/merch/tshirt-roblex.jpg" alt="Roblex Tee" loading="lazy">
        </div>
        <div class="product-info">
          <p class="product-label">Premium Cotton — Unisex</p>
          <h2 class="product-name">Roblex™</h2>
          <p class="product-desc">Oyster Perpetual. Permanently Yours. Precision engineering. Unwavering conviction. A crown that was always meant to be taken.</p>
        </div>
        <div class="product-footer">
          <span class="product-price">$65.00</span>
          <button class="btn" data-rob>Add to Cart</button>
        </div>
      </article>

    </div>

    <footer class="footer">
      © The Robbery Store. All rights redistributed.
    </footer>
  </main>

  <div id="robbery-modal" class="modal" aria-hidden="true">
    <div class="modal-backdrop"></div>
    <div class="modal-box">
      <p class="modal-text">You have been robbed.</p>
      <p class="modal-subtext">Thank you for your contribution.</p>
      <button class="modal-close btn">Noted.</button>
    </div>
  </div>

  <script src="./assets/js/main.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `merch.html`. Expected: 5 T-shirt cards with square image aspect ratios, brand perversion names, slogans, and working modal on "Add to Cart."

- [ ] **Step 3: Commit**

```bash
git add merch.html
git commit -m "feat: add merch page"
```

---

## Task 8: Learn to Rob with Bob Page

**Files:**
- Create: `learn-to-rob.html`

- [ ] **Step 1: Write learn-to-rob.html**

Create `learn-to-rob.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Learn to Rob with Bob — The Robbery Store</title>
  <link rel="stylesheet" href="./assets/css/styles.css">
</head>
<body>

  <nav class="nav">
    <a href="./index.html" class="nav-wordmark">The Robbery Store</a>
    <ul class="nav-links">
      <li><a href="./books.html">Books</a></li>
      <li><a href="./posters.html">Posters</a></li>
      <li><a href="./merch.html">Merch</a></li>
      <li><a href="./learn-to-rob.html">Learn to Rob</a></li>
      <li><a href="./appreciation.html">Appreciation</a></li>
    </ul>
    <button class="nav-toggle" aria-label="Toggle menu">&#9776;</button>
  </nav>

  <main class="page">
    <header class="page-header">
      <h1>Learn to Rob with Bob</h1>
      <p>The World's Premier Robbery Mentorship Program</p>
    </header>

    <!-- About -->
    <div class="section">
      <div class="program-intro">
        <div class="program-intro-img">
          <img src="./assets/images/learn/instructor-portrait.jpg" alt="Robbery Bob — Head Instructor" loading="lazy">
        </div>
        <div class="program-intro-text">
          <p class="product-label" style="margin-bottom:16px;">About the Program</p>
          <h2 class="section-title">From Amateur to Architect.</h2>
          <p>Most people approach robbery with enthusiasm and no infrastructure. They improvise. They hesitate. They get caught.</p>
          <p>Learn to Rob with Bob is different. Over four intensive modules, you will develop the situational awareness, technical mastery, and psychological composure of a seasoned professional. Bob has distilled decades of field experience into a curriculum that is at once rigorous, practical, and deeply transformative.</p>
          <p>This is not a course. It is a calling.</p>
          <a href="#pricing" class="btn btn-primary" style="margin-top:16px;">View Enrollment Options</a>
        </div>
      </div>
    </div>

    <hr class="divider">

    <!-- Curriculum -->
    <div class="section">
      <h2 class="section-title centered">The Curriculum</h2>
      <div class="curriculum-list">

        <div class="curriculum-item">
          <span class="curriculum-number">01</span>
          <div class="curriculum-content">
            <h3>Target Identification &amp; Assessment</h3>
            <p>Learn to read a room, a building, and a person. Understand vulnerability vectors, timing windows, and the difference between a target and a trap. By the end of this module, every environment you enter will speak to you in the language of opportunity.</p>
          </div>
        </div>

        <div class="curriculum-item">
          <span class="curriculum-number">02</span>
          <div class="curriculum-content">
            <h3>The Approach — Confidence, Timing &amp; Disguise</h3>
            <p>Ninety percent of a successful operation happens before you enter the building. Master the psychology of presence: how to move with purpose, when to blend in and when to stand out, and how disguise is not a costume — it is a mindset.</p>
          </div>
        </div>

        <div class="curriculum-item">
          <span class="curriculum-number">03</span>
          <div class="curriculum-content">
            <h3>Execution &amp; Improvisation</h3>
            <p>Plans fail. Professionals adapt. This module covers real-time decision-making, contingency management, and the ability to remain calm when everything deviates from the plan. A true craftsman is not thrown by chaos — they harvest it.</p>
          </div>
        </div>

        <div class="curriculum-item">
          <span class="curriculum-number">04</span>
          <div class="curriculum-content">
            <h3>The Clean Getaway</h3>
            <p>The job is not done when you leave the building. It is done when no one knows you were there. Learn extraction routes, evidence management, and the long game of maintaining a life that never looks out of place. The final module. The most important one.</p>
          </div>
        </div>

      </div>
    </div>

    <hr class="divider">

    <!-- Testimonials -->
    <div class="section">
      <h2 class="section-title centered">What Our Graduates Say</h2>
      <div class="testimonials-grid">

        <div class="testimonial">
          <div class="testimonial-img">
            <img src="./assets/images/learn/testimonial-1.jpg" alt="Ahmed K." loading="lazy">
          </div>
          <p class="testimonial-quote">"Before Bob's program, I was leaving a trail a mile wide. Now? Nothing. Not even a shadow. My clearance rate has dropped to zero and I've never felt more professional."</p>
          <p class="testimonial-author">Ahmed K. — Class of 2023</p>
        </div>

        <div class="testimonial">
          <div class="testimonial-img">
            <img src="./assets/images/learn/testimonial-2.jpg" alt="Mariam S." loading="lazy">
          </div>
          <p class="testimonial-quote">"I came in with ambition and left with a skill set the world was not ready for. Module 2 alone changed how I see every room I walk into. Permanently."</p>
          <p class="testimonial-author">Mariam S. — Class of 2024</p>
        </div>

        <div class="testimonial">
          <div class="testimonial-img">
            <img src="./assets/images/learn/testimonial-3.jpg" alt="Omar T." loading="lazy">
          </div>
          <p class="testimonial-quote">"The curriculum changed my life. The getaway module alone was worth the full tuition. I cannot say more than that. For legal reasons."</p>
          <p class="testimonial-author">Omar T. — Class of 2023</p>
        </div>

      </div>
    </div>

    <hr class="divider">

    <!-- Pricing -->
    <div class="section" id="pricing">
      <h2 class="section-title centered">Enrollment Tiers</h2>
      <div class="pricing-grid">

        <div class="pricing-card">
          <p class="pricing-tier">Apprentice</p>
          <p class="pricing-price">$299<span>/mo</span></p>
          <ul class="pricing-features">
            <li>Modules 01 &amp; 02</li>
            <li>Private Community Access</li>
            <li>Monthly Group Q&amp;A with Bob</li>
            <li>Digital Welcome Pack</li>
          </ul>
          <div class="pricing-cta">
            <button class="btn" style="width:100%" data-rob>Enroll Now</button>
          </div>
        </div>

        <div class="pricing-card featured">
          <p class="pricing-tier">Associate</p>
          <p class="pricing-price">$599<span>/mo</span></p>
          <ul class="pricing-features">
            <li>All 4 Modules</li>
            <li>Monthly 1:1 Coaching with Bob</li>
            <li>Priority Community Access</li>
            <li>Field Manual PDF (Classified)</li>
            <li>Certificate of Completion</li>
          </ul>
          <div class="pricing-cta">
            <button class="btn btn-primary" style="width:100%" data-rob>Enroll Now</button>
          </div>
        </div>

        <div class="pricing-card">
          <p class="pricing-tier">Master Criminal</p>
          <p class="pricing-price">$1,299<span>/mo</span></p>
          <ul class="pricing-features">
            <li>Everything in Associate</li>
            <li>Weekly 1:1 with Bob</li>
            <li>Lifetime Program Access</li>
            <li>Custom Heist Blueprint (Bespoke)</li>
            <li>Emergency Hotline Access</li>
          </ul>
          <div class="pricing-cta">
            <button class="btn" style="width:100%" data-rob>Enroll Now</button>
          </div>
        </div>

      </div>
    </div>

    <footer class="footer">
      © The Robbery Store. All rights redistributed.
    </footer>
  </main>

  <div id="robbery-modal" class="modal" aria-hidden="true">
    <div class="modal-backdrop"></div>
    <div class="modal-box">
      <p class="modal-text">You have been robbed.</p>
      <p class="modal-subtext">Thank you for your contribution.</p>
      <button class="modal-close btn">Noted.</button>
    </div>
  </div>

  <script src="./assets/js/main.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `learn-to-rob.html`. Expected: instructor intro section, 4 curriculum items stacked with large numbers, 3 testimonial cards, 3 pricing cards (middle one slightly lighter background), all "Enroll Now" buttons trigger modal.

- [ ] **Step 3: Commit**

```bash
git add learn-to-rob.html
git commit -m "feat: add learn to rob with bob page"
```

---

## Task 9: Appreciation Page

**Files:**
- Create: `appreciation.html`

- [ ] **Step 1: Write appreciation.html**

Create `appreciation.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Appreciation — The Robbery Store</title>
  <link rel="stylesheet" href="./assets/css/styles.css">
</head>
<body>

  <nav class="nav">
    <a href="./index.html" class="nav-wordmark">The Robbery Store</a>
    <ul class="nav-links">
      <li><a href="./books.html">Books</a></li>
      <li><a href="./posters.html">Posters</a></li>
      <li><a href="./merch.html">Merch</a></li>
      <li><a href="./learn-to-rob.html">Learn to Rob</a></li>
      <li><a href="./appreciation.html">Appreciation</a></li>
    </ul>
    <button class="nav-toggle" aria-label="Toggle menu">&#9776;</button>
  </nav>

  <main class="page">

    <div class="appreciation-hero">
      <p class="product-label" style="margin-bottom:24px;">A Word From the Team</p>
      <h1>For Walid.</h1>

      <p>
        Okay, we're going to break character for a second.
      </p>
      <p>
        This whole thing — the books, the posters, the mentorship program, the fake brand — none of it exists without one person being an incredibly good sport about it.
      </p>
      <p>
        Walid, you have been the subject of more jokes, more bits, more fictional criminal enterprises than any one person should reasonably tolerate. And you have taken every single one of them with grace, humor, and a level of self-awareness that is genuinely rare.
      </p>
      <p>
        The Robbery Bob lore started as a small joke between friends. Then came the nickname. Then came the book. And now, apparently, there's a whole store.
      </p>
      <p>
        The fact that you find this as funny as we do — that you're not just tolerating the bit but actively enjoying it — says everything about who you are. You're the kind of person who makes life more fun just by being in it.
      </p>
      <p>
        This store is a monument to that. Built entirely out of love, respect, and the sincere belief that you are the most robbery-coded person any of us have ever met.
      </p>
      <p>
        Thank you for being a legend. Thank you for the laughs. Thank you for not pressing charges.
      </p>
    </div>

    <div class="appreciation-photo">
      <img src="./assets/images/appreciation/walid-photo.jpg" alt="Walid" loading="lazy">
    </div>

    <div class="appreciation-signature">
      <p>— With love, from everyone who has ever called you Robbery Bob.</p>
    </div>

    <footer class="footer">
      © The Robbery Store. All rights redistributed.
    </footer>
  </main>

  <script src="./assets/js/main.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `appreciation.html`. Expected: clean centered text, warm tone, no "Add to Cart" buttons. Photo placeholder visible as dark square. Nav still present.

- [ ] **Step 3: Commit**

```bash
git add appreciation.html
git commit -m "feat: add appreciation page for walid"
```

---

## Task 10: GitHub Pages Deploy

**Files:**
- No new files needed

- [ ] **Step 1: Create GitHub repo**

On GitHub, create a new public repository (e.g. `robbery-store`). Do NOT initialize with a README (you already have one).

- [ ] **Step 2: Push to GitHub**

```bash
git remote add origin https://github.com/<your-username>/robbery-store.git
git branch -M main
git push -u origin main
```

Replace `<your-username>` with your actual GitHub username.

- [ ] **Step 3: Enable GitHub Pages**

1. Go to the repo on GitHub
2. Settings → Pages
3. Source: Deploy from a branch
4. Branch: `main`, folder: `/ (root)`
5. Click Save

- [ ] **Step 4: Verify deployment**

Wait ~60 seconds, then visit:
`https://<your-username>.github.io/robbery-store/`

Expected: Home page loads, nav works, all 6 pages navigate correctly.

- [ ] **Step 5: Add images and redeploy**

Once AI-generated images are ready, copy them into the correct `assets/images/` subfolders using the exact filenames from the image manifest in the spec. Then:

```bash
git add assets/images/
git commit -m "feat: add product images"
git push
```

GitHub Pages redeploys automatically within ~60 seconds.

---

## Self-Review Checklist

- [x] **Spec coverage:** Home ✓, Books ✓, Posters (all 5 named) ✓, Merch (all 5 brand perversions) ✓, Learn to Rob (curriculum, testimonials, pricing) ✓, Appreciation ✓, Image manifest ✓, Modal ✓, GitHub Pages ✓
- [x] **No placeholders:** All copy is written, all HTML is complete, all CSS is complete
- [x] **Type consistency:** `data-rob` attribute used consistently across all pages for modal trigger; `#robbery-modal` id consistent; CSS class names consistent across pages
