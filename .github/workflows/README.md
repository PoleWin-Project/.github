# Workflows partagés

Ce dossier range les workflows communs aux repos Polewin.
Un repo les appelle au lieu de les copier.

`validate.yml` n'est pas partagé : il vérifie ce repo.

## Appeler un workflow partagé

```yaml
jobs:
  ci:
    uses: PoleWin-Project/.github/.github/workflows/node-ci.yml@<sha-complet> # v1.0.0
    permissions:
      contents: read
    with:
      node-version-file: .nvmrc
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

- Toujours un SHA complet, jamais `@main`. Renovate le met à jour.
- Les secrets passent un par un. Jamais `secrets: inherit`.
- Les permissions sont données par l'appelant, au plus juste.

## Écrire un workflow partagé

- Déclenché par `workflow_call` seulement.
- Chaque entrée est déclarée dans `inputs`, avec un type et une description.
- `permissions` au plus juste, en tête du fichier et par job.
- Actions fixées par SHA complet, version en commentaire.
- `actions/checkout` avec `persist-credentials: false`.
- Jamais `${{ github.event.* }}` directement dans un `run:`. Passe par une
  variable `env:`, sinon un titre de PR peut injecter une commande.
- Aucun secret, aucune adresse ni aucun nom de serveur en dur : ce repo est public.
- Un `timeout-minutes` sur chaque job.

## Gérer les différences entre repos

On met en commun ce qui est vraiment pareil. Le reste vit dans le repo.

| Écart | Où le mettre |
|---|---|
| Petit : une commande ou une option change | Un `input` du workflow partagé, avec une valeur par défaut |
| Propre à un seul repo : Postgres, `docker build`, `expo install --check` | Un job en plus dans le workflow du repo, à côté de l'appel |
| Tout un pan que seuls certains repos font : image Docker | Un autre workflow partagé, appelé seulement par eux |

Exemple côté back :

```yaml
jobs:
  commun:
    uses: PoleWin-Project/.github/.github/workflows/node-ci.yml@<sha-complet> # v1.0.0
    with:
      build-command: npm run build

  test-db:
    # Job du back seulement : tests avec un Postgres de service
```

- Jamais de `if:` sur le nom du repo dans un workflow partagé.
  S'il en faut un, l'étape n'est pas commune : sors-la dans le repo.
- Un `input` de plus vaut mieux qu'une copie du workflow.

## Versions

Un changement cassant d'un workflow partagé crée un tag `vX.0.0`.
Les repos appelants passent au nouveau SHA par une PR Renovate.
