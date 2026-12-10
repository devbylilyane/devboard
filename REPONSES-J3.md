# TP DevOps — Jour 3

## Q1. Relevez les notes de fiabilité (Reliability), de sécurité (Security) et de maintenabilité (Maintainability) de DevBoard, ainsi que le verdict du quality gate.

DevBoard a A en fiabilité et C en sécurité et A en maintenabilité. Le résultat du Quality Gate n’a pas encore été calculé.


## Q2. Qu'a répondu docker compose exec api whoami ? Pourquoi est-il préférable que l'API ne tourne pas en root ?

whoami affiche node. L’API tourne avec moins de droits que root et ça limite les dégâts en cas de problème.


## Q3. Que se serait-il passé sans le docker compose down -v de l'étape 2 ? Pourquoi ?

L’ancien volume appartenait à root. L’utilisateur node aurait pu être bloqué au moment d’y écrire et les nouvelles tâches auraient pu ne pas s’enregistre

## Q4. Quelle était la taille de l'image de l'API avant et après ? Qu'est-ce qui explique la différence ?

L’image de l’API est passée de 270 Mo à 267 Mo, soit 3 Mo de moins. Le nouveau Dockerfile garde uniquement les dépendances nécessaires pour lancer l’API et retire des outils comme npm, qui est bien introuvable dans le conteneur.

## Q5. Comparez les deux résultats. Où se trouvent les failles éventuelles, et menacent-elles les utilisateurs de DevBoard ? Pourquoi cela change-t-il l'urgence de la correction ?

Les failles signalées se trouvent dans les dépendances de développement de l’API et du front. L’audit des dépendances de production n’en détecte aucune. La correction est donc moins urgente pour les utilisateurs de DevBoard, mais elle reste importante pour les développeurs et la CI.

## Q6. Quels tags portent vos deux images ? D'où vient chacun, et pourquoi le v du tag Git a-t-il disparu ?

1.0.0 est la version complète et 1.0 garde les deux premiers chiffres. Le workflow les crée à partir du tag Git v1.0.0 en gardant la partie numérique. Il ajoute aussi latest automatiquement pour cette version stable.

## Q7. Pourquoi la publication sur GHCR n'a-t-elle demandé la création d'aucun secret ? Que se passerait-il si le job n'avait pas la permission packages: write ?

GitHub Actions fournit déjà le jeton GITHUB_TOKEN. Avec packages: write, le job peut publier les images sur GHCR. Sans cette permission, la publication serait refusée.

## Q8. Quelle version affiche /api/health ? Pourquoi, alors que vous n'avez passé aucune variable d'environnement au lancement ?

Après avoir lancé l’image de l’API publiée sur GHCR, j’ai vérifié que /api/health renvoie ok et affiche la version 1.0.0. Cette version vient du tag Git v1.0.0 et a été intégrée à l’image lors de sa construction via APP_VERSION.

## Q9. Quels paquets vulnérables Trivy a-t-il trouvés, avec quelle gravité et quelle version corrigée ? Retrouvez-vous les paquets signalés par npm audit ? Qu'est-ce qui a été publié pour l'API ?

npm audit --omit=dev a signalé 7 vulnérabilités (3 faibles et 4 élevées). Le scan Trivy a fait échouer le job, donc l’image API 0.0.1-test n’a pas été publiée sur GHCR.
Trivy a signalé 7 vulnérabilités de gravité élevée. Parmi les paquets visibles dans le rapport, il y a body-parser (correctifs 1.20.3 et 1.20.9), path-to-regexp (0.1.10, 0.1.12 et 0.1.13) et qs (6.7.3). De son côté, npm audit --omit=dev a signalé 7 vulnérabilités, dont 3 faibles et 4 élevées. Le scan Trivy a bloqué la publication de l’image API 0.0.1-test sur GHCR

## Q10. Quelles sont les trois sources surveillées par ce fichier ? Pourquoi est-il utile de surveiller aussi les actions GitHub, alors qu'elles sont désignées par une empreinte fixe ?

Dependabot surveille les dépendances npm, les images de base Docker et les actions GitHub. Une empreinte fixe pointe toujours vers le même commit. Si une nouvelle version d’une action corrige une faille, Dependabot peut proposer une pull request pour mettre à jour cette empreinte.

## Q11. La branche test/scan-rouge contenait une version d'Express pleine de failles. Pourquoi Dependabot n'a-t-il émis aucune alerte ?

Dependabot surveille les dépendances de la branche par défaut, main pour ses alertes. L’ancienne version d’Express est restée sur test/scan-rouge. Trivy l’a détectée parce qu’il a analysé l’image construite à partir du tag de test.

## Q12. Quel verdict SonarQube Cloud a-t-il rendu, et pour quelle condition ? Pourquoi ESLint n'a-t-il rien signalé ? La fusion était-elle bloquée ?

SonarQube a fait échouer le contrôle qualité parce que le nouveau code a reçu la note C en fiabilité, alors qu’il fallait A. La fonction renvoie toujours « Terminée ». Les règles ESLint du projet ne détectent pas ce problème. La fusion restait possible, car le contrôle SonarQube était facultatif.