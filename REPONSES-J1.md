Q1. Quels sont les trois dossiers ou fichiers principaux du projet, et le rôle de chacun ?
Front/ contient l’interface Vue qui permet d’afficher et de gérer les tâches.
Api/ contient le serveur Node.js/Express qui reçoit les requêtes et enregistre les tâches dans un fichier JSON.
docker-compose.yml indique à Docker comment lancer le front et l’API ensemble. Il définit aussi le volume qui conserve les données des tâches.

Q2. Lisez front/nginx.conf. Quand le navigateur demande /api/tasks, à qui nginx transmet-il la requête ? Et pour / ?
pour api/tasks, Nginx transmet la requête à l’API Node.js/Express sur le port 3000.
Pour /, Nginx sert directement sur ma page d’accueil de l’application Vue.

Q3. Que signifie l'état healthy affiché pour le service api ? Quelle ligne de docker-compose.yml le produit ?
L’état healthy signifie que l’API a réussi la vérification de santé effectuée par Docker. Cette vérification est révelée dans le bloc healthcheck : du service api dans  docker-compose.yml

Q4. Pourquoi le service front attend-il que l'API soit healthy avant de démarrer ?
Parce que le front a besoin de l’API pour charger et enregistrer les tâches. Docker attend que l’API réponde à son test de santé avant de démarrer le front.

Q5. Les tâches survivent à docker compose down mais pas à docker compose down -v. Pourquoi ?
docker compose down retire les conteneurs et conserve le volume où sont stockées les tâches. Avec -v, Docker supprime aussi ce volume. Au redemarrage, il crée un volume vide et les tâches ont disparaissent.

Q6. Le fichier front/Dockerfile contient deux instructions FROM. À quoi sert la première étape, et que contient l'image finale ?
La première étape utilise Node.js pour installer les dépendances et construire le site Vue. L’image finale contient Nginx; sa configuration et les fichiers du site construits à la première étape. Nginx utilise ces fichiers pour afficher le site dans le navigateur.

Q7. À l'étape 5, la version a changé sans toucher au code. Quel est l'intérêt de passer la configuration par des variables d'environnement ?
On peut réutiliser le même code avec des réglages différents. Par exemple, j’ai changé la version affichée en passant par  APP_VERSION=1.0.0  au lancement.

Q8. Quelle différence entre npm ci et npm install ? Pourquoi npm ci convient-il mieux à un pipeline ?
npm ci installe les versions exactes enregistrées dans package-lock.json. npm install peut mettre à jour ce fichier. En CI, npm ci permet de refaire la même installation à chaque exécution.

Q9. Quels codes de sortie avez-vous obtenus à l'étape 3 ? Comment un outil de CI s'en sert-il ?
J’ai obtenu 1 quand le lint a détecté la variable inutilisée, puis 0 a^rès l’avoir supprimée. La CI lit ce code pour savoir si l’étape a réussi (0) ou échouté (un code différent de 0).

Q10. Les tests de l'API (api/tests/) et ceux du front (front/tests/unit/) ne testent pas la même chose. Pour chacun, dites ce qui est testé et s'il s'agit de tests unitaires ou d'intégration.
Le front fait des tests unitaires sur le composant TaskItem (donc affichage du titre, case à cocher, bouton supprimer). L’API fait des tests d’intégration qui envoient des requêtes à ses routes et vérifient les réponses.