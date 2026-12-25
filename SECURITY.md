# Politique de sécurité

Merci de nous aider à protéger Polewin et ses joueurs.

## Signaler une faille

Ne publie jamais une faille dans une issue, une PR ou une discussion.
Signale-la en privé, avec le bouton « Report a vulnerability » du repo concerné :

- API : [signaler sur `backend`](https://github.com/PoleWin-Project/backend/security/advisories/new)
- App mobile : [signaler sur `frontend`](https://github.com/PoleWin-Project/frontend/security/advisories/new)
- Workflows partagés : [signaler sur `.github`](https://github.com/PoleWin-Project/.github/security/advisories/new)

Seule l'équipe Polewin voit ton signalement.

## Ce qu'il nous faut

- Le repo, le fichier ou la route touchée
- Les étapes pour reproduire
- L'impact : ce qu'un attaquant peut lire, changer ou bloquer
- Une preuve de concept si tu en as une

## Nos délais

| Étape | Délai |
|---|---|
| Accusé de réception | 3 jours ouvrés |
| Premier diagnostic | 7 jours |
| Correctif d'une faille critique ou haute | 30 jours |
| Correctif d'une faille moyenne ou basse | 90 jours |

On te tient au courant à chaque étape.
Une fois le correctif en prod, on publie l'avis de sécurité.
On te cite si tu le souhaites.

## Versions suivies

Seule la dernière version en production reçoit des correctifs.
Mets l'app à jour avant de signaler.

## Règles du jeu

Tant que tu restes dans ces règles, on ne lancera aucune poursuite :

- Teste seulement avec tes propres comptes
- Ne lis, ne garde et ne modifie aucune donnée d'un autre joueur
- Arrête-toi dès que tu prouves la faille
- Ne publie rien avant le correctif

## Hors périmètre

- Déni de service et tests de charge
- Ingénierie sociale et hameçonnage
- Failles des services tiers : signale-les à leur éditeur
- Rapports d'outils automatiques sans impact démontré
