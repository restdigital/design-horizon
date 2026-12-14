# When design-horizon calls each skill and what to do if it is missing

| Skill | Step / case | When to load it | Fallback |
|---|---|---|---|
| Brief (worksheet and freelance review, no separate skill) | 0 | Always start here in case A | Nothing to install. Use `references/brief.md`. |
| refero-design (refero plugin) | 1 | Always in case A | Consult the design resources sheet and select 2 or 3 references manually. |
| Figma (MCP + figma-* skills) | 1 | A mockup or Figma file exists | Disclose the limitation and use the supplied screenshots. |
| ui-ux-pro-max | 2 | Always run its `--design-system` script | Use the priority table in `references/ui-ux-pro-max.md`, check manually and say « valeurs par défaut, pas de recherche ». |
| taste-skill / design-taste-frontend (plugin) | 3 | Always, for pages and tool screens | Use `references/taste-skill.md`. If Node or Chrome is missing, capture screenshots another way and disclose it. |
| impeccable (plugin) | 4, 7 | Always run `context`, apply the quality baseline before each change and polish the result | `references/impeccable.md` |
| frontend-design (plugin) | 4 | When writing interface code | Follow the direction set in step 3. |
| apple-design | 5 | Always, for motion, materials and typography | `references/apple-design.md` |
| filtre-ia (Claude account) | 6 | Always | `references/filtre-ia.md` (full text) |
| anti-vibecode | 6 | Run the scanner for code projects | Review the checklist in `references/filtre-ia.md` visually. |
| design-critique (Claude account) | 7 | Always before delivery | `references/design-critique.md` |
| better | 7 (case C) | Improve accessibility, layout and copy on a single screen | Perform case C manually. |
| Site-specific style guide skill | Case B | On every page of a site with its own style guide, that guide takes precedence | Disclose the limitation and keep the site's style unchanged. |
| publication-check | 8 | When the site or app goes live | Run checklist-lancement-web and avant-mise-en-ligne.py manually. |

For screens in an app with its own design skill, use that dedicated skill separately and skip design-horizon.
