# ui-ux-pro-max in design-horizon (step 2, design system and UX rules)

Source — ui-ux-pro-max skill (nextlevelbuilder/ui-ux-pro-max-skill repository). This summary uses our own wording. Keep the data (styles, palettes, fonts and 120 UX rules) in the skill and run its script without copying the data.

## Purpose
Provide an initial design system (style, palette, fonts, spacing, anti-patterns) and measurable UX rules. Treat the output as a PROPOSAL. Review it with taste-skill and filtre-ia (see Arbitrages in SKILL.md).

## Commands (run from the project root)
- For a new project or screen, run `python <dossier du skill ui-ux-pro-max>/scripts/search.py "<produit> <secteur> <2-3 mots>" --design-system -f markdown`
  - For an internal dashboard, add `--density 8` (8-32 px spacing). For a marketing page, use `--density 3`.
  - To save the system, use `--persist -p "<Projet>" --output-dir <racine du projet>` -> `design-system/<projet>/MASTER.md`. If MASTER.md already exists, read it. Never pass `--force` without approval.
- For a specific question, use `... "<2-5 mots>" --domain ux|color|typography|chart|icons|landing|gsap`.
- For a known stack (verified in package.json, never assumed), use `... "<mots>" --stack nextjs|react|astro|html-tailwind|svelte|vue|shadcn`.
- If `python` is missing, try `python3`, then `py -3`.
- For 0 results or irrelevant results, make ONE narrower query with an explicit `--domain`. If still empty, say « pas de correspondance, valeurs par défaut » and identify defaults as such.

## Rules in priority order (check in this sequence)
| # | Area | Minimum requirements | Avoid |
|---|---|---|---|
| 1 | Accessibility | Text contrast 4,5:1 (3:1 for large text and non-text elements), alt text, keyboard access, aria labels | Removing focus indicators, unnamed icon buttons |
| 2 | Touch and interaction | Targets 44x44 px (48 dp on Android), 8 px between targets, loading feedback | Hover-only interaction, 0 ms state changes |
| 3 | Performance | WebP/AVIF, lazy loading, reserved space (CLS < 0,1) | Reflows, layout shifts |
| 4 | Style | Consistent style suited to the product type, SVG icons | Mixing flat and skeuomorphic design, emoji icons |
| 5 | Responsive layout | Mobile first, viewport meta tag, no horizontal scrolling | Fixed widths in px, disabled zoom |
| 6 | Type and color | Body text 16 px, line height 1,5, semantic tokens | Body text < 12 px, gray on gray, hardcoded hex values |
| 7 | Animation | Context-specific duration, meaningful motion direction, continuity | One duration for everything, animating width/height, ignoring reduced-motion |
| 8 | Forms | Visible labels, inline field errors, help | Placeholders as labels, errors only at the top |
| 9 | Navigation | Predictable back action, at most 5 bottom bar entries, deep links | Overloaded navigation |
| 10 | Charts | Legends for multiple series, tooltips | Color as the only indicator |

## Pre-delivery checks (web version adapted from the canonical checklist)
- Test at 375-390 px and in landscape, with reduced-motion enabled. Check that enlarged text preserves the layout.
- Verify contrast separately in BOTH light and dark themes. Never infer one from the other.
- Use one icon family and stroke weight, tokenized sizes and `aria-hidden` for decorative icons.
- Pressed states must preserve layout. Disabled controls must remain legible and reject clicks.
- Match focus order to visual order. Keep sticky elements clear of focus indicators.
- Always provide a button or keyboard alternative to dragging and swiping.
- After form failure, keep errors near their fields and provide a linked summary for multiple errors.

## Pitfalls
- Automatic domain detection can misclassify “font” as typography or google-fonts. Pass `--domain` explicitly.
- The script sometimes suggests clichés prohibited by the house rules (the 20/11 test on « tableau de bord ops » suggested a navy palette and KPI cards). Keep its rules and spacing tokens. Check visual style against taste-skill.
- Never put private project data in a query.

## Required evidence (ui-ux-pro-max section of the evidence table)
```
Commande lancée : <commande exacte>
Résultat retenu : style <nom> · palette <rôles + hex> · polices <titre / texte> · espacement <échelle>
Écarté et pourquoi : <ex. bleu marine = interdit taste-skill app>
Priorités 1 à 3 vérifiées sur le rendu : contraste <valeur mesurée> · cibles <taille> · CLS <valeur ou « non mesuré »>
```
