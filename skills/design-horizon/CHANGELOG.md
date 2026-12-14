# Changelog design-horizon

## 1.0.0 (2026-11-20)
- Création par le CTO sur décision de l'utilisateur (tri des skills du 20/11) : chef d'orchestre de la chaîne design en 7 étapes, ligne de transparence, rappel des ressources (règle 22).
- Essai : cas fictif déroulé, 7 skills sur 7 trouvés dans ~/.claude.


## 2.0.0 (2026-11-20, super-skills)
- Un seul point d'entrée pour tout le design d'interface : 4 cas (chaîne complète, écran d'une app avec son propre skill de design, page d'un site avec sa propre charte, retouche d'un écran) et hors champ écrit (logo, bannière, slides, Roblox).
- Passe anti-IA : filtre-ia repris en entier dans references/anti-ia.md (historique, non fourni) + scanner anti-vibecode (43 signes) appelé ; references/appels.md = quand charger chaque skill et repli s'il manque.
- Étape 2 : taste-skill, ui-ux-pro-max et impeccable rattachés ; étape 6 : publication-check remplace checklist-lancement-web + seo-page-audit.
- Chemin privé remplacé par un chemin depuis la racine de l'AIOS.
- Essai : scan anti-vibecode sur un site réel : 0/43 trouvés + 6 à l'oeil, vérifiés sur une capture d'accueil.

## 2.1.0 (2026-11-20, demande de l'utilisateur : « vraiment respectés », base d'un tableau de bord interne)
- Skill de design d'une app dédiée retiré du point d'entrée : renvoi en hors champ.
- Skills obligatoires, chacun avec sa référence : references/ui-ux-pro-max.md, taste-skill.md, impeccable.md, filtre-ia.md (ex anti-ia.md, renommé ; historique, non fourni), design-critique.md. Résumés avec nos mots (licences : impeccable Apache 2.0, taste-skill MIT, autres sans licence écrite) ; scripts appelés, pas recopiés.
- Chaîne en 8 étapes, une étape par skill obligatoire, chacune remplit sa section du tableau de preuves (a_valider/preuves-design-AAAA-MM-JJ.md) ; section vide = étape non faite.
- Arbitrages écrits entre skills (verre et flou, filets, police, durées, sortie de ui-ux-pro-max, charte existante).
- Tableau de bord interne = écran d'outil : taste-skill mode écran d'outil, impeccable Operate, ui-ux-pro-max --density 8, posture souveraine.
- Essai : `search.py "internal ops dashboard dense" --design-system --density 8` fonctionne ; il propose bleu marine et cartes KPI, refusés par l'arbitrage (preuve que le filtre est utile).

## 2.2.0 (2026-11-20, corrections après le banc : 5 cas joués, moyenne 7,4)
- Repli écrit (le défaut le plus fréquent du banc : 7 cas « vérification annoncée non faite ») : budget limité = références appliquées depuis references/ avec preuve, sans sauter l'étape ; Refero refusé = 2 ou 3 sites ouverts pour de vrai, sinon étape 1 PARTIEL + preview ; outil de capture refusé = pas « fini » ; relecteur indépendant 2 passages au plus puis le contrôle final tranche ; faux positif d'un détecteur = exception enregistrée puis relance à 0 ; signes « à vérifier à l'œil » tranchés un par un.
- Scan anti-vibecode : cible 0/43 dans le périmètre, signes hors périmètre (retouche, page locale sans domaine) listés avec leur raison (fin de la contradiction « 0/43 » contre retouche).
- Statut par étape dans le tableau de preuves : FAIT / PARTIEL / NON LANCÉ.
- Cas C en mode léger (étapes 2, 4, 6, 7 depuis references/, police en place gardée, preuve de `better` = liste avant -> après).
- Arbitrages ajoutés : retouche contre fiche tirée ; action vers l'extérieur ou difficile à défaire = confirmation avant, « Annuler » en plus.
- Livrer : jeu de captures nommé et identique avant/après, états vide/erreur/chargement et clavier testés au rendu, stratégie mobile en une ligne, bouton flottant qui ne cache rien, COMPTE-RENDU.md, dossier a_valider propre (build et scans dans _travail/).
- Non testé sur un cas joué (plafond de crédit atteint) : vérifié par relecture contre les 30 défauts du banc (RESULTATS.md, section design-horizon).

## 2.3.0 (2026-11-20, étape 0 « Brief »)
- Étape 0 « Brief » avant l'étape 1 (cas A seulement, pas la retouche du cas C) : fiche `fiches/brief-design.md`, source unique (chose finie en une phrase, public, « fini » section par section, à inclure, à éviter, ton, test de réussite), sans aucun « comment ».
- Passe du freelance qui ne peut pas rappeler : tout ce qu'il faudrait deviner, une question par point avec une réponse recommandée, rien construit avant ; réponses recopiées dans la fiche ; utilisateur absent = HYPOTHÈSE, et preview courte si l'HYPOTHÈSE porte sur la chose finie, le public ou « fini ».
- Le test de réussite devient la ligne `Terminé =` ; section « 0 Brief » dans le tableau de preuves ; détail dans references/brief.md (idée tirée d'un article Codelynx, rien recopié).
- Essai avant/après sur un cas réel (non fourni) : environ la moitié des corrections demandées après rendu auraient été tranchées par les questions avant tout rendu (ESTIMÉ, relecture statique) ; les corrections de goût restent pour la preview.

## 2.3.1 (2026-11-20, relecture de contrôle)
- Plafond de questions selon la taille : 5 pour une page unique, 12 pour une application ou un site de plusieurs pages ; la relance reste dans le plafond.
- Preuve « 0 Brief » : n/8 = les 7 lignes de la fiche + les questions.

## 2.3.3 (2026-11-20, apple-design réintégré)
- apple-design réintégré à la demande de l'auteur : étape 5 « Mouvement et matière » appuyée de nouveau sur le skill apple-design, référence `references/apple-design.md` (ex `mouvement-matiere.md`, renommée), avec sa source et son crédit (conférences WWDC d'Apple), résumé avec nos mots.
- Six skills obligatoires (ui-ux-pro-max, taste-skill, impeccable, apple-design, filtre-ia, design-critique) : liste et nombre alignés dans le SKILL.md, la ligne de transparence, references/appels.md et le README.
- La variante 2.3.2 sans apple-design est annulée.

## 2.3.2 (2026-11-20, étape 5 autonome, annulée en 2.3.3)
- Étape 5 « Mouvement et matière » : appuyée sur une référence interne, `references/mouvement-matiere.md` (mouvement au geste, ressorts, élan, matières, typographie fine, trois réglages d'accessibilité), écrite avec nos mots ; plus aucun skill externe à installer pour cette étape.
- Cinq skills obligatoires (ui-ux-pro-max, taste-skill, impeccable, filtre-ia, design-critique) : liste et nombre alignés dans le SKILL.md, la ligne de transparence et references/appels.md.
- references/appels.md : ligne de l'étape 0 (brief) ajoutée.

## 2.3.4 (2026-11-21, avant/après)
- Étape 5 « Livrer » : une capture AVANT et une APRÈS pour chaque modification visible, même écran, même zone ; sans elles, la modification n'est pas terminée.
