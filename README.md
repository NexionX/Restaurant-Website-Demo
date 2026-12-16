# Zaiqa Darbar — Fine-Casual Pakistani Restaurant Website

A complete, single-file, client-ready restaurant website built for **Zaiqa Darbar** (Gulberg III, Lahore). Designed as a high-converting sales demo by **Nexionix**, it combines luxury fine-casual aesthetics with practical ordering and reservation tools—without relying on any external CSS frameworks or JavaScript libraries.

---

## Key Features

* **Zero-Dependency Single-File Architecture:** Built entirely with semantic HTML5, custom CSS3, and vanilla JavaScript inside a single `index.html` file for instant loading and effortless deployment.
* **Luxury Multi-Tone Palette:** Alternates between Deep Charcoal (`#161310`), Warm Cream (`#F7F1E5`), Deep Forest Green (`#182B21`), and Deep Royal Maroon (`#461319`), accented with Antique Gold (`#C99A3E`) and paired with `Cormorant Garamond` and `Inter` typography.
* **Interactive 7-Category Menu (38 Dishes):** Smooth category tab filtering with dietary/feature badges (*Spicy*, *Veg*, *Chef's Special*) and inline quantity steppers (`− [qty] +`).
* **Live WhatsApp Order Builder:** Real-time cart summary with item quantities, subtotal calculation in `Rs.`, customer name/address validation, and a one-click **Order on WhatsApp** button that pre-fills the complete order message.
* **Table Reservation System:** Client-side validated booking form (date, time, party size, special requests) with an instant booking summary and a pre-filled **Confirm via WhatsApp** option.
* **Masonry Gallery & Native `<dialog>` Lightbox:** Lazy-loaded 9-photo CSS masonry grid with full keyboard navigation (`ArrowLeft`, `ArrowRight`, `Escape`).
* **SEO & Accessibility Ready:** Includes `Restaurant` JSON-LD structured data, Open Graph meta tags, centralized inline SVG icon sprites, ARIA attributes, and `prefers-reduced-motion` support.
* **Clean Normal-Flow Layout:** Zero sticky headers, floating WhatsApp buttons, or fixed bottom bars.

---

## Sections Included

 1. **Demo Preview Bar** *(easily removable before client handover)*
 2. **Header & Mobile Slide-Out Drawer**
 3. **Full-Screen Hero Section** with rating pill, live open-hours badge & trust strip
 4. **Signature Dishes** (4 best-sellers with quick-add feedback)
 5. **Full Menu & WhatsApp Order Builder**
 6. **Our Story** with animated scroll-triggered stat counters
 7. **Why Choose Us** (4-pillar feature grid)
 8. **Photo Gallery & Lightbox**
 9. **Customer Reviews** with overall rating summary
10. **Catering & Private Dining** with WhatsApp quote CTA
11. **Book a Table** reservation form
12. **Location & Contact** with full-week hours and embedded Google Map
13. **FAQ Accordion** (native `<details>` / `<summary>`)
14. **Footer** with quick links, menu category shortcuts, and social icons

---

## Tech Stack

* **HTML5:** Semantic landmarks, native `<dialog>`, native `<details>`/`<summary>`, JSON-LD schema
* **CSS3:** Custom properties (`:root` tokens), CSS Grid, Flexbox, CSS Columns Masonry, responsive media queries
* **JavaScript (ES6+):** Event delegation, `IntersectionObserver` (scroll-reveal & stat counters), `Map`-based cart state, WhatsApp `wa.me` deep-linking
* **Fonts & Icons:** Google Fonts (`Cormorant Garamond`, `Inter`) and a hidden inline SVG `<symbol>` sprite

---

## Quick Start & Deployment

Because the entire website lives in a single HTML file, no build step or package installation is required.

### Run Locally

1. Clone or download this repository:

   ```bash
   git clone https://github.com/your-username/zaiqa-darbar-website.git
   ```
2. Open `index.html` directly in any modern browser (Chrome, Safari, Firefox, Edge).

### Deploy for Free

* **GitHub Pages:** Push `index.html` to your repository, go to **Settings → Pages**, and select the `main` branch.
* **Netlify / Vercel:** Drag and drop the project folder into Netlify Drop or connect your GitHub repo to Vercel.

---

## Customization Guide

To adapt this template for another restaurant client, update the following inside `index.html`:

1. **Remove the Demo Bar:** Delete the `<div class="demo-bar">...</div>` block at the top of `<body>`.
2. **Update WhatsApp Number:** Change `const WA_NUMBER = '923001234567';` in the `<script>` tag and update the `href="tel:..."` and `wa.me` links in the HTML.
3. **Edit Brand Colors:** Adjust the CSS variables inside `:root { ... }` (`--charcoal`, `--cream`, `--gold`, `--forest`, `--maroon`).
4. **Modify Menu & Prices:** Edit the `CATEGORIES`, `MENU_ITEMS`, and `SIGNATURES` arrays in the `<script>` section.
5. **Update SEO Schema:** Edit the `<script type="application/ld+json">` block in `<head>` with the client's real address, phone number, and hours.

---

## Project Structure

```text
.
├── index.html      # Complete single-file website (HTML, CSS, JS, SVG Sprite)
└── README.md       # Project documentation
```

---

## Credits

* **Design & Development:** Nexionix
* **Photography:** Curated food and dining photography via [Unsplash](https://unsplash.com)
