# 🔁 Mission 3 : Mise en place d’une stratégie CI/CD

## Automatiser les tests et garantir la qualité du code

### Étapes réalisées :

- Configuration de `.gitlab-ci.yml` pour intégrer :
  - Linting (ESLint)
  - Tests automatisés (unitaires via Jest)
- Ajout des badges dans le `README.md` : build status, couverture, etc.
- Intégration de **Husky** pour des hooks en local (`pre-commit`, `pre-push`)
- Mise en place de **Commitizen** pour des commits standardisés (`feat`, `fix`, etc.)

### Résultat :

Chaque commit déclenche automatiquement un pipeline CI. Le code est testé, vérifié, et validé avant d’être mergé.
