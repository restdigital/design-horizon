<p align="center">
  <img src="assets/banner.png" alt="Design Horizon" width="100%">
</p>

<p align="center">
  <img alt="Licence MIT" src="https://img.shields.io/badge/licence-MIT-2F5BFF?style=flat-square">
  <img alt="Skill Claude" src="https://img.shields.io/badge/Claude-skill-060A14?style=flat-square">
  <img alt="Version 2.3.3" src="https://img.shields.io/badge/version-2.3.3-8E9AB2?style=flat-square">
</p>

# design-horizon — Design Horizon

**Un seul point d'entrée pour tout design d'interface qui doit être beau et ne pas faire IA : site, landing page, application, SaaS, tableau de bord.**
*One entry point for interface design that looks crafted, not AI-made.*

## ✦ Ce que fait le skill

| | |
|---|---|
| **Le résultat d'abord** | Étape 0 : une fiche décrit la chose finie, puis une liste de questions lève tout ce qu'il faudrait deviner. Rien n'est construit avant. |
| **Une chaîne fixe** | refero-design, ui-ux-pro-max, taste-skill, impeccable, apple-design, filtre-ia (+ scan anti-vibecode), design-critique, puis publication-sure avant la mise en ligne. Six skills obligatoires : ui-ux-pro-max, taste-skill, impeccable, apple-design, filtre-ia, design-critique. |
| **Une preuve par étape** | Chaque étape remplit sa section d'un tableau de preuves : section vide = étape non faite. |
| **Transparence** | Première ligne : quels skills de la chaîne sont disponibles ; les absents sont appliqués à la main depuis `references/`. |
| **Arbitrages écrits** | Quand deux skills se contredisent, la règle de priorité est dans le SKILL.md. |

## ✦ Installation

**Télécharger** : bouton vert **Code → Download ZIP**, ou :

```bash
git clone https://github.com/horizonchapter/design-horizon.git
```

**Claude Code** (pour tous tes projets) :

```bash
cp -r design-horizon/skills/design-horizon ~/.claude/skills/
```

**Claude (app et web)** : importe le fichier [`design-horizon.zip`](design-horizon.zip) dans les réglages des skills de Claude.

## ✦ Utilisation

- « Refais cette landing page, elle fait trop IA. »
- « Crée le tableau de bord de mon app. »
- « Rends les animations de ce panneau plus fluides. »
- « Anime cette section façon Apple. »

## ✦ Crédits et licences

Le dossier `references/` contient des **résumés écrits avec nos mots** des skills tiers que la chaîne appelle, plus une référence écrite pour ce skill (brief) ; aucun de leurs fichiers n'est copié (vérifié par comparaison de passages). Les skills eux-mêmes restent à installer chez leurs auteurs :

| Skill | Auteur ou source | Licence |
|---|---|---|
| impeccable | Paul Bakaus | Apache-2.0 |
| taste-skill | Leonxlnx | MIT |
| ui-ux-pro-max | nextlevelbuilder | MIT |
| apple-design | synthèse des conférences WWDC d'Apple | pas de licence indiquée : résumé en mots propres |
| design-critique, refero-design | skill Claude et plugin Refero | non redistribués |

## ✦ Structure

```
design-horizon/
├── skills/design-horizon/
│   ├── SKILL.md           la chaîne et ses règles
│   ├── CHANGELOG.md
│   └── references/        un fichier par étape (appels, apple-design, brief,
│                          design-critique, filtre-ia, impeccable,
│                          taste-skill, ui-ux-pro-max)
├── design-horizon.zip
└── assets/             bannière
```

## ✦ Voir aussi

[publication-sure](https://github.com/horizonchapter/publication-sure) · [memoire-relais](https://github.com/horizonchapter/memoire-relais) · [pdf-sobre](https://github.com/horizonchapter/pdf-sobre) · [decision-business](https://github.com/horizonchapter/decision-business) · [skill-booster](https://github.com/horizonchapter/skill-booster) · [clearmind](https://github.com/horizonchapter/clearmind)

## ✦ Licence

[MIT](LICENSE). Historique des versions : [CHANGELOG](CHANGELOG.md).
