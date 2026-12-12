# Babla Studio® — Interactive SheryJS (`10k` Branch) Website

Clean, responsive wedding showcase website for **Babla Studio®** (Rewa, Madhya Pradesh, India) on the `10k` branch with locally bundled `sheryjs`, `three`, and `gsap` (`ScrollTrigger`).

## Architecture & Effects

- **Hero (`style: 5` + `gooey: true`):** Split hero with `Babla Studio®` (`Shery.textAnimate` scroll-triggered rise) and flagship dual-photo WebGL gooey metaball stage blending `/assets/prewedding.jpg` & `/assets/destination.jpg` on hover/click.
- **Selected Work (6-Photo WebGL Grid + Lightbox):** Responsive 3-column / 2-column / 1-column grid applying `Dynamic distortion blend` (`style: 2`), `Cursor refraction liquid` (`style: 5`), and `Perlin noise ripple` (`style: 6`) across the 6 core categories (`Pre-Wedding Shoot`, `Haldi Ceremony`, `Mehendi & Henna`, `Baby Shoot & Newborn`, `Maternity Shoot`, `Destination Wedding`) with an accessible keyboard-navigable Lightbox (`01 / 06`–`06 / 06`) and `Book Now →` CTA.
- **Scroll-Triggered Typography:** Section titles use `Shery.textAnimate(..., { style: 1 })` powered by GSAP `ScrollTrigger` with clean word-wrapping and `prefers-reduced-motion` support.
- **Studio Manifesto & Stats:** Rewa studio address, Pan-India coverage notes, and key studio metrics (`20+`, `500+`, `4K`, `Pan-India`).
- **Capabilities & Services Accordion:** 7 interactive service rows expandable via click or keyboard (`Enter` / `Space`) with clean inline image previews and direct WhatsApp booking pills.
- **FAQ, Navigation & Legal Policies:** Essential-first Cookie Consent banner & settings, tabbed Legal Center (`Privacy Policy`, `Terms & Conditions`, `Cookie Policy`, `Refund Policy`), direct WhatsApp/phone/email booking, floating Scroll-to-Top & WhatsApp buttons, WCAG 2.1 AA landmarks/focus states, and security headers (`vercel.json`).
