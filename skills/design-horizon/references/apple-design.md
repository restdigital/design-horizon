# apple-design dans design-horizon (étape 5, mouvement, matière, typographie)

Source : skill apple-design (synthèse des conférences WWDC d'Apple, notamment « Designing Fluid Interfaces » 2018 et « The Details of UI Typography » 2020, traduites pour le web). Pas de licence indiquée dans le fichier : résumé avec nos mots ; les valeurs numériques sont des faits publiés par Apple. Pour le code d'exemple, charger le skill.

## Le principe
Une interface paraît vivante quand le mouvement part de la valeur affichée, hérite de la vitesse du doigt, projette l'élan vers l'avant et peut être rattrapé et inversé à tout instant. L'outil pour ça : les ressorts.

## Règles
1. Réponse : retour au moment de l'appui (pointerdown), pas au relâchement ; aucune attente artificielle sur le chemin de l'entrée ; pendant un glisser, l'interface suit 1:1 tout du long.
2. Manipulation directe : l'élément reste collé au doigt en gardant le point où on l'a saisi (Pointer Events + `setPointerCapture`) ; garder un historique court positions + temps pour connaître la vitesse.
3. Interruptible, toujours : jamais d'entrée bloquée pendant une transition ; repartir de la valeur affichée, jamais de la cible ; pas de transition CSS ni de `@keyframes` pour ce qui se manipule au geste ; à l'inversion, garder la vitesse (pas de « mur ») ; X et Y en deux ressorts séparés.
4. Ressorts plutôt que durées fixes. Deux réglages : amortissement (1,0 = sans rebond) et réponse (en secondes, ce n'est pas une durée).
5. Passage du geste à l'animation : la vitesse de relâchement devient la vitesse initiale du ressort (relative = vitesse / (cible - position) si l'API le demande).
6. Projection de l'élan : point d'arrivée = position + (v / 1000) x d / (1 - d), d environ 0,998 (0,99 plus sec) ; viser le point d'accroche le plus proche de cette projection.
7. Cohérence spatiale : sortir par le chemin d'entrée ; menus et popovers naissent de leur déclencheur (`transform-origin`).
8. Bords élastiques : résistance progressive au-delà d'une limite, jamais d'arrêt sec.
9. Gestes : seuil de 10 px avant de choisir une direction ; reconnaître les gestes en parallèle dès le premier mouvement ; double-tap seulement là où il existe.
10. Fluidité : animer transform et opacity ; `will-change` seulement après une mesure.
11. Multisensoriel : son, vibration et image sur la même image ; seulement pour les moments qui comptent (succès, erreur, validation, accroche).

## Valeurs de référence
| Besoin | Valeur |
|---|---|
| Ressort par défaut | amortissement 1,0, réponse 0,3-0,4 s (Motion : `bounce: 0, duration: 0.4`) |
| Déplacement (type PiP) | 1,0 / 0,4 |
| Rotation | 0,8 / 0,4 |
| Tiroir, feuille | 0,8 / 0,3 |
| Rebond | amortissement environ 0,8, SEULEMENT après un geste avec élan (lancer, glisser relâché) |
| Bouton pressé | `scale(0.97)` en 100 ms |
| Approche typographique | titres grands négatifs (environ -0,02em), corps proche de 0 ; jamais une valeur unique pour toutes les tailles |
| Interligne | serré sur les grands titres (environ 1,05), plus large sur le corps (environ 1,5) |

## Matières et profondeur
- Translucidité (`backdrop-filter`) = calque fonctionnel qui flotte au-dessus d'un contenu qui défile, jamais un décor. Ne jamais empiler deux surfaces claires translucides.
- Plus la surface est grande, plus la matière est épaisse (flou et ombre plus forts).
- Tâche modale : voile qui assombrit l'arrière ; panneau parallèle : décalage sans voile.
- Texte sur matière : plus contrasté, un peu plus gras, légèrement espacé ; jamais un gris plat.
- Bord de défilement : léger fondu là où le contenu passe sous l'élément flottant, au lieu d'un filet.
- Apparition d'une matière : flou et échelle animés ensemble, pas un simple fondu.

## Accessibilité du mouvement (trois signaux, tous gérés)
- `prefers-reduced-motion: reduce` : fondus courts à la place des glissements, ressorts et parallaxes ; plus de rebond.
- `prefers-reduced-transparency: reduce` : surfaces opaques, plus de flou.
- `prefers-contrast: more` : fonds presque pleins et bordure nette.
- Éviter les fonds plein écran qui bougent, les oscillations lentes vers 0,2 Hz, les sauts de luminosité.

## Fondations (les 8 principes Apple, pour raisonner)
But, contrôle (annuler plutôt que confirmer ; confirmation seulement pour l'irréversible), responsabilité, familiarité, flexibilité, simplicité (pas minimalisme), soin du détail, plaisir (résultat des sept autres). Quatre retours : état, fin, avertissement, erreur (validation dans le champ, pas à l'envoi). Chaque écran répond à : où suis-je, où aller, qu'y a-t-il, comment sortir. Libellés précis plutôt que génériques.

## Preuve exigée (section apple-design du tableau de preuves)
```
| Interaction | Technique | Valeurs | Interruptible ? | Repli reduced-motion |
|---|---|---|---|---|
| <ex. ouverture du panneau> | ressort Motion | bounce 0, duration 0.4 | oui, repart de la valeur affichée | fondu 200 ms |
Typo : approche titres <valeur> / corps <valeur> · interligne titres <valeur> / corps <valeur>
Matières : <aucune> ou <élément flottant + pourquoi fonctionnel>
Signaux gérés : reduced-motion oui/non · reduced-transparency oui/non · contrast oui/non
Retour à l'appui : oui (pointerdown) / non, corrigé
```

