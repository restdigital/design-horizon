# taste-skill in design-horizon (step 3, art direction and house rules)

Source — taste-skill plugin 2.1.5, `design-taste-frontend` skill (MIT license). This summary uses our own words. Figures come from the skill's study of 247 gallery sites and 23 real product screens. Run the scripts (`draw.mjs`, `lint.mjs`, `inspect.mjs`) from the skill. Requires Node 22+ and Chrome or Edge.

## First determine whether this is a page or a tool screen
- For a page people read and scroll through (landing page, marketing site, portfolio), follow “Page workflow”.
- For a screen people work in (internal dashboard, admin, settings, inbox), follow “Tool screen”. Before starting, read the entire `references/app-screens.md` file in the installed taste-skill package (not included here).

## Page workflow
1. Inventory 8 to 12 details unique to this client (name and meaning, location, figures, constraints, materials, rituals, printed objects).
2. Write one “claim + evidence” line per section. Omit sections without a claim.
3. Generate 3 directions with `node <skill>/scripts/draw.mjs --sector <secteur> --brief "<une ligne>" --sections <rôles> --options 3`. Choose one, document why and use `--direction <id>`. For established brands, use `--keep palette,type`. Adopt the selected sheet in full without mixing in your usual layout.
4. Define the concept with « Sur cette page, [chose du sujet] devient [procédé de la direction]. » If the same sentence fits a competitor, the idea fails. Add ONE interaction with real content that visitors can use with a thumb and provide a fallback without scripts.
5. Write copy before code. Keep the headline to 2 lines at every width (about 32 characters), with one supporting sentence immediately below and a named primary action. Use real content throughout. Never fabricate evidence (customers, reviews, press, logos, statistics).
6. Build without motion. Include tokens, a hero, sections whose layouts differ from their neighbors, at least 4 real images and equal margins. Leave no gap taller than half the viewport.
7. Run `node <skill>/scripts/lint.mjs <sources>` then `node <skill>/scripts/inspect.mjs <url ou index.html>` (1440, 768, 390 px). Require 0 FAIL and a one-sentence justification for each WARN. Test the production build, never the development server.
8. Open every screenshot, write a critique and fix the 3 biggest issues. Limit this to 3 rounds.
9. Animate at least 8 elements. Stagger entrances by 60-90 ms and move elements up 16-32 px while fading in. Use only transform and opacity. Provide a reduced-motion fallback.

## House rules for pages (checked by inspect.mjs)
Limit headings to 2 lines. Use one clear `h1` in the first viewport, a heading per section and equal outer margins. Avoid eyebrows and badges above headings, monospace outside code, 01/02/03 numbering, thin rules and 1 px boxes, gradients, resting shadows, glows, purple, indigo, cream paired with terracotta, letter-spaced small caps, icon cards, glass, floating pill navigation, emoji, decorative shapes and individually styled words in headings. Use at most 2 fonts.

Measurements — display heading tracking -0,02 to -0,05em and line height 0,85-1,05. Body text 16-20 px, line height 1,45-1,6 and 45-75 characters per line. Use at most 5 sizes, left alignment, 16-32 px margins and 120-240 px between sections. Choose one background, one ink and one accent. Buttons should be square-cornered or fully rounded (soft radii of 9-16 px are a common weakness).

## Tool screen (an internal dashboard)
- Reserve color for data. Aim for about 3 % colored pixels, with a maximum of 5 %.
- Answer one question per screen in the largest block. At 1440x900 every requested block must show its title and first lines. Make the most frequent task accessible in one click.
- Give the product a recognizable identity. Put its brand and name at the top of the menu, load a deliberately chosen typeface, tint the primary data and name ONE unique product element in the notes.
- Present KPIs as text without tiles. Put the label above the value, set the value at 24-30 px and weight 400-600, never 48 px. Avoid circled icons and sparklines. Describe the change and its period in words and use gray for zero.
- Use a noun for the screen title at 24 px and weight 600. Avoid « Bon retour » and welcome banners.
- Keep surfaces flat. Choose either a 1 px border (about 1,1-1,3:1 against the background) OR a tonal step. Never combine both. Reserve shadows for floating elements (menus, popovers, dialogs).
- Use 1 px table rules without zebra stripes or header bands. Set gray sentence-case headers at 12 px and right-align tabular digits.
- Use 16-24 px badges only within rows, with a pale tint and dark text of the same hue.
- Use gray outline icons at 14-20 px from one family.
- Set labels at 12-14 px and keep everything at or above 11 px.
- Use one hue per chart and at most 4 hues per screen. Include 3-5 light gridlines, omit legends for single series and use a straight 2 px line without fill.
- Match the sidebar to the page background. Avoid a dark sidebar on light screens and navy themes. Use a neutral gray pill for the active item and an almost-black primary button.
- Represent states honestly. Show zero as 0, missing values as gray dashes and empty sections with their frames intact. Never use Lorem, Acme, John Doe or round vanity figures. Calculate totals from rows.
- Run `node <skill>/scripts/draw.mjs --app --kind <type> --brief "<produit>"` then `node <skill>/scripts/inspect.mjs --app <url>`.

## Required evidence (taste-skill section of the evidence table)
```
Type : page | écran d'outil
Page : inventaire (8-12 éléments) · direction tirée <nom, graine> et pourquoi · phrase de l'idée + test du concurrent · chose vivante
Écran d'outil : la question de l'écran · le visage choisi · l'élément propre au produit · % de pixels colorés (estimé)
lint.mjs : <n> problèmes -> 0 · inspect.mjs : <n> FAIL -> 0 FAIL à 1440/768/390 · WARN restants défendus : <phrase>
(Node ou Chrome absent : le dire, captures prises autrement)
Critique du dernier tour : score et 3 défauts restants
```
