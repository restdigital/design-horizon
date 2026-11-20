# impeccable dans design-horizon (étapes 4 et 7, plancher de finition et polissage)

Source : plugin impeccable 4.8.0 (licence Apache 2.0). Résumé et reformulé avec nos mots, pas de copie du texte d'origine ; pour le détail, charger le skill `impeccable:impeccable` et ses fichiers `reference/`.

## Démarrage
- Une fois par session, depuis la racine du projet : `"<dossier du skill impeccable>/scripts/impeccable" context` (Windows sans sh : `& "<dossier>/scripts/impeccable.cmd" context`). Il charge PRODUCT.md, DESIGN.md et le brief de la surface. Échec : le dire en une ligne, puis lire PRODUCT.md et DESIGN.md à la main, sans inventer ce qui manque.
- Pas de PRODUCT.md sur un nouveau produit : `impeccable init` d'abord (une seule fois).

## Choisir le mode (selon la surface, pas selon le produit)
| Mode | La réussite du visiteur | Exemples | Ambition |
|---|---|---|---|
| Persuade | Décider et agir | Landing, prix, campagne | Forte, un point de vue |
| Operate | Finir une tâche | tableau de bord interne, admin, réglages, outil | Précision et retenue ; motifs connus |
| Read | Comprendre | Docs, guide, article | Structure d'abord |
| Experience | Être dans l'oeuvre | Portfolio, galerie | L'oeuvre mène, l'interface s'efface |

## Règles de conduite
- Le brief gagne : une esthétique, une police ou une palette imposée se respecte, même si elle déclenche un avertissement.
- Retouche = on garde l'identité, les textes et tout ce qui est hors du périmètre. Refonte = on remplace le monde visuel en entier. Jamais un mélange des deux.
- Vérifier en regardant le rendu aux tailles réelles, et grouper les corrections avant de recapturer.

## Plancher de finition (à lire juste avant toute modification d'interface)
Contrôles sur le rendu, pas des intentions :
- Contraste : corps et placeholder 4,5:1, grand texte 3:1 ; sur fond coloré, texte secondaire teinté de la couleur, jamais gris.
- Profondeur : une ombre a un décalage et un flou doux ; un halo coloré sans décalage = décoration.
- Espacement : groupes serrés, séparations larges, plus d'espace au-dessus d'un titre qu'en dessous.
- Typo : corps 65-75 caractères par ligne, titre d'affichage 6rem maximum, approche jamais sous -0,04em, paliers de taille et de graisse nets, vrai texte testé à chaque largeur.
- Mouvement : un seul moment travaillé, pas le même effet d'entrée partout ; sortie exponentielle depuis un état déjà visible.
- États : survol, désactivé, chargement, erreur, vide, focus clavier, contenu réel.
- Surfaces du navigateur : sélection de texte, curseur, barres de défilement, anneaux de focus, décalage de soulignement, chiffres tabulaires : tous stylés depuis la palette (le signe le moins cher d'un site construit).
- Textes : la langue du produit ; un bouton nomme son action ; une erreur dit le problème et la sortie.

À refuser quand rien dans le brief ne le justifie :
- Grille de cartes identiques icône + titre + texte comme structure ; cartes imbriquées (toujours faux).
- Gabarit « gros chiffre + petit libellé + stats + accent ».
- Petit sur-titre au-dessus d'un titre : INTERDIT, sans exception.
- Numéros de section 01 / 02 / 03 sans valeur d'information ; une modale sans besoin.
- Texte en dégradé ; verre et flou décoratifs ; bordure gauche ou droite colorée de plus de 1 px ; ombre décalée dure hors monde néo-brutaliste ; sparklines et anneaux de progression en remplissage ; monospace comme costume ; police système comme voix d'affichage d'une page de marque ; emoji ou glyphes à la place d'icônes ; clair ou sombre choisi par catégorie au lieu de l'usage réel.

## Polissage (étape 7 : ordre de tri)
1. Tâche bloquée, perte de données, état trompeur, chemin inaccessible.
2. États manquants : chargement, vide, erreur, succès, désactivé, droits.
3. Flux, hiérarchie, responsive, écarts au système.
4. Incohérences visuelles et de mouvement.
5. Nettoyage du code et des fichiers.
Ne pas finir un coin parfaitement en laissant le reste en dessous.

## Commandes utiles
`critique`, `audit` (accessibilité, perf, responsive), `polish`, `harden` (erreurs, i18n, cas limites), `typeset`, `layout`, `quieter`, `distill`, `onboard` (premier lancement, états vides).

## Preuve exigée (section impeccable du tableau de preuves)
```
context : lancé (ou « échec, lu PRODUCT.md / DESIGN.md à la main »)
Mode choisi : <Persuade|Operate|Read|Experience> parce que <raison>
Plancher (9 contrôles) : contraste <mesure> · profondeur · espacement · typo <mesure> · mouvement · états · surfaces navigateur · textes · couverture -> chacun OK ou corrigé : <quoi>
Refus : aucun motif de la liste présent (ou présent car le brief l'impose : <citation>)
Polissage : défauts trouvés par niveau 1 à 5 et corrigés
```

