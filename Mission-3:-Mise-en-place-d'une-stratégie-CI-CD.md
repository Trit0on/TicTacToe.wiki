# 📚 Documentation des Workflows CI/CD

Ce document décrit les workflows CI/CD mis en place pour le projet, notamment les tests automatisés via GitHub Actions ainsi que les vérifications locales grâce à Husky.

## 📂 Structure des workflows

Les workflows disponibles dans `.github/workflows/` sont :

- `tests.yml` – **Tests automatisés** sur les branches `main`, `dev` et `staging`.
- `ci-nodejs.yml` – **Intégration continue** sur les branches `main` et `master`.

---

## 1️⃣ Tests Automatisés – `tests.yml`

**Déclencheurs (`on`) :**
- `push` et `pull_request` sur les branches : `main`, `dev`, `staging`

**Jobs exécutés :**

| Étape               | Description                                 |
|---------------------|---------------------------------------------|
| Checkout repository | Récupération du code                        |
| Setup Node.js       | Installation de Node.js version 18          |
| Install dependencies| Installation des dépendances avec `npm`     |
| Run tests           | Exécution des tests unitaires avec `npm test` |

---

## 2️⃣ Intégration Continue – `ci-nodejs.yml`

**Déclencheurs :**
- `push` et `pull_request` sur les branches : `main`, `master`

**Étapes :**
1. Checkout du dépôt
2. Setup de Node.js (v18)
3. Installation des dépendances via `npm install`
4. Exécution des tests unitaires avec `npm test`

---

## 3️⃣ Vérifications locales – Husky

Nous avons configuré **Husky** avec un hook `pre-commit` exécutant :

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"
npx lint-staged