# design-critique dans design-horizon (étape 7, critique sur captures réelles)

Source : skill design-critique (compte Claude). Pas de licence indiquée : résumé avec nos mots. Le fond est public (10 heuristiques de Nielsen, Laws of UX, Krug « Don't Make Me Think », Cooper « About Face »). Pour les catalogues complets et les modèles de rapport, charger le skill.

## Principe
On ne juge pas au goût mais à l'efficacité : « est-ce que ça marche pour la personne qui veut finir sa tâche ? ». Chaque remarque cite un principe nommé et donne une correction précise. Doute : écrire « à tester », pas deviner.

## Déroulé (sur captures 390 px et 1440 px du rendu réel)
1. Contexte : qui, pour quoi faire, à quel moment du parcours, quelles contraintes.
2. Test des 5 secondes : de quoi parle l'écran ? quelle action principale ? où cliquer d'abord ? qu'est-ce qui gêne ? Pas de réponse en 5 s = problème de hiérarchie.
3. Heuristiques de Nielsen, une par une :
   H1 état du système visible · H2 langage du monde réel · H3 contrôle et sortie (annuler, retour) · H4 cohérence et standards · H5 prévention des erreurs · H6 reconnaître plutôt que se souvenir · H7 souplesse et raccourcis · H8 design épuré (chaque élément mérite sa place) · H9 erreurs compréhensibles et réparables · H10 aide au bon endroit.
   Gravité : 0 pas un problème · 1 cosmétique · 2 mineur · 3 majeur (à corriger avant livraison) · 4 catastrophe (bloque la tâche).
4. Lois UX à vérifier : proximité, similarité, région commune, hiérarchie visuelle ; Hick (plus de 5-7 choix sans filtre), Miller (listes de plus de 7 sans groupes) ; Fitts (cibles petites ou loin), Doherty (retour visible en moins de 400 ms), Postel (saisie tolérante), Tesler (le système fait le travail) ; Von Restorff (l'important ressort, pas tout à la fois) ; Jakob (marche comme les sites connus).
5. Posture du produit : souveraine (des heures, attention pleine : dense, couleurs calmes, raccourcis, clavier d'abord ; c'est un tableau de bord interne), transitoire (quelques secondes : évident, rapide), en arrière-plan (pas d'interface sauf problème).
6. Excise (travail inutile) : navigation, modales, effort mental, mémoire. Compter les interactions de la tâche principale et celles qui la font vraiment avancer : l'écart est l'excise.
7. Temps de réponse : moins de 100 ms instantané · 100 ms-1 s petit indicateur · 1-10 s barre ou squelette · plus de 10 s tâche de fond + notification.
8. Architecture de l'information : rangée selon la tête de l'utilisateur, pas selon le code ; libellés précis et constants ; on sait où on est.
9. Textes : utiles, clairs, responsables ; un message d'erreur dit quoi, pourquoi, comment réparer.
10. Test de Krug : on trouve en balayant, on choisit juste du premier coup, c'est évident sans réfléchir, on sait où on est, le design respecte l'utilisateur.
11. Synthèse : défauts classés par gravité, les plus graves d'abord.

## Formule d'une remarque
« [Ce qui ne va pas] + [principe violé] + [pourquoi ça gêne l'utilisateur] + [correction précise] ».
Ex. : « 12 entrées de menu au premier niveau (Hick) : on cherche trop longtemps. Correction : 5 groupes, le détail au clic. »

## Preuve exigée (section design-critique du tableau de preuves)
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

