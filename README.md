# Liberti Lab: temporary parking page

This repository serves the temporary page at https://www.libertilab.ch/ while the Liberti Lab's website is being finished. GitHub Pages publishes it from the `main` branch (folder `/`).

It is temporary. When the website launches, the custom domain moves to the website's own repository, and this repository is unpublished and archived.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page: the background with the two logos laid over it, centered, with no other text. Each logo glows softly and slowly pulses, glows brighter on hover and brightest while pressed. The University of Geneva logo links to https://www.unige.ch/ and the Liberti Lab logo to the lab's page on the department website (https://genev.unige.ch/fr/research/laboratory/joanito-liberti). It asks search engines not to index it (`noindex, nofollow`) and opts out of AI training (`noai, noimageai`). |
| `bee-right-back-background.jpg` | The illustration without the two logos (1600 × 1600), rendered from the design file. |
| `unige-logo.png` | The University of Geneva logo, transparent, cut from the design file. |
| `liberti-logo.png` | The Liberti Lab logo, transparent, cut from the design file. |
| `bee-right-back-share.jpg` | The link-preview image (1200 × 630). |
| `bee.png` | The favicon. |
| `robots.txt` | Disallows AI and dataset crawlers; allows everyone else. |
| `CNAME` | The custom domain, `www.libertilab.ch`. |
| `.nojekyll` | Turns off Jekyll processing on GitHub Pages. |

## Image credits

The images are the Liberti Lab's own artwork, made for the lab and used with permission: the "We'll bee right back!" illustration (`bee-right-back-background.jpg`, `liberti-logo.png` and `bee-right-back-share.jpg`, web copies made 9 Dec 2026) and the bee illustration (`bee.png`, 2 Dec 2026). The page also shows the University of Geneva logo (`unige-logo.png`), as the lab's website does.
