# The Robbery Store — Design Spec
**Date:** 2026-05-13

---

## Overview

A premium static joke-brand website dedicated to "Robbery Bob" — a running gag among friends. The humor comes entirely from commitment to the bit: the site looks and feels like a real luxury brand (think Supreme, Celine, A-COLD-WALL) but the product is completely absurd. No winking at the camera except on the Appreciation page.

Built as a static multi-page site hosted on GitHub Pages. No backend, no framework — pure HTML/CSS/JS.

---

## Site Structure

| File | Page |
|------|------|
| `index.html` | Home / Landing |
| `books.html` | Books |
| `posters.html` | Posters |
| `merch.html` | Merch |
| `learn-to-rob.html` | Learn to Rob with Bob |
| `appreciation.html` | Appreciation (Walid) |

---

## Design System

- **Background:** Pure black (`#000000`)
- **Text:** White (`#ffffff`) and off-white (`#e5e5e5`)
- **Accent:** Subtle white borders, no color accents
- **Typography:** Sharp editorial font — a premium serif (e.g. Playfair Display) for headings, clean sans-serif (e.g. Inter) for body
- **Layout:** Lots of whitespace, centered content, minimal decoration
- **Tone:** Dead serious. No jokes in the copy — the copy IS the joke.
- **Buttons:** "Add to Cart", "Enroll Now", etc. — do nothing or trigger a joke modal ("You have been robbed.")

---

## Navigation

Persistent top nav across all pages:
- **Left:** "THE ROBBERY STORE" wordmark
- **Right:** Books | Posters | Merch | Learn to Rob | Appreciation

---

## Pages

### Home (`index.html`)
- Full-bleed hero with dramatic background image
- Large centered headline: "THE ROBBERY STORE"
- Tagline: something like "Luxury. Crime. Legacy."
- CTA buttons linking to shop sections
- Brief brand statement paragraph (written in dead-serious brand voice)

### Books (`books.html`)
- Page headline: "THE LITERATURE"
- Grid of 5 book cards: cover image, title, description, fake price
- Each card has an "Add to Cart" button
- 5 Robbery Bob book covers (AI-generated)

### Posters (`posters.html`)
- Page headline: "THE PRINTS"
- Gallery grid of 5 posters, each with title, edition info, fake price, "Add to Cart"
- **Poster 1:** Walid as Schopenhauer — serious philosophical portrait with a robbery quote
- **Poster 2:** Walid as a Wild West thief — wanted poster / outlaw aesthetic
- **Poster 3:** Walid on a Ferrari — luxury hustle quote, aspirational criminal energy
- **Poster 4:** Walid as a bodybuilder — gym poster style, tagline: "Robbery Gains"
- **Poster 5:** Walid as a pirate — classic maritime art style

### Merch (`merch.html`)
- Page headline: "THE COLLECTION"
- Product grid of 5 T-shirts — each a robbery-inspired perversion of a real brand name/logo
- Examples: "Thiké" (Nike), "Adibobs" (Adidas), "Larceny Vuitton" (Louis Vuitton), "Burglari" (Bulgari), "Roblex" (Rolex)
- Each item: mockup image, perverted brand name, fake price, "Add to Cart"

### Learn to Rob with Bob (`learn-to-rob.html`)
- Page headline: "LEARN TO ROB WITH BOB"
- Subheadline: "The World's Premier Robbery Mentorship Program"
- Sections:
  - **About the Program** — serious description of what you'll "learn"
  - **Curriculum** — 3–4 fake modules (e.g. "Module 1: Identifying Your Target", "Module 2: The Clean Getaway")
  - **Testimonials** — 3 fake student quotes with headshots
  - **Pricing Tiers** — 3 tiers (e.g. Apprentice / Associate / Master Criminal) with fake features and prices
  - **Enroll Now** CTA button (triggers joke modal or does nothing)

### Appreciation (`appreciation.html`)
- This page breaks the fourth wall — warm, genuine tone
- Headline: something like "A Word From the Team"
- Heartfelt thank-you to Walid for being a good sport and having a great sense of humor
- Photo of Walid (optional)
- Can include a brief note about the origin of the Robbery Bob lore

---

## Image Manifest

All images go in `assets/images/`, organized by page folder. Names are final — AI-generate to these exact filenames.

### `assets/images/home/`
| Filename | Description |
|----------|-------------|
| `hero-bg.jpg` | Dramatic full-bleed hero background — dark, moody, cinematic. Could be a dark alley, vault, or abstract black texture. |
| `logo.png` | "THE ROBBERY STORE" logo — transparent background, white text/mark |
| `bob-portrait-hero.jpg` | Main portrait of Robbery Bob — serious, well-lit, like a luxury brand campaign shot |

### `assets/images/books/`
| Filename | Description |
|----------|-------------|
| `book-cover-1.jpg` | "The Memoir of a Legend" — autobiography cover, ego and nightlife aesthetic |
| `book-cover-2.jpg` | "The Robbery Code" — dark luxury self-help cover, billionaire playboy vibes |
| `book-cover-3.jpg` | "The Hairline Protocol" — minimalist clinical cover, military/optimization aesthetic |
| `book-cover-4.jpg` | "Robbery Quotes" — Penguin Classics / Nietzsche style, serious philosophical design |
| `book-cover-5.jpg` | "The Robbery Bible" — sacred text cover, gospel/religious iconography, cult aesthetic |

### `assets/images/posters/`
| Filename | Description |
|----------|-------------|
| `poster-schopenhauer.jpg` | Walid as Schopenhauer — oil painting portrait style, serious philosopher aesthetic, robbery quote overlaid |
| `poster-wildwest.jpg` | Walid as a Wild West outlaw — wanted poster or dusty cowboy aesthetic |
| `poster-ferrari.jpg` | Walid on a Ferrari — cinematic, luxury, hustle quote overlay |
| `poster-bodybuilder.jpg` | Walid as a bodybuilder — gym motivation poster style, text: "ROBBERY GAINS" |
| `poster-pirate.jpg` | Walid as a pirate — classic maritime or oil painting style |

### `assets/images/merch/`
| Filename | Description |
|----------|-------------|
| `tshirt-thike.jpg` | Black T-shirt mockup — "Thiké" (Nike perversion), robbery swoosh logo |
| `tshirt-adibobs.jpg` | Black T-shirt mockup — "Adibobs" (Adidas perversion), three stripes replaced with prison bars |
| `tshirt-larceny-vuitton.jpg` | Black T-shirt mockup — "Larceny Vuitton" (Louis Vuitton perversion), monogram pattern |
| `tshirt-burglari.jpg` | Black T-shirt mockup — "Burglari" (Bulgari perversion), luxury jewel-heist aesthetic |
| `tshirt-roblex.jpg` | Black T-shirt mockup — "Roblex" (Rolex perversion), crown logo subverted |

### `assets/images/learn/`
| Filename | Description |
|----------|-------------|
| `instructor-portrait.jpg` | Bob as the instructor — serious headshot, maybe in a suit |
| `testimonial-1.jpg` | Fake student headshot #1 |
| `testimonial-2.jpg` | Fake student headshot #2 |
| `testimonial-3.jpg` | Fake student headshot #3 |

### `assets/images/appreciation/`
| Filename | Description |
|----------|-------------|
| `walid-photo.jpg` | Photo of Walid (real or AI-generated) |

---

## Technical Notes

- GitHub Pages serves from the repo root — no subdirectory needed
- All links use relative paths (`./books.html`, `./assets/images/...`)
- "Add to Cart" and "Enroll Now" buttons trigger a simple JS modal: **"You have been robbed."**
- No external dependencies except Google Fonts (loaded via `<link>`)
- One shared `assets/css/styles.css` for all pages
- One shared `assets/js/main.js` for the modal and any interactions

---

## Success Criteria

- Looks indistinguishable from a real premium brand site at first glance
- Every page is live and navigable on GitHub Pages
- Image slots are clearly marked so placeholders can be swapped for real AI-generated assets
- The joke lands because of how serious everything looks
