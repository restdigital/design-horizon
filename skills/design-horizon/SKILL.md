---
name: design-horizon
description: Seul point d'entrée pour tout design d'interface qui doit être beau et ne pas faire IA - site web, landing page, application, SaaS, tableau de bord, outil interne, refonte, animation façon Apple, « ça fait IA », « rends-le plus pro ». Commence par un brief « résultat d'abord » et ses questions (rien n'est construit avant), puis enchaîne dans un ordre fixe refero-design, ui-ux-pro-max, taste-skill, impeccable, apple-design, filtre-ia (+ scan anti-vibecode) et design-critique, chacun avec une preuve écrite dans un tableau de preuves, puis publication-check avant toute mise en ligne. À utiliser dès qu'on crée, refait, anime, améliore ou contrôle une interface, même si aucun skill n'est nommé. Pas pour les écrans d'une app qui a son propre skill de design, ni le jeu Roblox, ni un logo, une bannière ou des slides seuls.
---

# Design Horizon 2.3.4

Un seul nom pour le design d'interface, et la base d'un tableau de bord interne. On décrit d'abord le résultat fini (étape 0), puis la chaîne le construit. Six skills sont OBLIGATOIRES et chacun laisse une preuve écrite : ui-ux-pro-max, taste-skill, impeccable, apple-design, filtre-ia, design-critique. L'essentiel de chacun est dans `references/<nom>.md` ; le skill lui-même est chargé quand il est présent (ses scripts ne sont pas recopiés).

## Ligne de transparence (toujours, en première ligne)
Vérifie dans la liste des skills de la session : `ui-ux-pro-max`, `taste-skill:design-taste-frontend`, `impeccable:impeccable`, `apple-design`, `filtre-ia` (ou `anthropic-skills:filtre-ia`), `design-critique` (ou `anthropic-skills:design-critique`), plus `refero:refero-design` et `anti-vibecode`.
Écris : `Chaîne design : tout est disponible` ou `Chaîne design : absent(s) : <noms> -> appliqué(s) à la main depuis references/`.
Un skill absent ne dispense jamais de son étape : sa référence suffit pour l'appliquer à la main. Repli détaillé : `references/appels.md`.

## 1. Choisir le cas
| Demande | Cas | Étapes |
|---|---|---|
| Site, landing, app web, SaaS, tableau de bord | A. Chaîne complète | 0 (brief) puis 1 à 8 |
| Page ou bloc d'un site qui a sa propre charte | B. Charte propre | Charte du site d'abord (elle prime), puis 2 à 8 |
| Retouche d'un seul écran (« rends ça plus clair ») | C. Retouche (mode léger) | 2, 4, 6, 7 sur l'écran touché, depuis `references/` (pas de chargement des 7 skills) ; police et charte en place gardées ; `better` à l'étape 7 avec sa preuve : liste avant -> après de chaque changement ; signes anti-IA qui concernent tout le site = hors périmètre, listés |
| Écran, fenêtre, bouton d'une app qui a son propre skill de design | Hors champ | ce skill dédié, à part |
| Logo, identité, bannière, slides, affiche | Hors champ | `design`, `brand`, `banner-design`, `slides`, `canvas-design` |
| Jeu Roblox | Hors champ | skills `roblox-*` |

Tableau de bord interne, admin, réglages = écran d'outil : taste-skill en mode écran d'outil, impeccable en mode Operate, ui-ux-pro-max avec `--density 8`, design-critique en posture souveraine.

## 2. Ressources (règle 22 de l'AIOS)
AIOS = ton dossier de second cerveau ; adapte les chemins.

Le récap à l'utilisateur commence par les ressources, chemins complets (racine de l'AIOS + chemin), en disant lesquelles ont été ouvertes :
- `AIOS\01-projets\06-design\RESSOURCES-DESIGN-REFERO.md` : Refero Styles et styles aimés, recent.design, cosmos.so, kernclub.
- Figma en priorité (MCP Figma : maquette ou fichier existant d'abord).
- Références du projet (`references\` de l'agent ou du projet) et `AIOS\04-second-cerveau\Style\` (goûts de l'utilisateur, Checklist pas IA).
Un exemple de l'utilisateur montre un genre, jamais un modèle à copier : preview courte d'abord pour un gros travail.

## 3. La chaîne et ses preuves
Cas A : l'étape 0 vient avant tout le reste. Elle décrit le résultat, jamais le comment (ni techno, ni étapes, ni ordre des fichiers) ; le comment, ce sont les étapes 1 à 8.
- Fiche `fiches/brief-design.md` du projet, source unique : la chose finie en une phrase, pour qui, « fini » section par section, à inclure, à éviter, ton, test de réussite.
- Puis la passe du freelance qui ne peut pas rappeler : tout ce qu'il faudrait deviner, une question par point (2 ou 3 réponses, une recommandée), RIEN construit avant. Réponses recopiées dans la fiche. Utilisateur absent : réponse recommandée notée HYPOTHÈSE ; HYPOTHÈSE sur la chose finie, le public ou « fini » = preview courte avant le gros du travail.
- Le test de réussite devient la ligne `Terminé =`. Détail, modèle et format de preuve : `references/brief.md`.

Ensuite crée `a_valider/preuves-design-AAAA-MM-JJ.md` dans le projet et écris en tête `Terminé = <test de réussite du brief, écrans ou pages, largeurs, scores>`. Chaque étape remplit SA section, au format donné à la fin de sa référence, AVANT de passer à la suivante. Une section vide ou « à faire » = l'étape n'est pas faite.

| Étape | Skill | Référence | Preuve écrite exigée |
|---|---|---|---|
| 0 Brief (cas A) | aucun : fiche + passe du freelance | `references/brief.md` | Chemin de la fiche, lignes remplies n/8, questions posées / répondues / HYPOTHÈSE / INCONNU, « comment » retiré, preview exigée oui ou non |
| 1 Recherche | refero-design (+ Figma s'il y a une maquette) | fiche des ressources | 2 ou 3 références et pourquoi ; direction en une ligne (couleurs, typo, rythme, une idée de mise en page qui n'est pas « titre centré + 3 cartes ») |
| 2 Système et règles UX | ui-ux-pro-max | `references/ui-ux-pro-max.md` | Commande lancée, système retenu, ce qui est écarté et pourquoi, priorités 1 à 3 mesurées |
| 3 Direction | taste-skill | `references/taste-skill.md` | Page : inventaire, direction tirée, phrase de l'idée. Écran d'outil : question de l'écran, visage, élément propre. Puis lint et inspect : 0 FAIL |
| 4 Code et finition | impeccable (+ frontend-design pour écrire le code) | `references/impeccable.md` | `context` lancé, mode choisi, 9 contrôles du plancher sur le rendu, liste des refus vérifiée |
| 5 Mouvement et matière | apple-design | `references/apple-design.md` | Tableau interaction -> technique -> valeurs -> interruptible -> repli ; typo ; 3 signaux d'accessibilité |
| 6 Passe anti-IA | filtre-ia (+ scan anti-vibecode) | `references/filtre-ia.md` | Scan `NN/43 -> 0/43`, 8 signes passés un par un, captures avant/après, avis d'un relecteur indépendant |
| 7 Critique et polissage | design-critique, puis polissage impeccable | `references/design-critique.md` | Test des 5 s, H1 à H10 notées, posture, excise ; tout défaut de gravité 3 ou 4 corrigé puis recapturé |
| 8 Mise en ligne | publication-check | son SKILL.md | Seulement si ça part en ligne : son verdict PASSE ; sinon s'arrêter après l'étape 7 et le dire |

Chaque ligne du tableau de preuves porte un statut : FAIT, PARTIEL (raison + ce qui manque) ou NON LANCÉ (raison). Un PARTIEL ne s'écrit jamais « terminé » ; le récap compte les PARTIEL.

### Repli : outil refusé, skill absent, budget limité (règle écrite, pas d'improvisation)
- Budget ou contexte limité : on n'ouvre pas les SKILL.md complets, on applique `references/<nom>.md` (c'est leur partie opérationnelle) et la preuve dit « appliqué depuis references/ ». L'étape est FAIT si sa preuve est remplie ; on ne saute jamais l'étape elle-même.
- Refero refusé ou absent : la fiche des ressources (section 2) et 2 ou 3 sites ouverts pour de vrai (navigateur ou capture), avec l'URL et une capture ou une ligne de ce qu'on en tire. Des références citées de mémoire, non ouvertes = étape 1 PARTIEL, et une preview courte de la direction avant le gros du travail.
- Outil de capture ou navigateur refusé : captures NON LANCÉ (raison), et le livrable ne peut pas être dit fini (section 5).
- Relecteur indépendant (étape 6) : 2 passages au plus. Après un 2e « non » ou « j'hésite », écrire ce qui le fait douter et ce qui a été tenté, puis laisser trancher le contrôle final (contrôleur dans l'AIOS) ; pas de boucle sans fin.
- Détecteur (impeccable detect, scan anti-vibecode) qui signale un faux positif : enregistrer l'exception (règle ignorée ou commentaire, avec la raison) puis relancer jusqu'à 0 ; un signe « à vérifier à l'œil » reçoit un verdict écrit (oui ou non + capture), jamais laissé ouvert.
- Cible du scan : 0/43 dans le périmètre. Hors périmètre, listé avec la raison : signes qui portent sur tout le site lors d'une retouche, et sur une page locale sans domaine (og:image, page de confidentialité) qui seront traités à la mise en ligne (étape 8).

Une étape qui échoue renvoie à l'étape qui a produit le défaut, pas au début. `better` sert dans l'étape 7 d'une retouche (cas C), pas comme chaîne à part.

## 4. Arbitrages quand deux skills se contredisent
| Sujet | Règle |
|---|---|
| Sortie de ui-ux-pro-max contre règles maison | ui-ux-pro-max donne les règles UX et les jetons ; son style visuel passe au filtre de taste-skill et filtre-ia (ex. bleu marine et cartes KPI proposés pour un tableau de bord : refusés) |
| Verre, flou (apple-design le recommande, taste-skill et filtre-ia l'interdisent en décor) | Interdit par défaut. Permis seulement sur un élément qui flotte vraiment au-dessus d'un contenu qui défile (feuille, popover), justifié dans la preuve apple-design, avec repli reduced-transparency |
| Filets fins | Page : aucun (taste-skill). Écran d'outil : 1 px permis selon taste-skill (tableaux, panneaux) |
| Police | Corps : police système permise (apple-design) ; titres et voix de marque : une police choisie et chargée (taste-skill, impeccable) |
| Durées | Survol et changements d'état : transitions de 150 à 200 ms (filtre-ia) ; tout ce qui se manipule au geste : ressorts interruptibles (apple-design) |
| Marque ou charte existante | La charte gagne (impeccable : « le brief gagne ») ; le motif interdit qu'elle impose est gardé et signalé dans la preuve |
| Retouche contre fiche de direction tirée (taste-skill draw) | La police et la charte en place gardent ; la fiche tirée sert seulement aux choix que la retouche ouvre |
| Brief (étape 0) et entretien decision-business (refonte, nouveau projet) | L'entretien décide si on le fait ; le brief décrit le résultat. Ses réponses sont reprises dans la fiche, la passe du freelance ne repose que ce qui reste à deviner |
| Action qui part vers l'extérieur ou difficile à défaire (envoi, relance, suppression, paiement) | Confirmation AVANT l'action, qui montre ce qui part et à qui ; « Annuler » en plus, jamais à la place ; démo sans envoi réel : le dire dans l'écran |

## 5. Livrer
- Captures réelles nommées `avant-390.png`, `apres-390.png`, `avant-1440.png`, `apres-1440.png` (et `-768` si la tablette compte), le même jeu avant et après ; états vide, erreur et chargement provoqués au rendu et capturés ; test clavier (Tab dans l'ordre, focus visible capturé) ; stratégie mobile en une ligne (ex. « lignes en cartes à 390 px, colonne Échéance masquée, action visible ») ; aucun bouton flottant ne cache un contenu à 390 px.
- Avant/après à CHAQUE modification visible : une capture AVANT et une APRÈS, même écran, même zone ; si l'utilisateur n'est pas devant la machine, les captures partent avec le message. Pas de capture avant/après = modification non terminée.
- `a_valider/` ne contient que le livrable : tableau de preuves, `COMPTE-RENDU.md` (direction en une phrase, scan avant -> après, ce qui a été retiré et ajouté, captures, ce qui reste ou est PARTIEL) et les captures finales. Build, `node_modules`, scans intermédiaires et essais vont dans `_travail/`.
- Le contrôleur indépendant, avant toute remontée à l'utilisateur ou mise en ligne : il lit le tableau de preuves en premier.
- Récap : ressources (section 2, règle 22), puis les questions du brief restées HYPOTHÈSE ou INCONNU (cas A), puis chaîne (étape -> preuve, ou absent et appliqué à la main), scan anti-IA avant/après, ce qui reste.

## Interdits
- Sauter une étape ou laisser une section de preuve vide.
- Cas A : maquette ou code avant la passe du freelance ; « comment » écrit dans le brief.
- Annoncer une vérification non faite (« inspect 0 FAIL » sans l'avoir lancé) : écrire « non lancé, raison ».
- Recopier une marque, un logo, des textes ou des images d'un autre site.
- Faux chiffres, faux avis, faux logos clients pour remplir une page.
- Annoncer « fini » sans captures réelles, ni, pour une mise en ligne, le PASSE de publication-check.
