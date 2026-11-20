# filtre-ia dans design-horizon (étape 6, passe anti-IA)

Source : skill filtre-ia de l'utilisateur (15/11), repris en entier ici (skill perso, aucune licence tierce). Le scanner du skill anti-vibecode est appelé, pas recopié. But : une interface que personne ne soupçonne d'avoir été faite par une IA.

## 1. Mesurer
1. Scan automatique, si anti-vibecode est installé : `node <dossier du skill anti-vibecode>/scripts/scan.mjs <racine du projet>`. Il liste les signes trouvés (numéro, fichier, ligne) sur 43 et les signes « à vérifier à l'oeil ». Noter le compte : `NN/43`.
2. Captures de chaque écran, 390 px et 1440 px, regardées une par une avant de juger.

## 2. Signes à chasser (à l'oeil, sur les captures)
- Cartes arrondies partout avec ombre douce et bordure grise identiques ; tout est dans une boîte.
- Dégradés violet ou bleu, halos lumineux, verre dépoli décoratif sans raison.
- Emojis ou icônes génériques devant chaque titre ; pastilles colorées partout.
- Grilles de 3 ou 4 cartes de même taille avec titre + phrase + icône.
- Titres du type « Supercharge your workflow », textes vagues, majuscules partout, tirets longs dans chaque phrase.
- Espacements uniformes (aucune hiérarchie), tout centré, boutons tous en pilule.
- Police par défaut (Inter partout sans travail de graisse et de taille), chiffres non tabulaires.
- Données factices ou états vides non traités.
Plus les signes « à l'oeil » sortis par le scan (fond blanc plat partout, titre centré + deux boutons, 3 cartes côte à côte, espacements incohérents, aucune vraie démo du produit, pages lentes).

## 3. Corriger comme un studio
- Hiérarchie : une seule chose importante par écran, le reste plus petit et plus calme.
- Moins de boîtes : séparer par l'espace (page) ou par des filets de 1 px (écran d'outil, voir taste-skill) plutôt que par des cartes.
- Typographie : 2 graisses, 3 ou 4 tailles maximum, chiffres tabulaires dans les tableaux et statistiques.
- Couleur : une teinte d'accent, utilisée rarement ; gris légèrement teintés plutôt que neutres. Ne jamais remplacer un cliché par un autre (dégradé violet -> dégradé bleu = même signe).
- Densité d'outil pro (type Linear, Vercel, Arc) : alignements stricts sur une grille, tailles de clic correctes, états survol, actif, désactivé, chargement, vide et erreur tous dessinés.
- Textes courts, concrets, en français naturel ; libellés d'action précis (« Programmer », pas « Envoyer »).
- Détails pro : micro-transitions de 150 à 200 ms (survol, état), focus visible, raccourcis clavier affichés, infobulles sobres.
- Contenu réel : aucun témoignage, compteur ou mur de logos inventé. Ce qui n'existe pas encore est retiré, pas simulé. Pages légales manquantes : créées avec des champs `TODO` à remplir, jamais d'identité inventée.

## 4. Vérifier
- Scan relancé : compte avant -> après (`NN/43` -> `0/43`).
- Nouvelles captures avant/après ; la liste du point 2 passée : zéro signe restant.
- Un relecteur qui n'a pas fait le travail (contrôleur ou sous-agent) répond à : « Est-ce que ça ressemble à un produit fait par une équipe de design ? » S'il hésite, on reprend.

## Preuve exigée (section filtre-ia du tableau de preuves)
```
Scan anti-vibecode : avant NN/43 -> après 0/43 (ou « scanner absent, liste à l'oeil seule »)
Signes du point 2 : 8 lignes, chacune « absent » ou « corrigé : <quoi, où> »
Captures avant/après : <chemins>
Relecteur indépendant : <qui> -> « oui » (sinon reprise)
3 propositions d'amélioration : 1) ... 2) ... 3) ...
```

