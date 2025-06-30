### Réparation du code après erreur d’un nouveau développeur

Un nouveau développeur a rejoint l’équipe et a accidentellement introduit un bug lors de ses premières modifications. Le code ne compile plus / plante dans certaines conditions.

**Étapes à réaliser :**

* Analyse des différences avec les dernières versions stables (comparaison des commits / fichiers modifiés)

* Identification précise du bug en fonction des fichiers et lignes impactés

* Correction du code en rétablissant les bonnes pratiques et la logique d’origine

   **OU**

* `git revert 'HASH DU COMMIT'`

* Commit de la version corrigée avec message clair dans Git

* Ajout de paramètres de sécurité sur le projet (Protéger la branche principale, validations nécessaires pour la fusion de branches, etc.)

**Bug du développeur débutant :**

Le développeur débutant à modifié le fichier .husky/pre-commit qui permettait de réaliser les tests de formatage/linting

**Résultat :**

Le code fonctionne à nouveau comme prévu, il faut désormais plus de 2 validations nécessaires par les développeurs du projet pour fusionner une branche sur la branche principale. Et le fichier de pre-commit a été fixé.