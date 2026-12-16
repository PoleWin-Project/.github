## Carte Trello
<!-- Lien de la carte. Une PR = un sujet = une carte. -->


## Ce que fait cette PR
<!-- En quelques lignes : quoi et pourquoi. -->


## Type de changement
- [ ] `feat` : nouvelle fonctionnalité
- [ ] `fix` : correction de bug
- [ ] `refactor` : même comportement, code réorganisé
- [ ] `docs`, `test` ou `chore`
- [ ] Changement cassant : nouvelle version de route, `/api/v2`

## Branche cible
- [ ] `feature/*`, `fix/*` ou `chore/*` vers `develop`
- [ ] `develop` vers `main` : release
- [ ] `hotfix/*` vers `main`, à reporter ensuite sur `develop`

## Comment tester
<!-- Les étapes pour vérifier à la main. Captures si l'écran change. -->


## Checklist avant relecture
- [ ] Branche partie de `develop` à jour, ou de `main` pour un hotfix
- [ ] Tests écrits ou complétés, et ils passent
- [ ] Lint et types sans erreur
- [ ] Aucun secret, aucun `.env`, aucune donnée réelle de joueur
- [ ] Doc à jour si besoin : `swagger.yaml`, README, `contracts`
- [ ] Chaque critère d'acceptation de la carte est vérifié
- [ ] Je ne merge pas ma propre PR : j'attends la relecture d'un autre dev
