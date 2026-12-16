<!-- regles-communes:debut -->
## Règles communes Polewin

### Contrôle humain
- Propose d'abord, attends un « ok », puis agis. Une étape à la fois.
- Jamais de mode auto-accept ni de `--dangerously-skip-permissions`.
- Respecte le cadrage d'architecture. Un écart se discute avant d'être codé.

### Toute demande qui modifie le code
Peu importe la formulation : « fais le ticket 89 », « ajoute un bouton pour
quitter l'écurie », « la page des pronos plante », « change la couleur du header ».
Dès que la demande demande de modifier du code, suis ce déroulé complet.
Une question ou une explication n'est pas concernée : réponds simplement.

1. Retrouve la carte Trello.
   - Le dev donne un numéro ou un titre : lis cette carte.
   - Sinon, cherche la carte qui correspond à la demande et propose-la au dev.
   - Aucune carte ne correspond : propose d'en créer une avant de coder.
   🛑 Attends que le dev confirme la carte.
2. Lis le code concerné. Propose un plan découpé en tâches. 🛑 Attends l'ok.
3. Crée la branche depuis `develop` à jour : `feature/us-89-titre-court`,
   ou `fix/…` pour un bug.
4. Code tâche par tâche, en suivant les règles de ce fichier. 🛑 Ok à chaque tâche.
5. Écris ou complète les tests. Lance-les, avec le lint et les types.
6. Vérifie la sécurité du diff : secrets, données perso, failles.
7. Mets à jour la doc touchée : `swagger.yaml`, README, `contracts`.
8. Propose le commit, puis la PR vers `develop` avec le modèle. 🛑 Ok avant push.
9. Vérifie chaque critère d'acceptation de la carte, un par un.

Si une étape échoue, arrête-toi et explique. Ne saute jamais une étape.
Même un petit changement suit ce déroulé : il sera juste plus court.

### Sécurité
- Ne lis jamais : `.env`, `.env.*` sauf `.env.example`, `*.pem`, `*.key`, `*.p8`, `*.p12`, `.infisical.json`.
- Aucun secret dans le code, les logs, les tests ou les messages de commit.
- Aucune donnée réelle de joueur dans les prompts, les tests ou les seeds.

### Git
- Branches : `feature/*`, `fix/*`, `chore/*` depuis `develop`. `hotfix/*` depuis `main`.
- Commits : Conventional Commits, en français. `feat(scope): description`.
- Interdit : push sur `main` ou `develop`, `push --force`, `reset --hard`, merger une PR.
- Une PR = un sujet. Elle passe la CI avant relecture.

### Code
- TypeScript strict. Pas de `any` sans commentaire qui le justifie.
- Pas de nouveau dossier racine ni de nouvelle dépendance sans accord en PR.
- Node 26, version lue dans `.nvmrc`.

### Prod
- Ne touche jamais à la prod ni à sa base. Le déploiement passe par la CI.
<!-- regles-communes:fin -->
