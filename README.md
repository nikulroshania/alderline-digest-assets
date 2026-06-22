# alderline-digest-assets

Public, static image assets for the **Alderline Weekly Portfolio Digest** email.

This repo exists for one reason: an HTML email needs an absolute, publicly
reachable HTTPS URL for the masthead logo (a relative path only resolves on the
machine that rendered the file). The digest's content repo,
`alderline-digest-demo`, stays **private**; only this logo is public.

## Contents

| File | Role |
|------|------|
| `alderline_logo.png` | The white, reversed Alderline Group logo used on the digest's navy masthead band. |
| `index.html` | A minimal landing page (so the Pages root is not blank). |
| `.nojekyll` | Tells GitHub Pages to serve files as-is, with no Jekyll processing. |

## Hosted URL

GitHub Pages serves this repo at:

```
https://nikulroshania.github.io/alderline-digest-assets/alderline_logo.png
```

`scripts/render.py` in `alderline-digest-demo` points its `LOGO_SRC` constant at
that URL. To swap the logo, replace `alderline_logo.png` here (same filename) and
push; the email picks up the new image with no code change.
