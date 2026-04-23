## Metadata
name: Variant Reference 1 Package
description: Self-contained package for the LandingPage variant-reference-1 landing page, including HTML, CSS, JS, CTA source, and referenced media assets.

# Variant Reference 1 Package

This folder is a self-contained package of the active `variant-reference-1` landing page.

## Contents

- `variant-reference-1.html`
- `variant-reference-1.css`
- `script.js`
- `src/CTA`
- `src/diamond-showcase.mp4`
- `reference/Profile/*`
- `reference/Customer info/*`

## Run

Open `variant-reference-1.html` in a browser, or serve this folder with a simple static server if you want local fetch behavior for `src/CTA` to work consistently.

Example:

```bash
cd project/LandingPage/package/variant-reference-1
python3 -m http.server 8000
```

Then open:

`http://127.0.0.1:8000/variant-reference-1.html`
