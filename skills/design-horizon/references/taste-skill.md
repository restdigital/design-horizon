# taste-skill dans design-horizon (étape 3, direction artistique et règles maison)

Source : plugin taste-skill 2.1.5, skill `design-taste-frontend` (licence MIT). Résumé avec nos mots ; les chiffres viennent de l'étude du skill (247 sites de galerie, 23 écrans de produits réels). Les scripts (`draw.mjs`, `lint.mjs`, `inspect.mjs`) restent dans le skill : on les lance. Node 22+ et Chrome ou Edge requis.

## D'abord : page ou écran d'outil ?
- Page (lue et défilée : landing, vitrine, portfolio) -> « La course d'une page ».
- Écran d'outil (on y travaille : tableau de bord interne, admin, réglages, boîte de réception) -> « Écran d'outil » ; lire en entier `references/app-screens.md` du skill taste-skill installé (non fourni ici) avant de commencer.

## La course d'une page
1. Inventaire du sujet : 8 à 12 choses qui n'appartiennent qu'à ce client (nom et sens, lieu, chiffres, contrainte, matières, rituels, objets imprimés).
2. L'argument : une ligne « affirmation + preuve » par section ; une section sans affirmation est supprimée.
3. Tirer 3 directions : `node <skill>/scripts/draw.mjs --sector <secteur> --brief "<une ligne>" --sections <rôles> --options 3`, en choisir une pour une raison écrite, puis `--direction <id>`. Marque existante : `--keep palette,type`. La feuille tirée s'adopte, on ne la mélange pas avec sa mise en page habituelle.
4. L'idée : « Sur cette page, [chose du sujet] devient [procédé de la direction]. » Test du concurrent : si la phrase marche aussi pour le concurrent, ce n'est pas une idée. Plus UNE chose vivante (le visiteur fait quelque chose avec le vrai contenu, marche au pouce, repli sans script).
5. Les mots avant le code : titre de 2 lignes maximum à toutes les largeurs (environ 32 caractères), une phrase d'appui juste dessous, une action principale nommée ; tout le contenu réel ; aucune preuve inventée (clients, avis, presse, logos, statistiques).
6. Construire sans mouvement : jetons, héros, sections (deux voisines n'ont jamais la même mise en page), images (au moins 4 vraies images), marges égales, aucun vide de plus d'une demi-hauteur d'écran.
7. Porte : `node <skill>/scripts/lint.mjs <sources>` puis `node <skill>/scripts/inspect.mjs <url ou index.html>` (1440, 768, 390 px). 0 FAIL ; chaque WARN défendable en une phrase. Sur le build de production, pas le serveur de dev.
8. Regarder : ouvrir chaque capture, critique écrite, corriger les 3 plus gros problèmes, 3 tours maximum.
9. Mouvement : 8 éléments animés au minimum, entrée échelonnée de 60-90 ms, montée de 16-32 px avec opacité, transform et opacity seulement, repli reduced-motion.

## Règles maison des pages (vérifiées par inspect.mjs)
Titre de 2 lignes maximum · un `h1` clair au premier écran et un titre par section · marges extérieures égales · pas de sur-titre ni de pastille au-dessus d'un titre · pas de monospace hors code · pas de numérotation 01/02/03 · pas de filets fins ni de boîtes de 1 px · pas de dégradés · pas d'ombre au repos ni de halo · pas de violet, indigo ni crème + terre cuite · pas de petites capitales espacées · pas de cartes à icône · pas de verre ni de navigation en pilule flottante · pas d'emoji ni de formes décoratives · pas de mot stylé dans un titre · 2 polices maximum.

Lois chiffrées : titres d'affichage approche -0,02 à -0,05em, interligne 0,85-1,05 ; texte 16-20 px, interligne 1,45-1,6, 45-75 caractères ; 5 tailles maximum ; aligné à gauche ; marges 16-32 px ; 120-240 px entre sections ; un fond, une encre, un accent ; boutons carrés ou ronds complets (le rayon « doux » de 9-16 px est le défaut des sites faibles).

## Écran d'outil (le cas d'un tableau de bord interne)
- La couleur va sur les données, pas sur le décor : environ 3 % de pixels colorés, 5 % maximum.
- Une seule question par écran, répondue par le plus gros bloc ; à 1440x900, chaque bloc demandé montre son titre et ses premières lignes ; la tâche la plus fréquente à un clic.
- Le produit a un visage : sa marque et son nom en haut du menu, une police choisie et vraiment chargée, une teinte sur la donnée principale, UN élément que seul ce produit a (à nommer dans les notes).
- KPI = texte, pas tuiles : libellé au-dessus, valeur 24-30 px en graisse 400-600, jamais 48 px ; pas d'icône dans un rond, pas de sparkline ; écart en mots avec sa période, gris pour zéro.
- Titre d'écran : un nom à 24 px graisse 600 ; pas de « Bon retour » ni de bandeau d'accueil.
- Surfaces plates : bordure 1 px (environ 1,1-1,3:1 contre le fond) OU un palier de ton, jamais les deux ; ombre seulement sur ce qui flotte (menu, popover, dialogue).
- Tableaux : filets de 1 px, pas de zèbre ni de bande d'en-tête ; en-têtes 12 px gris en casse de phrase ; chiffres tabulaires alignés à droite.
- Pastilles 16-24 px, teinte pâle et texte foncé de la même teinte, seulement dans les lignes.
- Icônes 14-20 px, contour, une seule famille, grises.
- Libellés 12-14 px, rien sous 11 px.
- Graphiques : une teinte par graphique, 4 teintes maximum par écran ; 3-5 lignes de grille légères ; pas de légende pour une seule série ; ligne droite de 2 px sans remplissage.
- Menu latéral sur le fond de page (pas de menu sombre sur écran clair, pas de thème bleu marine) ; élément actif en pilule grise neutre ; bouton principal presque noir.
- États honnêtes : zéro affiché 0, valeur absente = tiret gris, section vide qui garde son cadre ; jamais Lorem, Acme, John Doe ni chiffres ronds de vanité ; totaux calculés depuis les lignes.
- Commandes : `node <skill>/scripts/draw.mjs --app --kind <type> --brief "<produit>"` puis `node <skill>/scripts/inspect.mjs --app <url>`.

## Preuve exigée (section taste-skill du tableau de preuves)
```
Type : page | écran d'outil
Page : inventaire (8-12 éléments) · direction tirée <nom, graine> et pourquoi · phrase de l'idée + test du concurrent · chose vivante
Écran d'outil : la question de l'écran · le visage choisi · l'élément propre au produit · % de pixels colorés (estimé)
lint.mjs : <n> problèmes -> 0 · inspect.mjs : <n> FAIL -> 0 FAIL à 1440/768/390 · WARN restants défendus : <phrase>
(Node ou Chrome absent : le dire, captures prises autrement)
Critique du dernier tour : score et 3 défauts restants
```

