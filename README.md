# Kelley Harris — website

One-page site for Kelley Harris (Los Angeles creator, beauty, style and real life after 40).

Plain HTML, CSS and JavaScript. No build step.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Files

- `index.html` — the whole page (styles and scripts inline)
- `img/` — web-sized photos

## Contact form

The form in the "Work With Me" section is built and validated, but not connected to an inbox yet.
To connect it, set `FORM_ENDPOINT` near the bottom of `index.html` to the URL of a form service
that emails Kelley. Until then the form says it is in preview and nothing is sent.

## Brand colors

Pink `#D76B9A`, Plum `#6B4A70`, Champagne Gold `#C4A15A`, Soft Blush `#F6EAF0`, Warm Cream `#FCF8F3`, Ink `#2E2830`.
