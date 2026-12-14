# Step 0, the outcome-first brief (case A only)

The goal is to eliminate guesswork. Every guess costs a revision after rendering. Describe the finished result and leave implementation out of the brief.

## 1. Worksheet (single source of truth in the project at `fiches/brief-design.md`)
Keep it to one page. Complete each line or mark it HYPOTHÈSE or INCONNU.

```
# Brief : <nom>
Propriétaire : <agent qui fait le design>
Date : AAAA-MM-JJ · Mis à jour : AAAA-MM-JJ

La chose finie, en une phrase : <ex. « une application de bureau qu'on ouvre le matin pour savoir quoi faire »>
Pour qui : <qui l'utilise, ce qu'il vient chercher, ce qui le ferait partir>
« Fini », section par section (dans l'ordre où on les voit) :
- <écran ou section> : <ce qu'on y voit et ce qu'on peut y faire ; textes exacts s'ils existent>
À inclure absolument : <infos, actions, données obligatoires>
À éviter absolument : <ce que l'utilisateur déteste, ce qui ferait faux ou « IA », ce qui ne doit pas revenir d'une ancienne version>
Ton : <3 adjectifs + l'exemple donné par l'utilisateur (un genre, pas un modèle à copier)>
Test de réussite : <un test concret qu'un autre agent peut vérifier, ex. « sans explication, l'utilisateur trouve sa prochaine tâche en 5 s »>

## Questions et réponses (passe du freelance)
| # | Ce que je devrais deviner | Question posée | Réponse | Statut |
|---|---|---|---|---|
| 1 | ... | ... | ... | RÉPONDU / HYPOTHÈSE / INCONNU |
```

Exclude implementation details such as technology, steps, file order and instructions to “start with” something. When the user mentions implementation (« utilise Electron »), retain only the underlying requirement if genuine (« application installée sur le PC, pas une page web »). Choose tools in step 4.

If the information already appears in scoping notes, the decision-business record or the project's retours.md, copy it into the worksheet with its source. Do not ask again.

## 2. Review as a freelancer who cannot call back
Read the worksheet as a contractor who must deliver without asking follow-up questions. Do this before creating any mockups or code.
1. List every point that would require guessing, from most to least costly to correct (product type and initial screen first, color details last).
2. Ask one short question per unresolved point. Offer 2 or 3 answers and mark one « (Recommandé) », following decision-business startup mode. Ask only what still requires guessing. Limit questions to 5 for a single page or 12 for an application or multipage site. Prioritize the costliest uncertainties if over the limit.
3. When the user is present, send one numbered list of questions and allow answers in any order. Record each answer in BOTH the Réponse column and the affected worksheet line. Never leave answers only in chat.
4. When the user is absent (overnight, scheduled run, another agent), record the recommendation as HYPOTHÈSE. An assumption about the finished product, audience or definition of « fini » requires a short preview before substantial work (examples indicate a genre and must never be copied). Keep the questions in the recap immediately after the resources (rule 22) for later decisions.
5. Review the completed worksheet once more. If anything still requires guessing, ask one more question within the same cap. Otherwise proceed to step 1.

Use the preview and steps 3 to 7 to resolve details visible only in a rendering (shade of green, excessively thin type, logo). This review establishes the outcome, audience, inclusions, exclusions and evaluation criteria.

## 3. How the brief informs later steps
- Use « Test de réussite » for the `Terminé =` line in the evidence table alongside widths and scores.
- Reread « À éviter absolument » in step 6 (AI pattern check) and step 7 (critique).
- When the user makes a new request during the work, update the worksheet first, including its « Mis à jour » date, then adjust the work.

## 4. Evidence to record (« 0 Brief » section of the evidence table)
```
0 Brief : FAIT | PARTIEL | NON LANCÉ
Fiche : <chemin de fiches/brief-design.md>
Lignes remplies : n/8 (les 7 lignes de la fiche + les questions : chose finie, public, fini par section, à inclure, à éviter, ton, test, questions)
Questions posées : n · répondues : n · HYPOTHÈSE : n · INCONNU : n
« Comment » retiré de la fiche : <lignes retirées, ou « aucun »>
Preview courte exigée : oui (HYPOTHÈSE sur <ligne>) | non
```
FAIT requires 8 completed lines and a status for every question. Use PARTIEL if a line is INCONNU and identify that line.
