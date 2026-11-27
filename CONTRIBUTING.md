# Contribuer aux projets Mojocom

Ces règles s'appliquent à tous les repos de l'organisation, sauf si un repo a son propre `CONTRIBUTING.md`.

## Branches

| Branche | Rôle |
|---|---|
| `main` | Production. Ce qui est sur `main` est en ligne (ou prêt à l'être). |
| `staging` | Optionnelle : préproduction / recette client. |
| `feature/<sujet>` | Nouvelle fonctionnalité |
| `fix/<sujet>` | Correction de bug |
| `hotfix/<sujet>` | Correctif urgent en production |

On ne pousse jamais directement sur `main` : on passe par une Pull Request.

## Commits

On suit [Conventional Commits](https://www.conventionalcommits.org/fr/), en français :

```
feat: ajout du bloc "Horaires" sur la page contact
fix: correction du calcul de livraison WooCommerce
style: alignement du header sur mobile
chore: mise à jour des dépendances npm
docs: ajout de la procédure de déploiement
```

Types courants : `feat`, `fix`, `style`, `refactor`, `perf`, `chore`, `docs`, `security`.

## Pull Requests

- Une PR = un sujet.
- Remplir le modèle de PR (contexte, captures si visuel, comment tester).
- Au moins une relecture avant merge quand c'est possible.
- Merge en *squash* de préférence pour garder un historique lisible.

## Conventions de code WordPress

- Respecter les [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/) (PHPCS `WordPress`).
- Préfixer fonctions, hooks, options et classes avec le préfixe du projet (ex. `mojo_`, `clientx_`).
- Échapper en sortie (`esc_html`, `esc_attr`, `esc_url`, `wp_kses_post`), valider/assainir en entrée, nonces sur les formulaires et actions AJAX.
- Chaînes traduisibles avec le *text domain* du thème ou plugin.
- Pas de modifications dans le thème parent ni dans les plugins tiers : thème enfant ou plugin dédié.

## Ce qui ne va jamais dans Git

- `wp-config.php`, `.env`, identifiants, clés API, exports de base de données
- `wp-content/uploads/`
- `node_modules/`, `vendor/` (sauf si le déploiement l'exige)
- Les fichiers de build générés, sauf choix explicite du projet

Les secrets passent par les **GitHub Secrets** (*Settings → Secrets and variables → Actions*).

## Questions

Équipe dev : [technique@mojocom.fr](mailto:technique@mojocom.fr)
