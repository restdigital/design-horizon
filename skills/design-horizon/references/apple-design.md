# apple-design dans design-horizon (étape 5, mouvement, matière, typographie)

Source et crédit : skill apple-design, synthèse des conférences WWDC d'Apple, notamment « Designing Fluid Interfaces » (2018) et « The Details of UI Typography » (2020), traduites pour le web. Pas de licence indiquée par le skill : ce fichier est un résumé écrit avec nos mots, aucun texte d'Apple ni du skill n'est recopié ; les valeurs numériques sont des faits publiés par Apple dans ces conférences. Pour le code d'exemple, installer et charger le skill apple-design.

## L'idée
Une interface paraît vivante quand elle répond tout de suite, suit la main sans retard et accepte d'être reprise en plein mouvement. Ce qui se manipule au geste s'anime avec des ressorts, pas avec des durées fixes.

## Règles du mouvement
1. Réponse immédiate : le retour visuel part à l'appui (`pointerdown`), pas au relâchement. Aucune attente ajoutée entre l'entrée et la réaction.
2. Suivi direct : pendant un glisser, l'élément reste sous le doigt ou le pointeur, au point exact où on l'a saisi (Pointer Events + `setPointerCapture`). Garder les dernières positions avec leur horodatage pour calculer la vitesse.
3. Toujours interruptible : une transition en cours n'empêche jamais une nouvelle entrée. On repart de la valeur affichée à l'écran, jamais de la cible prévue. Pas de transition CSS ni de `@keyframes` sur ce qui se manipule. Si l'utilisateur inverse le geste, la vitesse est conservée. Un ressort par axe (X et Y séparés).
4. Ressorts : deux réglages suffisent. L'amortissement (1,0 = aucun rebond, plus bas = rebond) et le temps de réponse (en secondes, la raideur ressentie ; ce n'est pas une durée totale).
5. Relais du geste : au relâchement, la vitesse mesurée devient la vitesse de départ du ressort (vitesse relative = vitesse / distance restante si la bibliothèque la demande).
6. Élan : estimer où l'élément s'arrêterait s'il glissait seul, avec un freinage par milliseconde `d` : arrivée = position + (v / 1000) x d / (1 - d), avec d autour de 0,998 (0,99 pour un arrêt plus sec). Puis viser le point d'accroche le plus proche de cette estimation.
7. Logique spatiale : un élément repart par où il est arrivé ; un menu ou un popover s'ouvre depuis le bouton qui le déclenche (`transform-origin`).
8. Limites souples : au-delà d'une butée, la résistance augmente progressivement ; jamais d'arrêt net.
9. Gestes : attendre environ 10 px de déplacement avant de décider de la direction ; écouter plusieurs gestes possibles dès le premier mouvement ; double-tap seulement là où il a un sens.
10. Performance : n'animer que `transform` et `opacity` ; `will-change` seulement si une mesure montre un besoin.
11. Retours combinés : son, vibration et image arrivent sur la même image, et seulement pour les moments qui comptent (succès, erreur, validation, accroche).

## Valeurs de départ
| Besoin | Valeur |
|---|---|
| Ressort par défaut | amortissement 1,0, réponse 0,3 à 0,4 s (bibliothèque Motion : `bounce: 0, duration: 0.4`) |
| Déplacer un élément flottant | 1,0 / 0,4 |
| Rotation | 0,8 / 0,4 |
| Tiroir, feuille qui monte | 0,8 / 0,3 |
| Rebond | amortissement autour de 0,8, SEULEMENT après un geste lancé (glisser relâché avec vitesse) |
| Bouton pressé | `scale(0.97)` en 100 ms |
| Espacement des lettres | légèrement négatif sur les grands titres (vers -0,02em), proche de 0 sur le corps ; il varie avec la taille, jamais une valeur unique |
| Interligne | serré sur les grands titres (vers 1,05), plus aéré sur le corps (vers 1,5) |

## Matière et profondeur
- Translucidité (`backdrop-filter`) : réservée à un calque qui flotte vraiment au-dessus d'un contenu qui défile (feuille, popover, barre). Jamais en décor. Jamais deux surfaces claires translucides l'une sur l'autre.
- Plus une surface est grande, plus elle est dense : flou et ombre plus marqués.
- Tâche qui bloque le reste : un voile assombrit l'arrière-plan. Panneau consulté à côté : décalage, sans voile.
- Texte posé sur une matière : contraste plus fort, graisse un cran au-dessus, espacement un peu ouvert ; jamais un gris plat.
- Là où le contenu passe sous un élément flottant : un léger fondu plutôt qu'un filet.
- Une matière qui apparaît anime son flou et son échelle ensemble, pas un simple fondu.

## Accessibilité du mouvement (trois réglages, tous gérés)
- `prefers-reduced-motion: reduce` : fondus courts à la place des glissements, ressorts et parallaxes ; aucun rebond.
- `prefers-reduced-transparency: reduce` : surfaces opaques, plus de flou.
- `prefers-contrast: more` : fonds presque pleins et bordures nettes.
- À éviter dans tous les cas : fond plein écran qui bouge, oscillation lente (vers 0,2 Hz), saut brusque de luminosité.

## Bases pour raisonner
- Laisser la main : « Annuler » plutôt que « Êtes-vous sûr ? » ; une confirmation seulement pour ce qui ne se rattrape pas.
- Quatre retours à prévoir : état en cours, fin, avertissement, erreur. L'erreur s'affiche dans le champ, au moment de la saisie, pas à l'envoi.
- Chaque écran dit où l'on est, où l'on peut aller, ce qu'il contient et comment en sortir.
- Simple n'est pas vide : retirer ce qui n'aide pas, garder ce qui guide. Libellés précis (« Enregistrer le devis ») plutôt que génériques (« Valider »).
- Le plaisir vient en dernier : il naît du reste bien fait, pas d'un effet ajouté.

## Preuve exigée (section apple-design du tableau de preuves)
```
| Interaction | Technique | Valeurs | Interruptible ? | Repli reduced-motion |
|---|---|---|---|---|
| <ex. ouverture du panneau> | ressort Motion | bounce 0, duration 0.4 | oui, repart de la valeur affichée | fondu 200 ms |
Typo : espacement titres <valeur> / corps <valeur> · interligne titres <valeur> / corps <valeur>
Matières : <aucune> ou <élément flottant + pourquoi il est fonctionnel>
Réglages gérés : reduced-motion oui/non · reduced-transparency oui/non · contrast oui/non
Retour à l'appui : oui (pointerdown) / non, corrigé
```
