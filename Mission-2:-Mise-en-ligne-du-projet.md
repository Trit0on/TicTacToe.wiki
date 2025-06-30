🚀 Mission 2 : Mise en ligne du projet TicTacToe

🎯 Objectif

Mettre en ligne automatiquement l’application TicTacToe via Render, avec un workflow GitHub Actions pour exécuter les tests à chaque push ou pull request, et un déploiement automatique sur Render pour 3 environnements : dev, staging et main.

⸻

🧱 Structure du projet
	•	index.js : point d’entrée principal de l’application.
	•	public/ : dossier contenant les assets statiques.
	•	.github/workflows/test.yml : pipeline GitHub Actions pour les tests.
	•	Branches Git :
	•	dev → déploiement vers l’environnement Render Dev
	•	staging → déploiement vers l’environnement Staging
	•	main → déploiement vers l’environnement Production

⸻

⚙️ Pipeline GitHub Actions

✅ Objectif :

Exécuter automatiquement les tests (npm test) pour s’assurer que l’application fonctionne correctement avant tout déploiement.

🧪 Fichier .github/workflows/test.yml : 


    name: Run Tests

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
        run: npm test

 Ce pipeline se déclenche automatiquement à chaque push ou pull request vers les branches main, dev ou staging.

🚀 Déploiement via Render

🔗 Environnements configurés :


| Description   | Nom Render    | URL       |
| ------------- | ------------- | -------------|
| dev  | TicTacToe  |https://tictactoe-dev-s4fi.onrender.com|
| staging  | TicTacToe-Staging  |https://tictactoe-1-g87f.onrender.com|
| prod  | TicTacToe  |https://tictactoe-7987.onrender.com|

	•	Chaque service Render est lié à une branche Git spécifique sur GitHub.
	•	Render détecte automatiquement les pushs et déclenche le déploiement.
	•	Aucun webhook ou commande curl n’est nécessaire : tout est automatisé côté Render.