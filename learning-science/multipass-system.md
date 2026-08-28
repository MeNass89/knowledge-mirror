---
tags: [learning-science, encoding, final-system, technique]
created: 2026-04-14
updated: 2026-04-14
---

# Multipass System

> **Phase** : encodage
> **Maturite** : final-system
> **Role** : chef d'orchestre — orchestre quand encoder et quand reviser a l'echelle du cours

## Quoi

Systeme d'orchestration de l'encodage a l'echelle d'un cours entier. Plusieurs passes sont appliquees layer par layer sur l'integralite du materiau, pas sujet par sujet. La Passe 1 = tout le L1 de tout le cours (ex : tout le L1 de cardiologie). La Passe 2 = tout le L2 du cours entier. La Passe 3 = tout le L3 du cours entier (flashcards). Ce n'est pas "relire plusieurs fois le meme sujet" — c'est un controle d'ordre macroscopique par couche, sur l'ensemble du cours.

Le Multipass est le chef d'orchestre, pas un instrument de plus. Il orchestre quand WPW, cued reconstruction, et flashcards interviennent. Les passes sont determinees par [[layers-of-learning]] : chaque layer dicte une passe. C'est l'architecture AIM-SHOOT appliquee systematiquement a l'echelle du cours.

## Pourquoi ca marche

L'efficacite repose sur deux principes complementaires. Premier principe : encoder layer par layer sur l'ensemble du cours permet aux connexions inter-sujets d'emerger naturellement au lieu de traiter chaque sujet en silos. Deuxieme principe : la difficulte desirable (voir [[desirable-difficulty]]) exige que chaque passe sollicite la reconstruction depuis zero a la profondeur du layer cible, pas la reconnaissance. Selon [[cognitive-load-theory]], progresser du L1 vers le L2 puis L3 reduit progressivement la charge extrinsique (structure de l'enseignement) tout en augmentant la charge germane (profondeur des relations). La repetition espacee entre les passes (au moins 3 jours entre passes) exploite la courbe d'Ebbinghaus. Le resultat : zero gaps de comprehension + details L3 consolides = niveau que "la plupart des gens ne peuvent pas atteindre dans une seule annee academique." [[sources/wpw-technique-transcript]]

## Comment

Les layers definis dans [[layers-of-learning]] determinent les passes. Chaque passe correspond a un layer et couvre l'integralite du cours.

**Passe 1 — L1 : Tout le cours (Big Picture) :**
- Timing : premiere exposition ou 3+ jours apres la derniere session d'encodage.
- Protocole : [[wpw]] complet sur chaque sujet du cours, en sequence. 2-3h par chapitre de taille standard.
- Echelle : l'integralite du cours est couverte avant de passer a la Passe 2.
- Output : liste des gaps L1 identifies pendant l'enseignement sur tout le materiau.
- Action post-passe : combler les gaps dans les sources, puis refaire le WPW sur les sections a gaps nombreux.

**Passe 2 — L2 : Tout le cours (Meccanismes et Relations) :**
- Timing : 3-7 jours apres la completion de la Passe 1 sur tout le cours.
- Protocole : [[cued-reconstruction]] sur les zones de faiblesse + les zones critiques pour l'examen. 45-90 min par sujet.
- Echelle : l'integralite du cours est couverte avant de passer a la Passe 3.
- Output : gaps residuels de precision (L3) identifies sur l'ensemble du cours.
- Action post-passe : creer des flashcards RemNote pour les details L3 manquants.

**Passe 3 — L3 : Tout le cours (Details de Precision) :**
- Timing : continu via RemNote (algorithm-driven), apres completion de la Passe 2.
- Protocole : [[flashcards-remnote]] pour les details L3 uniquement. 20-40 min/jour.
- Output : details de precision consolides en memoire long terme sur l'ensemble du cours.

**Passe Finale — Rapid Review (J-1 ou J-2) :**
- Timing : veille ou avant-veille de l'examen.
- Protocole : [[cued-reconstruction]] express sur les zones critiques du cours. PAS de relecture de notes. PAS de "WPW accelere" — la cued reconstruction EST l'outil de revision rapide.
- But : reactiver les schemas sur tout le cours, pas reapprendre.

---

**Variante Urgence — Cramming (dernier recours) :**
- Contexte : moins de 48h, matiere non encodee, examen imminent.
- Ce que ca peut faire : consolider le L1 (big picture, definitions majeures) sur les themes les plus probables. Pas L2-L3.
- Protocole abrege : WPW partiel sur les themes les plus probables. 1-2h max par sujet. Pas de flashcards (pas le temps de les consolider). Reverse explanations maintenues.
- Ce que ca ne peut pas faire : substituer un multipass normal. Le cramming est de l'encodage d'urgence — limitation des degats, pas une strategie.
- Apres l'examen : planifier un multipass complet pour consolider ce qui a ete vu en mode survie.

## Exemples

**Medecine interne — Cours de cardiologie (echelle cours) :**
- Passe 1 (S1) : WPW complet sur tous les sujets de cardiologie — IC, SCA, arythmies, valvulopathies, HTA. Gaps identifies sur l'ensemble du cours.
- Passe 2 (S2-S3) : Cued reconstruction sur chaque sujet, en ordre, focus sur les zones de faiblesse identifiees. Flashcards creees pour les details L3 manquants (seuils BNP, classes NYHA, criteres Framingham).
- Passe 3 (continu) : RemNote sur les flashcards crees pendant la Passe 2.
- Passe finale (J-1 exam) : cued reconstruction express sur les zones critiques.

**Masters — Justin Sung :** etude du cours de master avec WPW + cued reconstruction dans 1/6eme du temps attendu, avec niveau superieur aux etudiants en temps plein. La cle : encodage relationnel profond + multipass structure vs relecture + flashcards massives. [[sources/demo-studying-masters-1-6th]]

**Fellowship — Grace :** sa situation (bon L1-L2, gaps L3 declaratifs) correspond exactement a une Passe 3 du multipass. Le big picture est acquis — c'est les flashcards ciblees sur les details manquants qui vont combler le gap vers l'examen. [[sources/demo-medical-consultation]]

## Day-to-Day vs Multipass

**Attention :** Le Multipass (ALL L1 du cours → ALL L2 → ALL L3) s'applique specifiquement a l'echelle du cours sous pression de temps. Au quotidien, l'etude normale procede chapitre par chapitre : L1 du chapitre → L2 du chapitre → L3 du chapitre, puis chapitre suivant. Le Multipass est une architecture d'urgence/de course, pas le mode par defaut.

## Position dans le systeme

Systeme d'orchestration de l'encodage — integre WPW, cued reconstruction, flashcards en un pipeline coherent a l'echelle du cours. C'est le chef d'orchestre, pas un instrument de plus. Toutes les autres techniques lui sont subordonnes. La puissance du systeme vient du controle d'ordre par layer (pas par sujet) et de l'espacement entre les passes (forgetting curve exploitee). [[layers-of-learning]] est la colonne vertebrale : les layers determinent les passes.

## Mapping Claude Code ICS

| Passe Multipass | Etape ICS |
|---|---|
| Passe 1 — L1 tout le cours | P2 Slow Feeding + P3 Inquiry sur chaque section |
| Passe 2 — L2 tout le cours | WPW + Cued Reconstruction |
| Passe 3 — L3 tout le cours | P4 RemNote Flashcards |
| Passe Finale | Rapid Review pre-exam |

## Cross-References

- Backbone des passes (layers = passes) : [[layers-of-learning]]
- Etape 1 du systeme : [[wpw]]
- Etape 2 du systeme : [[cued-reconstruction]]
- Etape 3 du systeme : [[flashcards-remnote]]
- Mecanisme du recall entre les passes : [[active-recall-spacing]]
- Difficulte desirable comme principe fondateur : [[desirable-difficulty]]
- Theorie cognitive : [[cognitive-load-theory]]
