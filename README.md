# Liberti Lab: temporary parking page

This repository serves the temporary page at https://www.libertilab.ch/ while the Liberti Lab's website is being finished. GitHub Pages publishes it from the `main` branch (folder `/`).

It is temporary. When the website launches, the custom domain moves to the website's own repository, and this repository is unpublished and archived.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page: the background with the two logos laid over it, centered, with no other text. Each logo glows with a gentle pulse, glows brighter on hover and brightest while pressed. The bee reacts to the cursor or a finger: coming closer, its wings flutter faster and wider and its back leg slowly lifts, as bumblebees do when threatened; on the bee, or while pressing on it, both are at their maximum. A short script at the end of the page drives this; with reduced motion turned on, the bee stays still. The University of Geneva logo links to https://www.unige.ch/ and the Liberti Lab logo to the lab's page on the department website (https://genev.unige.ch/fr/research/laboratory/joanito-liberti). It asks search engines not to index it (`noindex, nofollow`) and opts out of AI training (`noai, noimageai`). |
| `bee-right-back-background.jpg` | The rings, without the bee, the title or the logos (1600 × 1600), rendered from the design file. |
| `bee-body.png`, `bee-head.png` | The bee's body and head, transparent full-size layers (1600 × 1600), with the wings between them. |
| `bee-wings.png` | The wings, cropped to their own box (560 × 140). They pivot on the dot where they meet the body. The design file's second wing copy, which covers the veins, is left out. |
| `bee-leg.png` | The back leg (the design file's `Pivot_Leg` group), cropped to its own box (280 × 335), drawn on top of the bee. It pivots on the design file's `Pivot_Point` marker, which is left out of the image. |
| `bee-right-back-text.png` | The "We'll bee right back!" title, a transparent full-size layer on top of the bee. |
| `unige-logo.png` | The University of Geneva logo, transparent, cut from the design file. |
| `liberti-logo.png` | The Liberti Lab logo, transparent, cut from the design file. |
| `bee-right-back-share.jpg` | The link-preview image (1200 × 630). |
| `bee.png` | The favicon. |
| `robots.txt` | Disallows AI and dataset crawlers; allows everyone else. |
| `CNAME` | The custom domain, `www.libertilab.ch`. |
| `.nojekyll` | Turns off Jekyll processing on GitHub Pages. |

## Image credits

The images are the Liberti Lab's own artwork, made for the lab and used with permission: the "We'll bee right back!" illustration (`bee-right-back-background.jpg`, the `bee-*.png` layers, `bee-right-back-text.png`, `liberti-logo.png` and `bee-right-back-share.jpg`, web copies made 9 Dec 2026) and the bee illustration (`bee.png`, 2 Dec 2026). The page also shows the University of Geneva logo (`unige-logo.png`), as the lab's website does.
