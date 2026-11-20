# Étape 0 : le brief « résultat d'abord » (cas A seulement)

But : que l'agent ne devine plus. Chaque point deviné coûte un tour de corrections après le rendu. Le brief décrit le résultat fini ; il ne dit jamais comment le faire.

## 1. La fiche (dans le projet : `fiches/brief-design.md`, source unique)
Une page au plus. Chaque ligne est remplie, ou porte HYPOTHÈSE, ou INCONNU.

```
# Brief : <nom>
Propriétaire : <agent qui fait le design>
Date : AAAA-MM-JJ · Mis à jour : AAAA-MM-JJ

La chose finie, en une phrase : <ex. « une application de bureau qu'on ouvre le matin pour savoir quoi faire »>
Pour qui : <qui l'utilise, ce qu'il vient chercher, ce qui le ferait partir>
« Fini », section par section (dans l'ordre où on les voit) :
- <écran ou section> : <ce qu'on y voit et ce qu'on peut y faire ; textes exacts s'ils existent>
À inclure absolument : <infos, actions, données obligatoires>
À éviter absolument : <ce que l'utilisateur déteste, ce qui ferait faux ou « IA », ce qui ne doit pas revenir d'une ancienne version>
Ton : <3 adjectifs + l'exemple donné par l'utilisateur (un genre, pas un modèle à copier)>
Test de réussite : <un test concret qu'un autre agent peut vérifier, ex. « sans explication, l'utilisateur trouve sa prochaine tâche en 5 s »>

## Questions et réponses (passe du freelance)
| # | Ce que je devrais deviner | Question posée | Réponse | Statut |
|---|---|---|---|---|
| 1 | ... | ... | ... | RÉPONDU / HYPOTHÈSE / INCONNU |
```

Le « comment » n'y entre pas : ni techno, ni étapes, ni ordre des fichiers, ni « commence par ». Une phrase de l'utilisateur qui en parle (« utilise Electron ») est gardée seulement si c'est un besoin réel (« application installée sur le PC, pas une page web ») ; le choix de l'outil reste à l'étape 4.

Déjà écrit ailleurs (cadrage, fiche de decision-business, retours.md du projet) : le reprendre dans la fiche avec sa source, ne pas reposer la question.

## 2. La passe du freelance qui ne peut pas rappeler
Relire la fiche comme un prestataire qui doit livrer sans jamais pouvoir reposer de question. Sans rien construire (ni maquette, ni code) :
1. Lister tout ce qu'il faudrait deviner, du plus coûteux au moins coûteux à rattraper (le genre de produit et l'écran d'arrivée d'abord, les détails de couleur en dernier).
2. Une question par point, courte, avec 2 ou 3 réponses possibles dont une marquée « (Recommandé) », comme decision-business en mode démarrage. Ne poser que ce qui reste vraiment à deviner. Plafond selon la taille : 5 questions pour une page unique, 12 pour une application ou un site de plusieurs pages ; au-delà, garder les plus coûteuses.
3. Utilisateur présent : envoyer les questions en une seule liste numérotée ; il répond dans l'ordre qu'il veut. Chaque réponse est recopiée dans la fiche (colonne Réponse ET la ligne de la fiche qu'elle change), jamais seulement dans le chat.
4. Utilisateur absent (nuit, routine, autre agent) : la réponse recommandée est écrite avec le statut HYPOTHÈSE. Une HYPOTHÈSE sur la chose finie, le public ou « fini » oblige une preview courte avant le gros du travail (un exemple montre un genre, pas un modèle). Les questions restent dans le récap, juste après les ressources (règle 22), pour qu'il les tranche plus tard.
5. Relancer la passe une fois sur la fiche complétée : s'il reste un point à deviner, une question de plus, dans le même plafond ; sinon on passe à l'étape 1.

Ce qui se voit seulement sur un rendu (nuance de vert, police trop fine, logo) ne se règle pas par question : c'est le rôle de la preview et des étapes 3 à 7. La passe sert au fond : quoi, pour qui, quoi dedans, quoi dehors, comment on juge.

## 3. Lien avec la suite
- Le « Test de réussite » devient la ligne `Terminé =` du tableau de preuves (en plus des largeurs et scores).
- « À éviter absolument » est relu à l'étape 6 (passe anti-IA) et à l'étape 7 (critique).
- Une nouvelle demande de l'utilisateur en cours de route met d'abord la fiche à jour (date « Mis à jour »), puis le travail.

## 4. Preuve à écrire (section « 0 Brief » du tableau de preuves)
```
0 Brief : FAIT | PARTIEL | NON LANCÉ
Fiche : <chemin de fiches/brief-design.md>
Lignes remplies : n/8 (les 7 lignes de la fiche + les questions : chose finie, public, fini par section, à inclure, à éviter, ton, test, questions)
Questions posées : n · répondues : n · HYPOTHÈSE : n · INCONNU : n
« Comment » retiré de la fiche : <lignes retirées, ou « aucun »>
Preview courte exigée : oui (HYPOTHÈSE sur <ligne>) | non
```
FAIT = 8 lignes remplies et aucune question sans statut. PARTIEL = une ligne INCONNU (dire laquelle).
