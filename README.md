# Usine du lycée — relais public

Ce dépôt ne contient que la recette qui fait tourner l'usine du lycée sans arrêt sur les serveurs de GitHub
(`.github/workflows/usine.yml`). Pour un dépôt public, les minutes de GitHub sont illimitées.

- Le code, les modèles 3D et les rapports restent dans le dépôt privé du projet.
- Chaque passage lit ce dépôt privé avec le jeton `VILLE3D_JETON` (secret de ce dépôt, jamais écrit en clair), fait
  travailler l'usine (création d'objets, collisions, physique, textures, verdicts) et publie son rapport dans le dépôt
  privé, branche `usine`.
- Chaque passage réussi lance le suivant ; un horaire toutes les 6 heures relance la chaîne si elle s'est arrêtée.

Les journaux des passages (onglet Actions) sont visibles de tous.
