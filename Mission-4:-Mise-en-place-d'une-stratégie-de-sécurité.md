# 🔐 Mission 4 : Mise en place d’une stratégie de sécurité

## Réflexion autour d’un incident de sécurité simulé

### Étapes réalisées :

- Création d’un fichier `SECURITY.md` décrivant :
  - Que faire en cas d'incident
  - Qui contacter
  - Les étapes pour isoler et relancer l'application
- Simulation d’un incident de type **défacement** (message modifié sur la page)
- Analyse du problème : absence de sanitation sur les inputs
- Correction du code et validation du correctif
- Mise en place des bonnes pratiques :
  - Pas de secrets dans le code
  - Fichier `.env` ignoré, `.env.example` fourni
  - Inputs utilisateurs validés et nettoyés

### Résultat :

L’incident est bien géré et documenté. Le projet respecte désormais plusieurs standards de sécurité. Une réflexion collective a été menée sur la prévention.
