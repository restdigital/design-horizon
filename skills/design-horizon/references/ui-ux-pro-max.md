# ui-ux-pro-max dans design-horizon (étape 2, système et règles UX)

Source : skill ui-ux-pro-max (dépôt nextlevelbuilder/ui-ux-pro-max-skill). Résumé avec nos mots ; les données (styles, palettes, polices, 120 règles UX) restent dans le skill : on lance son script, on ne les recopie pas.

## Rôle
Donner le système de départ (style, palette, polices, espacements, anti-motifs) et les règles UX chiffrées. Sa sortie est une PROPOSITION : elle passe ensuite au filtre de taste-skill et de filtre-ia (voir Arbitrages dans SKILL.md).

## Commandes (depuis la racine du projet)
- Nouveau projet ou nouvel écran : `python <dossier du skill ui-ux-pro-max>/scripts/search.py "<produit> <secteur> <2-3 mots>" --design-system -f markdown`
  - Tableau de bord interne : ajouter `--density 8` (espacements 8-32 px) ; page vitrine : `--density 3`.
  - Garder le système : `--persist -p "<Projet>" --output-dir <racine du projet>` -> `design-system/<projet>/MASTER.md`. Si MASTER.md existe déjà : le lire, ne jamais passer `--force` sans accord.
- Question précise : `... "<2-5 mots>" --domain ux|color|typography|chart|icons|landing|gsap`.
- Pile connue (détectée dans package.json, jamais supposée) : `... "<mots>" --stack nextjs|react|astro|html-tailwind|svelte|vue|shadcn`.
- `python` absent : `python3`, puis `py -3`.
- 0 résultat ou hors sujet : UNE nouvelle requête plus étroite avec `--domain` explicite ; toujours vide -> dire « pas de correspondance, valeurs par défaut » et ne pas présenter ça comme une donnée.

## Règles par priorité (à vérifier dans cet ordre)
| # | Domaine | Minimum exigé | À éviter |
|---|---|---|---|
| 1 | Accessibilité | Contraste texte 4,5:1 (3:1 grand texte et éléments non textuels), alt, clavier, libellés aria | Retirer le focus, bouton icône sans nom |
| 2 | Tactile, interaction | Cible 44x44 px (48 dp Android), 8 px entre cibles, retour de chargement | Survol seul, changement d'état à 0 ms |
| 3 | Performance | WebP/AVIF, chargement paresseux, place réservée (CLS < 0,1) | Reflows, décalages de mise en page |
| 4 | Style | Adapté au type de produit, cohérent, icônes SVG | Mélange plat/skeuomorphe, emoji comme icône |
| 5 | Responsive | Mobile d'abord, meta viewport, aucun défilement horizontal | Largeurs fixes en px, zoom bloqué |
| 6 | Typo et couleur | Corps 16 px, interligne 1,5, jetons sémantiques | Corps < 12 px, gris sur gris, hex en dur |
| 7 | Animation | Durée selon le contexte, sens du mouvement, continuité | Une durée pour tout, animer width/height, pas de reduced-motion |
| 8 | Formulaires | Libellé visible, erreur près du champ, aide | Placeholder comme libellé, erreurs seulement en haut |
| 9 | Navigation | Retour prévisible, 5 entrées max en barre basse, liens profonds | Navigation surchargée |
| 10 | Graphiques | Légende quand plusieurs séries, infobulles | Couleur comme seul indicateur |

## Contrôle avant livraison (version web, tiré de sa liste canonique)
- Testé à 375-390 px et en paysage ; reduced-motion actif ; texte agrandi sans casse.
- Contraste vérifié en clair ET en sombre, séparément (jamais déduit d'un thème).
- Icônes d'une seule famille, un seul trait, tailles en jetons ; icône décorative `aria-hidden`.
- État pressé sans décalage de mise en page ; état désactivé non cliquable et lisible.
- Ordre du focus = ordre visuel ; rien de collant ne cache le focus.
- Glisser ou balayer a toujours une alternative bouton ou clavier.
- Formulaire en échec : erreurs gardées près des champs, résumé lié si plusieurs.

## Pièges
- La détection automatique du domaine se trompe (« font » = typography ou google-fonts) : passer `--domain`.
- Le script propose parfois des clichés que la maison interdit (essai du 20/11 sur « tableau de bord ops » : palette bleu marine, cartes KPI). On garde ses règles et ses jetons d'espacement ; le style visuel passe au filtre de taste-skill.
- Ne mettre aucune donnée privée du projet dans la requête.

## Preuve exigée (section ui-ux-pro-max du tableau de preuves)
```
Commande lancée : <commande exacte>
Résultat retenu : style <nom> · palette <rôles + hex> · polices <titre / texte> · espacement <échelle>
Écarté et pourquoi : <ex. bleu marine = interdit taste-skill app>
Priorités 1 à 3 vérifiées sur le rendu : contraste <valeur mesurée> · cibles <taille> · CLS <valeur ou « non mesuré »>
```

