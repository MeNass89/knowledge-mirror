---
tags: [learning-science, theory]
created: 2026-04-14
updated: 2026-04-14
---

# Cognitive Load Theory (CLT)

> **Type** : theorie fondatrice
> **Auteur** : Sweller (1988, 2011) — applique a ICS par Dr Justin Sung

## Quoi

La CLT est la theorie de l'architecture cognitive humaine qui fonde l'ensemble du systeme ICS. Elle postule que les ressources cognitives disponibles pour apprendre sont fixes et limitees, et que leur allocation determine la qualite de l'apprentissage. L'enjeu central pour tout apprenant : minimiser les depenses cognitives inutiles et maximiser celles qui construisent des schemas durables.

## Architecture cognitive : memoire de travail vs memoire a long terme

**Memoire de travail (MT)** : severement limitee. 4 a 7 chunks d'information simultanes au maximum (Miller, 1956 ; Cowan, 2001). Elle traite l'information entrante, mais ne la retient pas longtemps sans encodage actif. C'est le goulot d'etranglement de tout apprentissage.

**Memoire a long terme (MLT)** : effectivement illimitee. Stocke des schemas — des structures organisees qui compriment l'information en unites fonctionnelles. Un expert en echecs ne voit pas 32 pieces separees : il voit des configurations, des ouvertures, des patterns. Chaque schema en MLT occupe UN slot en MT, peu importe sa complexite interne.

**L'implication cle :** apprendre, c'est construire des schemas en MLT qui reduisent progressivement la charge en MT. Un debutant est cognitivamente fragile parce qu'il n'a pas de schemas — il doit traiter chaque element separement. Un expert est cognitivamente robuste parce que ses schemas compressent des dizaines d'elements en un seul chunk disponible pour la MT.

Source directe : Sweller, 2011 ; Kahneman, 2011 (System 1 = reconnaissance de patterns via MLT / System 2 = traitement conscient couteux en MT). [Report on Learning, p.10-12]

## Les trois types de charge cognitive

### 1. Charge intrinseque
La difficulte inherente au contenu lui-meme. Un concept avec 10 elements interdependants a une charge intrinseque plus elevee qu'un concept isole. Elle est **fixe** — on ne peut pas la modifier sans changer le contenu. On peut la gerer en sequencant les concepts du plus simple au plus complexe ([[layers-of-learning]]).

### 2. Charge extrinseque (extraneous load)
Charge generee par la METHODE d'apprentissage, pas par le contenu. C'est du cout cognitif pur sans benefice pour l'apprentissage. Exemples : naviguer un mauvais support de cours, decoder un code de couleur arbitraire, gerer une interface complexe. **Objectif : eliminer.** ICS reduit la charge extrinseque en proposant des formats standardises (mind maps, GRINDE, templates de pipeline) qui permettent au cerveau de diriger toute son energie vers le contenu.

### 3. Charge germane (germane load)
Charge cognitive investie dans la **construction de schemas**. C'est l'effort productif — le seul qui produit un apprentissage durable. Exemples : etablir les relations entre deux concepts, generer une implication, tester une hypothese, enseigner un concept a voix haute. **Objectif : maximiser.** La difficulte desirable [[desirable-difficulty]] EST de la charge germane.

**Resume operationnel :** Methode = eliminer l'extrinseque + maximiser le germane. ICS est entierement concu autour de ce principe.

[Report on Learning, p.10-14 ; Sweller, 2011]

## Orders of Learning et Taxonomie de Bloom

ICS distingue deux grands niveaux d'apprentissage, alignes sur la Taxonomie de Bloom :

**Lower-Order Learning (LOL) — niveaux 1-2 Bloom :**
- Se souvenir (recall de definitions, listes, faits)
- Comprendre (paraphrase, resumé)
- Exige peu de charge germane — encodage superficiel, schemas peu structures
- Forte rate de declin mnemonique, necessite beaucoup de repetitions

**Higher-Order Thinking (HOT) — niveaux 3-6 Bloom :**
- Appliquer (utiliser un concept dans un nouveau contexte)
- Analyser (decomposer, trouver des relations, des patterns)
- Evaluer (juger, comparer, critiquer)
- Creer (synthetiser, generer du nouveau)
- Exige une charge germane elevee — mais produit des schemas riches, durables, transferables

ICS pousse systematiquement vers les niveaux HOT pendant la phase d'encodage, pas pendant la revision. L'idee critique : tenter du HOT pendant l'encodage initial peut etre contre-productif si les schemas L1 ne sont pas encore en place (charge intrinseque trop elevee). D'ou l'importance des [[layers-of-learning]] — construire le squelette HOT d'abord, puis remplir avec les details.

[Report on Learning, p.15-16]

## Implications pratiques pour l'apprenant

1. **La facilite ressentie n'est pas un indicateur de qualite d'apprentissage.** Ce qui se sent facile = charge germane faible = peu de construction de schemas. Voir [[desirable-difficulty]].

2. **Lire pour comprendre = LOL.** La comprehension immediate est necessaire mais insuffisante. L'encodage durable demande un investissement actif de charge germane au-dela de la simple comprehension.

3. **Chaque technique doit etre evaluee a travers le prisme CLT :** genere-t-elle de la charge extrinseque (mauvaise conception, format complexe) ou de la charge germane (questionnement actif, construction de relations) ?

4. **Le sequencage compte.** Commencer par les L1 reduit la charge intrinseque lors du traitement des L2, qui peuvent s'accrocher a des schemas existants plutot qu'a du vide.

5. **Les experts semblent apprendre plus vite** non pas parce qu'ils ont une meilleure MT, mais parce que leurs schemas MLT reduisent la charge intrinseque effective — ils traitent des chunks deja organises, pas des elements bruts.

[Report on Learning, p.17-19]

## Principes CLT cles identifies dans le rapport

**Information Store Principle** : les differences de performance entre individus s'expliquent en grande partie par la richesse des schemas en MLT, pas par la capacite brute de la MT. Implication : le seul investissement rentable a long terme est de construire des schemas solides.

**Borrowing and Reorganising Principle** : on apprend en empruntant l'information des MLT des autres (sources, professeurs, textes) et en la reorganisant dans notre propre MLT. Les nouvelles informations qui conforment aux schemas existants s'integrent ; celles qui les contredisent sont affaiblies (d'ou l'importance du questionnement actif pour detecter les contradictions).

**Randomness as Genesis Principle** : quand aucun schema existant ne s'applique, le cerveau engage une strategie "generate and test" — il genere des hypotheses et les teste. Ce processus est cognitivement couteux mais produit des schemas originaux. C'est le mecanisme sous-jacent de l'[[inquiry-based-learning]] et du [[kolb-experiential-cycle]] (stade Active Experimentation).

[Report on Learning, p.12-13]

## Position dans le systeme ICS

La CLT est le fondement theorique de CHAQUE decision de design dans ICS. Elle repond a la question "pourquoi cette technique plutot qu'une autre ?"

- [[aim]] : maximise la charge germane via le questionnement continu ; elimine la charge extrinseque du surlignage passif
- [[shoot]] : externalise les schemas construits pendant l'AIM, liberant la MT pour le prochain cycle
- [[grinde-maps]] : structure qui compresse l'information en schemas relationnels — exactement ce que la CLT prescrit
- [[wpw]] : force la charge germane maximale en reconstruisant les schemas depuis la MLT
- [[layers-of-learning]] : gere la charge intrinseque par sequencage L1 → L2 → L3
- [[active-recall-spacing]] : reinvestissement periodique de charge germane pour consolider les schemas contre l'oubli

## Cross-References

- [[desirable-difficulty]] — charge germane elevee = difficulte ressentie : le pont entre theorie et vecu
- [[inquiry-based-learning]] — IBL comme application de la charge germane a travers le questionnement
- [[kolb-experiential-cycle]] — le cycle Kolb vu comme sequence d'activations de charge germane
- [[layers-of-learning]] — gestion de la charge intrinseque via sequencage
- [[aim]] — maximisation de la charge germane a chaque instant de lecture
- [[shoot]] — externalisation des schemas pour liberer la MT
- [[grinde-maps]] — construction explicite de schemas relationnels
- [[wpw]] — testing de tous les niveaux Bloom = charge germane maximale
- [[active-recall-spacing]] — consolidation des schemas par retrieval actif
- [[hobbies/health/neuroscience/neuroplasticity]] — la formation de schemas = recablage neural ; les deux theories decrivent le meme phenomene a des niveaux differents d'analyse
- Creator parallel: [[../health/mental-health/diviney/the-attributes/09-compartmentalization|Diviney CH9 — Compartmentalization]] — Diviney's 3-step compartmentalization loop (assess-prioritize-focus) is the neural implementation of extraneous load reduction; efficient compartmentalization = less extraneous load on working memory during performance
- Creator parallel: [[../health/exercise/magness/do-hard-things/08-keep-your-mind-steady|Magness DHT CH8 — Keep Your Mind Steady]] — Magness's equanimity training reduces what functions as extraneous cognitive load: the catastrophic appraisal layer that inflates the subjective cost of stress; equanimity trained = cognitive resources available for germane load
- Creator parallel: [[../health/focus-productivity/shinzen/science-of-enlightenment/05-insight-and-purification|Shinzen SoE CH5 — Insight and Purification]] — Shinzen's tangling model (10×10=100 vs 10+10=20) is the phenomenological description of extraneous cognitive load generation; equanimity (R→0) = systematic extraneous load reduction; the Fundamental Theorem is CLT applied to contemplative practice
- Related: [[construal-level-theory]] — LOL (Lower-Order Learning) = low construal; HOT (Higher-Order Thinking) = high construal. Same structural mapping.
