🚀 Mission 2 : Mise en ligne du projet TicTacToe

🎯 Objectif

Mettre en ligne automatiquement l’application TicTacToe via Render, avec un workflow GitHub Actions pour exécuter les tests à chaque push ou pull request, et un déploiement automatique côté Render pour 3 environnements (dev, staging, main).

⸻

🧱 Structure du projet
	•	index.js : point d’entrée principal.
	•	public/ : dossier d’assets statiques.
	•	.github/workflows/test.yml : pipeline GitHub Actions de tests.
	•	Branches :
	•	dev → environnement Render Dev
	•	staging → environnement Render Staging
	•	main → environnement Render Production

⸻

⚙️ Pipeline GitHub Actions

✅ Objectif :
	•	Vérifie que l’application fonctionne correctement (via npm test) avant tout déploiement.

🧪 Fichier .github/workflows/test.yml : 

`name: Run Tests

on:
  push:
    branches: [main, dev, staging]
  pull_request:
    branches: [main, dev, staging]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test`

✅ Ce pipeline se lance automatiquement pour chaque push ou PR sur main, dev ou staging.

⸻

🚀 Déploiement via Render

🔗 Environnements configurés sur Render :
dev -> TicTacToe-DEV -> https://tictactoe-dev-s4fi.onrender.com
staging -> TicTacToe-Staging -> https://tictactoe-1-g87f.onrender.com
prod -> TicTacToe - > https://tictactoe-7987.onrender.com


•	Chaque service Render est lié à une branche Git via GitHub (Render détecte automatiquement les pushs).
•	Le déploiement est géré automatiquement par Render, pas besoin de webhook ou de commande curl.

