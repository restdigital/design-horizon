---
name: design-horizon
description: "Single entry point for polished interface design that avoids an AI-generated look, including websites, landing pages, apps, SaaS, dashboards, internal tools, redesigns, and Apple-style animation. Start with an outcome-first brief and its questions before building anything. Then apply refero-design, ui-ux-pro-max, taste-skill, impeccable, apple-design, filtre-ia (plus the anti-vibecode scan), and design-critique in that order. Record written evidence for each in an evidence table, and apply publication-check before going live. Use whenever creating, redesigning, animating, improving, or reviewing an interface, even if no skill is named. Excludes screens of apps with their own design skill, the Roblox game, and standalone logos, banners, or slides. French triggers: « ça fait IA », « rends-le plus pro »"
---
Answer in the user's language.


# Design Horizon 2.3.4

One entry point for interface design and the foundation of an internal dashboard. Describe the finished result first (step 0), then build it through the workflow. Six skills are REQUIRED and each leaves written evidence: ui-ux-pro-max, taste-skill, impeccable, apple-design, filtre-ia, design-critique. Key instructions for each are in `references/<nom>.md`. Load the skill itself when present. Its scripts are not copied.

## Availability line (always first)
Check the session's skill list for `ui-ux-pro-max`, `taste-skill:design-taste-frontend`, `impeccable:impeccable`, `apple-design`, `filtre-ia` (or `anthropic-skills:filtre-ia`), `design-critique` (or `anthropic-skills:design-critique`), plus `refero:refero-design` and `anti-vibecode`.
Write `Design workflow: all available` or `Design workflow: unavailable: <names> -> applied manually from references/`.
An unavailable skill never excuses skipping its step. Apply it manually from its reference. Detailed fallback: `references/appels.md`.

## 1. Choose the case
| Request | Case | Steps |
|---|---|---|
| Site, landing page, web app, SaaS, dashboard | A. Full workflow | 0 (brief), then 1 to 8 |
| Page or block of a site with its own guidelines | B. Site guidelines | Apply the site's guidelines first (they take precedence), then 2 to 8 |
| Edit one screen (« rends ça plus clair ») | C. Touch-up (light mode) | 2, 4, 6, 7 on the affected screen, using `references/` without loading the 7 skills. Keep existing font and guidelines. Run `better` at step 7 and show a before -> after list of every change. List site-wide AI indicators as out of scope |
| Screen, window, or button of an app with its own design skill | Out of scope | Use that dedicated skill separately |
| Logo, identity, banner, slides, poster | Out of scope | `design`, `brand`, `banner-design`, `slides`, `canvas-design` |
| Roblox game | Out of scope | `roblox-*` skills |

Internal dashboard, admin, and settings are tool screens. Use taste-skill in tool-screen mode, impeccable in Operate mode, ui-ux-pro-max with `--density 8`, and design-critique in sovereign stance.

## 2. Resources (AIOS rule 22)
AIOS is your second-brain folder. Adapt the paths.

Start the recap for the user with resources and full paths (AIOS root + path). Say which were opened.
- `AIOS\01-projets\06-design\RESSOURCES-DESIGN-REFERO.md`: Refero Styles and preferred styles, recent.design, cosmos.so, kernclub.
- Prioritize Figma (Figma MCP: existing mockup or file first).
- Project references (the agent's or project's `references\`) and `AIOS\04-second-cerveau\Style\` (the user's preferences and the Checklist pas IA).
An example from the user shows a genre. Never copy it as a template. Start substantial work with a short preview.

## 3. Workflow and evidence
In case A, step 0 comes first. Describe the result without technology, steps, or file order. Steps 1 to 8 define implementation.
- The project's `fiches/brief-design.md` is the single source. Record the finished result in one sentence, audience, what “done” means for each section, inclusions, exclusions, tone, and success test.
- Then review the brief like a freelancer who cannot call back. Ask one question for every point you would otherwise guess, with 2 or 3 answers and one recommendation. Build NOTHING before this. Copy responses into the brief. If the user is unavailable, mark the recommended answer HYPOTHÈSE. If the finished result, audience, or definition of “done” is a HYPOTHÈSE, produce a short preview before the bulk of the work.
- The success test becomes the `Terminé =` line. Details, template, and evidence format: `references/brief.md`.

Then create `a_valider/preuves-design-AAAA-MM-JJ.md` in the project and start with `Terminé = <brief's success test, screens or pages, widths, scores>`. Fill in EACH step's section as specified at the end of its reference BEFORE moving on. An empty section or “to do” means the step is incomplete.

| Step | Skill | Reference | Required written evidence |
|---|---|---|---|
| 0 Brief (case A) | none: brief + freelancer review | `references/brief.md` | Brief path, fields filled n/8, questions asked / answered / HYPOTHÈSE / INCONNU, implementation details removed, preview required yes or no |
| 1 Research | refero-design (+ Figma if a mockup exists) | resource sheet | 2 or 3 references and why, with a one-line direction (colors, type, rhythm, and a layout idea other than “centered title + 3 cards”) |
| 2 System and UX rules | ui-ux-pro-max | `references/ui-ux-pro-max.md` | Command run, chosen system, what was rejected and why, priorities 1 to 3 measured |
| 3 Direction | taste-skill | `references/taste-skill.md` | Page: inventory, drawn direction, concept sentence. Tool screen: the question the screen answers, its focal point, and distinctive element. Then lint and inspect: 0 FAIL |
| 4 Code and finish | impeccable (+ frontend-design to write code) | `references/impeccable.md` | `context` run, chosen mode, 9 baseline checks on the rendered result, refusal list checked |
| 5 Motion and materials | apple-design | `references/apple-design.md` | Table of interaction -> technique -> values -> interruptible -> fallback, plus typography and 3 accessibility signals |
| 6 AI-pattern review | filtre-ia (+ anti-vibecode scan) | `references/filtre-ia.md` | Scan `NN/43 -> 0/43`, all 8 indicators checked individually, before and after screenshots, independent reviewer verdict |
| 7 Critique and polish | design-critique, then impeccable polish | `references/design-critique.md` | 5 s test, scores for H1 to H10, stance, excise. Fix and recapture any severity 3 or 4 issue |
| 8 Publication | publication-check | its SKILL.md | For publication only, its PASS verdict. Otherwise stop after step 7 and say so |

Give each evidence row a status: FAIT, PARTIEL (reason + what is missing), or NOT RUN (reason). Never call a PARTIEL item done. Count PARTIEL items in the recap.

### Fallback for denied tool, unavailable skill, or limited budget (follow the written rule)
- Limited budget or context: use `references/<nom>.md` instead of opening the full SKILL.md files. It contains the operational instructions. Write “applied from references/” in the evidence. The step is FAIT if its evidence is complete. Never skip the step.
- Refero denied or unavailable: use the resource sheet (section 2) and open 2 or 3 sites (browser or screenshot). Record each URL and a screenshot or one line describing what you take from it. References cited from memory without opening them make step 1 PARTIEL. Produce a short preview of the direction before the bulk of the work.
- Browser or screenshot tool denied: mark screenshots NOT RUN with the reason. The deliverable cannot be called done (section 5).
- Independent reviewer (step 6): at most 2 passes. After a 2nd “no” or “I'm unsure,” record the reason for doubt and what you tried, then let the final reviewer decide (the reviewer in AIOS). Do not loop indefinitely.
- If a detector (impeccable detect or anti-vibecode scan) flags a false positive, record the exception (ignored rule or comment with reason) and rerun until 0. For a “check visually” indicator, write a yes or no verdict and include a screenshot. Close each item.
- Scan target: 0/43 within scope. List out-of-scope signals and why: site-wide signals for a touch-up and domain-related signals on a local page (og:image, privacy page), to be addressed at publication (step 8).

When a step fails, return to the step that caused the defect. Use `better` in step 7 for a touch-up (case C), never as a standalone workflow.

## 4. Resolving conflicts between skills
| Topic | Rule |
|---|---|
| ui-ux-pro-max output conflicts with house rules | ui-ux-pro-max supplies UX rules and tokens. Filter visual style through taste-skill and filtre-ia (e.g. reject proposed navy and KPI cards for a dashboard) |
| Glass and blur (apple-design recommends them, taste-skill and filtre-ia prohibit decorative use) | Prohibited by default. Allow only when an element genuinely floats over scrolling content (sheet, popover), with justification in the apple-design evidence and a reduced-transparency fallback |
| Thin rules | Page: none (taste-skill). Tool screen: 1 px allowed per taste-skill (tables, panels) |
| Font | Body: system font allowed (apple-design). Headings and brand voice: choose and load a font (taste-skill, impeccable) |
| Durations | Hover and state changes: 150 to 200 ms transitions (filtre-ia). Anything controlled by a gesture: interruptible springs (apple-design) |
| Existing brand or guidelines | The guidelines take precedence (impeccable: “the brief wins”). Keep any otherwise prohibited pattern they require and flag it in the evidence |
| Touch-up versus drawn direction (taste-skill draw) | Keep the current font and guidelines. Use the drawn direction only for choices opened up by the touch-up |
| Brief (step 0) and decision-business interview (redesign, new project) | The interview decides whether to proceed. The brief describes the result. Copy interview answers to the brief and ask only about what is still unknown in the freelancer review |
| External or hard-to-undo action (send, follow-up, deletion, payment) | Confirm BEFORE acting. Show what will be sent and to whom. Add “Undo” alongside confirmation. For a demo that sends nothing, state this on screen |

## 5. Deliver
- Take real screenshots named `avant-390.png`, `apres-390.png`, `avant-1440.png`, `apres-1440.png` (and `-768` if tablet matters), with the same set before and after. Trigger and capture empty, error, and loading states in the rendered interface. Test the keyboard (Tab order, capture visible focus). State the mobile strategy in one line (e.g. “rows become cards at 390 px, hide the Due Date column, keep the action visible”). No floating button may cover content at 390 px.
- For EVERY visible change, take a BEFORE and AFTER screenshot of the same screen and area. If the user is away from the machine, attach the screenshots to the message. A change without both screenshots is incomplete.
- Keep only the deliverable in `a_valider/`: evidence table, `COMPTE-RENDU.md` (one-sentence direction, scan before -> after, removals and additions, screenshots, remaining or PARTIEL items), and final screenshots. Put builds, `node_modules`, intermediate scans, and experiments in `_travail/`.
- The independent reviewer checks before any report to the user or publication. They read the evidence table first.
- Recap in order: resources (section 2, rule 22), brief questions still marked HYPOTHÈSE or INCONNU (case A), workflow (step -> evidence, or unavailable and applied manually), AI-pattern scan before/after, remaining work.

## Prohibitions
- Skipping a step or leaving an evidence section blank.
- In case A: mockup or code before the freelancer review, or implementation details in the brief.
- Claiming an unrun check (“inspect 0 FAIL” without running it). Write “not run” with the reason.
- Copying another site's brand, logo, copy, or images.
- Filling pages with fake figures, reviews, or customer logos.
- Calling the work “done” without real screenshots, or, for publication, without a PASS from publication-check.
