---
tags: [learning-science, revision, stepping-stone, technique]
created: 2026-04-14
updated: 2026-04-14
---

# Active Recall et Repetition Espacee

> **Phase** : revision
> **Maturite** : stepping-stone
> **Pipeline** : PAS une etape de pipeline — mecanisme sous-jacent transversal

## Quoi

L'active recall consiste a recuperer activement de la memoire (plutot que de relire passivement). La repetition espacee (spaced repetition) consiste a planifier ces recuperations a des intervalles croissants, exploitant la courbe de l'oubli d'Ebbinghaus pour maximiser la retention a long terme avec un minimum de repetitions. Puissants ensemble — mais insuffisants comme systeme principal.

## Pourquoi ca marche

La recuperation active renforce les traces mnésiques de facon plus durable que la reencodage passif — c'est l'effet de test (testing effect), bien documente. Selon [[cognitive-load-theory]], l'acte de reconstruire l'information depuis la memoire active des schemas cognitifs plus profonds que la simple reconnaissance. La repetition espacee tire parti de la courbe de l'oubli : reviser juste avant d'oublier maximise le renforcement synaptique par neuroplasticite. Ces mecanismes sont reels et valides. Le probleme n'est pas le mecanisme, c'est l'utilisation comme systeme primaire quand l'encodage en amont est insuffisant.

**Le probleme du rate-limiting step :**

Imagine un tonneau fait de planches de bois. Si une planche est a mi-hauteur, le tonneau ne peut se remplir que jusqu'a cette planche — l'eau deborde par le point le plus bas. C'est le rate-limiting step. Si l'encodage est la planche la plus courte du systeme d'apprentissage, augmenter la quantite d'active recall ne fait pas monter le niveau de l'eau. [[sources/demo-studying-masters-1-6th]]

Le phenomene concret : des etudiants avec 4000 flashcards actives passent tellement de temps en retrieval rehearsal qu'ils n'ont plus de temps pour l'encodage de qualite. Resultat — ils recuperent de memoire... mais ce qu'ils ont mal encode. Active recall sans encodage solide = rehearsal d'erreurs et de connexions superficielles. Comme l'explique Justin Sung : "they're actually not spending as much time on the encoding aspect of the information which we know is important so that there is actually useful stuff to retrieve." [[sources/demo-studying-masters-1-6th]]

L'active recall et la repetition espacee sont le point de depart (where it begins) — pas le systeme complet. Utiles en complement d'un encodage relationnel fort. Insuffisants comme methode unique, particulierement a partir de la 3eme-4eme annee universitaire et dans les carrieres professionnelles. [[sources/demo-studying-masters-1-6th]]

## Comment

**Usage correct (post-encodage) :**
1. Completer d'abord un cycle d'encodage solide : priming, mind mapping, WPW.
2. Identifier les details L3-L4 qui necessitent une memorisation de precision (chiffres, seuils, noms propres, doses).
3. Creer des flashcards ou des prompts de recall uniquement pour ces details — pas pour la comprehension generale (deja couverte par le WPW).
4. Planifier les sessions de recall selon un algorithme de repetition espacee (RemNote, Anki).
5. Lors du recall, si la reponse ne vient pas : ne pas regarder immediatement. Tenter une reconstruction, puis verifier.

**Signe d'abus a eviter :**
- Plus de 30-40 minutes/jour sur des flashcards = signal que le systeme d'encodage est sous-investi.
- Flashcards sur des concepts (pas des faits) = signe d'encodage insuffisant en amont.

## Exemples

**Exemple positif** : apres un WPW sur l'HTA, utiliser des flashcards pour memoriser les seuils precis (HTA grade 1 : 140-159/90-99 mmHg) que le WPW a integres dans le contexte mais dont le detail exact necessite consolidation. [[sources/report-on-learning-2022]]

**Exemple negatif** : 4000 flashcards en revision quotidienne, 3h/jour de reviews, pas de WPW — le niveau de comprehension stagne parce que l'encodage n'est jamais approfondi. La courbe de progression se plafonne malgre l'investissement en temps. [[sources/demo-studying-masters-1-6th]]

**Exemple medical** : Grace (fellowship prep) a du bon encodage L1-L2 mais des gaps L3-L4 declaratifs. Dans ce cas, les flashcards ciblées sur les details manquants sont parfaitement appropriées — parce que le L1-L2 est solide. [[sources/demo-medical-consultation]]

## Position dans le systeme

STEPPING-STONE — mecanisme puissant mais incomplet sans encodage de qualite en amont. L'active recall est le moteur de consolidation de la memoire a long terme ; la repetition espacee est son planificateur. Ensemble, ils sont indispensables pour les details L3-L4. Mais ils ne peuvent pas se substituer au WPW pour la comprehension et les relations. Voir [[flashcards-remnote]] pour l'implementation pratique.

## Cross-References

- Implementation pratique : [[flashcards-remnote]]
- Technique d'encodage qui rend le recall utile : [[wpw]]
- Theorie sous-jacente : [[cognitive-load-theory]]
- Layers de connaissance (L1-L4) : [[layers-of-learning]]
- Systeme integrant tout : [[multipass-system]]
