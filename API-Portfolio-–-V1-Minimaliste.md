Contexte : ce repo fait partie du projet global API Portfolio.

Objectif : version minimaliste pour tester GitHub Actions et la CI/CD.

Technique : Symfony minimal, PHPUnit pour tests unitaires, endpoints JSON REST.

CI/CD : GitHub Actions exécute les tests automatiquement.

Remarque : pas besoin d’installer PHP 8.3, Docker ou Symfony localement pour cette version.

Tu peux aussi ajouter un schéma ou un diagramme simple qui montre le flux du test :

Push / PR → GitHub Actions Runner → PHPUnit → Test des endpoints → Résultat ✅ / ❌