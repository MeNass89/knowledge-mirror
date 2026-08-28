---
tags: [learning-science, encoding, final-system, technique]
created: 2026-04-14
updated: 2026-04-14
status: growing
---

# GRINDE Maps

> **Phase** : encoding
> **Maturite** : final-system
> **Pipeline** : [[_pipeline-encoding]] — grammaire interne de [[shoot]], concurrent et non sequentiel

## Quoi

Grammaire des connexions produite en temps reel pendant [[shoot]]. GRINDE n'est pas une etape apres SHOOT — c'est le systeme de typage qui gouverne chaque trait que Justin trace PENDANT qu'il lit. Les connexions sont labellisees au moment ou elles sont identifiees, pas dans un passage de formalisation post-lecture.

Technique de mind-mapping relationnel structure avec des connexions TYPEES. Pas du brainstorming libre — chaque connexion entre concepts doit avoir un TYPE explicite (causale, temporelle, conditionnelle, contrastive, exemplaire, etc.). Cette contrainte de typage est ce qui distingue GRINDE des mind maps classiques et qui force le niveau d'analyse le plus eleve de la pipeline d'encodage ICS.

**GRINDE** = acronyme dont chaque lettre correspond a un type de relation :
- **G** — Group/Category (appartient a, est un type de)
- **R** — Result/Cause (cause, entraine, produit)
- **I** — Implication (implique, signifie que, donc)
- **N** — Note/Exception (sauf si, exception, nuance)
- **D** — Detail/Description (caracterise par, defini comme)
- **E** — Example (par exemple, illustre par)

## Pourquoi ca marche

Les mind maps classiques deviennent souvent des "listes jolies" — les concepts rayonnent depuis un centre mais les connexions restent vagues ("lie a", "en rapport avec"). Cette vagueur est un signal de traitement de bas niveau : on sait que les concepts sont proches, mais pas POURQUOI ni COMMENT. GRINDE elimine cette vagueur en rendant le typage obligatoire.

Forcer le type de chaque connexion est un acte d'analyse de niveau Bloom 4-5 (analyse et evaluation) : pour dire "A CAUSE B", il faut avoir compris le mecanisme, pas juste la correlation. Pour dire "A EST UNE EXCEPTION DE B", il faut avoir identifie la regle generale et compris pourquoi A y echappe. [[cognitive-load-theory]] — c'est le peak de la charge germane, l'effort le plus productif possible.

Chaque connexion typee est un lien de schema en construction. Les schemas sont des reseaux de relations — pas des collections de faits. Un reseau de connexions GRINDE est structurellement identique a un schema expert bien forme. C'est pourquoi les apprenants qui maitrisent GRINDE "pensent" la matiere plutot que de la "rappeler".

L'obligation de challenger chaque connexion ("est-ce vraiment causal, ou juste temporal ? est-ce conditionnel ou absolu ?") produit aussi un processus de test d'hypotheses pendant l'encodage — ce qui est une forme d'effet de testing avant meme la phase de revision. [[desirable-difficulty]]

## Comment

GRINDE opère en temps réel pendant [[shoot]], pas après. Les étapes ci-dessous décrivent ce qui se passe dans le flux de lecture :

1. Pendant la lecture, identifier un concept-noeud : le noter comme boite ou cercle immediatement sur la feuille.
2. Au moment ou une connexion apparait entre deux noeuds, tracer la fleche ET la labelliser dans le meme geste. Ne jamais laisser une connexion sans label — une fleche non typee est un signal que la comprehension n'est pas encore la.
3. Challenger la connexion au moment du traçage : "Est-ce vraiment R (causal) ou juste I (implication) ? Est-ce N (exception) ou D (detail) ?" Ce challenge se fait en temps reel, pas en revue posterieure.
4. Si un noeud reste isole apres avoir été place, chercher activement sa connexion avant de continuer la lecture. Un noeud isole = signal de traitement incomplet.
5. A la fin d'une section, verifier que la carte peut se lire comme un reseau de phrases : "A causes B which enables C, except when D, which instead produces E". Si non, des connexions manquent ou sont mal typees.

**Format physique :** papier blanc sans lignes (les lignes contraignent l'organisation spatiale). Stylo, pas crayon (la friction du repassage est inutile — si on retravaile une connexion, on la raye et en fait une nouvelle, ce qui est informatif).

**Taille typique :** une GRINDE map pour un chapitre dense contient 8-20 noeuds et 15-40 connexions typees. Plus petit = manque de granularite. Plus grand = probablement du L3/L4 qui n'aurait pas du etre inclus.

## Exemples

Justin Sung dans le Live Encoding Demo produit une carte pour le chapitre sur le product leadership qui montre les quatre responsabilites en relations causales et conditionnelles les unes avec les autres, et les connecte aux concepts de "trust" et "influence" des chapitres anterieurs via des connexions de type I (implication). La carte n'est pas belle — elle est fonctionnelle : densement connectee, fleches labellisees, organisation spatiale deliberee. [[sources/demo-live-encoding]]

Dans les modules ICS avances, Justin montre la difference entre une mind map standard et une GRINDE map sur le meme contenu : la mind map ressemble a un organigramme, la GRINDE map ressemble a un circuit logique. Il souligne : "The difference is that every arrow has a reason. You can't draw an arrow in GRINDE without knowing why it's there." [[sources/demo-guided-walkthrough]]

Application en medecine (medecine interne, the learner) : une GRINDE map de la physiopathologie du choc septique montre les connexions de type R (causal) entre SIRS → activation endotheliale → vasodilatation → hypoperfusion, avec des connexions N (exception) vers les cas ou la vasoplegic predomine, et des connexions I (implication therapeutique) vers chaque mecanisme. Ce type de carte est directement reproductible lors d'un examen de raisonnement clinique.

## Position dans le systeme

GRINDE est la grammaire interne de [[shoot]] — les deux sont concurrents, pas sequentiels. SHOOT produit des connexions ; GRINDE les type. Ils se passent dans le meme geste, au meme moment, sur la meme feuille.

La sortie est une carte relationnelle structuree des connaissances L1/L2, qui constitue la representation-cible de la matiere. Cette carte est la reference pour la phase de revision : [[wpw]] (Whole-Page Writing) demande de reconstruire ce reseau de memoire, sans la carte sous les yeux.

GRINDE sans [[shoot]] n'a pas de sens — SHOOT est le flux de lecture dont GRINDE est la contrainte de typage. Ils ne peuvent pas etre separes.

## Cross-References

- [[shoot]] — produit la matiere premiere relationnelle que GRINDE formalise
- [[layers-of-learning]] — GRINDE ne s'applique qu'aux L1/L2 ; essentiel de ne pas faire des cartes GRINDE pour du L3
- [[cognitive-load-theory]] — le typage des connexions est le peak de la charge germane
- [[wpw]] — utilise les GRINDE maps comme reference pour la reconstruction de memoire en revision
- [[aim]] — la posture de questionnement qui a permis d'identifier les connexions que GRINDE formalise
- [[desirable-difficulty]] — le challenge du typage comme forme de testing pendant l'encodage
- [[sources/demo-live-encoding]] — demonstration de GRINDE map en direct
- [[sources/demo-guided-walkthrough]] — distinction formelle mind map vs. GRINDE map
