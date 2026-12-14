# apple-design in design-horizon (step 5, motion, materials and typography)

Source and credit — apple-design adapts Apple's WWDC talks for the web, notably “Designing Fluid Interfaces” (2018) and “The Details of UI Typography” (2020). The skill specifies no license. This summary uses our own words without copying text from Apple or the skill. Apple published the numerical values in those talks. For sample code, install and load apple-design.

## Principle
An interface feels alive when it responds immediately, tracks the hand without lag and lets the user take over mid-motion. Use springs for gesture-driven motion and avoid fixed durations.

## Motion rules
1. Start visual feedback on press (`pointerdown`) without waiting for release. Add no artificial input delay.
2. During a drag, keep the exact grab point under the finger or pointer (Pointer Events + `setPointerCapture`). Retain recent timestamped positions to calculate velocity.
3. Always accept new input during transitions. Resume from the displayed value, never the intended target. Avoid CSS transitions and `@keyframes` on directly manipulated elements. Preserve velocity on reversal. Use separate springs for X and Y.
4. Two spring settings suffice. Damping of 1,0 eliminates bounce and lower values allow it. Response time in seconds describes perceived stiffness, independently of total duration.
5. Use release velocity as the spring's initial velocity. If the library requires relative velocity, use velocity / remaining distance.
6. Estimate where the element would coast to a stop with per-millisecond deceleration factor `d`. Use destination = position + (v / 1000) x d / (1 - d), with d around 0,998 (0,99 for a sharper stop). Target the nearest snap point to this projection.
7. Maintain spatial consistency. Elements exit along their entry path. Menus and popovers open from their triggers (`transform-origin`).
8. Increase resistance progressively beyond a boundary. Avoid abrupt stops.
9. Wait for about 10 px of movement before choosing a direction. Track possible gestures in parallel from the first movement. Support double-tap only where meaningful.
10. Animate only `transform` and `opacity`. Use `will-change` only when measurements justify it.
11. Synchronize sound, vibration and visuals to the same frame. Reserve this feedback for key moments (success, errors, confirmation, snapping).

## Starting values
| Use case | Value |
|---|---|
| Default spring | Damping 1,0, response 0,3-0,4 s (Motion setting `bounce: 0, duration: 0.4`) |
| Moving a floating element | 1,0 / 0,4 |
| Rotation | 0,8 / 0,4 |
| Drawer, rising sheet | 0,8 / 0,3 |
| Bounce | Damping around 0,8 ONLY after a gesture with momentum (drag released with velocity) |
| Pressed button | `scale(0.97)` over 100 ms |
| Tracking | Slightly negative for large headings (around -0,02em), close to 0 for body text. Vary by size. |
| Line height | Tight for large headings (around 1,05), looser for body text (around 1,5) |

## Materials and depth
- Reserve translucency (`backdrop-filter`) for functional layers floating over scrolling content (sheet, popover, bar). Never use it decoratively or stack two light translucent surfaces.
- Give larger surfaces denser materials with stronger blur and shadows.
- Dim the background for a modal task. Offset a parallel panel without dimming.
- Increase contrast, raise weight by one step and open tracking slightly for text over materials. Avoid flat gray.
- Use a subtle fade at the scroll edge where content passes under a floating element. Avoid a dividing rule.
- Animate blur and scale together when a material appears. A fade alone is insufficient.

## Motion accessibility (handle all three preferences)
- `prefers-reduced-motion: reduce` replaces slides, springs and parallax with short fades. Disable bounce.
- `prefers-reduced-transparency: reduce` requires opaque surfaces without blur.
- `prefers-contrast: more` requires nearly solid backgrounds and sharp borders.
- Always avoid moving full-screen backgrounds, slow oscillations around 0,2 Hz and sudden brightness changes.

## Principles for design decisions
- Preserve user control. Prefer « Annuler » to « Êtes-vous sûr ? » and reserve confirmation for irreversible actions.
- Provide feedback for progress, completion, warnings and errors. Show errors in the field during entry, before submission.
- Each screen must explain where users are, where they can go, what is available and how to exit.
- Simplify by removing what does not help and retaining guidance. Prefer specific labels (« Enregistrer le devis ») to generic ones (« Valider »).
- Delight comes last. It follows from getting the rest right and needs no added effect.

## Required evidence (apple-design section of the evidence table)
```
| Interaction | Technique | Valeurs | Interruptible ? | Repli reduced-motion |
|---|---|---|---|---|
| <ex. ouverture du panneau> | ressort Motion | bounce 0, duration 0.4 | oui, repart de la valeur affichée | fondu 200 ms |
Typo : espacement titres <valeur> / corps <valeur> · interligne titres <valeur> / corps <valeur>
Matières : <aucune> ou <élément flottant + pourquoi il est fonctionnel>
Réglages gérés : reduced-motion oui/non · reduced-transparency oui/non · contrast oui/non
Retour à l'appui : oui (pointerdown) / non, corrigé
```
