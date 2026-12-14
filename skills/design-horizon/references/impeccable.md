# impeccable in design-horizon (steps 4 and 7, quality baseline and polish)

Source — impeccable plugin 4.8.0 (Apache 2.0 license). This summary uses our own wording. For details, load `impeccable:impeccable` and its `reference/` files.

## Getting started
- Once per session, from the project root, run `"<dossier du skill impeccable>/scripts/impeccable" context` (Windows without sh, `& "<dossier>/scripts/impeccable.cmd" context`). This loads PRODUCT.md, DESIGN.md and the brief for the surface. If it fails, say so in one line and read PRODUCT.md and DESIGN.md manually. Never invent missing context.
- If a new product lacks PRODUCT.md, run `impeccable init` first (once only).

## Choose a mode for the specific surface, independently of the overall product
| Mode | Visitor's goal | Examples | Design intent |
|---|---|---|---|
| Persuade | Decide and act | Landing page, pricing, campaign | Express a strong point of view |
| Operate | Complete a task | Internal dashboard, admin, settings, tool | Precision, restraint and familiar patterns |
| Read | Understand | Documentation, guide, article | Structure first |
| Experience | Engage with the work | Portfolio, gallery | Give the work prominence and keep the interface unobtrusive |

## Working rules
- The brief takes precedence. Honor any required aesthetic, typeface or palette even when it triggers a warning.
- For a touch-up, retain the identity, copy and everything outside scope. For a redesign, replace the entire visual language. Never mix the two approaches.
- Inspect the rendered interface at actual sizes and group fixes before capturing new screenshots.

## Quality baseline (read immediately before any interface change)
Check the rendered result directly.
- Contrast. Require 4,5:1 for body text and placeholders, 3:1 for large text. On colored backgrounds, tint secondary text with the background hue. Never use gray there.
- Depth. Give shadows an offset and soft blur. A colored glow with no offset is decorative.
- Spacing. Keep related items close, leave wider gaps between groups and give headings more space above than below.
- Typography. Keep body lines to 65-75 characters, display headings to 6rem maximum and tracking at or above -0,04em. Use distinct size and weight steps. Test real copy at every width.
- Motion. Craft one distinctive moment. Avoid repeating a single entrance effect everywhere. Use exponential ease-out from an already visible state.
- States. Check hover, disabled, loading, error, empty, keyboard focus and real content.
- Browser details. Style text selection, cursor, scrollbars, focus rings, underline offset and tabular digits consistently with the palette. These inexpensive details signal deliberate design.
- Copy. Use the product language. Name each button's action and explain the problem and recovery in every error message.

Reject the following unless the brief specifically justifies them.
- A layout built from identical icon + heading + text cards. Nested cards are always wrong.
- The “large number + small label + statistics + accent” template.
- Small eyebrow text above a heading is FORBIDDEN without exception.
- Section numbers 01 / 02 / 03 with no informational value and unnecessary modals.
- Gradient text, decorative glass and blur, colored left or right borders thicker than 1 px, hard offset shadows outside neo-brutalism, filler sparklines and progress rings, monospace used for effect, system fonts as brand display type, emojis or glyphs standing in for icons, and light or dark themes chosen by category without considering actual use.

## Polish (step 7, in priority order)
1. Blocked tasks, data loss, misleading states and inaccessible paths.
2. Missing loading, empty, error, success, disabled and permissions states.
3. Flow, hierarchy, responsive behavior and departures from the design system.
4. Visual and motion inconsistencies.
5. Code and file cleanup.
Bring the whole interface up to standard before perfecting one area.

## Useful commands
`critique`, `audit` (accessibility, performance, responsive behavior), `polish`, `harden` (errors, i18n, edge cases), `typeset`, `layout`, `quieter`, `distill`, `onboard` (first launch, empty states).

## Required evidence (impeccable section of the evidence table)
```
context : lancé (ou « échec, lu PRODUCT.md / DESIGN.md à la main »)
Mode choisi : <Persuade|Operate|Read|Experience> parce que <raison>
Plancher (9 contrôles) : contraste <mesure> · profondeur · espacement · typo <mesure> · mouvement · états · surfaces navigateur · textes · couverture -> chacun OK ou corrigé : <quoi>
Refus : aucun motif de la liste présent (ou présent car le brief l'impose : <citation>)
Polissage : défauts trouvés par niveau 1 à 5 et corrigés
```
