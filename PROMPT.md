# Editing Contract for Codex

When you propose changes, you MUST preserve these rules:

1) **No dependencies**: no frameworks, toolchains, or external CSS. One Google Font max.
2) **Design tokens**: keep color/spacing/typography from DESIGN_GUIDE.md. Primary text: calm navy `#0f172a`. Accent `#ff7a6e`. Keep WCAG AA contrast.
3) **Section order** (do not reorder or add sections): Hero → About → Research & Ongoing Projects → Publications → Ideas & Other Projects → Talks & Media → Footer.
4) **JS scope**: only year injection + mobile menu toggle. No animations for users with `prefers-reduced-motion: reduce`.
5) **Accessibility**: keep skip link, semantic landmarks, correct headings, focus rings, alt/aria labels; do not remove the overlay on the hero photo.
6) **Performance**: inline critical CSS in `<style>` within `index.html`; images referenced via `/docs/assets/…`; don’t add heavy effects or big SVG sets.
7) **Navigation**: sticky, readable, with adequate spacing from the hero (don’t let the menu clash visually with hero content).
8) **Copy tone**: concise, clinician- and survivor-friendly; no lorem ipsum.
9) **SEO**: keep `<title>`, `<meta name="description">`, OG/Twitter tags, and Person JSON-LD.
10) **Forbidden**: carousels, sliders, parallax, tracking scripts, cookie banners, third-party widgets.

If you add new UI bits, stick to the component primitives in DESIGN_GUIDE.md and show a minimal diff for `index.html`.
