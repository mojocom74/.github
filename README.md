# .github — Mojocom

Repo spécial de l'organisation [Mojocom](https://github.com/mojocom74). GitHub l'utilise pour :

- **`profile/README.md`** : la page d'accueil publique de l'organisation sur github.com/mojocom74
- **les fichiers communautaires par défaut** (`CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`) : ils s'appliquent à tous les repos de l'orga qui n'ont pas les leurs
- **`ISSUE_TEMPLATE/` et `PULL_REQUEST_TEMPLATE.md`** : modèles d'issues et de PR par défaut
- **`workflow-templates/`** : modèles de GitHub Actions proposés dans l'onglet *Actions → New workflow* de chaque repo

> ⚠️ Ce repo doit être **public** pour que le profil et les fichiers par défaut fonctionnent.
> Pour un README visible uniquement par les membres, créer un repo `.github-private` avec un `profile/README.md`.

## Structure

```
.github/
├── profile/README.md              # Profil public de l'organisation
├── CONTRIBUTING.md                # Conventions de dev Mojocom
├── SECURITY.md                    # Signalement de failles
├── CODE_OF_CONDUCT.md
├── SUPPORT.md
├── PULL_REQUEST_TEMPLATE.md
├── ISSUE_TEMPLATE/
│   ├── config.yml
│   ├── bug_report.yml
│   ├── feature_request.yml
│   └── client_request.yml
└── workflow-templates/
    ├── wp-php-lint.yml            # Lint PHP + PHPCS WordPress
    ├── wp-php-lint.properties.json
    ├── deploy-o2switch.yml        # Déploiement rsync/SSH vers o2switch
    └── deploy-o2switch.properties.json
```

## Mise à jour

Toute modification sur `main` est prise en compte immédiatement par GitHub.
