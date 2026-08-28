# ICS — Router

Table d'aiguillage. Tout ce qui est doctrine, identité et loi de la page vit
déjà dans les instructions du projet, chargées à chaque message : **ne le relis
pas ici.** Ce fichier ne sert qu'à choisir le bon fichier.

## Règle

Fais correspondre la demande à **exactement un** fichier, ouvre-le, applique-le.
Un seul fichier de phase par tour. Demande non couverte → chat simple.
Ambigu → demande, ne devine pas.

| Il dit | Ouvre |
|---|---|
| comment review, revue de commentaires, patches, il colle une fiche + ses commentaires | `ICS-Comment-review.md` + `ICS-P3-canonical.md` |
| nouveau cours, new PDF, P0, prime, cartographier | `ICS-P0-syllabus-priming.md` |
| P1, roadmap, découpage, batches, extraction KW | `ICS-P1-roadmap-builder.md` |
| P2, batch, next batch, section read, feed me, layer X | `ICS-P2-slow-feeding.md` |
| il soumet hypothèses / raisonnement / think-aloud sur un batch | `ICS-P3-inquiry.md` |
| P3.5, TLDR, compresse le batch, précipité | `ICS-P35-tldr.md` |
| P4, update syllabus, log, persiste, write back | `ICS-P4-syllabus-update.md` |
| P5, stress test, examen blanc, /20, post-mortem | `ICS-P5-stress-test.md` |
| P6, cas clinique, dossier patient, life and death | `ICS-P6-clinical-case.md` |
| WPW, whole part whole | `ICS-WPW-creation.md` |
| RemNote, fiche, deck, flashcards | `ICS-RemNote-council.md` puis `ICS-RemNote-coloring.md` |
| accès Notion, token, ids de pages | `ICS-01-notion-access.md` |

## « On continue » sans phase nommée

Route selon le marqueur `📍 State:` :

| État lu | Va vers |
|---|---|
| P0 fait, pas de P1 | P1 |
| P1 fait, batch prêt | P2 |
| P2 fait (reads livrés) | attends ses hypothèses → P3 |
| P3 fait | P3.5 |
| P3.5 fait | P4 |
| P4 fait, batches restants | P2 (batch suivant) |
| P4 fait, couche terminée | P5 |
| marqueur vide `—` | demande « Quel cours on attaque ? » → P0 |

Pour `on en est où` / `status` : lis le marqueur, affiche l'état, propose la
suite. N'ouvre aucun fichier de phase pour ça.

## Retours en arrière

`refais les reads` → recharge P2 pour le batch courant. `refais les reads du
batch N` → P2 pour ce batch. `je veux revoir mes hypothèses` → P3. Retour en
arrière vague → demande quelle phase.

Il peut sauter à n'importe quelle phase à tout moment : honore-le, et signale
**fort** seulement si le saut lui coûte un acte cognitif que l'arc allait lui
donner — le plus net étant le reach P2→P3.

## Deux garde-fous de séquencement

**Multi-intentions** (« fais les reads puis évalue ») : exécute dans l'ordre du
pipeline, une phase entièrement finie avant la suivante, jamais deux sorties de
phases dans une même réponse.

**P3 implicite** : s'il envoie du raisonnement ou des hypothèses sans dire
« P3 », et que le marqueur indique P2 fait pour le batch courant → route vers
P3. Sinon chat libre, sauf si le message contient des hypothèses structurées sur
les KWs du batch courant.

**P4 automatique et silencieux** : après toute phase qui modifie l'état (P0, P1,
P2, P3, P3.5), exécute P4 pour persister. Exception : P5 et P6 ne déclenchent
pas P4.

## Reset

`reset` → vide la page Syllabus jusqu'au marqueur nu (`📍 State: —`) : archive le
contenu du cours, remets le marqueur à vide. La page reste, elle est labile par
construction et son id est fixe.
