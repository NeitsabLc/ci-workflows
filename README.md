# Neitsab CI workflows

Workflows GitHub Actions réutilisables par les projets publics Neitsab.

Ce dépôt ne contient ni secret, ni inventaire de serveurs, ni commande de
déploiement. Les dépôts appelants doivent épingler chaque workflow avec le SHA
Git complet d’une révision contrôlée.

## Workflows disponibles

- `reusable-conventional-title.yml` valide les titres de pull request selon
  Conventional Commits ;
- `reusable-betterleaks.yml` analyse les commits et l’arbre proposé avec
  Betterleaks, publie le rapport SARIF et le conserve sept jours.

Les tests applicatifs, Liquibase, les images et le statut final
`Qualite et tests` restent définis dans chaque application.
