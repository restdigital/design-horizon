# design-critique in design-horizon (step 7, review actual screenshots)

Source — design-critique skill (Claude account). No license is specified, so this is a summary in our own words. The underlying principles are public (Nielsen's 10 heuristics, Laws of UX, Krug's “Don't Make Me Think”, Cooper's “About Face”). Load the skill for the full catalogs and report templates.

## Principle
Judge effectiveness by asking whether the person can complete the task. Avoid personal taste judgments. Cite a named principle and give a precise fix for every finding. When uncertain, write « à tester » instead of guessing.

## Procedure (use screenshots of the actual interface at 390 px and 1440 px)
1. Establish who is using the screen, their goal, where they are in the journey and what constraints apply.
2. Run the 5-second test. What is the screen about? What is the main action? Where should someone click first? What gets in the way? If the answers are unclear after 5 s, the hierarchy needs work.
3. Review each Nielsen heuristic individually.
   H1 visible system status · H2 familiar real-world language · H3 control and exits (undo, back) · H4 consistency and standards · H5 error prevention · H6 recognition over recall · H7 flexibility and shortcuts · H8 minimalist design (each element earns its place) · H9 understandable, recoverable errors · H10 help where needed.
   Severity scale — 0 no issue · 1 cosmetic · 2 minor · 3 major (fix before delivery) · 4 catastrophic (blocks the task).
4. Check proximity, similarity, common region and visual hierarchy. Apply Hick (more than 5-7 unfiltered choices), Miller (ungrouped lists longer than 7), Fitts (small or distant targets), Doherty (visible feedback in under 400 ms), Postel (forgiving input), Tesler (the system handles the work), Von Restorff (only important items stand out) and Jakob (behavior matches familiar sites).
5. Identify product posture. Sovereign tools occupy hours of full attention and need dense layouts, calm colors, shortcuts and keyboard-first operation (an internal dashboard). Transient tools occupy seconds and must be obvious and fast. Background tools need no interface unless something goes wrong.
6. Measure excise (unnecessary work), including navigation, modals, mental effort and memory demands. Count interactions in the main task and subtract those that actually advance it. The difference is excise.
7. Match feedback to response time. Under 100 ms feels instant. For 100 ms-1 s show a small indicator, for 1-10 s a progress bar or skeleton, and above 10 s a background task with notification.
8. Organize information around the user's mental model, independently of code structure. Use precise, consistent labels and make the current location clear.
9. Write useful, clear, responsible copy. Error messages explain what happened, why and how to fix it.
10. Apply Krug's test. Users can find things by scanning, choose correctly on their first attempt, understand what to do without deliberation and tell where they are. The design respects them.
11. Rank findings by severity, most severe first.

## Finding format
« [Ce qui ne va pas] + [principe violé] + [pourquoi ça gêne l'utilisateur] + [correction précise] ».
Example — « 12 entrées de menu au premier niveau (Hick) : on cherche trop longtemps. Correction : 5 groupes, le détail au clic. »

## Required evidence (design-critique section of the evidence table)
```
Contexte : <qui / tâche / moment / contraintes>
Test des 5 s : sujet <...> · action principale <...> · premier clic <...> · gêne <...>
| Heuristique ou loi | Constat (capture) | Gravité 0-4 | Correction | Recapturé ? |
|---|---|---|---|---|
H1 à H10 : chacune notée, même « 0 »
Posture : <souveraine|transitoire|arrière-plan> et conforme oui/non
Excise : tâche principale <n> interactions dont <m> utiles
Règle : tout défaut de gravité 3 ou 4 est corrigé PUIS recapturé avant de livrer.
```
