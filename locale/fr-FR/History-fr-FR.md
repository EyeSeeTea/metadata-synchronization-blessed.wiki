# Historique

Pour tous les types de synchronisation (évènements, données agrégées, métadonnées), il y a un historique. Toutes les tentatives de synchronisation (manuelles, exécution des règles de synchronisation) sont sauvegardées dans l'historique.



![History/Untitled.png](History/Untitled.png)

Vous pouvez trier les éléments de l'historique selon la règle ou le résultat (succès, erreur). Chaque entrée présente les mêmes informations qui apparaissent à la suite de la synchronisation :

- Résultat: succès ou erreur.
- Résumé : nombre de valeurs qui ont été synchroniséeseffacées, mises-à-jour, créées) ou ignorées
- Réponse JSON : la réponse brute de l'instance de destination
- Statistiques de données (seulement pour évènements et données agrégées)La liste d'éléments de données créés / mis-à-jour / effacés… avec le nombre de valeurs de données (pas désagrégées par option de catégorie)

![History/Untitled%201.png](History/Untitled%201.png)


L'historique est un registre qui rend le processus reproductible. Il est particulièrement utile lors des synchronisations complexes où il est possible de perdre de vue ce qui a été fait et ce qui manque.

![History/history.gif](History/history.gif)