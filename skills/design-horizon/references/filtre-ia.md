# filtre-ia in design-horizon (step 6, check for signs of AI-generated design)

Source — the user's filtre-ia skill (15/11), reproduced in full here (personal skill, no third-party license). Invoke the anti-vibecode scanner without copying it. The goal is an interface that nobody suspects was made by AI.

## 1. Measure
1. If anti-vibecode is installed, run `node <dossier du skill anti-vibecode>/scripts/scan.mjs <racine du projet>`. It lists detected patterns (number, file, line) out of 43 and flags others « à vérifier à l'oeil ». Record the count as `NN/43`.
2. Capture every screen at 390 px and 1440 px. Inspect each screenshot individually before judging.

## 2. Patterns to find visually in screenshots
- Rounded cards everywhere, all with the same soft shadow and gray border, boxing in every element.
- Purple or blue gradients, glowing halos and decorative frosted glass without a purpose.
- Emojis or generic icons before every heading and colored badges everywhere.
- Grids of 3 or 4 equal cards, each with a heading, sentence and icon.
- Headings like “Supercharge your workflow”, vague copy, excessive capitals and long dashes in every sentence.
- Uniform spacing that obscures hierarchy, everything centered and every button pill-shaped.
- Default typography (Inter everywhere without deliberate weights or sizes) and proportional digits.
- Dummy data or neglected empty states.
Also check the scanner's visual review flags (flat white backgrounds everywhere, centered headline with two buttons, 3 cards side by side, inconsistent spacing, no real product demo, slow pages).

## 3. Apply studio-quality fixes
- Hierarchy. Give each screen one focal point. Make the rest smaller and quieter.
- Fewer boxes. Separate sections with whitespace on pages or 1 px rules on tool screens (see taste-skill), reducing reliance on cards.
- Typography. Use 2 weights, at most 3 or 4 sizes and tabular digits for tables and statistics.
- Color. Use one accent hue sparingly and slightly tinted grays in place of neutral grays. Avoid swapping clichés (purple gradient -> blue gradient still counts).
- Professional tool density (Linear, Vercel, Arc). Align strictly to a grid, size click targets appropriately and design hover, active, disabled, loading, empty and error states.
- Write short, concrete copy in natural French. Choose precise action labels (« Programmer » over « Envoyer »).
- Professional details. Use 150 to 200 ms microtransitions for hover and state changes, visible focus, displayed keyboard shortcuts and restrained tooltips.
- Real content. Never invent testimonials, counters or logo walls. Omit anything that does not exist yet. Create missing legal pages with `TODO` fields to complete. Never fabricate an identity.

## 4. Verify
- Rerun the scan and record before -> after (`NN/43` -> `0/43`).
- Capture fresh before-and-after screenshots. Check the list in section 2 and confirm zero patterns remain.
- Ask an independent reviewer (a quality reviewer or a subagent) « Est-ce que ça ressemble à un produit fait par une équipe de design ? » If they hesitate, revise the design.

## Required evidence (filtre-ia section of the evidence table)
```
Scan anti-vibecode : avant NN/43 -> après 0/43 (ou « scanner absent, liste à l'oeil seule »)
Signes du point 2 : 8 lignes, chacune « absent » ou « corrigé : <quoi, où> »
Captures avant/après : <chemins>
Relecteur indépendant : <qui> -> « oui » (sinon reprise)
3 propositions d'amélioration : 1) ... 2) ... 3) ...
```
