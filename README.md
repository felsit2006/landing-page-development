# Prosperum — Financial Planning Landing Page

A responsive landing page for **Prosperum**, a financial planning and investment
solutions brand, built with vanilla HTML, CSS, and JavaScript to match the
provided design reference.

## Structure

```
prosperum-landing/
├── index.html        # Page markup (header, hero, sections, footer)
├── css/
│   └── styles.css    # All styling, design tokens, responsive rules
├── js/
│   └── script.js     # Mobile nav toggle, scroll-spy nav, form handling
└── README.md
```

## Sections

1. **Header** — Logo + navigation menu + "Schedule Consultation" CTA (sticky, collapses to a hamburger menu on mobile)
2. **Hero** — Headline, subheading, "Learn More" CTA, and floating icon cards over a full-bleed background image
3. **Feature highlights** — Three overlapping cards: Wealth Building, Investment Growth, Financial Protection
4. **Our Financial Solutions** — Three image-led cards: Retirement Planning, Investment Management, Wealth Management
5. **How We Work** — Three-step process (Initial Consultation → Strategic Planning → Execution)
6. **Schedule Your Free Consultation** — Contact form (Name, Email, Phone, Subject, Message)
7. **Footer** — Copyright and quick links

## Design tokens

| Token        | Value              |
|--------------|--------------------|
| Navy (dark)  | `#1a2744` / `#131d33` |
| Gold accent  | `#c99a3d`          |
| Background   | `#f7f5f0`          |
| Display font | `Playfair Display` |
| Body font    | `Poppins`          |

## Running locally

No build step required — it's static HTML/CSS/JS.

```bash
# from the project folder
python3 -m http.server 8000
# then open http://localhost:8000
```

## Responsive behavior

- Breakpoints at `980px` (tablet) and `760px` / `480px` (mobile)
- Navigation collapses into a hamburger menu below `760px`
- Grids (feature cards, solutions, steps) stack to a single column on small screens
