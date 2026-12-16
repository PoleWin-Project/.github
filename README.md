# .github

Fichiers communs à tous les repos de l'organisation Polewin.
GitHub lit ce repo pour chaque repo qui n'a pas son propre fichier.

Ce repo est public : un repo public ne peut appeler un workflow
que s'il est rangé dans un repo public. Rien d'interne n'y va.

## Contenu

| Fichier | Rôle |
|---|---|
| `.github/PULL_REQUEST_TEMPLATE.md` | Modèle de PR de tous les repos |
| `.github/ISSUE_TEMPLATE/` | Formulaires d'issue : bug et idée |
| `.github/workflows/` | Workflows partagés, appelés par `workflow_call`. Voir son README |
| `SECURITY.md` | Comment signaler une faille, et nos délais |
| `renovate-config.json` | Preset Renovate commun |
| `agents/regles-communes.md` | Source du bloc « Règles communes » des `AGENTS.md` |

## Utiliser le preset Renovate

Dans le `renovate.json` d'un repo :

```json
{
  "extends": ["github>PoleWin-Project/.github:renovate-config"]
}
```

## Règles communes des agents IA

Chaque repo Polewin copie ce bloc dans son `AGENTS.md`,
entre les balises `regles-communes:debut` et `regles-communes:fin`.
Pour le changer, modifie `agents/regles-communes.md` ici, puis reporte-le dans chaque repo.

## Contribuer

Branche depuis `main`, puis PR vers `main`.
Une relecture est obligatoire. La CI vérifie la config Renovate et les workflows.
